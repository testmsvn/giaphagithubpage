# Phùng Tộc Gia Phả trên GitHub Pages

Trang GitHub Pages mở Web app Apps Script toàn màn hình. Các thao tác đọc/ghi vẫn chạy trong Apps Script, dùng Google Sheets và Google Drive hiện có. `Index.html` chứa bản giao diện static có lớp API riêng để dùng khi backend được cập nhật.

## Cấu hình lần đầu

1. Triển khai dự án Apps Script đang dùng cùng Google Sheet/Drive dưới dạng Web app. Chọn **Execute as: Me** và quyền truy cập **Anyone**.
2. Sao chép URL Web app kết thúc bằng `/exec`, rồi dán URL vào `config.js`:

   ```js
   window.GIAPHA_GAS_API_URL = "https://script.google.com/macros/s/DEPLOYMENT_ID/exec";
   ```

3. Đẩy các tệp trong kho lên GitHub. Workflow `.github/workflows/pages.yml` tự triển khai nhánh `main` lên GitHub Pages.
4. Trong GitHub, vào **Settings → Pages** và chọn nguồn **GitHub Actions**.

Nếu cập nhật Apps Script bằng `Code.gs` trong kho này, hãy đặt `ADMIN_PIN` mới trong **Project Settings → Script Properties** trước khi tạo deployment version mới (**Deploy → Manage deployments → Edit → New version**). Bản `Code.gs` mới cũng hỗ trợ giao diện static qua API. Trang GitHub Pages vẫn có thể mở Web app trực tiếp mà không cần cập nhật backend.

## Lưu trữ và quyền truy cập

- Thành viên, cấu hình, bài viết, yêu cầu chỉnh sửa và lượt thắp hương vẫn được lưu trong Google Sheets.
- Ảnh góp ý và thư viện ảnh vẫn được lưu trong Google Drive như trước.
- Apps Script phải chạy **as Me** để người truy cập GitHub Pages ghi được bằng quyền của chủ sở hữu.
- Với bản `Code.gs` mới, mã quản trị được đọc từ Script Properties ở Apps Script; không đưa PIN vào repository hoặc `config.js`.
- Workflow chỉ xuất bản `Index.html`, `index.html`, `config.js` và thư mục `public/`; `Code.gs` không nằm trong gói Pages.
- Nếu chưa điền URL trong `config.js`, trang chỉ có thể chạy ở chế độ lưu cục bộ trên trình duyệt.

## Chạy trực tiếp bằng Apps Script

`Index.html` vẫn dùng được qua Web app Apps Script và tiếp tục gọi `google.script.run`. URL trong `config.js` cho trang GitHub Pages biết Web app cần mở.
