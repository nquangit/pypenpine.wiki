# 07 — L3: Data, Context & Identity

[← L2 Auth](06-L2-Auth) · [Home](Home) · [Tiếp: L3.5 Flow →](08-L35-Flow)

Lớp L3 (`penpine/data`) là **bộ nhớ chạy (runtime) và cầu nối dữ liệu** giữa các
request: một `Context` thread-safe, các extractor để rút giá trị từ response,
templating `{{ }}` để chèn giá trị vào request, và `Identity` — một "vai" đóng gói
auth + dữ liệu.

## `Context` — bus dữ liệu thread-safe

```python
from penpine import Context

ctx = Context({"base": "https://t"})   # có thể khởi tạo với dict
ctx.set("token", "abc")
ctx.get("token")                  # "abc"
ctx.get("missing", default=0)     # 0
ctx.has("token")                  # True
ctx.require("token")              # ném nếu thiếu
ctx.update({"a": 1, "b": 2})      # set nhiều
ctx.keys()                        # các khoá
ctx.to_dict()                     # snapshot dict
```

Mọi thao tác an toàn khi nhiều coroutine/thread cùng đọc-ghi — phù hợp với flow
đồng thời và refresh nền.

### Namespace — tách không gian tên theo vai

```python
alice = ctx.namespace("alice")     # NamespacedView
alice.set("token", "A")            # thực chất ghi vào khoá "alice.token"
alice.get("token")                 # "A"
alice.require("token")
```

`NamespacedView` giúp nhiều identity dùng chung một `Context` mà không đè khoá của nhau.

## `Extract` — rút giá trị từ Response

`Extract` là một dataclass mô tả *lấy gì, từ đâu*:

```python
from penpine.data import Extract, extract_value, run_extractors

specs = [
    Extract(key="token",  json="$.access_token"),   # từ body JSON (JSONPath)
    Extract(key="csrf",   regex=r'name="csrf" value="([^"]+)"'),  # regex (group 1)
    Extract(key="sid",    cookie="session"),        # từ Set-Cookie
    Extract(key="loc",    header="Location"),        # từ header
    Extract(key="code",   status=True),              # status code
    Extract(key="opt",    json="$.x", required=False, default=None),
]

value = extract_value(response, specs[0])   # rút một giá trị
values = run_extractors(response, specs)     # dict {key: value} cho tất cả
```

Các nguồn (đặt đúng một trong số): `json`, `header`, `cookie`, `regex`, `status`.
`required=True` (mặc định) → thiếu thì ném `ExtractError`; đặt `False` để nhận `default`.

## `capture` — tự động rút vào Context

```python
from penpine.data import capture, CaptureInterceptor

# Thủ công: rút theo specs rồi ghi vào context
capture(context, response, specs)

# Tự động: một Interceptor rút trên MỌI response (best-effort)
engine = Engine(interceptors=[CaptureInterceptor(context, specs)])
```

`CaptureInterceptor` là seam ở tầng L1 giúp "bắt" dữ liệu (token, csrf…) mà không
cần viết code rút thủ công sau mỗi lần gửi.

## Templating `{{ }}` — chèn giá trị vào request

```python
from penpine.data import render, render_text, build_mapping

mapping = build_mapping(context=ctx, data=None, extra={"page": "2"})
text = render_text("Bearer {{ token }}", mapping)          # thay chuỗi
req2 = render(request, mapping, strict=True)               # thay trong toàn request
```

- `render(request, mapping, strict=True)`: quét mọi phần request (target, header,
  body…) thay `{{ key }}` bằng giá trị. `strict=True` → gặp placeholder không có
  trong mapping sẽ ném `TemplateError`; `strict=False` để bỏ qua.
- `build_mapping(context=, data=, extra=)`: gộp nhiều nguồn thành một mapping phẳng
  để render (ưu tiên `extra` > `data` > `context`).

Điều này cho phép viết request "khuôn" một lần rồi bơm dữ liệu động vào từng lượt.

## `Identity` — một "vai" tự chứa

`Identity` gói **auth + dữ liệu + context** thành một đối tượng đại diện cho một người
dùng/vai. Nó là **sender duck-typed** nên chạy tấn công/flow "dưới danh nghĩa" vai đó.

```python
from penpine import Identity, AuthProfile

alice = Identity(
    "alice",
    auth_profile=profile,        # hoặc truyền manager=... trực tiếp
    data={"user_id": 42},         # dữ liệu tĩnh của vai
    context=shared_ctx,           # (tuỳ chọn) chia sẻ Context
)

resp = await alice.send(request)          # gửi dưới danh nghĩa alice (tự auth)
resp = alice.send_sync(request)
req2 = alice.render(request, strict=True) # render {{ }} bằng data+context của alice
alice.capture(response, specs)            # rút giá trị vào context của alice
alice.manager                             # SessionManager bên dưới (property)
```

- Truyền `auth_profile=` **hoặc** `manager=` (một trong hai).
- `**manager_kw` được chuyển tiếp xuống `SessionManager` khi tạo từ profile.

### Data sharing xuyên vai

Nhiều `Identity` chia sẻ một `Context` (qua namespace) để chuyền dữ liệu cho nhau —
ví dụ alice tạo tài nguyên rồi bob thử truy cập (kiểm thử IDOR). Xem sample
`samples/data_sharing.py` và [Cookbook](16-Cookbook).

## `DataProfile`

`DataProfile` là khối khai báo dữ liệu tĩnh cho một vai (`get(key, default)`,
`require(key)`), thường được nhúng vào `Identity`.

## Tấn công qua Identity

```python
from penpine import Runner, AttackType
report = Runner(sender=alice).run_sync(request, attack=AttackType.SQLI)
```

Vì `Identity` phơi `async send`, `Runner` dùng nó làm sender → mọi request tấn công
đi kèm auth của alice.

## Exception

`DataError` (gốc), `ExtractError` (rút thiếu/spec sai), `TemplateError` (placeholder
lạ khi render strict).
