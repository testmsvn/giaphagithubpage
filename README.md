# Phùng Tộc Gia Phả trên GitHub Pages

Giao diện chạy dưới dạng static site. Google Apps Script tiếp tục làm backend, đọc/ghi Google Sheets và quản lý ảnh trên Google Drive.

## Cấu hình lần đầu

1. Mở dự án Apps Script đang dùng cùng Google Sheet/Drive và cập nhật `Code.gs` bằng phiên bản trong kho này.
2. Trong Apps Script **Project Settings → Script Properties**, thêm `ADMIN_PIN` và đặt một mã quản trị riêng. Mã cũ từng có trong mã nguồn đã bị lộ nếu repository công khai; hãy chọn mã mới.
3. Chọn **Deploy → New deployment → Web app**. Chọn **Execute as: Me** và quyền truy cập **Anyone**. Cấp quyền Google Sheets và Drive khi được hỏi.
4. Sao chép URL Web app kết thúc bằng `/exec`, rồi dán URL vào `config.js`:

   ```js
   window.GIAPHA_GAS_API_URL = "https://script.google.com/macros/s/DEPLOYMENT_ID/exec";
   ```

5. Đẩy các tệp trong kho lên GitHub. Workflow `.github/workflows/pages.yml` tự triển khai nhánh `main` lên GitHub Pages. Nếu kho dùng nhánh khác, đổi tên nhánh ở `branches` trong workflow.
6. Trong GitHub, vào **Settings → Pages** và chọn nguồn **GitHub Actions**.

Mỗi lần sửa `Code.gs`, hãy tạo deployment version mới trong Apps Script (**Deploy → Manage deployments → Edit → New version**). Nếu chỉ cập nhật giao diện hoặc `config.js`, GitHub Actions tự xuất bản lại khi push.

## Lưu trữ và quyền truy cập

- Thành viên, cấu hình, bài viết, yêu cầu chỉnh sửa và lượt thắp hương vẫn được lưu trong Google Sheets.
- Ảnh góp ý và thư viện ảnh vẫn được lưu trong Google Drive như trước.
- Apps Script phải chạy **as Me** để người truy cập GitHub Pages ghi được bằng quyền của chủ sở hữu.
- Mã quản trị được đọc từ Script Properties ở Apps Script; không đưa PIN vào repository hoặc `config.js`.
- Workflow chỉ xuất bản `Index.html`, `index.html`, `config.js` và thư mục `public/`; `Code.gs` không nằm trong gói Pages.
- Nếu chưa điền URL trong `config.js`, trang chỉ có thể chạy ở chế độ lưu cục bộ trên trình duyệt.

## Chạy trực tiếp bằng Apps Script

`Index.html` vẫn dùng được qua Web app Apps Script và tiếp tục gọi `google.script.run`. URL API trong `config.js` chỉ được dùng khi mở từ GitHub Pages.
