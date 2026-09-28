# penpine — Wiki

> **penpine** là một framework pentest HTTP viết bằng Python, xây dựng **hoàn toàn
> trên raw socket + thư viện chuẩn** — không dùng bất kỳ HTTP client bên thứ ba nào
> (`requests`, `httpx`, `urllib` đều bị cấm). HTTP/1.1 được parse/serialize thủ công
> nên request round-trip **đúng từng byte** và có thể cố tình tạo request dị dạng.
> penpine là một **thư viện bạn viết code lên trên**, không phải CLI dạng menu.

Phiên bản tài liệu này bám theo mã nguồn ở nhánh `main` (v0.6.2). Yêu cầu **Python 3.11+**.

---

## Wiki này dành cho ai

Cho lập trình viên/pentester dùng penpine để tự động hoá kiểm thử bảo mật trên hệ
thống **mình sở hữu hoặc được phép đánh giá**. Mỗi trang đi từ khái niệm cơ bản đến
kỹ thuật nâng cao, kèm ví dụ chạy được.

## Bản đồ tài liệu

| # | Trang | Nội dung |
|---|-------|----------|
| — | [Home](Home) | Trang này — tổng quan & điều hướng |
| 01 | [Bắt đầu nhanh](01-Getting-Started) | Cài đặt, quickstart, scaffold dự án |
| 02 | [Kiến trúc phân lớp](02-Architecture) | Mô hình L0→L4, sync/async, bất biến |
| 03 | [L0 — Request & Response](03-L0-Requests) | Dựng/nạp/biến đổi request, Headers, Body, Cookies |
| 04 | [L0 — Locator DSL](04-L0-Locator-DSL) | Địa chỉ hoá mọi phần của request, điểm tiêm |
| 05 | [L1 — Transport Engine](05-L1-Transport) | Engine, Connection, TLS, proxy, timeout, pool, interceptor |
| 06 | [L2 — Auth & Session](06-L2-Auth) | Session, scheme, provider, SessionManager, refresh, AuthProfile |
| 07 | [L3 — Data & Identity](07-L3-Data-Identity) | Context, Extract, capture, template `{{ }}`, Identity |
| 08 | [L3.5 — Flow Engine](08-L35-Flow) | Kịch bản nhiều bước, Step, guard, recovery, FlowResult |
| 09 | [L4 — Pipeline tấn công](09-L4-Attack-Pipeline) | analyze → generate → send → validate, Runner, Report |
| 10 | [L4 — Các module tấn công](10-L4-Attack-Modules) | SQLi, XSS, traversal, redirect, SSRF, SSTI, CRLF, CMDi, NoSQLi, fuzz, blind |
| 11 | [L4 — Tấn công Flow](11-L4-Flow-Attacks) | FlowRunner, skip-step, cross-user IDOR |
| 12 | [WebSocket](12-WebSocket) | Client WS, tấn công qua WS |
| 13 | [CLI & Scaffolding](13-CLI-Scaffolding) | `penpine new`, template dự án, samples |
| 14 | [Mở rộng framework](14-Extending) | Custom module/validator/payload/rule/auth/interceptor |
| 15 | [Exception, Logging, Rendering](15-Exceptions-Logging-Rendering) | Cây lỗi, log, in bảng bằng rich |
| 16 | [Cookbook](16-Cookbook) | Công thức thực chiến ghép nhiều lớp |

## 30 giây đầu tiên

```python
from penpine import Runner, Request, AttackType
from penpine.attack.modules import register_builtins

register_builtins()                       # đăng ký module built-in (không tự động)
report = Runner().run_sync(
    Request.from_url("http://target/item?id=7&q=hello"),
    attack=AttackType.SQLI,
)
for f in report.findings:
    print(f.confidence.name, f.point.expr, "→", f.evidence)
```

## Nguyên tắc thiết kế cần nhớ

- **Không HTTP library.** Parser/serializer HTTP/1.1 tự viết trên `socket` + `ssl`.
- **Async lõi, có facade sync.** Mọi entry point async đều có bản `*_sync` đi kèm.
- **L0 bất biến.** `Request`/`Response` không đổi tại chỗ; mutator trả về bản sao.
- **Đăng ký tường minh.** Module tấn công **không** tự đăng ký khi import — phải gọi
  `register_builtins()`.
- **Runner không ném lỗi ra ngoài batch.** Một test case hỏng không làm sập cả lượt chạy.
- **TLS mặc định KHÔNG verify cert.** Vì mục tiêu thường dùng self-signed.
- **Chỉ dùng cho kiểm thử được phép.** Xem [LICENSE](https://github.com/nquangit/pypenpine/blob/main/LICENSE) và CLAUDE.md.

> Xem thêm [README.md](https://github.com/nquangit/pypenpine/blob/main/README.md) ở gốc repo cho bản tóm tắt một trang.
