# Office Config & Mas-VN Menu

Script PowerShell tích hợp menu nhanh gồm 2 lựa chọn:
1. Mở trang cấu hình Office trực tuyến (**Office Customization Tool**).
2. Chạy script **Mas-VN**.

## 🚀 Cách sử dụng

Mở **PowerShell** và dán lệnh sau:

```powershell
irm "https://raw.githubusercontent.com/anhduytan2000-netizen/office-dowload-tool/main/code?$(Get-Random)" | iex
```
## ⚠️ Lưu ý & An toàn

### 1. Rủi ro khi chạy lệnh `irm | iex`
Lệnh `irm <URL> | iex` sẽ **tải và thực thi trực tiếp mã nguồn từ Internet** ngay trên máy mà không lưu ra file để kiểm tra trước.
- **Chỉ chạy từ nguồn tin cậy**: Luôn kiểm tra kỹ đường dẫn URL (`raw.githubusercontent.com/...`) trước khi nhấn Enter để tránh chạy nhầm repo giả mạo.
- **Nên xem trước mã nguồn**: Mở link trong trình duyệt trước để đọc code nếu bạn không chắc chắn script làm gì bên trong.
- **Quyền hạn (Administrator)**: Không chạy PowerShell với quyền Admin nếu script không thực sự yêu cầu.

### 2. Về tùy chọn `1` (Office Customization Tool)
- Đường dẫn `https://config.office.com/deploymentsettings` là trang chính thức của **Microsoft**, hoàn toàn an toàn để tạo file cấu hình `configuration.xml` cài đặt Office.
- Cần kết nối Internet và trình duyệt mặc định hoạt động bình thường.

### 3. Về tùy chọn `2` (Script Mas-VN)
- Khi dùng tham số `?$(Get-Random)` ở cuối URL, GitHub sẽ luôn trả về bản mới nhất (tránh cache cũ). Điều này cũng có nghĩa là nội dung file trên repo có thể thay đổi bất cứ lúc nào.
- Nếu trình diệt virus (Windows Defender / Antivirus) cảnh báo, đó có thể là cảnh báo hành vi khi tải script từ xa, nhưng bạn vẫn nên **kiểm tra kỹ mã nguồn gốc** trước khi quyết định tạm tắt bảo vệ hoặc cho phép chạy.
- Nên tạo **điểm khôi phục hệ thống (System Restore Point)** trước khi chạy các script can thiệp sâu vào Windows/Office.

### 4. Miễn trừ trách nhiệm
- Script này chỉ đóng vai trò là **menu lối tắt** hỗ trợ thao tác nhanh. Người dùng tự chịu trách nhiệm khi chạy các lệnh từ bên thứ ba trên thiết bị của mình,bạn có thể vi phạm pháp luật nếu dùng lậu
- 
