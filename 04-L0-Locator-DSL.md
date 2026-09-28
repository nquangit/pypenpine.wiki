# 04 — L0: Locator DSL & điểm tiêm

[← L0 Request](03-L0-Requests) · [Home](Home) · [Tiếp: L1 Transport →](05-L1-Transport)

**Locator DSL** cho phép địa chỉ hoá *bất kỳ phần nào* của một request bằng một chuỗi
biểu thức. Đây là nền tảng để nhắm mục tiêu payload chính xác và để bộ phân tích
liệt kê điểm tiêm.

## Cú pháp biểu thức

Có hai dạng:

1. **Từ khoá không tham số** — trỏ vào thành phần dòng đầu / body nguyên khối:
   `method`, `target`, `version`, `body`.
2. **`kind:name`** — trỏ vào một phần tử có tên trong một nhóm:

| Biểu thức | Trỏ tới |
|-----------|---------|
| `method` | HTTP method |
| `target` | request-target (path + query) |
| `version` | phiên bản HTTP |
| `body` | toàn bộ body (thô) |
| `param:id` | query param tên `id` |
| `header:Host` | header tên `Host` |
| `cookie:session` | cookie tên `session` |
| `json:$.user.id` | giá trị JSON theo JSONPath |
| `form:username` | field form-urlencoded |
| `multipart:file` | part trong multipart |
| `path-seg:2` | segment thứ 2 của path (đánh số theo vị trí) |

Biểu thức sai (thiếu `:` với các kind cần tên) ném `LocatorError`.

## Đọc và ghi

```python
req = Request.from_url("https://t/shop/item/7?ref=home")

# Đọc
loc = req.locate("param:ref")
loc.value          # "home"
loc.kind           # "param"
loc.name           # "ref"

# Ghi (trả về Request mới)
req2 = req.replace_at("param:ref", "evil")
req3 = req.replace_at("path-seg:2", "999")     # /shop/item/7 → /shop/999/7? ...
req4 = req.replace_at("json:$.user", "eve")    # với request có body JSON
```

`replace_at` nhận cả một `ResolvedLocator` (từ `locate`) lẫn chuỗi biểu thức.

### Ở cấp module

`penpine.core.locator` phơi ra: `parse_expr(expr)`, `locate(request, expr)`,
`enumerate_candidates(request, kinds=None)`, và `ResolvedLocator.replace(new_value)`.

## Liệt kê điểm tiêm — `injection_candidates()`

```python
for p in req.injection_candidates():
    print(p.expr, "=", p.value, "| kind:", p.kind)
```

Trả về danh sách `InjectionPoint`, mỗi cái gói một vị trí có thể tiêm cùng
giá trị hiện tại. Đây chính là đầu vào cho **bộ phân tích** (analyzer) ở L4b, nơi mỗi
điểm được gắn thêm các `attack_types` ứng viên.

### Lọc theo loại vị trí (`kinds`)

Bạn có thể giới hạn các loại vị trí được liệt kê:

```python
req.injection_candidates(kinds=["param", "json"])   # chỉ query param & JSON
```

## `InjectionPoint` gồm gì

- `.expr` — chuỗi locator (ví dụ `param:id`) để tiêm lại vào request.
- `.kind` — loại vị trí (`param`, `header`, `json`, `path-seg`, …).
- `.name` — tên phần tử (nếu có).
- `.value` — giá trị hiện tại (baseline).
- `.attack_types` — (sau khi qua analyzer) tập attack type ứng viên.
- `InjectionPoint.from_locator(loc)` — dựng từ một `ResolvedLocator`.

## Vì sao locator DSL quan trọng

- **Nhắm chính xác.** Bạn có thể chạy một module tấn công *chỉ* trên một điểm cụ thể
  bằng cách truyền `points=[...]` cho `Runner` (xem [09](09-L4-Attack-Pipeline)).
- **Bất biến an toàn.** Vì `replace_at` trả bản sao, sinh nhiều biến thể payload từ
  một baseline không gây tác dụng phụ.
- **Là ngôn ngữ chung** giữa L0 (định vị), L4b (phân tích/gắn nhãn) và L4c (tiêm).

## Ví dụ: chỉ tấn công một tham số

```python
from penpine import Runner, Request, AttackType
from penpine.attack.modules import register_builtins

register_builtins()
req = Request.from_url("https://t/search?q=a&page=1")
report = Runner().run_sync(
    req,
    attack=AttackType.SQLI,
    points=[p for p in req.injection_candidates() if p.expr == "param:q"],
)
```

## Bẫy thường gặp

- `path-seg:N` đánh số theo **vị trí** segment không rỗng, không phải chỉ số mảng
  tuyệt đối — kiểm tra bằng `injection_candidates()` nếu không chắc.
- Truy vấn `json:` cần body là JSON hợp lệ; nếu không sẽ ném lỗi khi đọc.
- `header:`/`cookie:` so khớp tên không phân biệt hoa/thường (giống `Headers`).
