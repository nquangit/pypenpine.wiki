# 14 — Mở rộng framework

[← CLI](13-CLI-Scaffolding) · [Home](Home) · [Tiếp: Exceptions & Logging →](15-Exceptions-Logging-Rendering)

penpine được thiết kế để mở rộng qua các **seam** rõ ràng. Mỗi seam có một sample
tham chiếu trong `samples/` (xem [13](13-CLI-Scaffolding)). Trang này gom tất cả.

## 1. Custom `PayloadGenerator`

Sinh payload cho một điểm tiêm:

```python
from penpine.attack import PayloadGenerator, Payload

class MyGenerator(PayloadGenerator):
    def generate(self, point, request):
        yield Payload(value="' OR 1=1--")           # sinh nhiều payload tuỳ ý
        yield Payload(value=f"{point.value}' AND SLEEP(2)--")
```

`generate(point, request)` trả về iterable `Payload`. Bạn có toàn quyền dùng
`point.value`, `point.kind`, v.v.

## 2. Custom `Validator`

Kết luận một response có phải lỗ hổng không:

```python
from penpine.attack import Validator, Finding, Confidence

class MyValidator(Validator):
    def evaluate(self, test_case, response, baseline=None):
        if b"root:x:0:0" in response.body.raw():
            return Finding(
                confidence=Confidence.HIGH,
                point=test_case.point,
                evidence="/etc/passwd leaked",
            )
        return None      # None = không có phát hiện
```

`evaluate` trả `Finding` hoặc `None`. So sánh với `baseline` để tránh dương tính giả.

## 3. Gói thành `AttackModule` và đăng ký

```python
from penpine.attack import AttackModule, AttackType, register
from penpine import Runner

module = AttackModule(
    name="my-attack",
    generator=MyGenerator(),
    validator=MyValidator(),
    attack_type=AttackType.LFI,          # loại tấn công module đại diện
    applies_to=("param", "json"),         # (tuỳ chọn) loại vị trí module hợp
    description="Đọc file qua tham số path",
)
register(module, replace=True)

Runner().run_sync(req, module="my-attack")          # chạy theo tên
# hoặc để analyzer chọn theo attack_type:
Runner().run_sync(req, attack=AttackType.LFI)
```

- `applies_to` giới hạn loại vị trí (`param`, `header`, `json`, `path-seg`…).
- Registry: `register`, `get`, `unregister`, `list_modules`, `clear`,
  `by_type(attack_type, signature_only=)`.

## 4. Custom module blind (differential)

Khi cần **tự chủ động gửi** nhiều request (blind/oracle):

```python
from penpine.attack.modules.differential import DifferentialModule

class MyBlind(DifferentialModule):
    async def probe(self, point, request, sender, *, baseline=None):
        r_true = await sender.send(request.replace_at(point.expr, "1=1"))
        r_false = await sender.send(request.replace_at(point.expr, "1=2"))
        if r_true.status_code != r_false.status_code:
            return Finding(...)
        return None
```

`sender` là bất kỳ đối tượng có `async send` (Engine/SessionManager/Identity).

## 5. Custom rule cho analyzer

Dạy analyzer nhận diện một điểm tiêm mới (`analyze/rules.py`):

```python
from penpine.attack.analyze.rules import ClassificationRule
from penpine.attack import AttackType, analyze

class GraphQLRule(ClassificationRule):
    def match(self, point):
        if point.name in ("query", "operationName"):
            return [AttackType.SQLI, AttackType.NOSQLI]   # gắn attack type ứng viên
        return []

analysis = analyze(request, rules=[*DEFAULT_RULES, GraphQLRule()])
```

`match(point)` trả về danh sách `AttackType` mà điểm này là ứng viên (rỗng nếu không
khớp). Có sẵn nhiều rule tham khảo: `StringContextRule`, `NumericValueRule`,
`UrlValueRule`, `RedirectNameRule`, `FileNameOrPathRule`, `HostHeaderRule`,
`CommandInjectionRule`, `NoSqlRule`, v.v. (xem `analyze/rules.py`).

Các "detector" hỗ trợ (`analyze/detectors.py`): `is_integer`, `is_numeric`, `is_url`,
`is_path`, `is_email`, `is_uuid`, `looks_like_json`, `is_boolean`, `is_empty`.

## 6. Custom `Interceptor` (L1)

Quan sát/biến đổi/retry ở tầng transport — xem [05](05-L1-Transport#interceptor):

```python
from penpine.transport import Interceptor, RetrySignal

class MyInterceptor(Interceptor):
    async def before_send(self, request): ...
    async def after_receive(self, request, response): ...
    async def on_error(self, request, exc): ...
```

## 7. Custom `AuthProvider` / `AuthScheme` (L2)

```python
from penpine.auth import AuthProvider, AuthScheme
from penpine.auth import Session

class MyProvider(AuthProvider):
    async def login(self, engine): ...      # trả về Session
    async def refresh(self, engine, session): ...
    async def validate(self, engine, session): ...

class MyScheme(AuthScheme):
    def apply(self, request, session):
        return request.set_header("X-Auth", session.token)
```

## 8. Bring-your-own `TestCase`

Bỏ qua analyze/generate, tự cấp test case cho Runner:

```python
report = Runner().run_sync(request, test_cases=[...])   # list TestCase
```

Xem `samples/byo_test_cases.py`.

## 9. Custom sender

Bất cứ thứ gì có `async def send(self, request) -> Response` đều là sender hợp lệ:

```python
class RecordingSender:
    def __init__(self, inner): self.inner, self.log = inner, []
    async def send(self, request):
        resp = await self.inner.send(request)
        self.log.append((request, resp))
        return resp

Runner(sender=RecordingSender(Engine())).run_sync(req, attack=AttackType.XSS)
```

## Quy ước khi đóng góp vào core

- Thêm gì hướng người dùng → nối qua `__init__.py` của lớp (mỗi lớp tự quản `__all__`)
  và, nếu top-level, qua `penpine/__init__.py`.
- Thêm method async → thêm bản `_sync` sinh đôi.
- Giữ `Request`/`Response` **bất biến** (mutator trả bản sao).
- Giữ tính chất **Runner không ném ra ngoài batch**.
- Giữ annotation đầy đủ (ship `py.typed`); chạy `ruff` (gating) và `mypy` (advisory).
