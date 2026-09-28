# 12 — WebSocket

[← Tấn công Flow](11-L4-Flow-Attacks) · [Home](Home) · [Tiếp: CLI →](13-CLI-Scaffolding)

penpine hỗ trợ **WebSocket** ở nhiều lớp: client cấp thấp (frame + connection) ở
transport, các bước WS khai báo trong Flow, và tấn công payload qua WS ở L4 — tất cả
vẫn trên raw socket, không thư viện ngoài.

## Client cấp cao — `ws_connect`

```python
from penpine import ws_connect, ws_connect_sync

ws = await ws_connect(
    "wss://t/socket",
    headers=None,           # header thêm cho handshake
    subprotocols=None,      # danh sách subprotocol đề xuất
    tls=None,               # TLSConfig (mặc định không verify)
    proxy=None,             # ProxyConfig
    timeouts=None,          # Timeouts
    auto_pong=True,         # tự trả PONG khi nhận PING
)
# hoặc bản sync:
ws = ws_connect_sync("wss://t/socket")
```

Trả về `WebSocketConnection`.

## `WebSocketConnection`

```python
await ws.send_text('{"cmd":"ping"}')
await ws.send_bytes(b"\x00\x01")
await ws.ping(b"hb")
msg = await ws.recv()               # nhận một Message (text/binary)
frame = await ws.recv_frame()       # nhận một Frame thô
await ws.close(code=1000, reason="")
ws.closed                           # trạng thái

# Bản sync tương ứng:
ws.send_text_sync(...); ws.recv_sync(); ws.close_sync()
```

- `Message` gói một thông điệp hoàn chỉnh (đã ghép frame), có nội dung + loại.
- Frame client được **mask** đúng chuẩn; `auto_pong` xử lý keep-alive.

## `Frame` — cấp thấp nhất

```python
from penpine import Frame

Frame.text("hi")
Frame.binary(b"...")
Frame.ping(b"x"); Frame.pong(b"x")
Frame.close(code=1000, reason="bye")

frame.serialize()          # bytes lên dây
Frame.parse(data)          # parse (ném IncompleteFrame nếu chưa đủ byte)
```

Dùng khi bạn cần dựng frame dị dạng để kiểm thử xử lý protocol.

## WebSocket trong Flow

Các bước WS khai báo (xem [08 — Flow](08-L35-Flow#websocket-trong-flow)):

```python
from penpine.flow import ws_open, ws_send, ws_close, ws_connect_authed

steps = [
    ws_open("open", "wss://t/socket", store="ws", identity=alice),
    ws_send("cmd", '{"action":"list"}', store="ws",
            capture=None, recv=True, recv_timeout=5.0, recv_count=1, binary=False),
    ws_close("bye", store="ws"),
]
```

- `store` là khoá context giữ kết nối để các bước sau tái dùng.
- `ws_connect_authed(url, identity=|session=|scheme=, headers=, **connect_kw)` mở một
  WS **đã gắn auth** (được `ws_open` dùng khi truyền `identity`).

## Tấn công qua WebSocket

`penpine.attack.websocket` cho phép chạy pipeline tấn công lên **nội dung message WS**:

```python
from penpine import run_ws_attack, run_ws_attack_sync, AttackType

report = await run_ws_attack(
    "wss://t/socket",
    message='{"q":"hello"}',      # message baseline
    attack=AttackType.SQLI,
    json=True,                     # coi message là JSON → tiêm vào các giá trị JSON
    points=None,                   # giới hạn điểm tiêm (mặc định tự liệt kê)
    sender=None,                   # WebSocketSender tuỳ chỉnh (mặc định tạo mới)
    max_concurrency=10,
)
report = run_ws_attack_sync("wss://t/socket", '{"q":"hello"}', AttackType.SQLI)
```

Cơ chế: một message WS được "bọc" thành một pseudo-request để dùng lại locator DSL +
analyzer + module y như HTTP. Các hàm hỗ trợ:

- `ws_message_request(url, message, json=True)` — dựng pseudo-request từ message.
- `ws_injection_points(request)` — liệt kê điểm tiêm trong message.

### `WebSocketSender`

Sender duck-typed: mỗi (biến thể) message được gửi qua một **kết nối WS mới**, rồi đọc
phản hồi:

```python
from penpine import WebSocketSender

sender = WebSocketSender(
    "wss://t/socket",
    headers=None, subprotocols=None, tls=None, proxy=None, timeouts=None,
    prelude=(),            # các message gửi trước (ví dụ handshake app-level)
    recv_count=1,          # số message chờ nhận sau khi gửi
    recv_timeout=5.0,
    binary=False,
)
report = Runner(sender=sender).run_sync(ws_message_request(url, msg), attack=AttackType.XSS)
```

`prelude` rất hữu ích khi server yêu cầu vài message khởi tạo (auth, subscribe) trước
khi nhận payload.

## Exception

`WebSocketError` (gốc, con của `TransportError`) và `WebSocketHandshakeError` (upgrade
bị từ chối/không hợp lệ). `IncompleteFrame` được ném nội bộ khi chưa đủ byte để parse
một frame — bắt và đọc thêm.

## Ví dụ

Xem sample `samples/websocket.py`.
