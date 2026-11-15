# Networking

`std.net` is a native HTTP client with in-house TLS (no external TLS library).

- **HTTPS and HTTP/2 (ADR 0913, `std.net.31`):** the client offers ALPN `h2`; when the server selects it, HTTP/2 is used (HPACK, flow control), with idle connections pooled.
- **Proxies (ADR 0869, `std.net.30`):** `HTTP_PROXY`, `HTTPS_PROXY` (through `CONNECT`) and `NO_PROXY`.
- **Retry (ADR 0915):** following current browser behaviour, any method (POST included) is resent **once** on a fresh connection when a *reused* keep-alive connection dies before any response byte. Never after a partial response, and never on a fresh connection.
- **Server (ADR 1009, `std.net.32`):** the HTTP server waits for its listener and its parked keep-alive connections in an `epoll` set on Linux and a `kqueue` set on macOS.
- **OS signals (ADR 1011):** `os.signals` delivers signals as a `Channel[str]`, so a server can shut down cleanly.
- Record and replay (`ail run --record`) captures `std.net` calls, so networked programs can be tested offline.
