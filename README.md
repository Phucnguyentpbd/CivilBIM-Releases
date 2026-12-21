# CivilBIM — Kênh Phát Hành Chính Thức (© NHP_T27)

Kho phát hành chính thức bộ cài đặt **CivilBIM** (Trợ lý AI `BOT`, cầu nối MCP đa cổng, dựng 3D Solid & xuất IFC 4.3 chuẩn QĐ 1986) cho **Autodesk AutoCAD & Civil 3D 2021–2027**.

> ⚠️ Kho này chỉ chứa bộ cài đặt (`.exe`) và manifest cập nhật (`latest.json`), không chứa mã nguồn.

---

## ⬇ Tải bản mới nhất

- **Phiên bản mới nhất:** **v3.1.1** (`2026-12-21`)
- **Tải trực tiếp bộ cài Windows (x64):** [CivilBIM-Setup-v3.1.1.exe](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.1.1/CivilBIM-Setup-v3.1.1.exe)
- **Trang Releases:** [Xem tất cả các bản phát hành](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases)

### Hỗ trợ phiên bản CAD (gom gọn theo đời `.NET`)
- **AutoCAD / Civil 3D 2021–2024** (`.NET Framework 4.8`)
- **AutoCAD / Civil 3D 2025–2026** (tự động nhận diện `.NET 8` / `.NET 10`)
- **AutoCAD / Civil 3D 2027** (`.NET 10` — kèm trọn bộ dựng 3D Solid & xuất IFC 4.3)

### Hướng dẫn cài đặt & cập nhật
1. Lưu bản vẽ và **đóng toàn bộ cửa sổ AutoCAD / Civil 3D**.
2. Chạy `CivilBIM-Setup-v3.1.1.exe` và tick chọn nhóm đời CAD cần cài (trình cài đặt tự phát hiện sẵn các đời CAD có trên máy).
3. Mở lại AutoCAD / Civil 3D và gõ lệnh **`BOT`** để bắt đầu.
4. Khi có phiên bản mới, thanh thông báo sẽ tự hiện trong bảng `BOT` kèm nội dung cập nhật; bạn cũng có thể bấm biểu tượng **`ℹ`** ở góc dưới bên trái bảng `BOT` để xem lịch sử phiên bản và kiểm tra cập nhật bất kỳ lúc nào.

---

## 📜 Lịch sử các phiên bản phát hành (Changelog)

| Phiên bản | Ngày phát hành | Nội dung cập nhật chính | Bộ cài |
|---|---|---|---|
| **v3.1.1** *(Mới nhất)* | 2026-12-21 | • **Quy tắc đơn vị dựng Solid3d thông minh:** cấu kiện BTCT / có cốt thép tự động dựng theo **`mm`** (phục vụ tính toán & rải thép); cấu kiện không thép / rải dọc tuyến dựng theo **`m`**. IFC 4.3 luôn giữ chuẩn SI mét, tự đặt sát bản vẽ 2D + Zoom Window.<br>• **Auto-Update kèm nội dung & lịch sử:** banner thông báo hiển thị tóm tắt nội dung bản mới + nút **Chi tiết**; hộp thoại **`ℹ Giới thiệu & Cập nhật`** bổ sung khung cuộn **Lịch sử các phiên bản**. | [v3.1.1 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.1.1/CivilBIM-Setup-v3.1.1.exe) |
| **v3.1.0** | 2026-12-21 | • Phát hành bộ cài 1 file `.exe` hỗ trợ trọn bộ AutoCAD / Civil 3D **2021–2027** (gom gọn 3 nhóm theo đời `.NET`).<br>• Cơ chế **đa cổng MCP thông minh** (`8080` cho phiên đầu, tự hỏi cổng `8081+` cho phiên thứ 2 trở đi).<br>• Xem trước trực tiếp ảnh 4 hình chiếu ISO trong khung chat `BOT` (bấm để phóng to) và hiển thị đúng thời gian trả lời + thời lượng.<br>• Đóng gói bảo vệ mã nguồn C# (Obfuscar) & Python (`.pyd` native) kèm khung bản quyền `NHP_T27`. | [v3.1.0 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.1.0/CivilBIM-Setup-v3.1.0.exe) |

---
*CivilBIM · © 2026 NHP_T27*
