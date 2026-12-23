# CivilBIM — Kênh Phát Hành Chính Thức (© T27 JSC)

Kho phát hành chính thức bộ cài đặt **CivilBIM** (Trợ lý AI `BOT`, cầu nối MCP đa cổng, dựng 3D Solid, xuất bản vẽ mặt cắt 2D HLR native & xuất IFC 4.3 chuẩn QĐ 1986) cho **Autodesk AutoCAD & Civil 3D 2021–2027**.

> ⚠️ Kho này chỉ chứa bộ cài đặt (`.exe`) và manifest cập nhật (`latest.json`), không chứa mã nguồn.

---

## ⬇ Tải bản mới nhất

- **Phiên bản mới nhất:** **v3.4.1** (`2026-12-23`)
- **Tải trực tiếp bộ cài Windows (x64):** [CivilBIM-Setup-v3.4.1.exe](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.4.1/CivilBIM-Setup-v3.4.1.exe)
- **Trang Releases:** [Xem tất cả các bản phát hành](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases)

### Hỗ trợ phiên bản CAD (gom gọn theo đời `.NET`)
- **AutoCAD / Civil 3D 2021–2024** (`.NET Framework 4.8`)
- **AutoCAD / Civil 3D 2025–2026** (tự động nhận diện `.NET 8` / `.NET 10`)
- **AutoCAD / Civil 3D 2027** (`.NET 10` — kèm trọn bộ dựng 3D Solid, xuất mặt cắt 2D native & IFC 4.3)

### Hướng dẫn cài đặt & cập nhật
1. Lưu bản vẽ và **đóng toàn bộ cửa sổ AutoCAD / Civil 3D**.
2. Chạy `CivilBIM-Setup-v3.4.1.exe` và tick chọn nhóm đời CAD cần cài (trình cài đặt tự phát hiện sẵn các đời CAD có trên máy).
3. Mở lại AutoCAD / Civil 3D và gõ lệnh **`BOT`** để bắt đầu.
4. Khi có phiên bản mới, thanh thông báo sẽ tự hiện trong bảng `BOT` kèm nội dung cập nhật; bạn cũng có thể bấm biểu tượng **`ℹ`** ở góc dưới bên trái bảng `BOT` để xem lịch sử phiên bản và kiểm tra cập nhật bất kỳ lúc nào.

---

## 📜 Lịch sử các phiên bản phát hành (Changelog)

| Phiên bản | Ngày phát hành | Nội dung cập nhật chính | Bộ cài |
|---|---|---|---|
| **v3.4.1** *(Mới nhất)* | 2026-12-23 | • Cập nhật nhận diện thương hiệu & footer bảng chat `BOT` sang **`T27 JSC`** (`CivilBIM v3.4.1 · © T27 JSC`). | [v3.4.1 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.4.1/CivilBIM-Setup-v3.4.1.exe) |
| **v3.4.0** | 2026-12-22 | • **Bản vẽ mặt cắt 2D chuẩn CAD thực chiến (1:1 thật):** 100% kích thước là đối tượng **`DIMENSION` native** đo tự động (`<>`, cắt chân Dim native `DIMFXLON=1`), 100% ghi chú vật liệu là **`MULTILEADER` native** (chấm tròn `_DOT` bám chính giữa ruột Hatch, chữ gạch chân kéo chỉnh trực tiếp).<br>• **Sửa triệt để Dim lệch & ghi chú lơ lửng:** lấy mốc Dim trực tiếp từ các cạnh tiết diện bị cắt thực tế (tách riêng Dim cổ ga lên đỉnh).<br>• **Bung thẳng đối tượng native ra ModelSpace** ở tỷ lệ 1:1 khớp khối Solid 3D (không khóa trong Block chết). | [v3.4.0 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.4.0/CivilBIM-Setup-v3.4.0.exe) |
| **v3.3.2** | 2026-12-22 | • **Quy tắc Tool-First cho toàn bộ BOT:** lọc yêu cầu ưu tiên gọi đúng MCP tool / Skill đã xây dựng sẵn, cấm tự hardcode C# Roslyn / LISP cho các tác vụ đã có tool.<br>• Tự cắt xuyên cổ ga lệch tâm, hộp `GHI CHÚ` tiếng Việt có dấu, tự quét fallback thư mục `jobs` cũ và nạp đủ MCP `civilbim` + cổng động cho Agent **Codex**. | [v3.3.2 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.3.2/CivilBIM-Setup-v3.3.2.exe) |
| **v3.3.1** | 2026-12-22 | • Sửa lỗi Agent **Codex** báo `Error loading config.toml: invalid transport in mcp_servers.autocad`.<br>• Hiển thị trực tiếp ảnh đính kèm đã gửi ngay trong bong bóng tin nhắn của Bạn (bấm phóng to) và lưu bền vững trong lịch sử chat. | [v3.3.1 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.3.1/CivilBIM-Setup-v3.3.1.exe) |
| **v3.3.0** | 2026-12-22 | • **Xuất bản vẽ mặt cắt 2D & Phối cảnh 3D cắt bổ tự động:** chỉ cần nói **`"xuất bản vẽ mặt cắt 2d"`** trong `BOT` để tự động chiếu 6 hình vector OpenCASCADE HLR (Mặt bằng, Mặt cắt A-A, B-B, 3D nguyên khối không mất nét, 3D cắt bổ A & B có Hatch bề mặt cắt). | [v3.3.0 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.3.0/CivilBIM-Setup-v3.3.0.exe) |
| **v3.2.0** | 2026-12-21 | • Thêm **Agent OpenAI Compatible** (nút `⚙` cạnh ô Model), thanh thông số **Context/Max (%), Cache hit, Token Quota/Used** và giữ nguyên lịch sử chat khi nâng cấp. | [v3.2.0 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.2.0/CivilBIM-Setup-v3.2.0.exe) |
| **v3.1.3** | 2026-12-21 | • Sửa lỗi Obfuscar (`OptimizeMethods`) gây lỗi JSON trên `getCivil3DHealth` và parse IR 3D Solid.<br>• Củng cố bộ cài chống lỗi RedirectionGuard Windows 11, ghi `install.log`. | [v3.1.3 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.1.3/CivilBIM-Setup-v3.1.3.exe) |
| **v3.1.2** | 2026-12-21 | • Mở hỗ trợ đa cổng MCP (`8080`, `8081`...) cho toàn bộ CAD 2021–2026; tách sạch `PortableBridge` khỏi bản 2027; sửa lỗi báo nhầm bận cổng `8080` khi đóng/mở lại `BOT`. | [v3.1.2 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.1.2/CivilBIM-Setup-v3.1.2.exe) |
| **v3.1.1** | 2026-12-21 | • Quy tắc đơn vị dựng Solid3d thông minh (`mm` cho BTCT có thép, `m` cho cấu kiện rải tuyến; IFC 4.3 chuẩn SI mét); nâng cấp Auto-Update + Changelog. | [v3.1.1 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.1.1/CivilBIM-Setup-v3.1.1.exe) |
| **v3.1.0** | 2026-12-21 | • Phát hành bộ cài 1 file `.exe` hỗ trợ AutoCAD / Civil 3D **2021–2027**, đa cổng MCP, ảnh preview ISO trong `BOT`, bảo vệ mã nguồn Obfuscar + Cython `.pyd`. | [v3.1.0 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.1.0/CivilBIM-Setup-v3.1.0.exe) |

---
*CivilBIM · © 2026 T27 JSC*
