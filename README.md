# coap

English | [简体中文](README.zh-CN.md)

Pure-Lin RFC 7252 Constrained Application Protocol (CoAP) binary codec, RFC 7959 Block1/Block2 option support, RFC 7641 Observe registry, and `std.net` UDP client/server for the [Lin](https://github.com/linlang-dev/lin) programming language (`>=0.22.0`).

## Features

- **Structured Errors (`CoapError`)**: All fallible APIs return `T ! CoapError` with `CoapErrorKind` (`InvalidInput`, `Protocol`, `LimitExceeded`, `Timeout`, `Io`, `Internal`) implementing `Eq` and `ToString`.
- **Zero third-party dependencies & 100% `[pure]`**: Zero third-party dependencies and zero FFI (`std.ffi` / `@Extern` / `@Link`); raw byte/string conversion and cloning helpers delegate to the published pure-Lin `lin-community/bytes` (`>=0.3.1`) package, while byte equality uses native `Slice[U8]` comparison. Core binary codec (`src/coap.lin`, `src/errors.lin`, `src/message.lin`, `src/options.lin`) has zero OS or networking imports and compiles on all Lin targets including bare-metal microcontrollers, WebAssembly (`wasm32`), JavaScript, and native hosts.
- **Full RFC 7252 Message Codec**:
  - Message Types (`CON`, `NON`, `ACK`, `RST`) and Message Codes (`Empty`, `GET`, `POST`, `PUT`, `DELETE`, `2.01`..`2.05`, `4.00`..`4.15`, `5.00`..`5.05`) with `CodeClass()`, `CodeDetail()`, `CodeString()`, `Name()`, and `ToString()`.
  - RFC 7252 §3.1 4-bit, 8-bit (`+13`), and 16-bit (`+269`) extended option delta and length encoding/decoding with stable canonical sorting of options and RFC 7252 §3.2 variable-length unsigned integer helpers.
  - Strict RFC 7252 §3 & §4.1 packet validation (version, token length `0..8`, empty message invariants, reserved option nibble `15`, and `0xFF` payload marker with non-empty payload).
- **RFC 7959 Block-Wise Transfer (`BlockOption`)**: Full `Block1` and `Block2` encoding/decoding (`16..1024` byte block sizes, 20-bit block numbers, `M` bit, and reserved `SZX=7` rejection).
- **RFC 7641 Observe, Deduplication & Transport DIP (`src/observe.lin`)**: `ObserveRegistry` (`Register`, `Deregister`, `DeregisterPeer`, `HandleReset`, `Count`, `CountForPath`, `NextSequence`, `BuildNotifications`, `ExtractObserveOption`), `MidDedupCache` (`DEFAULT_DEDUP_WINDOW_MS = 247_000`, `CheckAndRecord`, `Len`), and the `CoapDatagramTransport` trait for plugging custom DTLS/Noise/PSK or plain UDP transports beneath CoAP logic.
- **Retransmission Backoff (`src/retransmit.lin`)**: `TransmissionConfig` and `RetransmitTracker` for exponential RFC 7252 confirmable retransmission scheduling.
- **Ergonomic Builders**: `SetUriPath`, `GetUriPath`, `SetUriQuery`, `GetUriQuery`, `SetContentFormat`, `GetContentFormat`, `NewAck`, `NewReset`, `BuildResponse`, and `BuildTextResponse`.
- **UDP Client & Server (`@When(BuildTarget.HAS_NET)`)**: `CoapClient` (`Dial`, `Send`, `Get`, `Post`, `Put`, `Delete`) and lightweight `CoapServer` (`Bind`, `ServeOne`, `Serve`) built on `std.net.UdpSocket`. Supports IPv4 and IPv6 endpoints (`"127.0.0.1"`, `"::1"`, resolvable hostnames), sends directly from `Slice[U8]` without `String` round-trips, and reuses a preallocated 65535-byte receive buffer (cleared before every datagram) across receives.

## Installation

```toml
[dependencies]
"lin-community/coap" = "0.2.3"
```

```bash
lin fetch
```

## Usage

### Pure Binary Codec (Works on Bare-Metal, WASM, JS, and Native)

```lin
import coap

pub fun Main() -> I64 {
	var req = coap.Message.New(.Confirmable, coap.MsgCode.GET, 0x7d34 as U16)
	req.SetUriPath("/sensors/temperature")
	req.SetUriQuery("unit=celsius")

	let wire = match coap.Encode(req) {
		.Ok(bytes) => bytes
		.Err(e) => {
			Println("encode error: " + e.ToString())
			return 1
		}
	}

	if let .Ok(decoded) = coap.Decode(wire) {
		Println(decoded.msgType.ToString() + " " + decoded.code.ToString() + " " + decoded.GetUriPath())
	}
	0
}
```

### UDP CoAP Server & Client (`std.net`)

```lin
import coap

fun Handle(req: coap.Message) -> ?coap.Message {
	if req.code == coap.MsgCode.GET && req.GetUriPath() == "/hello" {
		return .Some(coap.Message.BuildTextResponse(req, coap.MsgCode.CONTENT, "hello from lin coap"))
	}
	.Some(coap.Message.BuildTextResponse(req, coap.MsgCode.NOT_FOUND, "not found"))
}

pub fun Main() -> I64 {
	var server = match coap.CoapServer.Bind("127.0.0.1", coap.DEFAULT_PORT) {
		.Ok(s) => s
		.Err(e) => {
			Println("bind error: " + e.ToString())
			return 1
		}
	}
	defer { server.Close() }
	_ = server.Serve(Handle)
	0
}
```

## Benchmarks

Measured on Apple Silicon (`aarch64-macos`) with `Lin 0.22.0-rc.1` (`lin bench . --samples 5 --time 200ms`):

| Benchmark | `0.2.2` | `0.2.3` | Speedup | Alloc / Heap (`0.2.3`) |
|---|---|---|---|---|
| `BenchCoapEncode` | `1.0 us` (`432 B / 5a`) | `603.6 ns` | **1.66x** | `161 B / 2a` (`2.7x` less heap) |
| `BenchCoapEncode1KB` | `842.6 ns` (`1.13 GB/s`, `4.0 KB / 3a`) | `555.2 ns` (`1.72 GB/s`) | **1.52x** | `1.3 KB / 2a` (`3.1x` less heap) |
| `BenchCoapDecode` | `2.3 us` (`45.7 MB/s`, `802 B / 19a`) | `2.1 us` (`50.2 MB/s`) | **1.10x** | `722 B / 18a` |
| `BenchCoapDecode1KB` | `1.9 us` (`508.7 MB/s`, `1.5 KB / 14a`) | `1.6 us` (`605.8 MB/s`) | **1.19x** | `1.5 KB / 14a` |
| `BenchCoapDecodeMalformed` | `34.4 ns` (`0 B / 0a`) | `31.6 ns` | **1.09x** | `0 B / 0a` |

## License

Apache-2.0
