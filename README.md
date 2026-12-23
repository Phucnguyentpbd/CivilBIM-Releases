# CivilBIM — Kênh Phát Hành Chính Thức (© T27 JSC)

Kho phát hành chính thức bộ cài đặt **CivilBIM** (Trợ lý AI `BOT`, cầu nối MCP đa cổng, dựng 3D Solid, xuất bản vẽ mặt cắt 2D native 1:1, thiết kế ATGT QCVN 41:2024 trọn gói & xuất IFC 4.3 chuẩn QĐ 1986) cho **Autodesk AutoCAD & Civil 3D 2021–2027**.

> ⚠️ Kho này chỉ chứa bộ cài đặt (`.exe`) và manifest cập nhật (`latest.json`), không chứa mã nguồn.

---

## ⬇ Tải bản mới nhất

- **Phiên bản mới nhất:** **v3.5.1** (`2026-12-23`)
- **Tải trực tiếp bộ cài Windows (x64):** [CivilBIM-Setup-v3.5.1.exe](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.5.1/CivilBIM-Setup-v3.5.1.exe)
- **Trang Releases:** [Xem tất cả các bản phát hành](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases)

### Hỗ trợ phiên bản CAD (gom gọn theo đời `.NET`)
- **AutoCAD / Civil 3D 2021–2024** (`.NET Framework 4.8`)
- **AutoCAD / Civil 3D 2025–2026** (tự động nhận diện `.NET 8` / `.NET 10`)
- **AutoCAD / Civil 3D 2027** (`.NET 10` — kèm trọn bộ dựng 3D Solid, xuất mặt cắt 2D native 1:1, ATGT QCVN 41:2024 trọn gói & IFC 4.3)

### Hướng dẫn cài đặt & cập nhật
1. Cài đặt & đăng nhập sẵn ít nhất 1 AI Agent (khuyến nghị **Antigravity**).
2. Lưu bản vẽ và **đóng toàn bộ cửa sổ AutoCAD / Civil 3D**.
3. Chạy `CivilBIM-Setup-v3.5.1.exe` và tick chọn nhóm đời CAD cần cài (trình cài đặt tự phát hiện sẵn các đời CAD có trên máy).
4. Mở lại AutoCAD / Civil 3D và gõ lệnh **`BOT`** để bắt đầu.

---

## 📜 Lịch sử các phiên bản phát hành (Changelog)

| Phiên bản | Ngày phát hành | Nội dung cập nhật chính | Bộ cài |
|---|---|---|---|
| **v3.5.1** *(Mới nhất)* | 2026-12-23 | • Đóng gói kèm trực tiếp **file Excel mẫu thống kê khối lượng ATGT (`1. THKL ATGT_HOAN_THIEN_V2 (3).xlsx`)** portable vào bộ cài và tự nhận diện đường dẫn/SHA-256 trên mọi máy cài đặt. | [v3.5.1 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.5.1/CivilBIM-Setup-v3.5.1.exe) |
| **v3.5.0** | 2026-12-23 | • **Tích hợp trọn bộ MCP ATGT QCVN 41:2024 (`atgt` + `atgt-cad`) & 3 Skill ATGT** kèm CSDL QCVN 41, TCVN 4054, ruleset và thư viện 338 biển báo `.dwg` portable.<br>• **Bản vẽ mặt cắt 2D chuẩn màu ACI & đúng cỡ chữ:** sửa triệt để cỡ chữ `MULTILEADER` (`scale=1.0`), áp bảng màu ACI chuẩn (`4 / 114 / 2 / 1 / 9`) và quy tắc Dim tách riêng từng bộ phận (Cổ/Thân/Đáy). | [v3.5.0 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.5.0/CivilBIM-Setup-v3.5.0.exe) |
| **v3.4.1** | 2026-12-23 | • Cập nhật nhận diện thương hiệu & footer bảng chat `BOT` sang **`T27 JSC`** (`CivilBIM v3.4.1 · © T27 JSC`). | [v3.4.1 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.4.1/CivilBIM-Setup-v3.4.1.exe) |
| **v3.4.0** | 2026-12-22 | • **Bản vẽ mặt cắt 2D chuẩn CAD thực chiến (1:1 thật):** 100% kích thước là đối tượng **`DIMENSION` native** đo tự động (`<>`, cắt chân Dim native `DIMFXLON=1`), 100% ghi chú vật liệu là **`MULTILEADER` native** bám chính giữa ruột Hatch, **bung thẳng ra ModelSpace** không khóa Block. | [v3.4.0 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.4.0/CivilBIM-Setup-v3.4.0.exe) |
| **v3.3.2** | 2026-12-22 | • **Quy tắc Tool-First cho toàn bộ BOT:** lọc yêu cầu ưu tiên gọi đúng MCP tool / Skill đã xây dựng sẵn, cấm tự hardcode; tự cắt xuyên cổ ga lệch tâm, hộp `GHI CHÚ` tiếng Việt có dấu, tự quét fallback `jobs` cũ và nạp đủ MCP `civilbim` cho Agent **Codex**. | [v3.3.2 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.3.2/CivilBIM-Setup-v3.3.2.exe) |
| **v3.3.1** | 2026-12-22 | • Sửa lỗi Agent **Codex** (`invalid transport in mcp_servers.autocad`) và hiển thị trực tiếp ảnh đính kèm đã gửi ngay trong bong bóng tin nhắn của Bạn. | [v3.3.1 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.3.1/CivilBIM-Setup-v3.3.1.exe) |
| **v3.3.0** | 2026-12-22 | • **Xuất bản vẽ mặt cắt 2D & Phối cảnh 3D cắt bổ tự động:** chỉ cần nói **`"xuất bản vẽ mặt cắt 2d"`** trong `BOT` để chiếu 6 hình vector OpenCASCADE HLR. | [v3.3.0 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.3.0/CivilBIM-Setup-v3.3.0.exe) |
| **v3.2.0** | 2026-12-21 | • Thêm **Agent OpenAI Compatible**, thanh thông số **Context/Max (%), Cache hit, Token Quota/Used** và giữ nguyên lịch sử chat khi nâng cấp. | [v3.2.0 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.2.0/CivilBIM-Setup-v3.2.0.exe) |
| **v3.1.3** | 2026-12-21 | • Sửa lỗi Obfuscar (`OptimizeMethods`) trên `getCivil3DHealth` và củng cố bộ cài chống lỗi RedirectionGuard Windows 11. | [v3.1.3 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.1.3/CivilBIM-Setup-v3.1.3.exe) |
| **v3.1.2** | 2026-12-21 | • Hỗ trợ đa cổng MCP (`8080`, `8081`...) cho toàn bộ CAD 2021–2026; tách `PortableBridge` khỏi 2027; sửa lỗi báo bận cổng `8080` khi đóng/mở lại `BOT`. | [v3.1.2 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.1.2/CivilBIM-Setup-v3.1.2.exe) |
| **v3.1.1** | 2026-12-21 | • Quy tắc đơn vị dựng Solid3d thông minh (`mm` cho BTCT có thép, `m` cho cấu kiện rải tuyến; IFC 4.3 chuẩn SI mét); nâng cấp Auto-Update + Changelog. | [v3.1.1 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.1.1/CivilBIM-Setup-v3.1.1.exe) |
| **v3.1.0** | 2026-12-21 | • Phát hành bộ cài 1 file `.exe` hỗ trợ AutoCAD / Civil 3D **2021–2027**, đa cổng MCP, ảnh preview ISO trong `BOT`, bảo vệ mã nguồn Obfuscar + Cython `.pyd`. | [v3.1.0 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.1.0/CivilBIM-Setup-v3.1.0.exe) |

---
*CivilBIM · © 2026 T27 JSC*
