# CivilBIM — Kênh Phát Hành Chính Thức (© T27 JSC)

Kho phát hành chính thức bộ cài đặt **CivilBIM** (Trợ lý AI `BOT`, cầu nối MCP đa cổng, dựng 3D Solid, xuất bản vẽ mặt cắt 2D & 3D cắt bổ có bố trí cốt thép native 1:1, thiết kế ATGT QCVN 41:2024 trọn gói & xuất IFC 4.3 chuẩn QĐ 1986) cho **Autodesk AutoCAD & Civil 3D 2021–2027**.

> ⚠️ Kho này chỉ chứa bộ cài đặt (`.exe`) và manifest cập nhật (`latest.json`), không chứa mã nguồn.

---

## ⬇ Tải bản mới nhất

- **Phiên bản mới nhất:** **v3.5.4** (`2026-12-24`)
- **Tải trực tiếp bộ cài Windows (x64):** [CivilBIM-Setup-v3.5.4.exe](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.5.4/CivilBIM-Setup-v3.5.4.exe)
- **Trang Releases:** [Xem tất cả các bản phát hành](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases)

### Hỗ trợ phiên bản CAD (gom gọn theo đời `.NET`)
- **AutoCAD / Civil 3D 2021–2024** (`.NET Framework 4.8`)
- **AutoCAD / Civil 3D 2025–2026** (tự động nhận diện `.NET 8` / `.NET 10`)
- **AutoCAD / Civil 3D 2027** (`.NET 10` — kèm trọn bộ dựng 3D Solid, xuất mặt cắt 2D có cốt thép native 1:1, ATGT QCVN 41:2024 trọn gói & IFC 4.3)

### Hướng dẫn cài đặt & cập nhật
1. Cài đặt & đăng nhập sẵn ít nhất 1 AI Agent (khuyến nghị **Antigravity**).
2. Lưu bản vẽ và **đóng toàn bộ cửa sổ AutoCAD / Civil 3D**.
3. Chạy `CivilBIM-Setup-v3.5.4.exe` và tick chọn nhóm đời CAD cần cài (trình cài đặt tự phát hiện sẵn các đời CAD có trên máy).
4. Mở lại AutoCAD / Civil 3D và gõ lệnh **`BOT`** để bắt đầu.

---

## 📜 Lịch sử các phiên bản phát hành (Changelog)

| Phiên bản | Ngày phát hành | Nội dung cập nhật chính | Bộ cài |
|---|---|---|---|
| **v3.5.4** *(Mới nhất)* | 2026-12-24 | • **Xuất bản vẽ mặt cắt 2D & 3D cắt bổ có bố trí cốt thép (`bim_generate_drawing_sheet`):** tự nhận diện cốt thép, tách riêng khỏi HLR bê tông để chạy nhanh và không bị vỏ bê tông che khuất.<br>• Bổ sung layer **`CBIM_THEP`** (đỏ ACI `1`, nét đậm) và **`CBIM_THEP_DOT`** (chấm tròn `DONUT` cắt ngang), MLeader cốt thép trên MC B-B, thống kê thép trong hộp `GHI CHÚ` và tham số **`extra_job_ids`** gộp nhiều job bê tông + thép. | [v3.5.4 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.5.4/CivilBIM-Setup-v3.5.4.exe) |
| **v3.5.3** | 2026-12-24 | • **Tự động bật MCP mặc định khi mở `BOT` (không cần bấm tick, không hỏi cổng):** thay checkbox bằng badge hiển thị cố định cổng (`⚡ MCP :8080`, `:8081`...) trên thanh công cụ & header.<br>• Phiên CAD đầu tiên luôn dùng cổng **`8080`**; các phiên CAD mở song song tự cấp tuần tự **`8081 → 8082 → 8083...`** (hỗ trợ cả 2021–2027) và tự nối lại khi mở bản vẽ mới hoặc trước khi gửi tin nhắn. | [v3.5.3 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.5.3/CivilBIM-Setup-v3.5.3.exe) |
| **v3.5.2** | 2026-12-23 | • **Khóa cứng bảng màu ACI cho bản vẽ mặt cắt 2D:** tách hệ layer riêng **`CBIM_*`** (`CBIM_NET_BAO` màu `4`, `CBIM_DIM` màu `114`, `CBIM_GHICHU` màu `2`, `CBIM_TIEUDE` màu đỏ `1`, `CBIM_NET_DUT`/`CBIM_DUC_LO`/`CBIM_HATCH` màu `9`) và ép đồng bộ màu chuẩn ACI khi chèn vào Civil 3D, không còn bị lẫn màu layer cũ trong DWG. | [v3.5.2 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.5.2/CivilBIM-Setup-v3.5.2.exe) |
| **v3.5.1** | 2026-12-23 | • Đóng gói kèm trực tiếp **file Excel mẫu thống kê khối lượng ATGT (`1. THKL ATGT_HOAN_THIEN_V2 (3).xlsx`)** portable vào bộ cài và tự nhận diện đường dẫn/SHA-256 trên mọi máy cài đặt. | [v3.5.1 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.5.1/CivilBIM-Setup-v3.5.1.exe) |
| **v3.5.0** | 2026-12-23 | • **Tích hợp trọn bộ MCP ATGT QCVN 41:2024 (`atgt` + `atgt-cad`) & 3 Skill ATGT** kèm CSDL QCVN 41, TCVN 4054, ruleset và thư viện 338 biển báo `.dwg` portable.<br>• Sửa cỡ chữ `MULTILEADER` (`scale=1.0`) và chuẩn hóa quy tắc Dim tách riêng từng bộ phận (Cổ/Thân/Đáy). | [v3.5.0 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.5.0/CivilBIM-Setup-v3.5.0.exe) |
| **v3.4.1** | 2026-12-23 | • Cập nhật nhận diện thương hiệu & footer bảng chat `BOT` sang **`T27 JSC`** (`CivilBIM v3.4.1 · © T27 JSC`). | [v3.4.1 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.4.1/CivilBIM-Setup-v3.4.1.exe) |
| **v3.4.0** | 2026-12-22 | • **Bản vẽ mặt cắt 2D chuẩn CAD thực chiến (1:1 thật):** 100% **`DIMENSION` native** đo tự động (`<>`, cắt chân Dim `DIMFXLON=1`), 100% **`MULTILEADER` native** bám ruột Hatch, **bung thẳng ra ModelSpace** không khóa Block. | [v3.4.0 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.4.0/CivilBIM-Setup-v3.4.0.exe) |
| **v3.3.2** | 2026-12-22 | • **Quy tắc Tool-First** cấm tự hardcode; tự cắt qua cổ ga lệch tâm, hộp `GHI CHÚ` tiếng Việt có dấu, tự quét fallback `jobs` cũ và nạp đủ MCP `civilbim` cho **Codex**. | [v3.3.2 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.3.2/CivilBIM-Setup-v3.3.2.exe) |
| **v3.3.1** | 2026-12-22 | • Sửa lỗi **Codex** (`invalid transport in mcp_servers.autocad`) và hiển thị ảnh đính kèm ngay trong bong bóng tin nhắn của Bạn. | [v3.3.1 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.3.1/CivilBIM-Setup-v3.3.1.exe) |
| **v3.3.0** | 2026-12-22 | • Ra mắt tính năng nói **`"xuất bản vẽ mặt cắt 2d"`** trong `BOT` tự động chiếu 6 hình vector OpenCASCADE HLR. | [v3.3.0 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.3.0/CivilBIM-Setup-v3.3.0.exe) |
| **v3.2.0** | 2026-12-21 | • Thêm **Agent OpenAI Compatible**, thanh **Context/Max (%), Cache, Token Quota** và giữ nguyên lịch sử chat khi nâng cấp. | [v3.2.0 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.2.0/CivilBIM-Setup-v3.2.0.exe) |
| **v3.1.3** | 2026-12-21 | • Sửa lỗi Obfuscar (`OptimizeMethods`) trên `getCivil3DHealth` và củng cố bộ cài chống lỗi RedirectionGuard Windows 11. | [v3.1.3 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.1.3/CivilBIM-Setup-v3.1.3.exe) |
| **v3.1.2** | 2026-12-21 | • Đa cổng MCP (`8080`, `8081`...) cho CAD 2021–2026; tách `PortableBridge` khỏi 2027; sửa lỗi báo bận cổng `8080`. | [v3.1.2 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.1.2/CivilBIM-Setup-v3.1.2.exe) |
| **v3.1.1** | 2026-12-21 | • Đơn vị dựng Solid3d thông minh (`mm` cho BTCT có thép, `m` cho cấu kiện rải tuyến; IFC 4.3 chuẩn SI mét); nâng cấp Auto-Update. | [v3.1.1 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.1.1/CivilBIM-Setup-v3.1.1.exe) |
| **v3.1.0** | 2026-12-21 | • Phát hành bộ cài 1 file `.exe` hỗ trợ AutoCAD / Civil 3D **2021–2027**, đa cổng MCP, ảnh preview ISO trong `BOT`, bảo vệ mã nguồn Obfuscar + Cython `.pyd`. | [v3.1.0 (.exe)](https://github.com/Phucnguyentpbd/CivilBIM-Releases/releases/download/v3.1.0/CivilBIM-Setup-v3.1.0.exe) |

---
*CivilBIM · © 2026 T27 JSC*
