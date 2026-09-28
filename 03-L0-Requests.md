# 03 — L0: Request & Response

[← Kiến trúc](02-Architecture) · [Home](Home) · [Tiếp: Locator DSL →](04-L0-Locator-DSL)

Lớp L0 (`penpine/core`) là trái tim của framework: kiểu `Request`/`Response` **bất
biến, đúng từng byte**, một parser/serializer HTTP/1.1 viết tay, `Headers`, các view
body có kiểu, cookies, và các bộ nạp (loaders). Không có gì ở L0 chạm tới mạng.

## `Request` — bốn cách khởi tạo

```python
from penpine import Request

# 1) Từ URL
req = Request.from_url("https://t/item?id=7", method="GET")

# 2) Từ byte thô (đúng như trên dây) — dùng cho request đã bắt được
raw = b"GET /a?x=1 HTTP/1.1\r\nHost: t\r\n\r\n"
req = Request.from_raw(raw, scheme="https")     # có thể ép scheme/host/port

# 3) Từ file .http
req = Request.from_file("captured.http", scheme="https")

# 4) Từ lệnh curl (dán từ DevTools "Copy as cURL")
req = Request.from_curl("curl 'https://t/login' -H 'X: 1' --data 'a=b'")
```

`from_raw`/`from_file` nhận `strict=False` (mặc định) — parser khoan dung; đặt
`strict=True` để bắt vi phạm framing HTTP/1.1 (`MalformedRequestError`). Các tham số
`scheme`/`host`/`port` bổ sung thông tin không có trong dòng request thô (vì
request-target thường là dạng origin `/path`).

### Cùng nhóm hàm loaders ở cấp module

`penpine.core.loaders` phơi ra các hàm tương ứng nếu bạn muốn gọi trực tiếp:
`from_raw`, `from_file`, `from_url`, `from_curl`.

## `RequestBuilder` — dựng bằng builder trôi chảy

```python
from penpine import RequestBuilder

req = (
    RequestBuilder()
    .method("POST")
    .url("https://t/api/login")
    .header("X-Trace", "abc")
    .json({"user": "admin", "pw": "x"})     # tự set Content-Type: application/json
    .build()
)
```

Các method: `.method()`, `.url()`, `.version()`, `.header()`, `.body(data, content_type=)`,
`.json(obj)`, `.form(dict)`, `.build()`. Dùng sai builder ném `BuildError`.

## Biến đổi request (bất biến → trả bản sao)

Mọi mutator trả về **bản sao mới**, request gốc không đổi:

```python
req2 = (
    req.with_method("PUT")
       .with_target("/api/item?id=9")
       .with_version("HTTP/1.1")
       .set_header("Authorization", "Bearer x")   # thay/thêm 1 header
       .add_header("X-Multi", "a")                 # thêm header trùng tên
       .remove_header("Cookie")
       .set_param("id", "9")                       # sửa query param
       .set_form_field("csrf", "tok")              # sửa 1 field form-urlencoded
       .set_json("$.user.role", "admin")           # sửa 1 giá trị trong body JSON
)
```

- `with_headers(headers)` thay toàn bộ khối header bằng một `Headers` khác.
- `with_body(body)` thay body (nhận `bytes` hoặc một `Body`).
- `clone(**changes)` sao chép có thay đổi tuỳ ý ở cấp thấp.

### Định địa chỉ theo biểu thức — `locate` / `replace_at`

```python
val = req.locate("param:id").value          # đọc giá trị tại một vị trí
req3 = req.replace_at("json:$.user", "eve")  # thay giá trị tại một vị trí
points = req.injection_candidates()          # liệt kê MỌI vị trí có thể tiêm
```

Đây là **locator DSL** — sức mạnh cốt lõi để nhắm mục tiêu. Xem riêng ở
[04 — Locator DSL](04-L0-Locator-DSL).

## Serialize — đúng từng byte

```python
wire_bytes = req.serialize()    # (alias: req.to_bytes()) — chính xác byte lên dây
```

Vì serialize round-trip đúng byte, bạn có thể **cố tình tạo request dị dạng** để
kiểm thử smuggling, xử lý header lạ, v.v. — điều mà một HTTP client thông thường
không cho phép.

## `Response`

`Response` cũng bất biến, có `status_code`, `reason`, `headers` (`Headers`), và
`body` (`Body`). Nó được parser tạo ra từ byte trên dây:

```python
resp = Engine().send_sync(req)
resp.status_code      # int, ví dụ 200
resp.reason           # "OK"
resp.headers.get("content-type")
resp.body.text()      # giải mã body thành str
resp.body.json        # view JSON (thuộc tính; xem Body bên dưới)
```

## `Headers` — đa giá trị, không phân biệt hoa/thường

`Headers` giữ **thứ tự** và cho phép **trùng tên** (quan trọng với `Set-Cookie`).
So khớp tên không phân biệt hoa/thường.

```python
from penpine import Headers

h = Headers([("Host", "t"), ("Accept", "*/*")])
h.get("host")                 # "t"  (không phân biệt hoa/thường)
h.get_all("set-cookie")       # list tất cả giá trị trùng tên
h.names()                     # list tên (giữ thứ tự)
h.items()                     # list (name, value)
h.add("X-A", "1")             # thêm (giữ bản cũ nếu trùng)
h.set("X-A", "2")             # thay: xoá mọi bản cũ rồi set một
h.remove("X-A")
```

## `Body` — view thô + các view có kiểu

`Body` bọc byte thô và cho bạn "nhìn" nó dưới nhiều định dạng:

```python
from penpine import Body

b = Body(b'{"a":1}', content_type="application/json")
b.raw()          # bytes thô
b.text()         # str (mặc định utf-8; b.text("latin-1") để đổi)
b.json           # JsonBody  — .data(), .get("$.a"), .set("$.a", 2), .to_bytes()
b.form           # FormBody  — .fields(), .get("k"), .set("k","v"), .to_bytes()
b.multipart      # MultipartBody — .names(), .get("k"), .set("k", b"..."), .to_bytes()
```

> Lưu ý: `json`/`form`/`multipart` là **thuộc tính** trên `Body`; gọi một view sai
> định dạng sẽ ném `BodyParseError`.

### `JsonBody` — địa chỉ theo JSONPath

```python
jb = b.json
jb.get("$.user.name")          # đọc theo JSONPath (jsonpath-ng)
jb2 = jb.set("$.user.role", "admin")   # trả bản mới
jb.to_bytes()                  # serialize lại thành JSON bytes
```

### `FormBody` — application/x-www-form-urlencoded

Giữ danh sách cặp `(name, value)` **có thứ tự** (cho phép trùng khoá):

```python
fb = FormBody([("a", "1"), ("b", "2")])
fb.get("a")                    # "1"
fb2 = fb.set("a", "9")
fb.to_bytes()
```

### `MultipartBody` — multipart/form-data

```python
mp = b.multipart
mp.names()                     # tên các part
mp.get("file")                 # nội dung part
mp2 = mp.set("field", b"value")
mp.to_bytes()
```

## Cookies

`penpine.core.cookies` cung cấp:

- `parse_cookie_header(value)` — parse header `Cookie:` phía client thành cặp.
- `parse_set_cookie(value)` — parse header `Set-Cookie:` phía server thành một
  `SetCookie` (có `name`, `value`, và các thuộc tính).

Các extractor cookie ở L3 (xem [07](07-L3-Data-Identity)) dựa trên chính các hàm này.

## Parser & serializer cấp thấp

Nếu cần thao tác trực tiếp:

- `penpine.core.parse.http_parser.parse_request(data, strict=False)` /
  `parse_response(data, strict=False)`.
- `penpine.core.parse.framing.body_length(headers)` và `decode_chunked(data)` xử lý
  Content-Length và Transfer-Encoding: chunked.
- `penpine.core.serialize.serialize_request(req)` (được `Request.serialize()` gọi).
- `penpine.core.url` — `parse_url`, `parse_query`, `build_query`, `split_target`,
  `set_query_param`.

## Bẫy thường gặp

- **Đừng sửa tại chỗ.** Mọi mutator trả bản sao — nhớ gán lại kết quả.
- **`from_raw` cần scheme/host/port** nếu request-target là dạng origin và bạn muốn
  gửi đi (Engine cần biết đích).
- **View body sai định dạng** ném `BodyParseError` — bắt hoặc kiểm tra Content-Type trước.
