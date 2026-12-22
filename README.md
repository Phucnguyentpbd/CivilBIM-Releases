# CivilBIM — Kênh Phát Hành Chính Thức (© NHP_T27)

Kho phát hành chính thức bộ cài đặt **CivilBIM** (Trợ lý AI `BOT`, cầu nối MCP đa cổng, dựng 3D Solid, xuất bản vẽ mặt cắt 2D HLR & xuất IFC 4.3 chuẩn QĐ 1986) cho **Autodesk AutoCAD & Civil 3D 2021–2027**.

> ⚠️ Kho này chỉ chứa bộ cài đặt (`.exe`) và manifest cập nhật (`latest.json`), không chứa mã nguồn.

---

## ⬇ Tải bản mới nhất

- **Phiên bản mới nhất:** **v3.3.2** (`2026-12-22`)
- **Tải trực tiếp bộ cài Windows (x64):** [CivilBIM-Setup-v3.3.2.exe](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.3.2/CivilBIM-Setup-v3.3.2.exe)
- **Trang Releases:** [Xem tất cả các bản phát hành](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases)

### Hỗ trợ phiên bản CAD (gom gọn theo đời `.NET`)
- **AutoCAD / Civil 3D 2021–2024** (`.NET Framework 4.8`)
- **AutoCAD / Civil 3D 2025–2026** (tự động nhận diện `.NET 8` / `.NET 10`)
- **AutoCAD / Civil 3D 2027** (`.NET 10` — kèm trọn bộ dựng 3D Solid, xuất mặt cắt 2D & IFC 4.3)

### Hướng dẫn cài đặt & cập nhật
1. Lưu bản vẽ và **đóng toàn bộ cửa sổ AutoCAD / Civil 3D**.
2. Chạy `CivilBIM-Setup-v3.3.2.exe` và tick chọn nhóm đời CAD cần cài (trình cài đặt tự phát hiện sẵn các đời CAD có trên máy).
3. Mở lại AutoCAD / Civil 3D và gõ lệnh **`BOT`** để bắt đầu.
4. Khi có phiên bản mới, thanh thông báo sẽ tự hiện trong bảng `BOT` kèm nội dung cập nhật; bạn cũng có thể bấm biểu tượng **`ℹ`** ở góc dưới bên trái bảng `BOT` để xem lịch sử phiên bản và kiểm tra cập nhật bất kỳ lúc nào.

---

## 📜 Lịch sử các phiên bản phát hành (Changelog)

| Phiên bản | Ngày phát hành | Nội dung cập nhật chính | Bộ cài |
|---|---|---|---|
| **v3.3.2** *(Mới nhất)* | 2026-12-22 | • **Quy tắc Tool-First cho toàn bộ BOT:** lọc yêu cầu ưu tiên gọi đúng MCP tool / Skill đã xây dựng sẵn, cấm tự hardcode C# Roslyn / LISP cho các tác vụ đã có tool (hardcode là lựa chọn cuối cùng).<br>• **Nâng cấp xuất bản vẽ mặt cắt 2D (`bim_generate_drawing_sheet`):** chống chạm chữ số Dim đoạn ngắn, tự động cắt xuyên cổ hố ga lệch tâm, tiếng Việt có dấu hộp `GHI CHÚ` + mũi tên ghi chú vật liệu gọn ngoài vùng Dim, chuẩn Metric DXF Hatch và tự quét bổ sung thư mục `jobs` cũ.<br>• Nạp đầy đủ MCP server `civilbim` + cổng CAD động cho Agent **Codex**. | [v3.3.2 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.3.2/CivilBIM-Setup-v3.3.2.exe) |
| **v3.3.1** | 2026-12-22 | • Sửa lỗi Agent **Codex** báo `Error loading config.toml: invalid transport in mcp_servers.autocad` (chỉ tắt server cũ khi thực sự tồn tại trong `config.toml`).<br>• Hiển thị trực tiếp ảnh đính kèm đã gửi ngay trong bong bóng tin nhắn của Bạn (bấm phóng to) và lưu bền vững trong lịch sử chat. | [v3.3.1 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.3.1/CivilBIM-Setup-v3.3.1.exe) |
| **v3.3.0** | 2026-12-22 | • **Xuất bản vẽ mặt cắt 2D & Phối cảnh 3D cắt bổ tự động:** chỉ cần nói **`"xuất bản vẽ mặt cắt 2d"`** trong `BOT` để tự động chiếu 6 hình vector OpenCASCADE HLR (Mặt bằng, Mặt cắt A-A, B-B, 3D nguyên khối không mất nét, 3D cắt bổ A & B có Hatch bề mặt cắt).<br>• Tự động **cắt chân Dim chuẩn TCVN**, phân lớp Hatch vật liệu, ghi cao độ, hộp ghi chú & khung tên.<br>• Xuất file CAD `.dxf` + ảnh xem trước ngay trong `BOT` và **tự động chèn bản vẽ 2D đặt ngay cạnh khối Solid 3D** trong Civil 3D. | [v3.3.0 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.3.0/CivilBIM-Setup-v3.3.0.exe) |
| **v3.2.0** | 2026-12-21 | • Thêm **Agent OpenAI Compatible** (nút `⚙` cạnh ô Model): cấu hình nhiều profile Base URL, API Key, Model ID, Context Max, streaming SSE, reasoning và gọi trực tiếp Civil 3D MCP.<br>• Thêm thanh thông số **Context/Max (%), Cache hit, Token Quota/Used**.<br>• Sửa giữ nguyên lịch sử chat khi nâng cấp (`%LOCALAPPDATA%\CivilBIMAssistant\workspace\sessions`). | [v3.2.0 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.2.0/CivilBIM-Setup-v3.2.0.exe) |
| **v3.1.3** | 2026-12-21 | • Sửa lỗi Obfuscar (`OptimizeMethods`) gây lỗi JSON trên `getCivil3DHealth` và parse IR 3D Solid.<br>• Củng cố bộ cài chống lỗi RedirectionGuard Windows 11, ghi `install.log`. | [v3.1.3 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.1.3/CivilBIM-Setup-v3.1.3.exe) |
| **v3.1.2** | 2026-12-21 | • Mở hỗ trợ đa cổng MCP (`8080`, `8081`...) cho toàn bộ CAD 2021–2026; tách sạch `PortableBridge` khỏi bản 2027.<br>• Sửa lỗi báo nhầm bận cổng `8080` khi đóng/mở lại bảng `BOT` trên cùng phiên CAD. | [v3.1.2 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.1.2/CivilBIM-Setup-v3.1.2.exe) |
| **v3.1.1** | 2026-12-21 | • Quy tắc đơn vị dựng Solid3d thông minh: BTCT/có cốt thép dựng theo **`mm`**, không thép/rải tuyến dựng theo **`m`**; IFC 4.3 giữ chuẩn SI mét.<br>• Nâng cấp Auto-Update hiển thị nội dung bản mới và Lịch sử các phiên bản trong hộp thoại `ℹ`. | [v3.1.1 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.1.1/CivilBIM-Setup-v3.1.1.exe) |
| **v3.1.0** | 2026-12-21 | • Phát hành bộ cài 1 file `.exe` hỗ trợ AutoCAD / Civil 3D **2021–2027** (3 nhóm `.NET`), đa cổng MCP, ảnh preview ISO trực tiếp trong `BOT`, bảo vệ mã nguồn Obfuscar + Cython `.pyd` (`© NHP_T27`). | [v3.1.0 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.1.0/CivilBIM-Setup-v3.1.0.exe) |

---
*CivilBIM · © 2026 NHP_T27*
