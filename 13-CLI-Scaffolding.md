# 13 — CLI & Scaffolding

[← WebSocket](12-WebSocket) · [Home](Home) · [Tiếp: Mở rộng →](14-Extending)

penpine là **thư viện**, không phải CLI dạng menu. CLI (`penpine/cli`) chỉ có **một
nhiệm vụ**: scaffold (tạo khung) dự án mới để bạn viết code lên trên.

## `penpine new`

```bash
penpine new my-assessment                 # tạo dự án + venv + cài deps
penpine new my-assessment --no-venv       # bỏ qua tạo venv
penpine new my-assessment --force         # ghi đè nếu thư mục đã tồn tại
penpine new my-assessment --target-dir /path
penpine new my-assessment --python python3.12
```

Kết quả: một thư mục dự án dựng từ `cli/templates/project/`, có sẵn cấu trúc, một
virtualenv (trừ khi `--no-venv`), và các dependency đã cài.

Gọi tương đương trong Python:

```python
from penpine.cli.commands.new import run
run("my-assessment", target_dir=".", create_venv=True, force=False, python=None)
```

## Cây dự án scaffold

Template ở `cli/templates/project/` (được ship dưới dạng package data, và được ruff
loại trừ qua `extend-exclude`). Điểm quan trọng nhất là thư mục **`samples/`** — chứa
ví dụ chuẩn cho **mọi điểm mở rộng** của framework:

| Sample | Minh hoạ |
|--------|----------|
| `flow_basic.py` | Flow nhiều bước + đọc `FlowResult` an toàn |
| `flow_login.py` | Đăng nhập bằng Flow → map sang Session ([FlowLoginProvider](06-L2-Auth)) |
| `flow_with_identity.py` | Chạy Flow dưới danh nghĩa một `Identity` |
| `flow_attacks.py` | Tấn công cấu trúc flow (skip-step, cross-user) |
| `multi_host_auth.py` | Nhiều host, mỗi host một credential + refresh |
| `data_sharing.py` | Chia sẻ dữ liệu xuyên vai qua `Context` |
| `websocket.py` | Client WS + tấn công qua WS |
| `custom_module.py` | Viết một `AttackModule` mới |
| `custom_validator.py` | Viết `Validator` riêng |
| `custom_payload.py` | Viết `PayloadGenerator` riêng |
| `custom_rule.py` | Thêm luật phân loại cho analyzer |
| `custom_auth.py` | Viết `AuthProvider`/`AuthScheme` riêng |
| `custom_interceptor.py` | Viết `Interceptor` riêng |
| `byo_test_cases.py` | Tự cấp `TestCase` cho Runner |

> Khi cần minh hoạ hoặc mở rộng framework, **đọc các sample này trước** — chúng là
> khuôn tham chiếu cho từng seam.

## Bên trong CLI

- `cli/main.py` — `build_parser()` và `main(argv=None)` (entry point).
- `cli/commands/new.py` — lệnh `new`.
- `cli/scaffold.py` — `render_project(dst, variables, source=, force=)` render template.
- `cli/venv.py` — `create_venv(...)`, `pip_install(...)`.
- `cli/paths.py` — `slugify(name)` chuẩn hoá tên dự án.

## Exception

`CliError` (gốc), `ScaffoldError` (tên xấu, thư mục đích không rỗng, lỗi template),
`VenvError` (tạo venv/cài deps thất bại).

## Chạy CLI

```bash
penpine --help
python -m penpine.cli --help     # tương đương
```
