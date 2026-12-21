# grpc-dc examples — the catalog

Every runnable example in the grpc-over-datachannels project,
indexed by language and scenario. This repository is a
**generated catalog** (version v0.58.1): it copies no code, so it
cannot drift — each entry links to the example in the main
repo at this release's tag, where it is tested by the same
CI that tests the runtimes.

[Guided lessons and Docker projects](https://github.com/browser-grpc/grpc-over-datachannels/blob/v0.58.1/EXAMPLES.md)

New here? Run your first RPC in the browser, no install:
[live generator](https://browser-grpc.github.io/grpc-over-datachannels/app/).


## Support

If this project saves you time, Bitcoin tips help keep it maintained — gratefully accepted at [bc1qxmuahw98un4e5j84we4yptxncsy83c4pcx3dln](bitcoin:bc1qxmuahw98un4e5j84we4yptxncsy83c4pcx3dln).

## Scenarios

- **Echo in every language** — the same unary / server-streaming /
  client-streaming / bidi service in all sixteen languages:
  [gallery](https://browser-grpc.github.io/grpc-over-datachannels/gallery.html).
- **Event bus** — publish/subscribe as a gRPC service:
  [browser-grpc/eventbus](https://github.com/browser-grpc/eventbus).
- **Kafka clients** — produce/consume through the Rust proxy:
  [browser-grpc/kafka-proxy](https://github.com/browser-grpc/kafka-proxy).
- **Browser starter** — browser client ↔ Node server with
  WebSocket signaling: [`examples/starter`](https://github.com/browser-grpc/grpc-over-datachannels/tree/v0.58.1/examples/starter).
- **WebRTC-Direct** — signaling-free Echo in every language
  (direct, TURN, and STUN peer modes, compose included):
  [`examples/direct`](https://github.com/browser-grpc/grpc-over-datachannels/tree/v0.58.1/examples/direct).
- **VoxelSeed** — the procgen voxel dashboard (WebGPU):
  [play it](https://voxelseed.lunchgamer.com/) ·
  [source](https://github.com/browser-grpc/grpc-over-datachannels/tree/v0.58.1/examples/browser/voxelseed).

## Examples by language (441 files)

| Language | Example files | In the main repo | First run |
|---|---|---|---|
| C | 21 | [examples](https://github.com/browser-grpc/grpc-over-datachannels/tree/v0.58.1/c/examples) · [readme](https://github.com/browser-grpc/grpc-over-datachannels/blob/v0.58.1/c/README.md) | `docker build -f docker/c.Dockerfile -t grpc-dc-c . && docker run --rm grpc-dc-c` |
| C++ | 31 | [examples](https://github.com/browser-grpc/grpc-over-datachannels/tree/v0.58.1/cpp/examples) · [readme](https://github.com/browser-grpc/grpc-over-datachannels/blob/v0.58.1/cpp/README.md) | `docker build -f docker/cpp.Dockerfile -t grpc-dc-cpp . && docker run --rm grpc-dc-cpp` |
| C# | 58 | [examples](https://github.com/browser-grpc/grpc-over-datachannels/tree/v0.58.1/csharp/examples) · [readme](https://github.com/browser-grpc/grpc-over-datachannels/blob/v0.58.1/csharp/README.md) | `cd csharp && dotnet run --project tests -- TestEcho` |
| Dart | 27 | [examples](https://github.com/browser-grpc/grpc-over-datachannels/tree/v0.58.1/dart/examples) · [readme](https://github.com/browser-grpc/grpc-over-datachannels/blob/v0.58.1/dart/README.md) | `docker build -f docker/dart.Dockerfile -t grpc-dc-dart . && docker run --rm grpc-dc-dart` |
| Go | 18 | [examples](https://github.com/browser-grpc/grpc-over-datachannels/tree/v0.58.1/go/examples) · [readme](https://github.com/browser-grpc/grpc-over-datachannels/blob/v0.58.1/go/README.md) | `docker build -f docker/go.Dockerfile -t grpc-dc-go .` |
| Java | 50 | [examples](https://github.com/browser-grpc/grpc-over-datachannels/tree/v0.58.1/java/examples) · [readme](https://github.com/browser-grpc/grpc-over-datachannels/blob/v0.58.1/java/README.md) | `docker build -f docker/java.Dockerfile -t grpc-dc-java . && docker run --rm grpc-dc-java` |
| JavaScript | 21 | [examples](https://github.com/browser-grpc/grpc-over-datachannels/tree/v0.58.1/js/examples) · [readme](https://github.com/browser-grpc/grpc-over-datachannels/blob/v0.58.1/js/README.md) | `node js/examples/echo_demo.js   # all four method shapes, in-memory pair` |
| Kotlin | 24 | [examples](https://github.com/browser-grpc/grpc-over-datachannels/tree/v0.58.1/kotlin/examples) · [readme](https://github.com/browser-grpc/grpc-over-datachannels/blob/v0.58.1/kotlin/README.md) | `docker build -f docker/kotlin.Dockerfile -t grpc-dc-kotlin . && docker run --rm grpc-dc-kotlin` |
| Lua | 31 | [examples](https://github.com/browser-grpc/grpc-over-datachannels/tree/v0.58.1/lua/examples) · [readme](https://github.com/browser-grpc/grpc-over-datachannels/blob/v0.58.1/lua/README.md) | `docker build -f docker/lua.Dockerfile -t grpc-dc-lua . && docker run --rm grpc-dc-lua` |
| PHP | 21 | [examples](https://github.com/browser-grpc/grpc-over-datachannels/tree/v0.58.1/php/examples) · [readme](https://github.com/browser-grpc/grpc-over-datachannels/blob/v0.58.1/php/README.md) | `docker build -f docker/php.Dockerfile -t grpc-dc-php . && docker run --rm grpc-dc-php` |
| Python | 21 | [examples](https://github.com/browser-grpc/grpc-over-datachannels/tree/v0.58.1/python/examples) · [readme](https://github.com/browser-grpc/grpc-over-datachannels/blob/v0.58.1/python/README.md) | `cd python && python3 -m unittest tests.test_echo -v` |
| Ruby | 21 | [examples](https://github.com/browser-grpc/grpc-over-datachannels/tree/v0.58.1/ruby/examples) · [readme](https://github.com/browser-grpc/grpc-over-datachannels/blob/v0.58.1/ruby/README.md) | `docker build -f docker/ruby.Dockerfile -t grpc-dc-ruby . && docker run --rm grpc-dc-ruby` |
| Rust | 14 | [examples](https://github.com/browser-grpc/grpc-over-datachannels/tree/v0.58.1/rust/examples) · [readme](https://github.com/browser-grpc/grpc-over-datachannels/blob/v0.58.1/rust/README.md) | `cd rust && cargo test --locked --test echo_e2e` |
| Scala | 23 | [examples](https://github.com/browser-grpc/grpc-over-datachannels/tree/v0.58.1/scala/examples) · [readme](https://github.com/browser-grpc/grpc-over-datachannels/blob/v0.58.1/scala/README.md) | `docker build -f docker/scala.Dockerfile -t grpc-dc-scala . && docker run --rm grpc-dc-scala` |
| Swift | 26 | [examples](https://github.com/browser-grpc/grpc-over-datachannels/tree/v0.58.1/swift/examples) · [readme](https://github.com/browser-grpc/grpc-over-datachannels/blob/v0.58.1/swift/README.md) | `docker build -f docker/swift.Dockerfile -t grpc-dc-swift .` |
| Zig | 34 | [examples](https://github.com/browser-grpc/grpc-over-datachannels/tree/v0.58.1/zig/examples) · [readme](https://github.com/browser-grpc/grpc-over-datachannels/blob/v0.58.1/zig/README.md) | `docker build -f docker/zig.Dockerfile -t grpc-dc-zig .` |

Generated code may be used without restriction (see
GENERATED-CODE-LICENSE.md); everything else is Apache-2.0
(see LICENSE). Background and design posts:
[project blog](https://c100k.blogspot.com/).
