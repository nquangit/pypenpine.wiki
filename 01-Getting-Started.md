# 01 — Bắt đầu nhanh

[← Home](Home) · [Tiếp: Kiến trúc →](02-Architecture)

## Yêu cầu

- **Python 3.11+** (dùng cú pháp `X | Y`, `match`, v.v.).
- Chỉ hai dependency runtime ngoài stdlib: `jsonpath-ng` (locator JSON) và `rich`
  (in terminal). Phần lõi (socket, parse/serialize HTTP, engine tấn công) chỉ dùng
  thư viện chuẩn.

## Cài đặt

### Dùng như thư viện

```bash
pip install penpine            # từ registry PyPI của Gitea (nếu đã cấu hình)
```

### Cài từ mã nguồn (để phát triển)

```bash
git clone <repo-url> && cd pypenpine
pip install -e ".[dev]"        # cài kèm bộ công cụ dev (pytest, ruff, mypy…)
pre-commit install             # hook ruff + ruff-format chạy khi commit
```

## Quickstart — chạy thử ngay

Cách nhanh nhất để hiểu penpine là **scaffold một dự án chạy được** rồi mở thư mục
`samples/`:

```bash
penpine new my-assessment          # tạo dự án + venv + cài deps
cd my-assessment
source .venv/bin/activate
python samples/flow_basic.py       # chạy một ví dụ bất kỳ
```

`penpine new` tạo cây dự án từ template, tạo virtualenv và cài dependency (bỏ qua
venv bằng `--no-venv`). Xem chi tiết ở [CLI & Scaffolding](13-CLI-Scaffolding).

### Ví dụ tối thiểu (không cần scaffold)

```python
from penpine import Engine, Request

# Gửi một request thô qua raw socket
resp = Engine().send_sync(Request.from_url("http://example.com/"))
print(resp.status_code, resp.reason)
print(resp.headers.get("content-type"))
print(resp.body.text()[:200])
```

### Ví dụ tấn công tối thiểu

```python
from penpine import Runner, Request, AttackType
from penpine.attack.modules import register_builtins

register_builtins()                       # BẮT BUỘC — module không tự đăng ký
report = Runner().run_sync(
    Request.from_url("http://target/item?id=7&q=hello"),
    attack=AttackType.SQLI,
)
print(report.summary())
for f in report.findings:
    print(f.confidence.name, f.point.expr, "→", f.evidence)
```

## Các lệnh phát triển thường dùng

```bash
pytest                                   # toàn bộ ~400 test, không cần mạng
pytest tests/attack/test_runner.py       # một file
pytest -m slow                           # test end-to-end (dựng venv thật) — opt-in
pytest --cov=penpine --cov-report=term-missing

ruff check . && ruff format --check .     # lint + format — GATING trong CI
mypy penpine                              # kiểm tra type — ADVISORY (không chặn CI)
```

- Test async dùng `asyncio_mode = "auto"` — **không cần** decorator
  `@pytest.mark.asyncio`.
- CI chạy trên Python 3.11 và 3.12. Ruff lint/format là điều kiện gating; mypy chỉ
  mang tính khuyến nghị.

## Sync hay async?

Mọi thứ đều có hai mặt. Nếu bạn không muốn đụng `await`, dùng bản `*_sync`:

```python
# async
resp = await Engine().send(request)
report = await Runner().run(request, attack=AttackType.XSS)

# sync (tự quản lý event loop bên trong)
resp = Engine().send_sync(request)
report = Runner().run_sync(request, attack=AttackType.XSS)
```

Chi tiết ở [Kiến trúc → Sync/async duality](02-Architecture#tính-hai-mặt-syncasync).

## Bước tiếp theo

- Chưa quen kiến trúc? → [02 — Kiến trúc phân lớp](02-Architecture)
- Muốn dựng/biến đổi request? → [03 — L0 Request](03-L0-Requests)
- Muốn hiểu ngay pipeline tấn công? → [09 — Pipeline tấn công](09-L4-Attack-Pipeline)
