# 02 — Kiến trúc phân lớp

[← Bắt đầu](01-Getting-Started) · [Home](Home) · [Tiếp: L0 Request →](03-L0-Requests)

penpine được xây theo **các lớp có thứ tự chặt chẽ** dưới `penpine/`. Mỗi lớp dùng
được độc lập và có test riêng; thư mục `tests/` phản chiếu đúng cấu trúc package.

## Sơ đồ lớp

```
L4d  attack/modules      Module cụ thể: SQLi, XSS, traversal, redirect, SSRF, SSTI,
                         CRLF, CMDi, NoSQLi, fuzz + module blind (boolean/time)
L4c  attack/runner.py    Runner — analyze → generate → send → validate → Report
L4b  attack/analyze      Bộ phân tích điểm tiêm (gán attack_type cho từng vị trí)
L4a  attack              Hợp đồng tấn công + registry toàn cục
L4-flow attack/flow      Tấn công cấu trúc flow (skip-step, cross-user IDOR)
─────────────────────────────────────────────────────────────────────────────
L3.5 flow                Flow engine — kịch bản nhiều bước trên nhiều identity
L3   data                Context bus (thread-safe), extractor/capture, template
                         {{ }}, Identity xuyên vai
L2   auth                Session, auth scheme, login provider, refresh gate/scheduler,
                         SessionManager, AuthProfile
L1   transport           Engine — gửi async qua raw socket, TLS, proxy HTTP/SOCKS5,
                         interceptor, connection pool
L0   core                Request/Response đúng byte, parser/serializer HTTP, Headers,
                         body views, locator DSL, builder/loader
```

| Lớp | Package | Trách nhiệm | Trang wiki |
|-----|---------|-------------|-----------|
| L0 | `core` | `Request`/`Response` bất biến, parser/serializer, `Headers`, body views, locator DSL, builder/loader | [03](03-L0-Requests), [04](04-L0-Locator-DSL) |
| L1 | `transport` | `Engine` gửi async qua raw socket, TLS, proxy, interceptor, pool | [05](05-L1-Transport) |
| L2 | `auth` | Session, scheme, provider, refresh gate/scheduler, `SessionManager`, `AuthProfile` | [06](06-L2-Auth) |
| L3 | `data` | `Context`, extractor/capture, template `{{ }}`, `Identity` | [07](07-L3-Data-Identity) |
| L3.5 | `flow` | `Flow`/`Step` — kịch bản nhiều bước | [08](08-L35-Flow) |
| L4a/b | `attack`, `attack/analyze` | Hợp đồng + registry; bộ phân tích điểm tiêm | [09](09-L4-Attack-Pipeline) |
| L4c | `attack/runner.py` | `Runner` | [09](09-L4-Attack-Pipeline) |
| L4d | `attack/modules` | Module cụ thể | [10](10-L4-Attack-Modules) |
| L4-flow | `attack/flow` | Tấn công cấu trúc flow | [11](11-L4-Flow-Attacks) |

API công khai được re-export từ `penpine/__init__.py`. Khi thêm thứ gì đó hướng
người dùng, hãy nối qua `__init__.py` của lớp tương ứng (mỗi lớp tự quản `__all__`)
và, nếu ở cấp cao nhất, qua `__init__.py` gốc.

## Tính hai mặt sync/async

Lõi dùng `asyncio` xuyên suốt (transport và attack runner). **Mọi entry point
async đều có một facade đồng bộ hậu tố `_sync`** (`Engine.send_sync`,
`Runner.run_sync`, `Identity.send_sync`, `Flow.run_sync`, …) — nó tự khởi tạo/quản
lý event loop nên người gọi không bao giờ phải `await`.

> Quy ước khi phát triển: thêm một method async thì thêm luôn bản `_sync` sinh đôi.

Cơ chế nằm ở [_sync.py](https://github.com/nquangit/pypenpine/blob/main/penpine/_sync.py): `run_on_loop`/`wait_interruptible`
cho phép chạy coroutine trên loop và chờ có thể ngắt được (Ctrl-C).

## Bất biến ở L0

`Request`/`Response` là **bất biến**; mọi mutator trả về một bản sao mới
(`with_method`, `with_target`, `replace_at`, …). `serialize()` trả về **đúng các
byte** sẽ đi trên dây.

```python
req = Request.from_url("http://t/a")
req2 = req.with_method("POST")     # req không đổi; req2 là bản sao
assert req.method == "GET" and req2.method == "POST"
```

Điều này giúp fan-out tấn công an toàn: nhiều biến thể payload dựa trên cùng một
baseline mà không giẫm lên nhau.

## Sender là duck-typed

Bất cứ thứ gì phơi ra `async send(request)` đều là một `sender` hợp lệ cho `Runner`:
`Engine`, `SessionManager`, và `Identity` đều đủ điều kiện. Đây là cách chạy tấn
công **qua một phiên đã xác thực**:

```python
Runner(sender=identity).run_sync(request, attack=AttackType.SQLI)
```

## Cây exception

Toàn bộ lỗi bắt nguồn từ `penpine.exceptions.PenpineError`, với các lớp con theo
từng lớp (`TransportError`, `AuthError`, `DataError`, `FlowError`, `AttackError`,
`LocatorError`, `ParseError`…). Bạn có thể bắt rộng (`PenpineError`) hoặc hẹp. Xem
[15 — Exceptions](15-Exceptions-Logging-Rendering).

## Đăng ký tường minh, không tại import-time

Module tấn công **không tự đăng ký** khi import. Gọi `register_builtins()` trước khi
chạy. `BUILTIN_MODULES` (dựa signature) và `DIFFERENTIAL_MODULES` (blind) được tách
riêng — module blind dùng đường "active prober" trong Runner và bị loại khỏi danh
sách module signature mặc định. Xem [09](09-L4-Attack-Pipeline#đăng-ký-module).
