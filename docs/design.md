# maitre-d design

This document describes the design of maitre-d before any code is written. Details may change.

## Purpose

maitre-d is a gateway that queues requests to manage model swaps on one or more oMLX servers and to optimize those swaps across the servers. The aim is that each server can run the largest model it can hold while several workflows and harnesses share it.

maitre-d does not load or unload models itself; oMLX does that. By controlling when each queued request is sent, maitre-d must do two things at once:

- avoid too much switching between models, and
- avoid one model becoming "stuck" so that calls to other models never run.

It does this as the single entry point for the oMLX servers it fronts.

## oMLX behaviour the design relies on

Read from the oMLX source and observed in testing on oMLX 0.8.4:

- A model loads when a request names it. When memory is short, the least recently used idle model is evicted. A model with active requests is never evicted.
- If a request names a model that cannot fit beside a busy one, oMLX does not queue it. It answers HTTP 507 in about a second. The busy model is not interrupted.
- The same request succeeds once the busy model has finished.
- A request for a model that is in the middle of loading gets HTTP 409.
- A refused request can still evict idle models on its way to being refused.
- The memory ceiling is not fixed. It moves with what the rest of the machine is using, and an administrator can change it.
- A newly downloaded model appears in the server's model list without a restart.

## Terms

- **Resident model:** the model a server is currently serving.
- **Swap cost:** the measured time for a server to bring a model in, eviction included. maitre-d records it per server and model each time a swap happens.
- **Eligible server:** a server that lists the model and whose memory ceiling is large enough to hold it.

## Queues

- One first-in, first-out queue per model, shared across all servers.
- A request joins its model's queue on arrival and is bound to a server only when it is sent ("queue before route").
- A server with a free slot takes the oldest request for its resident model.
- While a request waits, maitre-d keeps the client connection alive.

## Eligibility

- maitre-d polls each server's model list on a short interval. A request for an unknown model triggers one refresh before it is rejected.
- If a model disappears and no eligible server remains, its queued requests fail at once with a clear error.
- If a server answers "not found" when a request is sent, the server is dropped from that model's list and the request goes back into the queue at its original position.
- If a server answers "too large", that server is marked ineligible for that model until the server's ceiling or the model changes.
- An operator can add an allow list or a deny list on top of discovery.
- Model names are matched exactly and are case-sensitive, on the name each server reports. maitre-d does no aliasing and does not detect mismatched names. Two servers that report the same model under different names are treated as holding two different models; the only symptom is that they never share load for it.

## Scheduling

The policy is drain-then-switch, with a floor on how long a model stays and a ceiling on how long a request waits.

### When a server switches

Each server looks at the shared queues and switches when one of these is true:

- **Idle:** its resident model has nothing queued and nothing in flight for a short linger.
- **Pressure:** its resident model has held the server for at least `min_resident`, and the requests waiting for another model have together waited more than `k` times the swap cost.
- **Ceiling:** the oldest waiting request has reached `max_wait`. This overrides the floor.

### How a server switches

1. **Drain.** Stop sending the server new requests for the resident model. Let the ones in flight finish. A stream is never cut off.
2. **Swap.** Send the first request for the waiting model and let oMLX evict the now-idle model. Record how long the load took as that model's swap cost.
3. **Protect the new turn.** The incoming model gets its own `min_resident`, and everything that was queued for it at swap time is served before it can be drained.

### Which server switches

- Only eligible servers are considered.
- An idle server is chosen first, then one that is past its floor.
- A server is preferred if its resident model has little demand or is also resident on another server.
- Ties go to the server with the lowest load time for the model.
- A server that is draining toward a model registers a claim on that model's queue, so that other servers do not all switch to the same model.
- When a request is sent, the server that last served the same session is preferred, to reuse its cache, but a request never waits for that server.

### Default values

| Setting | Default | Meaning |
| --- | --- | --- |
| `min_resident` | 3 x swap cost, and at least 30 s | How long a model holds a server before pressure can move it |
| `k` | 2 | Waiting requests must have accumulated `k` x swap cost of waiting before a swap is worth it |
| `max_wait` | 5 min | The longest a request waits before a swap is forced |
| linger | 2 s | How long a server stays on an idle model before it is free to switch |

All four can be changed in the config file.

### Bounds

- No request waits longer than `max_wait` plus one drain and one load.
- While busy, each server swaps at most once per `min_resident`.

### Known limit

A workload that strictly alternates single requests between two models needs a swap every time, whatever the policy. maitre-d reports its swap rate so that this is visible.

## Fit check and retries

Because a refused request can evict idle models, maitre-d reads each server's memory ceiling at the moment of sending and does not send a request it expects to be refused.

Retries are a backstop behind that check, not the main mechanism:

| Setting | Default |
| --- | --- |
| Retry on | HTTP 507, HTTP 409, and connection errors. Not 400 or 404. |
| Backoff | Starts at 2 s, doubles each time, capped at 30 s, with jitter |
| Budget | 10 to 15 minutes; it should be longer than the longest expected generation |
| When the budget is spent | The request fails with a clear error. It never hangs silently. |

These values can also be changed in the config file.

## API

- OpenAI-compatible `/v1/chat/completions` and `/v1/models`.
- Anthropic-compatible `/v1/messages`.
- Streaming and non-streaming for both.

maitre-d only needs the `model` field of a request to queue it, so other endpoints can be passed through later. Clients change only their base URL.

## Access and keys

- By default, a call from the same machine needs no key and a call from another machine does.
- The administrator can change either: require a key from the same machine, or accept calls from other machines without one.
- maitre-d starts whether or not a key is configured.
- Keys are held in a key file that only the owning user can read. This covers the key callers present to maitre-d and the key maitre-d presents to each oMLX server. Keys are never written to the JSON config file and never logged.

## Configuration and running

- A `-config` flag gives the path to the JSON config file. The default is `maitre-d/config.json` under the user's config directory.
- The config is read at start and reloaded on SIGHUP. A config that fails validation is rejected and the running one is kept.
- A `-print-config` flag prints the defaults.
- maitre-d runs in the foreground and logs to standard output. On SIGINT or SIGTERM it stops accepting requests and lets the ones in flight finish. It does not turn itself into a background service.
- It listens on `127.0.0.1:8080` by default.

## Deployment notes

- For a single oMLX server, maitre-d runs on the same machine.
- For several servers, maitre-d runs on one machine and reaches each server by the URL in its config. Each of those oMLX servers must be set to accept calls from that machine.
- oMLX should be reachable only through maitre-d. A client that calls oMLX directly bypasses the queue.
- Each client's own timeout must be longer than maitre-d's wait budget.

## Implementation rules

- Written in Go, using only the Go standard library.
- No code is copied from other projects.

## Open questions

- What oMLX returns for a request that names a model deleted since the last poll.
- The format of the key file.
- oMLX has its own per-model alias setting, which changes the name a server reports. The release notes will need to cover it alongside the advice to use matching names.
