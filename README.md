# Hệ thống Thi & Ôn tập Trực tuyến — PXVH NMNĐ Vĩnh Tân 4

Gói triển khai bảo mật **AES-256-GCM + PBKDF2-SHA256 (250.000 vòng)** cho phép đưa lên **GitHub Pages công khai** mà hoàn toàn không lộ ngân hàng 3.819 câu hỏi nội bộ.

## 1. Thành phần trong gói
- `index.html`: Ứng dụng web thi & ôn tập hoàn chỉnh (không chứa bất kỳ câu hỏi nào dạng văn bản gốc).
- `data.enc`: Toàn bộ **3.819 câu hỏi** (21 chuyên đề từ 4 file Excel gốc) đã được mã hóa AES-256-GCM.

## 2. Mật khẩu mặc định
- Mật khẩu mở khóa mặc định: **`PXVH@VT4#2026`**
- Đồng nghiệp chỉ cần nhập mật khẩu **1 lần duy nhất** trên thiết bị; hệ thống tự giải mã trên trình duyệt và lưu vào IndexedDB cho các lần sau.

## 3. Cách đưa lên GitHub Pages (2 phút)
1. Tạo 1 repository mới trên GitHub (để Public).
2. Tải lên đúng 2 tệp: `index.html` và `data.enc` vào thư mục gốc của repository.
3. Vào **Settings → Pages → Build and deployment → Branch: `main` / `(root)` → Save**.
4. Đợi khoảng 1 phút để nhận link web `https://<ten-github>.github.io/<ten-repo>/` và gửi kèm mật khẩu vào nhóm nội bộ.

## 4. Cách đổi mật khẩu hoặc cập nhật câu hỏi sau này
1. Mở trang web đã triển khai, vào tab **🔐 Quản trị & Mã hóa**.
2. (Tùy chọn) Kéo thả file Excel `.xlsx` mới nếu có bổ sung câu hỏi (ví dụ sheet Hydro - MNK).
3. Nhập mật khẩu mới → bấm **Mã hóa & Tải file data.enc**.
4. Thay thế tệp `data.enc` cũ trên GitHub bằng tệp vừa tải về.
