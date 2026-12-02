# maitre-d

*Seats each request when its model is ready.*

maitre-d is a gateway that sits in front of one or more [oMLX](https://github.com/jundot/omlx) servers. It queues requests by model and controls when each one is sent, so that model swaps are managed in one place and optimized across servers.

> **Status: design stage.** There is no code in this repo yet. The design is written up in [docs/design.md](docs/design.md), and the planned settings are shown in [config.example.json](config.example.json). Both may change before the first release.

## The problem

oMLX loads a model when a request names it and evicts idle models when memory is short. That works well until two models that cannot both fit in memory are wanted at the same time. A request for the second model is not queued: oMLX refuses it with HTTP 507 in about a second, and the busy model carries on.

With one client, a retry loop in the client is enough. With several workflows and harnesses sharing a server, each one retrying on its own, two things go wrong:

- **Thrashing.** The server swaps models back and forth and spends its time loading instead of generating.
- **Starvation.** One model stays busy, and requests for any other model never get a turn.

maitre-d exists to avoid both at once, so that each server can run the largest model it can hold while several callers share it.

## How it works

- Every request joins a first-in, first-out queue for its model. The queues are shared across all the servers maitre-d fronts.
- A request is bound to a server only when it is sent, not when it arrives.
- A server keeps serving its current model until that model goes idle, or until other requests have waited long enough to justify the cost of a swap. A hard limit on waiting time guarantees that every model gets a turn.
- When a server switches, maitre-d stops sending it requests for the old model, lets the ones in flight finish, and then sends the first request for the new model. A stream is never cut off.
- Before sending, maitre-d checks that the model fits under the server's current memory ceiling, and does not send a request it expects to be refused.

maitre-d does not load or unload models itself. oMLX does that. maitre-d only decides when each request goes to which server.

## Planned for the first release

- A command-line program written in Go, using only the Go standard library.
- Settings in a JSON config file. Every timing value has a default and can be changed.
- OpenAI-compatible `/v1/chat/completions` and `/v1/models`, and Anthropic-compatible `/v1/messages`, streaming and non-streaming. Clients only change their base URL.
- Servers and models are discovered from what each oMLX server reports, so models can be added or removed while maitre-d runs.
- Model names are matched exactly and are case-sensitive. maitre-d does no aliasing: use the same model name on every server.
- Optional API key for callers. By default, calls from the same machine need no key and calls from other machines do.

## Documentation

- [Design](docs/design.md): queues, scheduling rules, defaults, and limits.
- [Example config](config.example.json): the planned settings and their default values.

## License

[Apache-2.0](LICENSE).

maitre-d is an independent project and is not affiliated with oMLX.
