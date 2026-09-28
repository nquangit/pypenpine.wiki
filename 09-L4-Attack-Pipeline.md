# 09 — L4: Pipeline tấn công

[← L3.5 Flow](08-L35-Flow) · [Home](Home) · [Tiếp: Các module →](10-L4-Attack-Modules)

Lớp L4 là động cơ tấn công. Pipeline gồm 4 bước:

```
analyze  →  generate  →  send  →  validate  →  Report
(L4b)       (module)     (L4c)    (module)
```

1. **Analyze** (`attack/analyze`): quét điểm tiêm, gắn mỗi `InjectionPoint` với các
   `attack_types` ứng viên.
2. **Runner** (`attack/runner.py`): chọn điểm mà analyzer đã gắn cho loại tấn công
   được chọn, hỏi module lấy payload, tiêm vào, gửi đồng thời so với baseline, rồi
   chạy validator để ra `Finding`.
3. **Module** (`attack/modules`): mỗi module = `PayloadGenerator` + `Validator`.

## Bước 0 — Đăng ký module

Module **không tự đăng ký** khi import. Luôn gọi `register_builtins()` trước:

```python
from penpine.attack.modules import register_builtins
register_builtins()             # idempotent; replace=True mặc định
```

- `BUILTIN_MODULES` (dựa signature): `sqli`, `xss`, `traversal`, `redirect`, `fuzz`,
  `ssti`, `crlf`, `ssrf`, `cmdi`, `nosqli`.
- `DIFFERENTIAL_MODULES` (blind): `sqli-boolean`, `sqli-time` — chạy qua đường
  "active prober" riêng, không nằm trong danh sách signature mặc định.

Registry (`penpine.attack.registry`): `register`, `get`, `unregister`, `list_modules`,
`by_type(attack_type, signature_only=)`, `clear`.

## Bước 1 — Analyze

```python
from penpine.attack import analyze
from penpine import Request

req = Request.from_url("https://t/go?next=/home&id=7")
analysis = analyze(req)

analysis.attack_types()             # tập attack type xuất hiện
analysis.by_kind()                  # nhóm điểm theo loại vị trí
analysis.for_attack(AttackType.OPEN_REDIRECT)   # các điểm ứng viên cho redirect
analysis.all()                      # tất cả điểm đã gắn nhãn
```

`analyze(request, rules=None, kinds=None)`:
- `rules`: bộ luật phân loại tuỳ chỉnh (mặc định `DEFAULT_RULES` trong
  `analyze/rules.py`). Xem [14 — custom rule](14-Extending#custom-rule).
- `kinds`: giới hạn loại vị trí xét (giống `injection_candidates`).

Ví dụ: `param:next` thường được gắn `open-redirect`, `sqli`, `ssrf`, `xss` — vì tên
`next` và giá trị dạng URL khớp nhiều luật.

## Bước 2–4 — `Runner`

```python
from penpine import Runner, AttackType

runner = Runner(
    sender=None,             # Engine/SessionManager/Identity; mặc định tạo Engine
    max_concurrency=10,      # số test case gửi song song
    capture_baseline=True,   # gửi request gốc trước để so sánh
)

report = await runner.run(request, attack=AttackType.SQLI)
report = runner.run_sync(request, attack=AttackType.SQLI)
runner.close()
```

### Các tham số của `run()`

```python
runner.run(
    request,
    attack=AttackType.SQLI,          # 1 attack type, list nhiều, hoặc None
    module=None,                     # ép dùng một module cụ thể (bỏ qua analyze)
    test_cases=None,                 # tự cấp sẵn TestCase (bring-your-own)
    points=None,                     # giới hạn điểm tiêm (list InjectionPoint)
    validator=None,                  # ghi đè validator của module
    sender=None,                     # ghi đè sender cho lần chạy này
)
```

- `attack` nhận **list** để chạy nhiều loại trong một lượt:
  `attack=[AttackType.SQLI, AttackType.XSS]`.
- `points=` để nhắm chính xác (kết hợp locator DSL — xem [04](04-L0-Locator-DSL)).
- `test_cases=` để tự dựng test (xem sample `samples/byo_test_cases.py`).
- `sender=identity` để tấn công qua phiên xác thực.

### Nguyên tắc bất khả xâm phạm: Runner không ném ra ngoài batch

> **Mọi** lỗi build/gửi/validator được ghi lại trên `Attempt.error` của test case đó —
> một test case hỏng **không bao giờ** làm sập cả lượt chạy. Hãy giữ tính chất này khi
> chỉnh `runner.py`.

## Đọc `Report`

```python
report.summary()          # chuỗi tóm tắt (số attempt, số finding, lỗi…)
report.findings           # list Finding (property)
report.errors()           # các attempt bị lỗi
for f in report.findings:
    print(f.confidence.name, f.point.expr, "→", f.evidence)
```

### `Finding`

- `.confidence` — `Confidence` (IntEnum: mức tin cậy, so sánh được bằng `<`, `>`).
- `.point` — `InjectionPoint` bị dính (dùng `.point.expr` để biết vị trí).
- `.evidence` — bằng chứng (chuỗi/dữ liệu) mà validator trích ra.
- `.attack_type`, và thông tin test case liên quan.

### `Attempt`

Mỗi test case gửi đi tạo một `Attempt`:
- `.ok()` — gửi thành công (không lỗi transport).
- `.found()` — validator kết luận có lỗ hổng.
- `.error` — lỗi (nếu có), thay vì ném ra ngoài.

## Các "hợp đồng" (contracts) L4a

Nếu tự viết module (xem [14](14-Extending)):

- `PayloadGenerator.generate(point, request) -> Iterable[Payload]`.
- `Validator.evaluate(test_case, response, baseline) -> Finding | None`.
- `AttackModule(name, generator, validator, attack_type=, applies_to=, description=)`
  gói cả hai; `.applies(kind)` quyết định module hợp với loại vị trí nào.
- `TestCase` = một payload đã tiêm vào một điểm; `Payload` = giá trị + metadata.

## Model blind (differential)

Module blind cài đặt `DifferentialModule.probe(point, request, sender, baseline=)` —
**tự chủ động gửi** nhiều request (ví dụ so cặp true/false, hoặc đo thời gian) rồi tự
kết luận `Finding`. Runner định tuyến chúng qua đường prober riêng, khoá theo
`select_attack_type` của module. Chi tiết ở [10 — module blind](10-L4-Attack-Modules#module-blind-differential).

## WebSocket & Flow

- Tấn công qua **WebSocket**: `run_ws_attack` / `WebSocketSender` — xem [12](12-WebSocket).
- Tấn công **cấu trúc flow** (skip-step, cross-user): `FlowRunner` — xem [11](11-L4-Flow-Attacks).

## Module `echo` để học

`ECHO_MODULE` (+ `EchoGenerator`, `EchoValidator`) trong `attack/example.py` là mẫu
tối giản: đọc nó để hiểu khuôn một module trước khi viết module thật.
