# 08 — L3.5: Flow Engine

[← L3 Data](07-L3-Data-Identity) · [Home](Home) · [Tiếp: L4 Pipeline →](09-L4-Attack-Pipeline)

Lớp L3.5 (`penpine/flow`) là **flow engine** — mô tả một kịch bản nhiều bước
(đăng nhập → tạo tài nguyên → thao tác → xoá) một cách **khai báo**, chạy tuần tự,
chuyền dữ liệu qua `Context`, và trả về `FlowResult` để đọc kết quả từng bước.

Flow đứng trên L3 (dùng `Context`, `Identity`, template) và dưới L4 (bộ tấn công flow
ở [11](11-L4-Flow-Attacks) biến đổi flow để tìm lỗ hổng logic).

## `Step` — đơn vị khai báo

Một `Step` làm **đúng một** trong hai việc: gửi một `request`, **hoặc** chạy một
`action` (escape hatch cho logic tuỳ ý).

```python
from penpine import Step
from penpine.data import Extract

step = Step(
    "login",
    actor=alice,                 # Identity/sender chạy bước này (ghi đè actor của Flow)
    request=login_request,       # HOẶC action=... (đúng một trong hai)
    capture=[Extract(key="token", json="$.access_token")],  # rút vào context sau khi chạy
    guard=lambda ctx: True,      # chỉ chạy khi guard trả True (bỏ qua nếu False)
    recovery=recovery_obj,       # xử lý khi bước lỗi (xem bên dưới)
)
```

- Truyền `request` **hoặc** `action`, không cả hai và không thiếu — nếu sai ném `FlowError`.
- `capture` chạy sau khi bước thành công, ghi giá trị rút được vào `Context` chung.
- `guard(ctx) -> bool` cho phép bước có điều kiện.

### Step dạng `action` (escape hatch)

Khi cần logic không gói gọn trong một request đơn, dùng `action`:

```python
async def do_stuff(fc):          # fc: FlowContext
    r = await fc.send(some_request)          # gửi bằng actor hiện tại
    r2 = await fc.send(other_request, actor=bob)   # hoặc ghi đè actor
    return r2                                 # response cuối (để capture nếu cần)

step = Step("custom", action=do_stuff)
```

`FlowContext` (`fc`) có `ctx` (Context) và `send(request, actor=None)`.

## `Recovery` — phục hồi khi bước lỗi

```python
from penpine.flow import Recovery, StepOutcome

recovery = Recovery(
    when=lambda outcome: outcome.error is not None,   # điều kiện kích hoạt
    do=relogin_flow,          # một Flow con, chạy với context chung của cha
    retry=True,               # sau khi 'do' xong thì thử lại bước gốc
)
```

`StepOutcome` (chỉ đọc) truyền vào `when`: có `ctx`, `actor`, `response`, `error`.
Đây là cách mô tả "nếu bước này 401 thì đăng nhập lại rồi thử lại".

## `Flow` — ghép các bước

```python
from penpine import Flow

flow = Flow(
    steps=[login, create, act, cleanup],
    actor=alice,                  # actor mặc định cho các bước không tự khai báo
    context=shared_ctx,           # (tuỳ chọn) Context có sẵn
    continue_on_error=False,      # True để chạy tiếp dù một bước lỗi
)

result = await flow.run()         # async
result = flow.run_sync()          # sync

flow.steps()                      # danh sách bước
flow.actor()                      # actor mặc định
flow.step("login")                # lấy một bước theo tên
```

- `continue_on_error=False` (mặc định): bước lỗi → dừng, ném `StepError` (trừ khi có
  recovery xử lý được).
- `continue_on_error=True`: ghi nhận lỗi rồi chạy tiếp các bước sau.

## Đọc `FlowResult` an toàn

```python
result = flow.run_sync()

result.ok                        # True nếu mọi bước thành công
result.failed_step()             # StepResult của bước lỗi đầu tiên (hoặc None)
result.summary()                 # chuỗi tóm tắt ngắn gọn
sr = result.step("login")        # StepResult theo tên bước

# Duyệt từng bước
for sr in result.steps:          # mỗi phần tử là StepResult
    print(sr.name, sr.response.status_code if sr.response else sr.error)

# Đọc context đã capture (dạng dict)
token = result.context["token"]  # giá trị các bước đã capture
```

> Mẹo an toàn: bước dùng `action` có thể không có `response`; luôn kiểm tra
> `sr.response is not None` trước khi đọc `.status_code`. Xem sample
> `samples/flow_basic.py`.

## Chạy Flow "dưới danh nghĩa" một Identity

Vì `Step.actor` và `Flow.actor` nhận bất kỳ sender nào (kể cả `Identity`), một flow
có thể chạy hoàn toàn dưới auth của một vai. Xem sample `samples/flow_with_identity.py`
và `samples/flow_login.py` (đăng nhập bằng flow rồi map sang session ở
[L2](06-L2-Auth#flowloginprovider--flowauthprovider--login-bằng-flow-nhiều-bước)).

## WebSocket trong Flow

`penpine.flow.websocket` cung cấp các bước WS khai báo, dùng ngay trong danh sách `steps`:

```python
from penpine.flow import ws_open, ws_send, ws_close

steps = [
    ws_open("open", "wss://t/socket", store="ws", identity=alice, guard=None),
    ws_send("hello", '{"cmd":"ping"}', store="ws", capture=None, recv=True,
            recv_timeout=5.0, recv_count=1, binary=False),
    ws_close("bye", store="ws"),
]
```

- `store` là khoá trong context giữ kết nối WS để các bước sau tái dùng.
- `ws_connect_authed(...)` mở một WS đã gắn auth (dùng bên trong `ws_open`).

Chi tiết WS ở [12 — WebSocket](12-WebSocket).

## Exception

`FlowError` (gốc), `StepError` (một bước lỗi và không được phục hồi). `StepError`
**bọc nguyên nhân gốc** (`.cause`), kèm `.name`, `.index`, `.status`, và `.result` —
nên khi flow hỏng bạn biết ngay bước nào, vì sao, trả về status gì.

## Vì sao Flow quan trọng

- Mô tả **kịch bản thực tế** thay vì một request lẻ.
- Là **đầu vào cho tấn công logic** ở [L4-flow](11-L4-Flow-Attacks): bỏ bước, đổi
  actor, seed context để tìm skip-step và cross-user IDOR.
- Có thể dùng làm **login provider** ([FlowLoginProvider](06-L2-Auth)).
