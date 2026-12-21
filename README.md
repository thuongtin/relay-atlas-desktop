# Relay Atlas Desktop

Ứng dụng desktop đa nền tảng (macOS và Windows) quản lý Gateway proxy HTTP/SOCKS5 cục bộ và nhiều cổng Multi-Port với Sticky Sessions, ưu tiên kiểm tra Exit IPv4 và giao diện thuần native.

Kho lưu trữ này chỉ dùng để phân phối các bản phát hành (binary/installer) và checksum chính thức; không chứa mã nguồn.

## Tải về

Tải phiên bản mới nhất tại trang [Releases](https://github.com/thuongtin/relay-atlas-desktop/releases):

- **macOS Apple Silicon (M1/M2/M3/M4/M5):** `relay-atlas-desktop-<version>-arm64.dmg`
- **macOS Intel:** `relay-atlas-desktop-<version>-amd64.dmg`
- **Windows x64 (bộ cài):** `relay-atlas-desktop-setup-<version>-amd64.exe` hoặc bản chạy trực tiếp `relay-atlas-desktop-<version>-windows-amd64.exe`
- **Windows ARM64 (bộ cài):** `relay-atlas-desktop-setup-<version>-arm64.exe` hoặc bản chạy trực tiếp `relay-atlas-desktop-<version>-windows-arm64.exe`
- **Checksum:** `SHA256SUMS.txt`

## Cài đặt và nạp danh sách tuyến (Catalog)

Các gói phát hành không kèm sẵn danh sách tuyến riêng (`*.private.json`) hay thông tin bí mật. Sau khi mở ứng dụng, vào mục **Catalog & Tuyến** để nạp tệp catalog của bạn.

- **Lưu ý macOS:** Bản DMG đã được ký bằng Developer ID Application. Nếu macOS (khi chưa qua notarization) hiện cảnh báo ở lần mở đầu tiên, bấm chuột phải vào ứng dụng và chọn **Mở** (hoặc cho phép trong **System Settings -> Privacy & Security**).
- **Lưu ý Windows:** Bản Windows hiện chưa ký chứng chỉ Authenticode. Nếu Windows SmartScreen hiện cảnh báo, hãy đối chiếu `SHA256SUMS.txt` trước rồi chọn **More info -> Run anyway**.

## Xác minh SHA-256

macOS (Terminal):

```bash
shasum -a 256 -c SHA256SUMS.txt
```

Windows (PowerShell):

```powershell
Get-FileHash <ten-file> -Algorithm SHA256
```

Bản quyền © 2026 hothuongtin
