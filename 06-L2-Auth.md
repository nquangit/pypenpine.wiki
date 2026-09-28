# 06 — L2: Auth, Session & Refresh

[← L1 Transport](05-L1-Transport) · [Home](Home) · [Tiếp: L3 Data →](07-L3-Data-Identity)

Lớp L2 (`penpine/auth`) lo việc **đăng nhập, giữ phiên, gắn credential vào request,
và tự làm mới token** khi hết hạn — an toàn dưới điều kiện đồng thời.

## Bức tranh tổng thể

```
AuthProvider   → biết cách login/refresh/validate (JSON, form, hoặc Flow)
AuthScheme     → biết cách GẮN credential vào một Request (Bearer, Basic, Cookie…)
Session        → giữ token/cookie/expiry hiện tại
SessionManager → keo dính tất cả: apply scheme, phát hiện auth-failure, refresh
RefreshGate    → điều phối để chỉ MỘT lần refresh chạy khi nhiều request cùng hết hạn
RefreshScheduler → refresh chủ động theo lịch (trước khi hết hạn)
AuthProfile    → khai báo gọn để tạo SessionManager
```

## `AuthScheme` — gắn credential vào request

```python
from penpine.auth import BearerAuth, BasicAuth, CookieAuth, HeaderAuth, MultiScheme, HostScoped

BearerAuth()                       # lấy token từ session.token → "Authorization: Bearer <t>"
BearerAuth(token_source="api_key") # lấy từ một khoá khác trong session
BasicAuth("user", "pass")          # "Authorization: Basic ..."
HeaderAuth("X-API-Key", value_source="api_key")   # header tuỳ ý từ session
CookieAuth()                       # gắn cookie phiên
MultiScheme([BearerAuth(), HeaderAuth("X-CSRF", value_source="csrf")])  # nhiều scheme
HostScoped(BearerAuth(), "api.target.com")   # chỉ áp scheme khi request tới host này
```

Mọi scheme cài đặt `apply(request, session) -> Request`. `HostScoped` cực hữu ích
khi một Engine gửi tới nhiều host mà chỉ một số host được nhận token (tránh rò token).

## `AuthProvider` — login/refresh/validate

Ba provider dựng sẵn + hai provider dựa trên Flow:

### `JsonLoginProvider` — API trả JSON

```python
from penpine.auth import JsonLoginProvider

provider = JsonLoginProvider(
    url="https://api.t/login",
    payload={"username": "admin", "password": "x"},
    method="POST",
    token_path="$.access_token",     # JSONPath tới token trong response
    expires_path="$.expires_in",     # (tuỳ chọn) JSONPath tới hạn
    headers=None,
)
```

### `FormLoginProvider` — login form-urlencoded

```python
from penpine.auth import FormLoginProvider

provider = FormLoginProvider(
    url="https://t/login",
    fields={"user": "admin", "pass": "x"},
    method="POST",
)
```

### `FlowLoginProvider` / `FlowAuthProvider` — login bằng Flow nhiều bước

Khi đăng nhập cần nhiều bước (lấy CSRF → submit → đổi token), dùng một [Flow](08-L35-Flow)
rồi ánh xạ context đã capture sang `Session`:

```python
from penpine.auth import FlowLoginProvider, FlowAuthProvider

# Chạy một flow, map context → session
provider = FlowLoginProvider(
    flow=login_flow,
    token_key="access_token",     # khoá trong context flow chứa token
    expires_key=None,
    cookie_keys=("session",),
    data_keys=("refresh_token",),
)

# Token-exchange: hai flow, một để login, một để refresh
provider = FlowAuthProvider(
    login_flow=login_flow,
    refresh_flow=refresh_flow,
    token_key="access_token",
    cookie_keys=None,
    data_keys=("refresh_token",),
    relogin_on_refresh_error=True,  # nếu refresh lỗi thì login lại từ đầu
)
```

## `SessionManager` — trung tâm điều phối

```python
from penpine.auth import SessionManager, BearerAuth

mgr = SessionManager(
    provider,                    # AuthProvider
    BearerAuth(),                # AuthScheme
    auth_engine=None,            # Engine dùng cho login/refresh (mặc định tạo mới)
    send_engine=None,            # Engine dùng để gửi request nghiệp vụ
    expiry_skew=30.0,            # coi như hết hạn sớm 30s để refresh kịp
    auth_failure=None,           # callable(response)->bool: phát hiện response "hết phiên"
)

resp = await mgr.send(request)              # tự đảm bảo token tươi, tự retry nếu 401
resp = mgr.send_sync(request)
resps = await mgr.send_many([r1, r2])       # gửi nhiều
await mgr.ensure_fresh()                    # đảm bảo token còn hạn
await mgr.refresh_now(force=True)           # ép refresh ngay
mgr.invalidate()                            # đánh dấu phiên hết hiệu lực
mgr.apply(request)                          # chỉ gắn credential, không gửi
mgr.session                                 # Session hiện tại (property)
mgr.close()
```

- `send(request, max_auth_retries=1)`: nếu response bị coi là auth-failure (theo
  `auth_failure` hoặc `is_auth_failure`), manager refresh rồi gửi lại tối đa
  `max_auth_retries` lần.
- `SessionManager` là **sender duck-typed** hợp lệ cho `Runner` → chạy tấn công qua
  phiên đã xác thực.

## `RefreshGate` — chống refresh dồn dập (thundering herd)

Khi nhiều request đồng thời cùng phát hiện token hết hạn, `RefreshGate` đảm bảo
**chỉ một** coroutine thực sự refresh, số còn lại chờ và tái dùng token mới:

```python
async with gate.access():      # đường "đọc" — nhiều người vào song song
    ...
async with gate.exclusive():   # đường "ghi" — độc quyền để refresh
    ...
```

`SessionManager` dùng gate này bên trong; bạn hiếm khi phải chạm tay.

## `RefreshScheduler` — refresh chủ động

Thay vì đợi tới lúc 401, làm mới token *trước* khi hết hạn:

```python
from penpine.auth import RefreshScheduler

sched = RefreshScheduler(mgr, every=None, before_expiry=30.0)
await sched.start()      # nền: refresh khi còn 30s là hết hạn
...
await sched.stop()
```

- `every`: nếu đặt, refresh theo chu kỳ cố định (giây).
- `before_expiry`: refresh khi còn ngần này giây trước hạn.

## `AuthProfile` — khai báo gọn

`AuthProfile` gom cấu hình auth thành một khối khai báo rồi tạo `SessionManager`:

```python
from penpine import AuthProfile

profile = AuthProfile(provider=provider, scheme=BearerAuth(), expiry_skew=30.0)
mgr = profile.manager(auth_engine=my_engine, send_engine=my_engine)
```

`AuthProfile` cũng là mảnh ghép để tạo [`Identity`](07-L3-Data-Identity) ở L3.

## Tiện ích JWT

```python
from penpine.auth import jwt_claims, jwt_expiry

claims = jwt_claims(token)     # dict payload (không verify chữ ký — chỉ decode)
exp = jwt_expiry(token)        # thời điểm hết hạn (từ claim exp) hoặc None
```

Hữu ích để tự suy ra hạn token khi API không trả `expires_in`.

## `AuthInterceptor`

`AuthInterceptor(manager)` là một [Interceptor](05-L1-Transport#interceptor) gắn
credential ở tầng transport và có thể kích hoạt refresh dựa trên response — dùng khi
bạn muốn auth "tự động" cho mọi request qua một Engine thay vì gọi `mgr.send`.

## Multi-host & token refresh

Kết hợp `HostScoped` + `SessionManager` để một Engine phục vụ nhiều host, mỗi host
một credential, refresh độc lập. Xem sample `samples/multi_host_auth.py` và
[Cookbook](16-Cookbook).

## Exception

`AuthError` (gốc), `LoginError`, `RefreshError`, `AuthConfigError`.
