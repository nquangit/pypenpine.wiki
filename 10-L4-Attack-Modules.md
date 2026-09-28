# 10 — L4: Các module tấn công built-in

[← Pipeline](09-L4-Attack-Pipeline) · [Home](Home) · [Tiếp: Tấn công Flow →](11-L4-Flow-Attacks)

Mỗi module là cặp **`PayloadGenerator` + `Validator`** gói trong `AttackModule`, đăng
ký vào registry theo tên. Điểm chung: cả generator lẫn validator nhận **default của
mình qua tham số constructor** (danh sách payload / chữ ký), nên bạn có thể mở rộng
mà không cần kế thừa.

Đăng ký tất cả:

```python
from penpine.attack.modules import register_builtins
register_builtins()
```

Chọn module qua `AttackType` (Runner tự ánh xạ) hoặc theo tên qua registry.

## Bảng tổng hợp

| `AttackType` | Tên module | Generator | Validator dựa trên | Trang |
|--------------|-----------|-----------|--------------------|-------|
| `SQLI` | `sqli` | `SqliGenerator` | chữ ký lỗi SQL (`SQL_ERROR_SIGNATURES`) | ↓ |
| `XSS` | `xss` | `XssGenerator` | phản chiếu marker chưa bị escape | ↓ |
| `PATH_TRAVERSAL` / `LFI` | `traversal` | `TraversalGenerator` | chữ ký file (`/etc/passwd`…) | ↓ |
| `OPEN_REDIRECT` | `redirect` | `RedirectGenerator` | `Location` trỏ tới canary host | ↓ |
| `SSRF` | `ssrf` | `SsrfGenerator` | chữ ký OOB/nội bộ | ↓ |
| `SSTI` | `ssti` | `SstiGenerator` | kết quả biểu thức template | ↓ |
| `CRLF` / `HEADER_INJECTION` | `crlf` | `CrlfGenerator` | header đã tiêm phản chiếu | ↓ |
| `CMDI` | `cmdi` | `CmdiGenerator` | chữ ký lệnh OS | ↓ |
| `NOSQLI` | `nosqli` | `NosqliGenerator` | chữ ký NoSQL | ↓ |
| `FUZZ` | `fuzz` | `FuzzGenerator` | bất thường/lỗi | ↓ |
| `SQLI` (blind) | `sqli-boolean` | — (prober) | so cặp true/false | ↓ |
| `SQLI` (blind) | `sqli-time` | — (prober) | trễ thời gian | ↓ |

---

## SQLi — `sqli`

```python
from penpine.attack.modules import SqliGenerator, SqliValidator, SQLI_MODULE
from penpine.attack.modules import SQLI_PAYLOADS, SQLI_NUMERIC_PAYLOADS, SQL_ERROR_SIGNATURES
```

- **Generator**: sinh payload từ `SQLI_PAYLOADS` (chuỗi) và `SQLI_NUMERIC_PAYLOADS`
  (khi giá trị baseline là số). Tuỳ biến:
  `SqliGenerator(payloads=[...], numeric_payloads=[...])`.
- **Validator**: bắt **chữ ký lỗi SQL** trong response (`SQL_ERROR_SIGNATURES`) mà
  baseline không có. Tuỳ biến: `SqliValidator(signatures=[...])`.

```python
report = Runner().run_sync(req, attack=AttackType.SQLI)
```

## XSS — `xss`

- **Generator** (`XssGenerator(templates=...)`): dựng payload từ `XSS_PAYLOAD_TEMPLATES`,
  mỗi payload nhúng một **marker** duy nhất để nhận diện phản chiếu.
- **Validator**: phát hiện marker được **phản chiếu chưa bị escape** trong ngữ cảnh
  nguy hiểm (không chỉ so chuỗi).

## Path traversal / LFI — `traversal`

- **Generator** (`TraversalGenerator(payloads=...)`): các chuỗi `../`, mã hoá, byte
  null, v.v. từ `TRAVERSAL_PAYLOADS`.
- **Validator**: khớp `TRAVERSAL_SIGNATURES` (dấu vết `/etc/passwd`, `win.ini`…).
- Dùng cho cả `AttackType.PATH_TRAVERSAL` và `LFI`.

## Open redirect — `redirect`

- **Generator** (`RedirectGenerator(payloads=...)`): payload chuyển hướng dựa trên
  `REDIRECT_PAYLOADS`, dùng **canary host** `penpine-canary.example` (`CANARY_HOST`).
- **Validator** (`RedirectValidator(host=CANARY_HOST)`): coi là dính khi `Location`
  (hoặc redirect phía client) trỏ tới canary host.

## SSRF — `ssrf`

- **Generator** (`SsrfGenerator(payloads=..., canary_host=CANARY_HOST)`): payload trỏ
  tới host nội bộ / OOB canary `penpine-oob.example`.
- **Validator** (`SsrfValidator(signatures=..., error_signatures=...)`): khớp chữ ký
  phản hồi từ đích nội bộ / lỗi đặc trưng.

## SSTI — `ssti`

- **Generator** (`SstiGenerator(templates=...)`): tiêm biểu thức template
  (`SSTI_TEMPLATES`, ví dụ `{{7*7}}` và biến thể theo engine).
- **Validator**: xác nhận **biểu thức được tính** (ví dụ thấy `49`) trong response.

## CRLF / Header injection — `crlf`

- **Generator** (`CrlfGenerator(templates=..., header=INJECTED_HEADER)`): payload chèn
  `\r\n` để tiêm một header (`INJECTED_HEADER = "X-Penpine-Inj"`).
- **Validator**: xác nhận header đã tiêm xuất hiện trong response.
- Dùng cho `AttackType.CRLF` và `HEADER_INJECTION`.

## Command injection — `cmdi`

- **Generator** (`CmdiGenerator(templates=...)`): payload chèn lệnh OS (`CMDI_TEMPLATES`).
- **Validator** (`CmdiValidator(signatures=...)`): khớp dấu vết đầu ra lệnh (uid, tên
  máy, v.v.).

## NoSQLi — `nosqli`

- **Generator** (`NosqliGenerator(payloads=...)`): payload NoSQL (`NOSQLI_PAYLOADS`,
  ví dụ operator injection `[$ne]`).
- **Validator** (`NosqliValidator(signatures=...)`): khớp `NOSQLI_SIGNATURES` / thay
  đổi hành vi.

## Fuzz — `fuzz`

Module tổng quát để "chọc" một điểm với danh sách payload rộng:

- **Generator** (`FuzzGenerator(payloads=...)`): `FUZZ_PAYLOADS` (ký tự đặc biệt,
  giá trị biên, chuỗi dài…).
- **Validator** (`FuzzValidator(signatures=...)`): báo bất thường (5xx, chữ ký lỗi,
  lệch lớn so baseline).

Hữu ích khi chưa rõ loại lỗ hổng — dùng làm bước trinh sát.

## Module blind (differential)

Hai module blind cho SQLi mù, đăng ký cùng `register_builtins()` nhưng chạy qua đường
**active prober** (tự gửi nhiều request):

```python
from penpine.attack.modules import (
    BooleanSqliModule, TimeSqliModule,
    BOOLEAN_SQLI_MODULE, TIME_SQLI_MODULE,
    BOOLEAN_PAYLOAD_PAIRS, TIME_PAYLOAD_TEMPLATES,
)
```

### `sqli-boolean` — `BooleanSqliModule(pairs=...)`

So một **cặp** payload (điều kiện đúng vs. sai). Nếu response khác nhau theo đúng
hướng logic → có SQLi boolean-based. Cặp mặc định: `BOOLEAN_PAYLOAD_PAIRS`.

### `sqli-time` — `TimeSqliModule(templates=..., delay=3, threshold=0.8, clock=...)`

Tiêm payload gây trễ (`SLEEP`/`WAITFOR`) và đo thời gian. Nếu độ trễ vượt ngưỡng
tương ứng với `delay` (theo `threshold`) → có SQLi time-based.

Vì là blind, chúng dùng `probe(point, request, sender, baseline=)` — cần một `sender`
để tự bắn request. Runner tự lo điều này khi bạn chọn `AttackType.SQLI` và bật đường
differential.

## Tuỳ biến nhanh (không cần kế thừa)

Mọi generator/validator nhận default qua constructor → mở rộng bằng cách truyền danh
sách của bạn:

```python
from penpine.attack.modules import SqliGenerator, SqliValidator, SQLI_PAYLOADS
from penpine.attack import AttackModule, AttackType, register

my_sqli = AttackModule(
    name="sqli-custom",
    generator=SqliGenerator(payloads=[*SQLI_PAYLOADS, "' OR pg_sleep(1)--"]),
    validator=SqliValidator(signatures=["PG::", "SQLSTATE"]),
    attack_type=AttackType.SQLI,
)
register(my_sqli, replace=True)
Runner().run_sync(req, module="sqli-custom")
```

Viết module hoàn toàn mới? → [14 — Mở rộng](14-Extending).
