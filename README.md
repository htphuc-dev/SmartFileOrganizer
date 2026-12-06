# SmartFileOrganizer

SmartFileOrganizer là ứng dụng Windows của **Hoàng Phúc** giúp xem trước, chọn và sắp xếp file vào các thư mục theo phần mở rộng. Bản **1.0** có quét nền, xử lý trùng tên, hoàn tác và quy tắc phân loại tùy chỉnh.

## Chạy bản 1.0

Bản đóng gói dành cho **Windows x64** là một file `SmartFileOrganizer.exe` có sẵn .NET. Mở file để chạy trực tiếp. Phần [Đóng gói từ mã nguồn](#đóng-gói-từ-mã-nguồn) hướng dẫn cách tạo file này từ tag `v1.0`.

1. Nhấn **Browse** hoặc nhập đường dẫn rồi chọn **Scan Files**. Ứng dụng chỉ quét file ở cấp hiện tại của thư mục.
2. Dùng checkbox, **Select All** hoặc **Clear Selection** để chọn file. Kiểm tra tổng dung lượng và đường dẫn đích dự kiến trong bảng.
3. Nhấn **Organize** và xác nhận. Ứng dụng chỉ di chuyển các file đã chọn, kiểm tra lại xung đột và thêm hậu tố như `(1)` khi tên đã được dùng. Các file lỗi hoặc chưa xử lý có thể được chọn lại.

Ví dụ, `ảnh.jpg` vào `Images/`, `báo cáo.PDF` vào `Documents/` và `bài hát.mp3` vào `Music/`. Quy tắc mặc định còn có `Videos`, `Archives` và `Applications`. File không có phần mở rộng hoặc không khớp quy tắc vào `Others`. Phân loại dựa trên phần mở rộng cuối cùng và bỏ qua khác biệt hoa thường.

## Cancel, Undo và Settings

- **Cancel** yêu cầu dừng trước file tiếp theo. Những file đã chuyển vẫn ở đích. Quét bị hủy sẽ bỏ kết quả chưa hoàn tất.
- **Undo** khôi phục về đường dẫn gốc của lần Organize gần nhất có file chuyển thành công trong phiên hiện tại. Ứng dụng kiểm tra kích thước và thời gian sửa, không tính hash nội dung. File bị thiếu, thay đổi hoặc có đường dẫn gốc đã bị chiếm sẽ được giữ trong danh sách để thử lại. Lịch sử kết thúc khi thoát ứng dụng.
- **Settings** cho phép chỉnh nhóm, thư mục đích và phần mở rộng. **Save** lưu quy tắc vào `%LOCALAPPDATA%\SmartFileOrganizer\settings.json`. **Cancel** bỏ bản nháp. Hãy quét lại sau khi đổi đường dẫn hoặc lưu quy tắc mới.

## Build và kiểm tra

Dự án dùng **C#**, **WinForms**, **.NET 10** và **FontAwesome.Sharp 6.6.0**. Cần Windows và .NET 10 SDK để build. Với Visual Studio 2026, cài workload **.NET desktop development**, mở `SmartFileOrganizer.slnx` và chọn `SmartFileOrganizer` làm startup project.

```powershell
git clone --branch v1.0 https://github.com/htphuc-dev/SmartFileOrganizer.git
cd SmartFileOrganizer
dotnet restore SmartFileOrganizer.slnx -m:1
dotnet build SmartFileOrganizer.slnx -c Release --no-restore -m:1
dotnet run --project SmartFileOrganizer/SmartFileOrganizer.csproj -c Release --no-build
dotnet run --project SmartFileOrganizer.Tests/SmartFileOrganizer.Tests.csproj -c Release --no-build
```

`SmartFileOrganizer.Tests` là bộ kiểm tra chạy qua console, sử dụng file và cấu hình tạm. Mã ứng dụng nằm trong `SmartFileOrganizer/`, với giao diện trong `Forms/` và xử lý file, Undo, cấu hình trong `Services/`.

## Đóng gói từ mã nguồn

```powershell
dotnet publish SmartFileOrganizer/SmartFileOrganizer.csproj -c Release -r win-x64 --self-contained true -m:1 -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:DebugType=None -o artifacts/SmartFileOrganizer-win-x64
```

File đóng gói nằm tại `artifacts/SmartFileOrganizer-win-x64/SmartFileOrganizer.exe`.
