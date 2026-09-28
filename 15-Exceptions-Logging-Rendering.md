# 15 — Exceptions, Logging & Rendering

[← Mở rộng](14-Extending) · [Home](Home) · [Tiếp: Cookbook →](16-Cookbook)

## Cây exception

Tất cả lỗi của penpine bắt nguồn từ `penpine.exceptions.PenpineError`. Bạn có thể bắt
rộng (một `except PenpineError`) hoặc hẹp theo từng lớp.

```
PenpineError
├── ParseError                     (core/parse)
│   ├── MalformedRequestError      request vi phạm framing khi strict
│   └── BodyParseError             view body có kiểu không parse được
├── LocatorError                   biểu thức locator sai / vị trí không tồn tại
├── BuildError                     dùng RequestBuilder sai
│
├── TransportError                 (L1)
│   ├── ConnectError               không lập được TCP
│   ├── TLSError                   handshake/verify TLS lỗi
│   ├── ProxyError                 CONNECT/SOCKS5 lỗi
│   ├── TransportTimeout
│   │   ├── ReadTimeout            một lần đọc vượt timeout
│   │   └── TotalTimeout           cả send vượt total
│   ├── IncompleteResponseError    đứt trước khi đọc xong response
│   └── WebSocketError
│       └── WebSocketHandshakeError
│
├── AuthError                      (L2)
│   ├── LoginError
│   ├── RefreshError
│   └── AuthConfigError
│
├── DataError                      (L3)
│   ├── ExtractError               rút thiếu / spec sai
│   └── TemplateError              placeholder lạ khi render strict
│
├── FlowError                      (L3.5)
│   └── StepError                  bước lỗi & không phục hồi (bọc .cause, .status…)
│
├── AttackError                    (L4)
│   └── AttackConfigError          module không rõ/trùng, cấu hình sai
│
└── CliError                       (CLI)
    ├── ScaffoldError
    └── VenvError
```

### Chi tiết đáng nhớ

- `ParseError.__init__(message, offset=, snippet=)` — kèm vị trí & đoạn byte lỗi để debug.
- `StepError.__init__(name, index=, result=, cause=, status=)` — **bọc nguyên nhân
  gốc** và trả về status/step, nên khi flow hỏng bạn biết ngay bước nào & vì sao.
- `WebSocketHandshakeError(message, response=)` — giữ luôn response bị từ chối.

```python
from penpine.exceptions import PenpineError
from penpine.transport import ReadTimeout, TLSError

try:
    resp = Engine().send_sync(req)
except (ReadTimeout, TLSError) as e:
    ...                       # xử lý hẹp
except PenpineError as e:
    ...                       # bắt mọi lỗi framework
```

## Logging

Logger được đặt tên theo namespace `penpine.*` (ví dụ `penpine.transport`).

```python
from penpine import configure_logging, get_logger

configure_logging(level="DEBUG", log_file="run.log")   # cấu hình một lần
log = get_logger("penpine.myscript")
log.info("bắt đầu quét")
```

- `configure_logging(level=logging.INFO, log_file=None)` — đặt mức & (tuỳ chọn) ghi
  file. Log ra file được **strip markup rich** để giữ plain text (`_PlainFormatter`).
- `get_logger(name)` — lấy logger namespaced.

## Rendering — in đẹp bằng rich

`penpine.render` cung cấp output terminal bằng `rich`:

```python
from penpine import console, render_report, render_run_summary, RequestTableRenderer

render_report(report)                 # in Report tấn công thành bảng finding
render_run_summary(results)           # in tóm tắt một lượt chạy
console.print("[green]xong[/]")       # Console rich dùng chung

# Bảng hoạt động request thủ công:
tbl = RequestTableRenderer()
tbl.row(status=200, method="GET", size=1234, timing="12ms",
        url="https://t/", timestamp="", injection=None, failed=False)
```

### Log request dạng bảng tự động

Kết hợp với [`RequestLogInterceptor`](05-L1-Transport#requestloginterceptor-sẵn-có)
để mỗi request tự in một dòng bảng (TIME STATUS METHOD SIZE TOOK URL), có đánh dấu
dòng nào là request tấn công (qua `InjectionInfo`):

```python
from penpine.transport import RequestLogInterceptor
engine = Engine(interceptors=[RequestLogInterceptor()])
```

## Mẹo

- Đặt `configure_logging("DEBUG")` khi cần soi từng byte gửi/nhận.
- Dùng `render_report(report)` thay vì tự lặp `report.findings` khi trình bày cho người.
- Ghi `log_file=` khi chạy lâu để có bản plain-text lưu lại.
