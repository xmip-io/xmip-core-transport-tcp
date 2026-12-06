# xmip-core-transport-tcp

TCP transport: the Transmission Control Protocol, one connection one Stream, closed to end it. A Receive Location listens and takes each connection's bytes as one Stream; a Send Location connects, writes the Message and closes. A technology of [xmip-core-transport](https://github.com/xmip-io/xmip-core-transport).

A Receive Location keeps the listener its open binds (`Configured::listening`, `transport::kept::Kept`), so a sender that connects between two receives waits in its backlog for the next. An arrival's origin is its peer, `tcp://<peer>`, which ADR-0019 clause 8 calls an inferred identity rather than an absent one. A send writes the Message to its connection as it is read from the Ledger, a piece at a time, never whole in memory (`Sending::Streamed`).

## Acknowledgement

Acceptance is at-most-once here. Raw TCP frames a Stream by the connection
itself, closed to end it, and has no application-level reply: the sender's
write completed when its kernel took the bytes, so there is nobody left to
tell how the receive cycle ended. The body is the connection, read to its end
as the runtime asks, never whole in memory. Because the sender is done
already, a node's stop drains what is queued in the listener's backlog
before it closes it (`xmip-core-runtime`'s `receiving::drain`; ADR-0018,
amendment 2026-10-15).

A connection ends as TCP ends it, closed by both sides. Since the close
frames the Stream, its sender closes first and keeps the connection waiting
to close, its port held two minutes on Windows and one on Linux: one
connection a Message, never kept. A sender of many Messages to one far end
uses a technology whose protocol carries many on one kept connection — the Hypertext Transfer Protocol (HTTP),
the Minimal Lower Layer Protocol (MLLP), syslog over TCP, WebSocket (ADR-0018,
amendment 2026-10-21).

## Security

- **The wire.** On receive, Xmip's mutual TLS (Transport Layer Security) where the Location says `tls = true`, else the clear. TLS is terminated on every connection with the guard the node hands every transport it builds (`transport::Guard`): the node's `[provision.receive]` certificate, and the client's verified against the anchors given there (ADR-0033, amendment 2026-10-19). This is the one transport that keeps the node's guard. On send, the clear: a Send Location takes no `tls`.
  - The handshake finishes before a byte of content is read, under the guard's own bound, the node's `[tuning] receive_handshake`; the Location's `timeout` is put back for the content, so a client slow between its handshake messages is answered, and one whose content stalls is let go after that wait (ADR-0033, amendment 2026-10-20).
  - What the handshake proved, the client certificate's subject, issuer and fingerprint and that they verified, is written on the arrival under `context::property`'s `tls.peer.*` names, for the identity gates to claim and record as `mutual-tls`.
  - A client the handshake refuses is that client's failure alone, and the Location takes the next. A Location asking for TLS on a node with no `receive` certificate is refused as it is built, and a build without the crate's `tls` feature refuses `tls = true` in words; the service links tcp with it (`transport-tcp` in the root `Cargo.toml`).
- **What it presents.** Nothing, either way: the crate declares no frame (`Configured::FRAMES`), and a TCP Location naming a `secret` is refused as its node starts.
- **Not spoken yet** (open problem 278): TLS on send. In the assembled service a Receive Location in the clear meets open problem 196: no authenticator verifies a peer's address, so a sender that TLS did not prove is refused at the gates.

## The declaration

`src/declaration.rs` declares `timeout` and `tls` and the scheme `tcp`, which `Configured` reads; the crate builds with its `declaration` feature alone, as the capability's guide says: [The declaration](https://github.com/xmip-io/xmip-core-transport/blob/main/doc/adding-a-transport.md#the-declaration). Its `tls` feature, being code, turns the default on.

| setting | side | default | what it sets |
| --- | --- | --- | --- |
| `timeout` | both | optional | the wait for a connection, and on one that stalls |
| `tls` | receive | `false` | whether a receive terminates TLS with the node's certificate |

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
