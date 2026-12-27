# rustp2pmesh

A learning project: building a peer-to-peer mesh in Rust, one step at a time.

**Status:** early. The program is an async TCP echo server built on Tokio, with one task per connection. Peer identity and networking are not finished.

```bash
cargo run
echo "hello" | nc 127.0.0.1 9001
```
