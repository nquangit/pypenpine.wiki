# 05 — L1: Transport Engine

[← Locator DSL](04-L0-Locator-DSL) · [Home](Home) · [Tiếp: L2 Auth →](06-L2-Auth)

Lớp L1 (`penpine/transport`) đưa `Request` lên dây qua **raw socket** và đọc byte trả
về thành `Response`. Không có HTTP client bên thứ ba — chỉ `socket` + `ssl` của stdlib.

## `Engine` — điểm vào chính

```python
from penpine import Engine, Request

engine = Engine()
resp = await engine.send(Request.from_url("https://t/"))   # async
resp = engine.send_sync(Request.from_url("https://t/"))    # sync

# Gửi hàng loạt, đồng thời (giới hạn bởi max_concurrency)
resps = await engine.send_many([r1, r2, r3])
resps = engine.send_many_sync([r1, r2, r3], return_exceptions=True)

await engine.aclose()      # đóng pool/connection (async)
engine.close()             # bản sync
```

### Tham số khởi tạo

```python
Engine(
    *,
    tls=None,                 # TLSConfig | None
    proxy=None,               # ProxyConfig | None
    interceptors=(),          # chuỗi Interceptor
    timeouts=None,            # Timeouts | None
    max_concurrency=10,       # số request đồng thời tối đa
    max_retries=0,            # số lần thử lại khi lỗi transport
    connection_factory=Connection,
    reuse_connections=False,  # bật để tái dùng connection (keep-alive)
    pool=None,                # PoolConfig | None
)
```

- `send_many(..., return_exceptions=False)`: nếu `True`, exception của từng request
  được trả về trong list thay vì ném ra.

## TLS — mặc định KHÔNG verify

> **Quan trọng:** `Engine` **không verify chứng chỉ TLS mặc định** vì mục tiêu pentest
> thường dùng self-signed. Đây là hành vi có chủ đích — đừng "sửa" thành verify mặc định.

```python
from penpine.transport import TLSConfig
import ssl

tls = TLSConfig(
    verify=False,                       # mặc định False
    server_hostname="target.internal",  # ép SNI
    min_version=ssl.TLSVersion.TLSv1_2,
    max_version=None,
    ciphers=None,
    ca_file="/path/ca.pem",             # để verify chuỗi tuỳ chỉnh
    client_cert=("cert.pem", "key.pem"),# mTLS: (cert, key|None)
    alpn=["http/1.1"],
)
engine = Engine(tls=tls)
```

`TLSConfig.build_ssl_context()` dựng `ssl.SSLContext` tương ứng.

## Proxy — HTTP CONNECT & SOCKS5

```python
from penpine.transport import ProxyConfig

proxy = ProxyConfig(scheme="http",  host="127.0.0.1", port=8080)          # HTTP CONNECT
proxy = ProxyConfig(scheme="socks5", host="127.0.0.1", port=1080,
                    username="u", password="p")                           # SOCKS5 có auth
proxy = ProxyConfig.from_url("http://user:pass@127.0.0.1:8080")           # từ URL

engine = Engine(proxy=proxy)
```

Rất tiện để định tuyến toàn bộ lưu lượng qua Burp/mitmproxy khi cần quan sát.

## Timeouts

```python
from penpine.transport import Timeouts

Timeouts(
    connect=10.0,   # timeout thiết lập TCP (mặc định 10s)
    read=30.0,      # timeout mỗi lần đọc (mặc định 30s)
    total=None,     # timeout tổng cho cả send (mặc định None = không giới hạn)
)
```

Vượt timeout ném `ReadTimeout` hoặc `TotalTimeout` (đều là con của `TransportTimeout`).

## Connection & Pool

- `Connection` là một kết nối đơn (`open`, `send_bytes`, `read_response`, `close`).
  Thường bạn không dùng trực tiếp; `Engine` quản lý giúp.
- Bật `reuse_connections=True` và/hoặc truyền `PoolConfig` để tái dùng kết nối
  (keep-alive), giảm chi phí handshake khi bắn nhiều request tới cùng host.

```python
from penpine.transport import PoolConfig
engine = Engine(reuse_connections=True, pool=PoolConfig())
```

## Interceptor — chèn logic quanh mỗi request

Interceptor cho phép quan sát/biến đổi request-response, hoặc yêu cầu retry. Kế thừa
`Interceptor` và cài đặt một hoặc nhiều hook:

```python
from penpine.transport import Interceptor, RetrySignal

class TagInterceptor(Interceptor):
    async def before_send(self, request):
        return request.set_header("X-Trace", "run-1")   # trả request đã sửa (hoặc None)

    async def after_receive(self, request, response):
        if response.status_code == 429:
            raise RetrySignal()                          # yêu cầu Engine gửi lại
        return response

    async def on_error(self, request, exc):
        ...                                              # quan sát lỗi transport

engine = Engine(interceptors=[TagInterceptor()])
```

- `before_send(request)` → trả `Request` mới (hoặc `None` để giữ nguyên).
- `after_receive(request, response)` → trả `Response` (hoặc raise `RetrySignal` để retry).
- `on_error(request, exc)` → quan sát lỗi.

### `RequestLogInterceptor` sẵn có

In mỗi request thành một dòng bảng căn chỉnh (STATUS METHOD SIZE TIME URL):

```python
from penpine.transport import RequestLogInterceptor
engine = Engine(interceptors=[RequestLogInterceptor()])
```

Xem thêm [15 — Rendering](15-Exceptions-Logging-Rendering) cho bảng đẹp bằng rich.

## Injection trace

`penpine.transport.trace` cung cấp `InjectionInfo` và `current_injection()` —
context về payload đang được tiêm, để interceptor/log gắn nhãn dòng nào là request
tấn công (được `RequestLogInterceptor` dùng để đánh dấu).

## Exception ở lớp transport

Tất cả là con của `TransportError`:

| Exception | Khi nào |
|-----------|---------|
| `ConnectError` | Không thiết lập được TCP |
| `TLSError` | Handshake/verify TLS thất bại |
| `ProxyError` | Thương lượng proxy (CONNECT/SOCKS5) thất bại |
| `ReadTimeout` | Một lần đọc vượt timeout |
| `TotalTimeout` | Cả lượt send vượt `total` |
| `IncompleteResponseError` | Kết nối đứt trước khi đọc xong response |
| `WebSocketError` / `WebSocketHandshakeError` | Lỗi WS (xem [12](12-WebSocket)) |

## Nâng cao: tầng stream & reader

Bên dưới `Connection` là các `ByteStream` trừu tượng
(`AsyncioByteStream`, `BlockingByteStream`, `FakeByteStream` cho test) và
`ResponseReader` đọc/giải mã (chunked). Thường chỉ cần khi viết transport tuỳ chỉnh
hoặc test — `Engine` là API bạn dùng hằng ngày.
