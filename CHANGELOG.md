# Changelog — KingDesk

## [Version 0.2.3] - 2026-12-21: Trạng thái thiết bị ngoài phiên, đồng bộ clipboard văn bản hai chiều, thông số phiên và hoàn tất MSI gọn

### Thay đổi

- **Trạng thái thiết bị ngoài phiên (Desktop Compact & Web)**: hiển thị chấm trạng thái kiểu DeskIn (xanh cho **Trực tuyến** / **Đang kết nối**, xám đặc cho **Ngoại tuyến**, vòng tròn rỗng cho **Chưa rõ**), bộ đếm `online/tổng trực tuyến` và khung chi tiết máy đang chọn. Máy đích cấp token 256-bit sau khi xác thực phiên **Điều khiển** hoặc **Chỉ xem** thành công và chỉ đăng ký mã băm SHA-256 tách miền lên máy chủ qua `RegisterPresenceWatcher`; tra cứu theo từng máy chủ qua `POST /api/presence/query` và tự dự phòng **Chưa rõ** khi chưa xác thực, lỗi mạng, máy chủ khởi động lại hoặc máy chủ cũ chưa hỗ trợ.
- **Đồng bộ clipboard văn bản hai chiều**: trên Windows, **clipboard văn bản tự đồng bộ hai chiều khi đang ở chế độ Điều khiển** (kể cả từ ứng dụng khác khi thu nhỏ KingDesk; tối đa 256 KiB UTF-8 mỗi lần, không đồng bộ ảnh/tệp, không tự gửi nội dung có sẵn lúc mới kết nối; tắt hoàn toàn trong Chỉ xem, Truyền tệp và thao tác nguồn). Trên Web, nhấn **Ctrl+V** trong vùng điều khiển để gửi và dán; giữ trang ở phía trước để nhận từ máy đích hoặc dùng nút **Sao chép từ máy đích**.
- **Thanh công cụ thu gọn & bảng Thông số phiên**: giảm chiều cao thanh phiên trên Desktop và Web (giữ gọn hai hàng trên màn hình hẹp 320 px), hiển thị vạch tín hiệu và độ trễ (ms); rê chuột hoặc bấm vào chỉ số để mở bảng **Thông số phiên** (trạng thái đường truyền, RTT, FPS, độ phân giải, lưu lượng, thời gian giải mã, khung bỏ qua).
- **Cửa sổ hoàn tất MSI gọn độc lập**: sau khi cài mới bằng giao diện đầy đủ, gói MSI gọi `kingdesk.exe --install-complete` để mở cửa sổ hoàn tất độc lập theo giao diện Sáng/Tối của Windows kèm biểu tượng KingDesk và hai nút **Đóng** (mặc định với Enter/Esc/×) và **Mở KingDesk** (có hộp thoại dự phòng nếu lỗi đồ họa). Đồng bộ phiên bản `0.2.3` cho Desktop, máy chủ chuyển tiếp và gói Web Controller.

### Hướng dẫn cập nhật

1. Tải `checksums.txt` và gói cần dùng cùng phiên bản `0.2.3`. Chạy `Get-FileHash .\kingdesk-setup-0.2.3.msi -Algorithm SHA256` hoặc `Get-FileHash .\kingdesk-webapp-0.2.3.zip -Algorithm SHA256` trong PowerShell và đối chiếu đúng dòng tên tệp. Dừng ngay nếu sai mã băm. `CHANGELOG.md` lưu lịch sử cập nhật.
2. Windows x64 — Đóng hẳn KingDesk ở khay hệ thống rồi chạy `kingdesk-setup-0.2.3.msi`. MSI gồm Desktop, server và Web, **chưa ký số** (Windows SmartScreen có thể cảnh báo). Bản này không phát hành EXE rời; người tự build có thể chạy trực tiếp `target\release\kingdesk.exe`. Để dùng đồng bộ clipboard văn bản tự động hai chiều khi đang **Điều khiển** trên Windows, cần cập nhật KingDesk Desktop trên cả hai máy và tránh sao chép mật khẩu hoặc mã xác thực trong phiên.
3. Web & Máy chủ / VPS — `kingdesk-webapp-0.2.3.zip` chỉ chứa giao diện web; giải nén vào thư mục mới, trỏ `--web-dir` đến đó và giữ bản cũ để quay lui. **Lưu ý quan trọng**: tính năng **trạng thái thiết bị ngoài phiên** (`POST /api/presence/query`, `RegisterPresenceWatcher`) **cần máy chủ chuyển tiếp `kingdesk-server` bản mới (v0.2.3)**; nếu vẫn dùng máy chủ cũ chưa nâng cấp, Desktop và Web sẽ giữ trạng thái **Chưa rõ** an toàn. Quản trị viên VPS dùng gói bàn giao riêng khi cập nhật máy chủ; khởi động lại server sẽ ngắt phiên đang mở và xóa danh sách theo dõi trạng thái trong RAM (cần xác thực lại phiên mới).
4. Giới hạn — MSI và EXE bên trong **chưa ký số**. Các tính năng mới đã kiểm thử tự động cục bộ và với máy đích mô phỏng, **chưa kiểm thử thực tế trên hai máy Windows thật** (bao gồm đồng bộ clipboard hai chiều, trạng thái thiết bị ngoài phiên và điều khiển qua tunnel sau khi khởi động lại VPS). Cửa sổ hoàn tất MSI và nút **Mở KingDesk** **chưa được xác minh cho cài mới và nâng cấp trên tài khoản chuẩn Windows x64 với UAC mặc định** (`KD-26`); nếu ứng dụng không tự mở sau khi bấm, hãy mở KingDesk từ Start Menu hoặc biểu tượng Desktop. Chưa xác nhận cảm ứng trên điện thoại Android và iPhone thật hoặc hoạt động khi ngắt RDP. Đường truyền hiện dùng JPEG qua WebSocket.

## [Version 0.2.2] - 2026-12-20: Giao diện màn hình hoàn tất MSI mới kèm biểu tượng và nút thao tác trực tiếp

### Thay đổi

- Thiết kế lại màn hình hoàn tất của bộ cài Windows x64 MSI: bổ sung biểu tượng **KingDesk** 48 px (`wix/kingdesk-48.ico`), tiêu đề gọn rõ cùng gợi ý mở lại ứng dụng từ Desktop hoặc menu Start.
- Thay ô đánh dấu cũ bằng hai nút trực tiếp **Đóng** (nút mặc định khi nhấn Enter, cùng Esc và nút × đều đóng an toàn không mở ứng dụng) và **Mở KingDesk** (chỉ khởi chạy khi bấm trực tiếp sau cài mới hoặc nâng cấp bằng giao diện đầy đủ).
- Cập nhật kiểm tra tĩnh gói MSI (`scripts/verify_windows_msi.ps1`) cho hai lối tắt, biểu tượng nhúng, hộp thoại hoàn tất mới và điều kiện nút mở; đồng bộ phiên bản `0.2.2` cho Desktop, máy chủ chuyển tiếp và gói Web Controller.

### Hướng dẫn cập nhật

1. Tải `checksums.txt` và gói cần dùng cùng phiên bản `0.2.2`. Chạy `Get-FileHash .\kingdesk-setup-0.2.2.msi -Algorithm SHA256` hoặc `Get-FileHash .\kingdesk-webapp-0.2.2.zip -Algorithm SHA256` trong PowerShell và đối chiếu đúng dòng tên tệp. Dừng ngay nếu sai mã băm. `CHANGELOG.md` lưu lịch sử cập nhật.
2. Windows x64 — Đóng hẳn KingDesk ở khay hệ thống rồi chạy `kingdesk-setup-0.2.2.msi`. Sau khi cài mới hoặc nâng cấp bằng giao diện đầy đủ, đợi màn hình hoàn tất hiện hai nút **Đóng** (mặc định) và **Mở KingDesk**; bấm **Mở KingDesk** để chạy ngay hoặc mở từ Start Menu / biểu tượng Desktop nếu cần. MSI gồm Desktop, server và Web, **chưa ký số** (Windows SmartScreen có thể cảnh báo). Bản này không phát hành EXE rời; người tự build có thể chạy trực tiếp `target\release\kingdesk.exe`.
3. Web/VPS — `kingdesk-webapp-0.2.2.zip` chỉ chứa giao diện web. Nếu đang dùng bản Web v0.2.1 ổn định thì không bắt buộc nâng cấp; khi cần đồng bộ bản mới, giải nén vào thư mục mới, trỏ `--web-dir` đến đó và giữ bản cũ để quay lui. Quản trị viên VPS dùng gói bàn giao riêng khi thay máy chủ. Khởi động lại server sẽ ngắt phiên đang mở.
4. Giới hạn — MSI và EXE bên trong chưa ký số. Nút **Mở KingDesk** từ bộ cài vẫn chưa được xác minh cho cài mới và nâng cấp trên tài khoản chuẩn Windows x64 với UAC mặc định (`KD-26`); nếu ứng dụng không tự mở sau khi bấm, hãy mở KingDesk từ Start Menu hoặc Desktop. Chưa xác nhận cảm ứng trên điện thoại Android và iPhone thật, điều khiển hai máy qua tunnel sau khi khởi động lại VPS, hoặc hoạt động khi ngắt RDP. Đường truyền hiện dùng JPEG qua WebSocket.

## [Version 0.2.1] - 2026-12-19: Lối tắt Desktop, màn hình hoàn tất và tùy chọn mở ứng dụng cho MSI

### Thay đổi

- Bộ cài Windows x64 MSI tạo thêm lối tắt **KingDesk** trên Desktop dùng chung bên cạnh lối tắt Start Menu, và tự xóa cả hai lối tắt khi gỡ cài đặt.
- Thêm màn hình thông báo cài đặt thành công bằng tiếng Việt khi cài mới hoặc nâng cấp bằng giao diện đầy đủ (không hiện khi cài im lặng, sửa chữa hoặc gỡ cài đặt).
- Thêm tùy chọn **Mở KingDesk ngay** (mặc định bỏ chọn) trên màn hình hoàn tất để khởi chạy ứng dụng khi bấm **Hoàn tất**; bấm **Đóng mà không mở** hoặc bỏ chọn sẽ không tự mở ứng dụng.
- Đồng bộ số phiên bản `0.2.1` cho Desktop, máy chủ chuyển tiếp và gói Web Controller; giữ nguyên các chức năng kết nối và điều khiển từ v0.2.0.

### Hướng dẫn cập nhật

1. Tải `checksums.txt` và gói cần dùng cùng phiên bản `0.2.1`. Chạy `Get-FileHash .\kingdesk-setup-0.2.1.msi -Algorithm SHA256` hoặc `Get-FileHash .\kingdesk-webapp-0.2.1.zip -Algorithm SHA256` trong PowerShell và đối chiếu đúng dòng tên tệp. Dừng ngay nếu sai mã băm. `CHANGELOG.md` lưu lịch sử cập nhật.
2. Windows x64 — Đóng hẳn KingDesk ở khay hệ thống rồi chạy `kingdesk-setup-0.2.1.msi`. Sau khi cài mới hoặc nâng cấp bằng giao diện đầy đủ, đợi màn hình cài đặt thành công; có thể chọn **Mở KingDesk ngay** rồi bấm **Hoàn tất**, hoặc mở **KingDesk** từ Start Menu hay biểu tượng Desktop nếu cần. MSI gồm Desktop, server và Web, **chưa ký số** (Windows SmartScreen có thể cảnh báo). Bản này không phát hành EXE rời; người tự build có thể chạy trực tiếp `target\release\kingdesk.exe`.
3. Web/VPS — `kingdesk-webapp-0.2.1.zip` chỉ chứa giao diện web. Nếu đang dùng bản Web v0.2.0 ổn định thì không bắt buộc nâng cấp; khi cần đồng bộ bản mới, giải nén vào thư mục mới, trỏ `--web-dir` đến đó và giữ bản cũ để quay lui. Quản trị viên VPS dùng gói bàn giao riêng khi thay máy chủ. Khởi động lại server sẽ ngắt phiên đang mở.
4. Giới hạn — MSI và EXE bên trong chưa ký số. Tùy chọn **Mở KingDesk ngay** chưa được xác minh cho cài mới và nâng cấp trên tài khoản chuẩn Windows x64 với UAC mặc định; nếu ứng dụng không tự mở sau khi bấm **Hoàn tất**, hãy mở KingDesk từ Start Menu hoặc Desktop. Chưa xác nhận cảm ứng trên điện thoại Android và iPhone thật hoặc hoạt động khi ngắt RDP. Đường truyền hiện dùng JPEG qua WebSocket.

## [Version 0.2.0] - 2026-12-17: Chuột ảo, điều khiển cảm ứng và khôi phục kết nối

### Thay đổi

- Web Controller có chuột ảo, phóng to cục bộ, bàn phím cảm ứng, chế độ Chỉ xem, chọn màn hình được cấp quyền và chỉ số đường truyền. Khi điều khiển, trình duyệt gửi vị trí cuối trước thao tác chuột.
- Desktop và Web thử kết nối lại có giới hạn khi phiên xem hoặc điều khiển bị gián đoạn. Desktop cải thiện phát hiện nét mảnh, giữ cập nhật hình khi nghẽn và cho phép điều tiết FPS.
- Truyền tệp có tốc độ, thời gian còn lại và hàng chờ trong bộ nhớ. Mỗi tệp vẫn cần một phiên và xác nhận riêng.
- Trên Windows, chế độ đồ họa tự động chọn DirectX 12 trong phiên Remote Desktop và OpenGL tại màn hình vật lý. Khi khởi tạo giao diện bị lỗi, có thể thử đổi chế độ theo hướng dẫn trong [README](https://github.com/NguyenKieuVuong/kingdesk-releases/blob/v0.2.0/README.md).

### Hướng dẫn cập nhật

1. Tải `checksums.txt` và gói cần dùng cùng phiên bản. Chạy `Get-FileHash .\kingdesk-setup-0.2.0.msi -Algorithm SHA256` hoặc `Get-FileHash .\kingdesk-webapp-0.2.0.zip -Algorithm SHA256` trong PowerShell. Đối chiếu với dòng đúng tên tệp. Dừng nếu sai mã băm. `CHANGELOG.md` lưu lịch sử cập nhật.
2. Windows x64 — Đóng hẳn KingDesk ở khay hệ thống, chạy MSI rồi mở lại từ Start. MSI gồm Desktop, server và Web. MSI và EXE bên trong chưa ký số, Windows có thể cảnh báo. Bản này không phát hành EXE rời. Người tự build có thể chạy trực tiếp `target\release\kingdesk.exe`.
3. Web/VPS — ZIP chỉ chứa giao diện web. Giải nén vào thư mục mới, trỏ `--web-dir` đến đó và giữ bản cũ để quay lui. Cập nhật cả Desktop chia sẻ và Web để dùng đầy đủ tính năng. Quản trị viên dùng gói riêng khi cần thay máy chủ VPS. Khởi động lại server sẽ ngắt phiên đang mở.
4. Giới hạn — Chuột ảo đạt 25/25 ca trên MuMu Android 15 với Chromium 110 và máy đích mô phỏng. Chưa xác nhận cảm ứng trên điện thoại Android và iPhone thật, nâng cấp MSI trực tiếp hoặc hoạt động khi ngắt RDP. Đường truyền hiện dùng JPEG qua WebSocket.

## [Version 0.1.0] - 2026-12-10: KingDesk Desktop, máy chủ chuyển tiếp và Web Controller

### Thay đổi

- Bản đầu tiên hỗ trợ chia sẻ màn hình và điều khiển từ Desktop hoặc trình duyệt. Dữ liệu phiên được mã hóa đầu cuối. Một tiến trình Rust phục vụ cả giao diện web, API và WebSocket.
- Ngày 12/12, sửa lỗi giữ nút chuột khi kéo ra ngoài màn hình điều khiển và lỗi kẹt phím khi chuyển ô nhập, đổi cửa sổ hoặc rời trang. Hai phím Shift có thể được nhấn và nhả độc lập.
- Ngày 13/12, đóng gói MSI Windows x64 kèm Desktop, server và giao diện web. Cả 9 tệp web trong ZIP riêng khớp với gói VPS.
- Tách kho mã nguồn và [kho phát hành](https://github.com/NguyenKieuVuong/kingdesk-releases/releases). Bước tăng phiên bản và bước phát hành đều kiểm tra ghi chú thay đổi và hướng dẫn cập nhật. GitHub Release Notes lấy đúng nội dung của từng phiên bản.

### Hướng dẫn cập nhật

1. **Windows x64** — Đối chiếu `Get-FileHash .\kingdesk-setup-0.1.0.msi -Algorithm SHA256` với `checksums.txt` cùng bản. Nếu khớp và nguồn tin cậy, đóng KingDesk rồi chạy MSI. Kiểm tra lại mã băm khi thay một bản thử có cùng số 0.1.0.
2. **Web Controller** — Kiểm tra SHA-256 của ZIP web, giải nén vào thư mục mới và trỏ `--web-dir` đến đó. Giữ bản cũ để có thể quay lui.
3. **VPS Windows** — Dùng gói bàn giao riêng. Kiểm tra health, JS, CSS và WebSocket trên loopback trước khi chuyển hostname. Theo [hướng dẫn Cloudflare](https://github.com/NguyenKieuVuong/kingdesk/blob/master/deploy/windows-server/CLOUDFLARE.md), gói mới dùng cổng 9091.

### Các tệp build ngày 13/12/2026

| Tệp | SHA-256 |
|---|---|
| `kingdesk-setup-0.1.0.msi` | `201c9c36571b78a95448f77e963b8b663748d4c35bb31e5ae358ec99eb039964` |
| `kingdesk-webapp-0.1.0.zip` | `c4cc2d437dd1a08b545293087fd3237993629217f34c57abb87f86f7b0d23ed1` |

Khi tải từ GitHub Releases, dùng `checksums.txt` và `CHANGELOG.md` đính kèm đúng phiên bản. Các mã trên chỉ dùng cho hai tệp build ghi trong bảng.

### Giới hạn đã biết

MSI chưa ký số. Việc nâng cấp trên máy Windows thật và kết nối qua VPS công khai vẫn cần kiểm chứng. Khởi động lại máy chủ sẽ ngắt các phiên đang mở.
