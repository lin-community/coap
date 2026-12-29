# coap

[English](README.md) | 简体中文

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言（`>=0.22.0`）的纯 Lin RFC 7252 受限应用协议（CoAP）二进制编解码器、RFC 7959 Block1/Block2 分块传输选项、RFC 7641 Observe 注册表与 `std.net` UDP 客户端/服务端库。

## 功能特性

- **结构化错误（`CoapError`）**：所有可能失败的 API 均返回 `T ! CoapError`，搭配 `CoapErrorKind`（`InvalidInput`、`Protocol`、`LimitExceeded`、`Timeout`、`Io`、`Internal`），并实现 `Eq` 与 `ToString`。
- **零第三方依赖且 100% `[pure]`**：无第三方依赖、无 FFI（`std.ffi` / `@Extern` / `@Link`）；原始字节/字符串转换与克隆辅助函数委托给纯 Lin 包 `lin-community/bytes`，字节相等性使用原生 `Slice[U8]` 比较。核心二进制编解码器无 OS 或网络依赖，可在裸机微控制器、WebAssembly（`wasm32`）、JavaScript 与原生主机等所有 Lin 目标上编译运行。
- **完整的 RFC 7252 消息编解码**：
  - 支持消息类型（`CON`、`NON`、`ACK`、`RST`）与消息码（`Empty`、`GET`、`POST`、`PUT`、`DELETE`、`2.01`..`2.05`、`4.00`..`4.15`、`5.00`..`5.05`），并提供 `CodeClass()`、`CodeDetail()`、`CodeString()`、`Name()` 与 `ToString()`。
  - 支持 RFC 7252 §3.1 的 4 位、8 位（`+13`）与 16 位（`+269`）扩展选项 delta/length 编解码、稳定规范化选项排序以及 RFC 7252 §3.2 变长无符号整数编解码。
  - 严格遵循 RFC 7252 §3 与 §4.1 数据包校验（版本号、令牌长度 `0..8`、空消息约束、保留选项半字节 `15` 以及非空载荷的 `0xFF` 分隔符）。
- **RFC 7959 分块传输（`BlockOption`）**：完整支持 `Block1` 与 `Block2` 编解码（`16..1024` 字节块大小、20 位块号、`M` 标志位与保留 `SZX=7` 拒绝）。
- **RFC 7641 Observe、MID 去重与传输层 DIP（`src/observe.lin`）**：提供 `ObserveRegistry`（`Register`、`Deregister`、`DeregisterPeer`、`HandleReset`、`Count`、`CountForPath`、`NextSequence`、`BuildNotifications`、`ExtractObserveOption`）、`MidDedupCache`（默认 `DEFAULT_DEDUP_WINDOW_MS = 247_000`，`CheckAndRecord`、`Len`）以及 `CoapDatagramTransport` trait，支持在 CoAP 协议逻辑下热插拔 DTLS/Noise/PSK 或普通 UDP 传输层。
- **重传退避（`src/retransmit.lin`）**：提供 `TransmissionConfig` 与 `RetransmitTracker`，实现 RFC 7252 确认消息指数退避调度。
- **易用的构建方法**：提供 `SetUriPath`、`GetUriPath`、`SetUriQuery`、`GetUriQuery`、`SetContentFormat`、`GetContentFormat`、`NewAck`、`NewReset`、`BuildResponse` 与 `BuildTextResponse`。
- **UDP 客户端与服务端（`@When(BuildTarget.HAS_NET)`）**：基于 `std.net.UdpSocket` 构建的 `CoapClient`（`Dial`、`Send`、`Get`、`Post`、`Put`、`Delete`）与轻量级 `CoapServer`（`Bind`、`ServeOne`、`Serve`），支持 IPv4 与 IPv6 端点（`"127.0.0.1"`、`"::1"` 与可解析主机名），直接从 `Slice[U8]` 发送并复用预分配的 65535 字节接收缓冲区。

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/coap" = "0.2.3"
```

```bash
lin fetch
```

## 使用示例

### 纯二进制编解码（支持裸机、WASM、JS 与原生目标）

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

### UDP CoAP 服务端与客户端（`std.net`）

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

## 性能基准

在 Apple Silicon (`aarch64-macos`) 上使用 `Lin 0.22.0-rc.1`（`lin bench . --samples 5 --time 200ms`）实测结果：

| 基准项 | `0.2.2` | `0.2.3` | 加速比 | 内存 / 分配（`0.2.3`） |
|---|---|---|---|---|
| `BenchCoapEncode` | `1.0 us`（`432 B / 5a`） | `603.6 ns` | **1.66x** | `161 B / 2a`（堆占用降低 `2.7x`） |
| `BenchCoapEncode1KB` | `842.6 ns`（`1.13 GB/s`，`4.0 KB / 3a`） | `555.2 ns`（`1.72 GB/s`） | **1.52x** | `1.3 KB / 2a`（堆占用降低 `3.1x`） |
| `BenchCoapDecode` | `2.3 us`（`45.7 MB/s`，`802 B / 19a`） | `2.1 us`（`50.2 MB/s`） | **1.10x** | `722 B / 18a` |
| `BenchCoapDecode1KB` | `1.9 us`（`508.7 MB/s`，`1.5 KB / 14a`） | `1.6 us`（`605.8 MB/s`） | **1.19x** | `1.5 KB / 14a` |
| `BenchCoapDecodeMalformed` | `34.4 ns`（`0 B / 0a`） | `31.6 ns` | **1.09x** | `0 B / 0a` |

## 许可证

Apache-2.0
