# 16 — Cookbook

[← Exceptions & Logging](15-Exceptions-Logging-Rendering) · [Home](Home)

Các công thức thực chiến ghép nhiều lớp. Tất cả giả định bạn kiểm thử hệ thống **mình
được phép** đánh giá.

---

## 1. Quét một request đơn với nhiều loại tấn công

```python
from penpine import Runner, Request, AttackType
from penpine.attack.modules import register_builtins

register_builtins()
req = Request.from_url("https://t/item?id=7&q=hello&next=/home")
report = Runner().run_sync(req, attack=[AttackType.SQLI, AttackType.XSS, AttackType.OPEN_REDIRECT])
print(report.summary())
for f in report.findings:
    print(f.confidence.name, f.point.expr, "→", f.evidence)
```

## 2. Để analyzer tự chọn loại tấn công cho từng điểm

```python
from penpine.attack import analyze

req = Request.from_url("https://t/go?next=/x&id=9")
analysis = analyze(req)
for atype in analysis.attack_types():
    report = Runner().run_sync(req, attack=atype,
                               points=analysis.for_attack(atype))
    for f in report.findings:
        print(atype.value, f.point.expr, f.evidence)
```

## 3. Tấn công qua phiên đã xác thực (Identity làm sender)

```python
from penpine import Identity, AuthProfile, Runner, AttackType
from penpine.auth import JsonLoginProvider, BearerAuth

profile = AuthProfile(
    provider=JsonLoginProvider("https://api.t/login",
                               {"user": "admin", "pass": "x"},
                               token_path="$.access_token"),
    scheme=BearerAuth(),
)
alice = Identity("alice", auth_profile=profile)

report = Runner(sender=alice).run_sync(
    Request.from_url("https://api.t/account?id=7"),
    attack=AttackType.SQLI,
)
```

## 4. Từ cURL (dán từ DevTools) tới tấn công

```python
req = Request.from_curl("""curl 'https://t/api/search' \
  -H 'authorization: Bearer x' --data '{"q":"a"}' \
  -H 'content-type: application/json'""")
report = Runner().run_sync(req, attack=AttackType.SQLI)
```

## 5. Định tuyến toàn bộ qua Burp/mitmproxy để quan sát

```python
from penpine import Engine, Runner
from penpine.transport import ProxyConfig, RequestLogInterceptor

engine = Engine(
    proxy=ProxyConfig.from_url("http://127.0.0.1:8080"),
    interceptors=[RequestLogInterceptor()],
)
Runner(sender=engine).run_sync(req, attack=AttackType.XSS)
```

## 6. Đăng nhập nhiều bước (Flow) rồi dùng làm login provider

```python
from penpine import Flow, Step, Request
from penpine.data import Extract
from penpine.auth import FlowLoginProvider, BearerAuth, SessionManager

login_flow = Flow(steps=[
    Step("get-csrf", request=Request.from_url("https://t/login"),
         capture=[Extract(key="csrf", regex=r'name="csrf" value="([^"]+)"')]),
    Step("submit", request=Request.from_url("https://t/login")  # dựng POST thực tế
         , capture=[Extract(key="access_token", json="$.token")]),
])
provider = FlowLoginProvider(login_flow, token_key="access_token")
mgr = SessionManager(provider, BearerAuth())
resp = mgr.send_sync(Request.from_url("https://t/me"))
```

## 7. Kịch bản nghiệp vụ + đọc kết quả từng bước

```python
from penpine import Flow, Step, Request

flow = Flow(steps=[
    Step("create", request=Request.from_url("https://t/items"),   # POST tạo item
         capture=[Extract(key="item_id", json="$.id")]),
    Step("read", action=lambda fc: fc.send(
         Request.from_url(f"https://t/items/{fc.ctx.require('item_id')}"))),
])
result = flow.run_sync()
print(result.ok, result.summary())
for sr in result.steps:
    print(sr.name, sr.response.status_code if sr.response else sr.error)
```

## 8. Cross-user IDOR trên một flow

```python
from penpine import FlowRunner
from penpine.attack.flow import CrossUserModule

report = FlowRunner().run_sync(
    base_flow,
    module=CrossUserModule(owner=alice, attacker=bob),
)
for f in report.findings():
    print("IDOR:", f)
```

## 9. Skip-step trên luồng checkout

```python
from penpine.attack.flow import SkipStepModule

report = FlowRunner().run_sync(checkout_flow, module=SkipStepModule())
for f in report.findings():
    print("Logic flaw:", f)
```

## 10. Multi-host, mỗi host một credential

```python
from penpine.auth import HostScoped, BearerAuth, MultiScheme, SessionManager

scheme = MultiScheme([
    HostScoped(BearerAuth(token_source="api_token"), "api.t"),
    HostScoped(BearerAuth(token_source="admin_token"), "admin.t"),
])
mgr = SessionManager(provider, scheme)
```

Xem `samples/multi_host_auth.py`.

## 11. Tấn công nội dung message WebSocket

```python
from penpine import run_ws_attack_sync, AttackType
report = run_ws_attack_sync("wss://t/socket", '{"q":"hello"}', AttackType.SQLI, json=True)
```

## 12. Tự cấp payload/test case

```python
from penpine.attack.modules import SqliGenerator, SqliValidator
from penpine.attack import AttackModule, AttackType, register

register(AttackModule(
    name="sqli-pg",
    generator=SqliGenerator(payloads=["' OR pg_sleep(1)--", "')--"]),
    validator=SqliValidator(signatures=["SQLSTATE", "PG::"]),
    attack_type=AttackType.SQLI,
), replace=True)
Runner().run_sync(req, module="sqli-pg")
```

## 13. Chỉ nhắm một điểm tiêm cụ thể

```python
req = Request.from_url("https://t/search?q=a&page=1")
only_q = [p for p in req.injection_candidates() if p.expr == "param:q"]
Runner().run_sync(req, attack=AttackType.SQLI, points=only_q)
```

## 14. Refresh token chủ động khi chạy dài

```python
from penpine.auth import RefreshScheduler

sched = RefreshScheduler(mgr, before_expiry=30.0)
await sched.start()
try:
    ...   # chạy chiến dịch dài
finally:
    await sched.stop()
```

---

Còn thiếu công thức bạn cần? Đọc sample tương ứng trong `samples/` (xem
[13 — CLI](13-CLI-Scaffolding)) hoặc trang lớp liên quan trong wiki này.
