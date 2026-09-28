# 11 — L4: Tấn công cấu trúc Flow

[← Các module](10-L4-Attack-Modules) · [Home](Home) · [Tiếp: WebSocket →](12-WebSocket)

Trong khi các module ở [10](10-L4-Attack-Modules) tấn công **một request** (SQLi,
XSS…), lớp `attack/flow` tấn công **cấu trúc của một kịch bản nhiều bước** — tìm lỗi
**logic nghiệp vụ** như bỏ qua bước bắt buộc (skip-step) và truy cập chéo người dùng
(cross-user IDOR / broken access).

Ý tưởng: lấy một [`Flow`](08-L35-Flow) đã hoạt động làm **baseline**, sinh các
**biến thể** (bỏ bước, đổi actor, seed context), chạy lại, rồi **validate** xem biến
thể lẽ ra phải thất bại có "lọt" hay không.

## `FlowRunner`

```python
from penpine import FlowRunner
from penpine.attack.flow import SkipStepModule, CrossUserModule

runner = FlowRunner(max_concurrency=10)
report = await runner.run(base_flow, module=SkipStepModule(), targets=None)
report = runner.run_sync(base_flow, module=CrossUserModule(owner=alice, attacker=bob))
```

- Chạy **baseline** trước, rồi mỗi biến thể của module, rồi validate từng cái.
- `targets`: giới hạn bước/đối tượng bị biến đổi (tuỳ module).

## `SkipStepModule` — bỏ qua bước bắt buộc

Kiểm tra: nếu bỏ một bước (ví dụ bước thanh toán, bước xác thực OTP) mà kịch bản vẫn
đạt "mục tiêu" → có lỗ hổng logic.

```python
from penpine.attack.flow import SkipStepModule

module = SkipStepModule(
    goal=None,        # cách xác định "đã đạt mục tiêu" (mặc định: bước cuối OK)
    success=None,     # callable(FlowResult)->bool: coi biến thể là "thành công ngoài ý muốn"
)
report = FlowRunner().run_sync(checkout_flow, module=module)
```

Module tự sinh biến thể "drop từng bước", chạy, và báo `FlowFinding` khi biến thể lẽ
ra phải hỏng lại thành công.

## `CrossUserModule` — cross-user IDOR / broken access

Kiểm tra: tài nguyên do **owner** tạo có bị **attacker** truy cập không.

```python
from penpine.attack.flow import CrossUserModule

module = CrossUserModule(
    owner=alice,               # Identity tạo/sở hữu tài nguyên
    attacker=bob,              # Identity thử truy cập
    access_steps=None,         # các bước "truy cập" sẽ bị đổi actor sang attacker
)
report = FlowRunner().run_sync(base_flow, module=module)
```

Module đổi actor ở các bước truy cập sang `attacker` (giữ nguyên id tài nguyên của
owner trong context) và báo lỗ hổng nếu attacker vẫn đọc/sửa được.

## Mutator — khối xây dựng biến thể

Nếu tự viết module tấn công flow, dùng các mutator sẵn có (`attack/flow/mutators.py`):

```python
from penpine.attack.flow import drop_step, swap_actor, seed_context

flow2 = drop_step(flow, "payment")             # bỏ một bước theo tên hoặc chỉ số
flow3 = swap_actor(flow, ["view", "edit"], bob) # đổi actor cho các bước nêu tên
flow4 = seed_context(flow, {"item_id": "42"})   # bơm sẵn giá trị vào context
```

Chúng đều trả về **Flow mới** (không sửa flow gốc).

## Viết `FlowAttackModule` của riêng bạn

```python
from penpine.attack.flow import FlowAttackModule, FlowVariant

class MyFlowAttack(FlowAttackModule):
    def mutate(self, base_flow, baseline_result, targets):
        # trả về danh sách FlowVariant (mỗi cái gói một flow đã biến đổi + metadata)
        return [FlowVariant(...)]

    def validate(self, variant, variant_result, baseline_result):
        # trả FlowFinding nếu biến thể cho thấy lỗ hổng, ngược lại None
        ...
```

`FlowRunner` gọi `mutate` để sinh biến thể, chạy từng cái, rồi gọi `validate`.

## Đọc `FlowReport`

```python
report.findings()      # list FlowFinding
report.errors()        # các FlowAttempt lỗi
report.summary()       # tóm tắt

for f in report.findings():
    print(f)           # mô tả lỗ hổng logic tìm được
```

`FlowAttempt` có `.ok()` (chạy được) và `.found()` (phát hiện lỗ hổng), giống tinh
thần `Attempt` ở [09](09-L4-Attack-Pipeline).

## Ví dụ đầy đủ

Xem sample `samples/flow_attacks.py` để thấy một baseline flow + skip-step +
cross-user chạy end-to-end, và [Cookbook](16-Cookbook) để ghép với auth thật.
