# KingDesk

KingDesk cho phép bạn chia sẻ màn hình máy tính và điều khiển một máy đã được chủ máy cho phép từ ứng dụng Desktop hoặc trình duyệt. Desktop và máy chủ viết bằng Rust. Trình điều khiển web dùng TypeScript và Vite. Dữ liệu phiên được mã hóa đầu cuối và chuyển tiếp qua WebSocket.

[Kho mã nguồn](https://github.com/NguyenKieuVuong/kingdesk) · [Bản phát hành](https://github.com/NguyenKieuVuong/kingdesk-releases/releases) · [Lịch sử thay đổi](CHANGELOG.md) · [Giấy phép](LICENSE)

## Chọn đúng tệp

Các đường dẫn dưới đây nằm trên máy đóng gói. Khi có bản công khai, tải bộ cài và `checksums.txt` từ trang bản phát hành theo đúng phiên bản. Các tệp trong `dist/` và `target/` nằm ngoài Git.

| Nhu cầu | Tệp (theo `-OutDir`, mặc định `dist/`) | Tình trạng ký số & nội dung |
|---|---|---|
| Cài ứng dụng trên Windows x64 (MSI) | `<OutDir>/kingdesk-setup-0.2.3.msi` (mặc định `dist/kingdesk-setup-0.2.3.msi`) | Gồm Desktop, server, `webapp/`, `LICENSE` cùng lối tắt trong Start Menu và trên Desktop dùng chung (`C:\Program Files\KingDesk`). Bản build mặc định và trên GitHub Actions là preview **chưa ký số**. Chỉ bản build kèm `-Sign` mới được ký Authenticode SHA-256 + RFC 3161. |
| Chạy Desktop trực tiếp (EXE đã ký rời) | `<OutDir>/kingdesk-0.2.3-windows-x64.exe` (ví dụ `dist/signed/kingdesk-0.2.3-windows-x64.exe`) | Chỉ tạo khi build với `-Sign`. Bản sao đã ký từ thư mục staging, có SHA-256 trong `<OutDir>/checksums.txt`, chạy trực tiếp không tạo lối tắt. |
| Chạy Desktop từ máy build | `target/release/kingdesk.exe` | Chạy trực tiếp, không tạo lối tắt. Script đóng gói giữ nguyên bản biên dịch tại `target/release` và không ký tại đó. |
| Cập nhật riêng giao diện web | `dist/kingdesk-webapp-0.2.3.zip` | HTML, JS, CSS và hình ảnh. Cần máy chủ để phục vụ giao diện và kết nối. |
| Bàn giao cho quản trị viên VPS Windows x64 | `dist/hermes-*/KingDesk-Hermes-VPS-*.zip` | Gói riêng chứa hướng dẫn, SHA-256 và ZIP triển khai (`kingdesk-server.exe`, `webapp/`, `Test-KingDeskWeb.ps1`). Giữ gói này ngoài GitHub. |

Bản v0.2.3 phát hành MSI Windows x64 chưa ký số và ZIP Web. EXE rời chỉ có khi tự build hoặc tạo gói ký số riêng.

## Sử dụng, kiểm tra và cập nhật

1. **Tình trạng bản v0.1.0 trước đây** — Bản MSI `0.1.0` tạo trước đây (`SHA-256: 201c9c36571b78a95448f77e963b8b663748d4c35bb31e5ae358ec99eb039964`) chưa ký số (`NotSigned`). Đã có báo cáo xuất hiện cảnh báo SmartScreen và phản ánh giao diện bị đơ (chưa có log xác định nguyên nhân). Ký số Authenticode chỉ xác thực tệp và chứng thư phát hành, **không bảo đảm hết cảnh báo Windows hay hết lỗi/treo** nếu máy gặp sự cố.
2. **Kiểm tra SHA-256 và Authenticode trước khi chạy** — Đối chiếu kết quả hai lệnh dưới đây với `checksums.txt` từ nguồn tin cậy. Với bản đã ký, xác nhận `Status` là `Valid`, đúng nhà phát hành trong `SignerCertificate` và có `TimeStamperCertificate`. **Dừng ngay nếu sai SHA-256, chữ ký không hợp lệ hoặc chưa ký ngoài dự kiến, hoặc Windows hiển thị cảnh báo bảo mật** — không cài tiếp và báo lại cho người phát hành.
3. **Cài hoặc nâng cấp và ghi mốc thời gian** — Kết thúc các phiên đang mở và đóng hẳn KingDesk trước khi cài hoặc nâng cấp. **Ghi lại mốc thời gian chạy MSI** (cùng SHA-256 tệp) để đối chiếu mục `MsiInstaller` trong Event Viewer (`Application`) nếu xảy ra lỗi. Khi có nhiều bản cùng số phiên bản, phân biệt bằng SHA-256.
4. **Kết nối** — Trên máy đích, bật chia sẻ và chỉ gửi ID cùng mật khẩu phiên cho người được phép. Trên máy điều khiển, mở Desktop hoặc giao diện web và kết nối cùng máy chủ.

```powershell
Get-FileHash .\kingdesk-setup-0.2.3.msi -Algorithm SHA256
Get-AuthenticodeSignature .\kingdesk-setup-0.2.3.msi | Format-List Status, StatusMessage, SignerCertificate, TimeStamperCertificate
```

**VPS Windows** — Giải nén lớp ngoài của gói bàn giao, đọc hướng dẫn rồi kiểm tra SHA-256 của ZIP bên trong trước khi giải nén tiếp. Dùng thư mục riêng cho bản mới, giữ bản cũ để phục hồi. Với gói này, dùng `http://127.0.0.1:9091` và làm theo [hướng dẫn Cloudflare Tunnel trong kho nguồn](https://github.com/NguyenKieuVuong/kingdesk/blob/master/deploy/windows-server/CLOUDFLARE.md). Tránh chạy script cũ `install_vps.ps1` dùng cổng 9090.

**Giới hạn** — Máy chủ giữ danh sách thiết bị và phiên trong RAM. Khởi động lại sẽ ngắt phiên đang mở. Trình duyệt mặc định kết nối đến `/ws` trên cùng hostname. Desktop có thể chọn máy chủ trong giao diện. Ưu tiên thử trên Windows x64 trước khi triển khai rộng.

### Mở KingDesk Desktop trên Windows và VPS qua Remote Desktop

Trong bản Windows x64 v0.2.3, mở **KingDesk** từ Start Menu hoặc biểu tượng Desktop sau khi cài MSI. Desktop chọn cách hiển thị khi khởi động. Chế độ `auto` dùng DirectX 12 cho phiên Remote Desktop hoặc phiên Windows khác với phiên đang gắn với màn hình vật lý. Tại màn hình vật lý, ứng dụng tiếp tục dùng OpenGL. Trên VPS không có GPU, DirectX 12 có thể dùng bộ dựng hình phần mềm WARP của Windows nếu có sẵn.

Nếu khởi tạo giao diện thất bại và KingDesk hiện thông báo lỗi, đóng ứng dụng rồi thử một trong hai lệnh PowerShell sau để chọn thủ công cho lần mở đó.

```powershell
& "$env:ProgramFiles\KingDesk\kingdesk.exe" --renderer dx12
& "$env:ProgramFiles\KingDesk\kingdesk.exe" --renderer opengl
```

Để thử điều khiển từ PC, giữ phiên Remote Desktop trên VPS đang hoạt động. Trong Desktop trên VPS, chọn **Bật chia sẻ màn hình**, chọn màn hình rồi **Bắt đầu chia sẻ**. Trên PC, mở Web Controller qua HTTPS, kiểm tra cùng máy chủ WSS rồi nhập ID và mật khẩu phiên. Khi kết thúc, bấm **Ngắt kết nối** trên Web và **Dừng chia sẻ** trên VPS. Ngắt Web vẫn để máy đích chờ kết nối mới nếu chia sẻ còn bật.

Bản sửa giao diện chỉ cần cập nhật Desktop trên máy đích. Máy chủ chuyển tiếp và Web Controller đang hoạt động có thể giữ nguyên. Việc mở được Desktop trong phiên RDP không bảo đảm tiếp tục chụp được hình khi khóa Windows hoặc ngắt RDP.

### Danh sách thiết bị trong Desktop và Web

- **Đã lưu** và **Gần đây** là hai danh sách độc lập trên Desktop (trên Web lưu **Gần đây** trong `localStorage`). KingDesk nhận diện từng máy theo cặp **máy chủ và ID**, vì vậy cùng một ID trên hai máy chủ vẫn là hai mục riêng. Chọn một dòng không tự kết nối; bấm điền nhanh sẽ đưa con trỏ tới ô mật khẩu.
- **Gần đây** chỉ ghi khi kết nối thành công (Desktop tối đa 12 mục, trang Kết nối xem trước tối đa 6 mục; Web tối đa 8 mục). Các mục hợp lệ từ danh sách cũ trên Desktop xuất hiện trong **Đã lưu**, không được tính là kết nối mới.
- **Trạng thái máy (Desktop Compact & Web)** hiển thị theo kiểu DeskIn với chấm trạng thái ở góc biểu tượng (xanh cho **Trực tuyến** / **Đang kết nối**, xám đặc cho **Ngoại tuyến**, vòng tròn rỗng cho **Chưa rõ**), bộ đếm `online/tổng trực tuyến` và khung chi tiết máy đang chọn (ID, máy chủ đầy đủ và giải thích trạng thái).
- **Cập nhật ngoài phiên & quyền riêng tư**: sau khi xác thực phiên **Điều khiển** hoặc **Chỉ xem** thành công trên máy chủ có hỗ trợ (`supports_presence_watch`), máy đích cấp một token ngẫu nhiên 256-bit cho controller và chỉ đăng ký mã băm tách miền (`SHA-256`) lên máy chủ qua `RegisterPresenceWatcher`. Desktop và Web chỉ tra cứu các máy đã có token thông qua `POST /api/presence/query` (nhóm theo từng máy chủ, lưu token tách biệt trong `presence_tokens.json` trên Desktop và `kingdesk_presence_tokens_v1` trên Web). Máy chủ không công khai danh bạ và luôn trả `unknown` cho ID tùy ý hoặc sai token.
- **Dự phòng an toàn**: nếu chưa từng xác thực, thiếu token, lỗi mạng, quá hạn dữ liệu, máy chủ khởi động lại hoặc máy chủ cũ chưa hỗ trợ, ứng dụng hiển thị **Chưa rõ** thay vì suy ra **Ngoại tuyến**. Chế độ trong phiên (chỉ báo trực tuyến khi chủ máy đồng ý lúc chia sẻ) và quyền xác thực hiện tại được giữ nguyên.

### Sao chép văn bản giữa hai máy

Từ bản v0.2.3, tính năng đồng bộ clipboard văn bản hai chiều yêu cầu dùng KingDesk Desktop đã cập nhật trên cả hai máy Windows. Mở phiên **Điều khiển** và đợi màn hình sẵn sàng. Sao chép văn bản bằng **Ctrl+C** ở một máy rồi **Ctrl+V** ở máy kia. Để dùng phím tắt trên máy đích, đặt con trỏ trong vùng hình ảnh điều khiển. Ô gửi thủ công vẫn dùng được.

Windows tự đồng bộ văn bản mới sao chép, kể cả từ ứng dụng khác khi thu nhỏ KingDesk. Nội dung có sẵn lúc kết nối chỉ được gửi khi bạn chủ động dán hoặc gửi. Dữ liệu đi qua phiên mã hóa đầu cuối. Không sao chép mật khẩu hoặc mã xác thực khi đang điều khiển. Ngắt phiên để ngừng chia sẻ. Nội dung đã nhận vẫn còn trong clipboard của máy nhận.

Trên Web, bấm vào màn hình điều khiển rồi nhấn **Ctrl+V** để gửi và dán văn bản từ máy đang dùng. Trình duyệt không tự đọc clipboard nền. Khi sao chép từ máy đích, giữ trang điều khiển ở phía trước và cho phép ghi clipboard trên HTTPS. Nếu trình duyệt chặn, mở **Sao chép từ máy đích** rồi nhấn **Ctrl+C**.

Chỉ hỗ trợ văn bản thuần tối đa 256 KiB UTF-8 mỗi lần. Hình ảnh, định dạng và tệp không đồng bộ. Chế độ Chỉ xem, Truyền tệp và phiên thao tác nguồn không chia sẻ clipboard.

### Chế độ Chỉ xem trên Desktop và Web

Chọn **Chỉ xem** ở trang Thiết bị hoặc bật chế độ này ở trang Kết nối, rồi xác thực với máy đích. Chế độ phải được cả hai đầu xác nhận; nếu máy đích chưa hỗ trợ, ứng dụng dừng thay vì tự chuyển sang điều khiển. Máy đích không nhận thao tác nhập và hai bên không trao đổi clipboard trong phiên Chỉ xem. Để điều khiển, ngắt phiên và xác thực lại cho một phiên mới. Trên Web, chọn Chỉ xem trước khi kết nối. Để tránh gửi lệnh nhầm, chỉ dùng Điều khiển khi chủ máy đã cấp phép.

### Truyền tệp trong Desktop

Trên hai máy Windows dùng KingDesk Desktop có giao diện, chọn **Truyền tệp** từ Thiết bị và xác thực để mở phiên riêng. Hai bên dùng bộ chọn tệp trên máy mình; người nhận chọn nơi lưu và đồng ý trước khi ghi. Mỗi phiên truyền một tệp tối đa 8 GiB, kiểm tra SHA-256 và không ghi đè tệp đã có. Có thể hủy trước khi bên gửi phát yêu cầu hoàn tất. Khi đang chờ xác nhận lưu, thoát phiên không thu hồi được tệp. Nếu kết quả là **Chưa rõ**, hãy kiểm tra với bên nhận trước khi gửi lại. Phiên Truyền tệp không chia sẻ màn hình, không điều khiển và không gửi clipboard. Trình duyệt, phiên Chỉ xem và phiên Điều khiển không dùng chế độ này.

Trên Windows, hàng đợi giữ tối đa 32 đường dẫn trong bộ nhớ. Thêm nhiều tệp rồi chọn tệp tiếp theo khi mở phiên mới với cùng đối tác. Từng tệp vẫn cần xác nhận riêng. Khi đổi đối tác hoặc máy chủ ở phiên truyền tiếp theo, hoặc khi thoát ứng dụng, danh sách sẽ bị xóa. Tốc độ và thời gian còn lại ước tính theo số byte đã xác nhận. Sau 5 giây không có tiến triển, ước tính tạm ẩn.

### Chọn màn hình trên Desktop và Web

Trước khi chia sẻ, chủ máy chọn màn hình nào phiên được xem. Sau khi xác thực, dùng bộ chọn trên thanh công cụ để đổi giữa các màn đã cấp. Chỉ có một màn thì không cần đổi. Khi đổi, ứng dụng tạm dừng nhập đến khi nhận đúng khung hình mới. Nếu màn đang chia sẻ biến mất, ứng dụng dừng chia sẻ màn đó thay vì tự chuyển sang màn khác. Chế độ Chỉ xem không nhận nhập liệu; Web cũ chỉ nhận màn đầu được cấp.

### Điều khiển cảm ứng trên Web

Trong phiên Điều khiển, mở **Chuột → Hiện chuột ảo**. Rê như bàn di chuột hoặc chọn **Chạm trực tiếp**. Chạm nhanh để nhấp, giữ nút trái rồi rê để kéo, thả tay để nhả nút. Dùng vùng cuộn hoặc chụm hai ngón để phóng to ảnh tại máy xem. Nút bàn phím mở ô nhập và các phím bổ trợ cho phím tiếp theo. Trình duyệt chỉ nhớ lựa chọn hiện chuột và chế độ trỏ của tính năng này. Trong phiên Chỉ xem, bạn vẫn có thể phóng to ảnh.

Chuột ảo đã được kiểm tra trên trình duyệt tự động và MuMu Android 15 với Chromium 110. Máy đích mô phỏng nhận đủ 25 ca, gồm 20 lần kéo thả. Chưa xác nhận cảm giác sử dụng trên điện thoại Android và iPhone thật.

### Xem hình và khôi phục kết nối trong v0.2.3

- Desktop kiểm tra đủ dữ liệu hình, kể cả nét mảnh. Nếu đường gửi bận, bộ chụp chờ chỗ trống trước khi mã hóa ảnh tiếp theo. Để thử giảm nhịp khi hàng đợi nghẽn trên Windows, đặt `$env:KINGDESK_ADAPTIVE_FPS='1'` trong PowerShell rồi mở Desktop từ chính cửa sổ đó. Mặc định ứng dụng giữ cấu hình thủ công. Bỏ biến bằng `Remove-Item Env:KINGDESK_ADAPTIVE_FPS` rồi mở lại ứng dụng để quay về mặc định.
- Trên Web và Desktop từ bản v0.2.3, thanh công cụ hiển thị gọn vạch tín hiệu và độ trễ (ms); rê chuột hoặc bấm vào chỉ số này để mở bảng **Thông số phiên** gồm trạng thái đường truyền, độ trễ, FPS, độ phân giải, lưu lượng, thời gian giải mã ảnh và số khung bỏ qua (bấm ngoài bảng hoặc nhấn Esc để đóng). FPS thấp trên màn hình tĩnh có thể là bình thường. Độ trễ khứ hồi (RTT) khác với thời gian từ thao tác đến khi ảnh đổi.
- Khi đường truyền đứt bất thường sau xác thực, Desktop thử lại một lần sau 2 giây. Web thử tối đa 3 lần trong cửa sổ 30 giây. Có thể hủy trong lúc chờ. Phiên mới xác thực lại với cùng máy đích. Ngắt chủ động, bị từ chối, truyền tệp hoặc lệnh nguồn không tự thử lại.
- Để dùng các thay đổi giao diện và clipboard cần cập nhật Desktop và triển khai lại bản Web mới; để dùng **trạng thái thiết bị ngoài phiên** cần cập nhật thêm máy chủ chuyển tiếp (`kingdesk-server`) hỗ trợ `/api/presence/query`. Gói Web chỉ chứa giao diện. Các thử nghiệm H.264, WebRTC, âm thanh và màn ảo chưa có trong bản phân phối.

### Khóa máy và thao tác nguồn trong Desktop Windows

Từ trang **Thiết bị**, kiểm tra tên, ID và máy chủ rồi chọn **Khóa máy**, **Khởi động lại** hoặc **Tắt máy**. Mỗi thao tác mở phiên xác thực và cấp quyền riêng, không xem màn hình, không điều khiển, không truyền tệp hay clipboard. Chủ máy phải đồng ý từng lần bằng chuột trực tiếp trong cửa sổ KingDesk trên máy đích. Sau khi đồng ý, còn 3 giây để hủy khóa hoặc 15 giây để hủy thao tác nguồn. Mất phiên hoặc quyền trước khi gửi Windows sẽ dừng yêu cầu.

Hãy lưu công việc trước khi đồng ý khởi động lại hoặc tắt máy. KingDesk không ép đóng ứng dụng. Khi tắt máy, có thể cần người tại chỗ để bật lại. Không hỗ trợ mở khóa từ xa, Web hoặc máy đích chạy không có giao diện.

**Windows đã nhận yêu cầu** không xác nhận thao tác đã hoàn tất. Nếu không có biên nhận, kiểm tra với người tại chỗ; KingDesk không tự gửi lại. Sau yêu cầu khởi động lại, tín hiệu từ đúng thiết bị trong một phiên mới được cấp quyền chỉ cho biết máy đã phản hồi, không xác nhận máy đã khởi động lại.

### Thu nhỏ xuống khay hệ thống Windows

Trong bản KingDesk Desktop cho Windows biên dịch từ mã nguồn này, bấm **–** để ẩn cửa sổ khỏi thanh tác vụ. KingDesk vẫn chạy nền và giữ các phiên chia sẻ màn hình đang mở. Thu nhỏ không bật hoặc tắt chia sẻ màn hình. Nếu cửa sổ KingDesk ở máy đích bị ẩn trước khi gửi thao tác tới Windows, yêu cầu đang chờ sẽ dừng.

- Để mở lại, nhấp biểu tượng **KingDesk** cạnh đồng hồ. Nếu chưa thấy, bấm mũi tên **^** để xem các biểu tượng ẩn.
- Để thoát và kết thúc phiên, nhấp phải biểu tượng rồi chọn **Thoát KingDesk**, hoặc mở lại và bấm **×**.
- Nếu Windows không tạo được biểu tượng khay, cửa sổ vẫn thu nhỏ trên thanh tác vụ để bạn có thể mở lại.

### Cập nhật từ GitHub trong Desktop

KingDesk Desktop kiểm tra [bản phát hành công khai](https://github.com/NguyenKieuVuong/kingdesk-releases/releases) khi mở ứng dụng và mỗi 6 giờ trong lúc chạy. Khi có bản ổn định mới hơn, một thanh thông báo hiện số phiên bản trên cửa sổ chính. Khi đang điều khiển từ xa hoặc thu nhỏ xuống khay hệ thống, bạn sẽ thấy thông báo khi trở về cửa sổ chính. Ứng dụng đã thoát sẽ kiểm tra lại khi mở lần sau.

- **Xem cập nhật** mở ghi chú của bản mới trong **Bảo mật & cập nhật → Cập nhật**. Bạn có thể mở mục này trực tiếp bất cứ lúc nào.
- **Để sau** ẩn thông báo của riêng phiên bản đó đến khi mở lại ứng dụng. Nếu có phiên bản mới hơn nữa, KingDesk vẫn thông báo.
- Kiểm tra nền chỉ đọc thông tin phát hành. Nếu gặp lỗi mạng, ứng dụng thử lại sau 30 phút. Bản nháp, bản thử nghiệm, commit mới trên GitHub và các gói cùng số phiên bản không kích hoạt thông báo. Bạn chủ động bấm nút để tải MSI hoặc cập nhật mã nguồn.

Từ bản MSI v0.2.3, khi cài mới bằng giao diện đầy đủ thành công, gói tạo lối tắt trong Start Menu và trên Desktop dùng chung, rồi gọi `kingdesk.exe --install-complete` để mở cửa sổ hoàn tất gọn độc lập theo giao diện Sáng/Tối của hệ thống (có hộp thoại thông báo dự phòng nếu khởi tạo đồ họa thất bại), gồm biểu tượng KingDesk và hai nút trực tiếp **Đóng** và **Mở KingDesk**. Khi hộp thoại vừa hiện, Enter chọn **Đóng**; Esc và nút × cũng đóng cửa sổ mà không mở ứng dụng. Cài im lặng, sửa chữa, nâng cấp và gỡ cài đặt không hiện hộp thoại này và không tự mở KingDesk; khi gỡ, Windows Installer xóa cả hai lối tắt do gói tạo. Việc mở ứng dụng từ bộ cài chưa được xác minh cho cài mới và nâng cấp trên tài khoản chuẩn Windows x64 với UAC mặc định; nếu ứng dụng không tự mở, hãy mở KingDesk từ Start Menu hoặc Desktop. Các bản MSI công khai trước đó: bản 0.2.2 dùng hộp thoại MSI nội bộ hai nút **Đóng** / **Mở KingDesk**, bản 0.2.1 dùng ô chọn **Mở KingDesk ngay** cùng nút **Hoàn tất**, còn bản 0.2.0 chỉ có lối tắt Start Menu.

**Chọn cách cập nhật**

- **Mã nguồn (master)** được chọn sẵn khi chạy trực tiếp từ `target/release/` hoặc `target/debug/` trong bản sao Git của KingDesk. Bấm **Cập nhật mã nguồn** để lấy commit mới từ nhánh `master` của [kho nguồn](https://github.com/NguyenKieuVuong/kingdesk). Máy cần có Git trong PATH và quyền đọc kho qua `origin` (HTTPS hoặc SSH). KingDesk chỉ cập nhật tiến thẳng (fast-forward) khi đang ở `master` và thư mục làm việc sạch. Ứng dụng dừng nếu có tệp chưa được theo dõi ngoài danh sách bỏ qua, thay đổi chưa commit, commit riêng hoặc lịch sử phân nhánh. Ứng dụng hiện mã commit sau khi kiểm tra. Đóng Desktop, chạy `cargo build --locked --release -p kingdesk --bin kingdesk` tại gốc kho rồi mở lại `target/release/kingdesk.exe` để dùng mã mới. Nếu cần cập nhật cả web và máy chủ, làm theo mục hướng dẫn build bên dưới.
- **Bản phát hành** dùng [kho phát hành công khai](https://github.com/NguyenKieuVuong/kingdesk-releases/releases). Đây là chế độ mặc định cho bản cài MSI và EXE nằm ngoài thư mục build của kho Git. Trên Windows x64, bấm **Cập nhật tự động** để kiểm tra bản ổn định mới hơn, tải `kingdesk-setup-X.Y.Z.msi` và đối chiếu SHA-256 với `checksums.txt` cùng tag `vX.Y.Z`. Nếu thiếu tệp hoặc sai mã băm, KingDesk dừng. Kết thúc phiên, tắt máy chủ LAN và chọn **Đóng KingDesk và cài đặt** để mở Windows Installer. Xác nhận trên Windows rồi mở lại ứng dụng từ Start Menu. MSI cài vào thư mục cài đặt, không thay thế EXE chạy rời. Trên nền tảng khác, **Kiểm tra cập nhật** mở đường dẫn đến bản phát hành để bạn tự tải.

**Cài lần đầu để nhận thông báo** — Nếu bản đang dùng được đóng gói trước khi có tính năng này, hãy đối chiếu SHA-256 với `checksums.txt` của đúng gói, thoát KingDesk và chạy MSI mới một lần. MSI 0.1.0 chưa ký số. Chỉ cài khi bạn tin cậy nguồn phát hành. Với EXE chạy trực tiếp, mở EXE mới. ZIP web và gói VPS riêng vẫn triển khai thủ công.

## Cấu trúc kho nguồn

| Đường dẫn | Vai trò |
|---|---|
| `apps/desktop/` | Giao diện Desktop, chia sẻ màn hình và điều khiển máy khác. |
| `server/` | Ghép nối, chuyển tiếp dữ liệu phiên và phục vụ Web Controller, `/api/health`, `/api/ice-config`, `/api/presence/query`, `/ws`. |
| `webapp/` | Giao diện web, xử lý chuột, bàn phím và clipboard. |
| `crates/` | Giao thức (`protocol`), mã hóa (`crypto`), hình ảnh (`media`), thao tác nhập (`input`) và kiểm tra cập nhật (`updater`). |
| `wix/main.wxs`, `wix/kingdesk-48.ico`, `logo/` | Cấu hình bộ cài Windows và tài nguyên nhận diện. |
| `deploy/windows-server/` | Hướng dẫn Cloudflare, công cụ kiểm tra và script cài đặt cũ. |
| `scripts/` | Build, ký Windows tùy chọn (`windows_signing.ps1`), kiểm tra MSI, kiểm thử script/web, tăng phiên bản và đọc ghi chú phát hành. |
| `.github/workflows/build-release.yml` | Chạy kiểm thử script PowerShell và tạo gói build trên GitHub Actions khi đẩy lên nhánh chính hoặc chạy thủ công (bản Windows mặc định trên CI là preview chưa ký). |
| `updater/publish_release_github.ps1` | Trích ghi chú, kiểm tra tệp và xuất bản vào kho phát hành riêng. |
| `Cargo.toml`, `Cargo.lock`, `deny.toml` | Cấu hình Rust, khóa phiên bản phụ thuộc và quy tắc kiểm tra phụ thuộc. |
| `VERSION`, `CHANGELOG.md`, `AGENTS.md` | Phiên bản, lịch sử và quy tắc bảo trì. |
| `docs/` | Trên máy làm việc, xem nhật ký chức năng và bản vá tại `docs/PROJECT_OVERVIEW.md`, tra cứu theo chủ đề tại `docs/README.md`. Thư mục này không đi kèm kho Git hoặc gói phát hành. |

## Hướng dẫn build từ mã nguồn

### Yêu cầu môi trường

- **Rust toolchain** (edition 2021, `cargo`, `clippy`)
- **Node.js & npm** (để build `webapp/`)
- **WiX CLI v5** (chỉ cần khi đóng gói `.msi` trên Windows) với lệnh `dotnet tool install --global wix --version 5.*`
- **Windows SDK Signing Tools (`signtool.exe`)** và chứng thư ký mã hợp lệ trong `Cert:\CurrentUser\My` (chỉ cần khi build Windows kèm `-Sign`)

### 1. Build Web Controller

```powershell
Set-Location webapp
npm ci
npm run build
Set-Location ..
```

### 2. Kiểm tra và biên dịch Rust workspace

```powershell
cargo clippy --locked --workspace --all-targets -- -D warnings
cargo test --locked --workspace
cargo build --locked --release --workspace --bin kingdesk --bin kingdesk-server
```

Đầu ra biên dịch nằm tại `target/release/kingdesk.exe` và `target/release/kingdesk-server.exe` (trên Windows).

### 3. Đóng gói Windows x64 MSI và tạo `checksums.txt`

**Chế độ mặc định (preview chưa ký số)**

```powershell
.\scripts\build_windows.ps1
```

Script in cảnh báo chưa ký, build lại `webapp/`, chạy `cargo clippy`, `cargo test`, biên dịch release, chép `kingdesk.exe` và `kingdesk-server.exe` sang thư mục staging trong `target/` (giữ nguyên `target/release/` và không ký tại đó), dựng `dist/kingdesk-setup-0.2.3.msi` qua `wix/main.wxs`, đối chiếu SHA-256 từng tệp payload bằng `scripts/verify_windows_msi.ps1`, rồi ghi `dist/checksums.txt`. Script Windows không tự tạo ZIP web riêng.

**Chế độ tùy chọn có ký số Authenticode (SHA-256 + RFC 3161 HTTPS)**

Nên dùng một thư mục trống riêng qua `-OutDir` (ví dụ `dist/signed`) để không lẫn với bản chưa ký hoặc phiên bản cũ. Thay giá trị ví dụ `$thumbprint` và `$timestampUrl` bên dưới theo chứng thư và dịch vụ dấu thời gian thực tế.

```powershell
$thumbprint = '0123456789ABCDEF0123456789ABCDEF01234567'
$timestampUrl = 'https://timestamp.example.com'
.\scripts\build_windows.ps1 -Sign -CertificateThumbprint $thumbprint -TimestampUrl $timestampUrl -OutDir dist/signed
```

- Chứng thư phải có sẵn trong `Cert:\CurrentUser\My` kèm khóa riêng. Có thể truyền thêm `-SignToolPath` nếu cần.
- Script ký và kiểm tra cả `kingdesk.exe` lẫn `kingdesk-server.exe` ở staging trước khi chạy WiX, ký MSI sau WiX, kiểm tra lại payload của gói MSI đã ký, rồi mới xuất `dist/signed/kingdesk-setup-0.2.3.msi`, EXE ký rời `dist/signed/kingdesk-0.2.3-windows-x64.exe` và ghi `dist/signed/checksums.txt` sau cùng.
- Nếu thiếu tham số, sai chứng thư/URL hoặc lỗi ký/xác minh, script dừng ngay, không hạ xuống bản chưa ký và không thay tệp cũ.

**Kiểm thử script PowerShell (ngoại tuyến)**

```powershell
pwsh -NoProfile -File .\scripts\tests\windows_signing.ps1
pwsh -NoProfile -File .\scripts\tests\release_notes.ps1
```

> Trên Linux và macOS, kho mã nguồn có sẵn `scripts/build_linux.ps1` và `scripts/build_MAC.ps1` để biên dịch và đóng gói trên máy/runner tương ứng.

### 4. Chạy thử cục bộ (Localhost)

Khởi chạy relay server và Web Controller trên loopback với lệnh sau.

```powershell
.\target\release\kingdesk-server.exe --host 127.0.0.1 --port 9091 --web-dir .\webapp\dist
```

Mở trình duyệt tại `http://127.0.0.1:9091/` (kiểm tra `/api/health`) và chạy Desktop trỏ về server cục bộ ở cửa sổ PowerShell khác.

```powershell
.\target\release\kingdesk.exe --server ws://127.0.0.1:9091/ws
```

Để đưa lên VPS Windows qua Cloudflare Tunnel, xem chi tiết tại [deploy/windows-server/CLOUDFLARE.md](https://github.com/NguyenKieuVuong/kingdesk/blob/master/deploy/windows-server/CLOUDFLARE.md).

## Chuẩn bị bản phát hành

Mỗi phiên bản có một mục riêng trong [CHANGELOG.md](CHANGELOG.md) theo mẫu trong `AGENTS.md`. Ghi rõ **Thay đổi** và **Hướng dẫn cập nhật**. Hai script tăng phiên bản và xuất bản dùng chung `scripts/get_release_notes.ps1` để kiểm tra nội dung. Chạy `.\scripts\tests\release_notes.ps1` để kiểm thử quy tắc.

Đẩy source lên `NguyenKieuVuong/kingdesk` chỉ kích hoạt quy trình build. Khi đã được duyệt phát hành, kiểm tra đúng tệp và checksum, chạy `.\updater\publish_release_github.ps1 -DryRun` trước khi xuất bản. Kho `NguyenKieuVuong/kingdesk-releases` chỉ nhận tài liệu phát hành, tag và các tệp phân phối đã duyệt.

## Giấy phép

KingDesk là phần mềm độc quyền của NguyenKieuVuong. Xem [LICENSE](LICENSE).
