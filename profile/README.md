## `@rsocket-ts`

A TypeScript implementation of [**RSocket**](https://rsocket.io/) — Reactive Streams semantics over an
async binary transport, for browsers and Node.js. Four symmetric interaction models over one
connection: request/response, request/stream, fire-and-forget and channel, with application-level
flow control, fragmentation and session resumption.

Everything lives in one repository: **[rsocket-ts/rsocket-ts](https://github.com/rsocket-ts/rsocket-ts)**.

```sh
npm i @rsocket-ts/core @rsocket-ts/tcp-client
```

### Packages

| Package                                                                                                                                                                           | What it does                                                                                                |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| [`@rsocket-ts/core`](https://www.npmjs.com/package/@rsocket-ts/core)                                                                                                              | The transport-agnostic protocol engine: frames, interaction models, flow control, fragmentation, resumption |
| [`@rsocket-ts/tcp-client`](https://www.npmjs.com/package/@rsocket-ts/tcp-client) · [`-server`](https://www.npmjs.com/package/@rsocket-ts/tcp-server)                              | TCP transport                                                                                               |
| [`@rsocket-ts/websocket-client`](https://www.npmjs.com/package/@rsocket-ts/websocket-client) · [`-server`](https://www.npmjs.com/package/@rsocket-ts/websocket-server)            | WebSocket transport (browser + Node.js)                                                                     |
| [`@rsocket-ts/composite-metadata`](https://www.npmjs.com/package/@rsocket-ts/composite-metadata)                                                                                  | Composite metadata, well-known MIME and auth types, routing                                                 |
| [`@rsocket-ts/messaging`](https://www.npmjs.com/package/@rsocket-ts/messaging)                                                                                                    | Routing-oriented requester/responder API                                                                    |
| [`@rsocket-ts/adapter-rxjs`](https://www.npmjs.com/package/@rsocket-ts/adapter-rxjs)                                                                                              | RxJS Observable bindings                                                                                    |
| [`@rsocket-ts/graphql-apollo-link`](https://www.npmjs.com/package/@rsocket-ts/graphql-apollo-link) · [`-server`](https://www.npmjs.com/package/@rsocket-ts/graphql-apollo-server) | GraphQL over RSocket, via Apollo                                                                            |

### About this project

An **independent fork** of [`rsocket/rsocket-js`](https://github.com/rsocket/rsocket-js) that picks up
its stalled Flow → TypeScript rewrite ([upstream #158](https://github.com/rsocket/rsocket-js/issues/158))
and carries it forward: Node 24, strict TypeScript 6, a `Uint8Array` public API, dual ESM + CJS output,
and around twenty protocol fixes, each with regression tests. Developed independently — no pull requests
are sent upstream and upstream releases are not tracked.

The unscoped `rsocket-*` packages on npm belong to upstream and are unrelated. See
[FORK.md](https://github.com/rsocket-ts/rsocket-ts/blob/main/FORK.md) for a side-by-side comparison.

This is a young fork, so breaking changes are still possible between releases.
Bugs and questions: [rsocket-ts/rsocket-ts/issues](https://github.com/rsocket-ts/rsocket-ts/issues).
