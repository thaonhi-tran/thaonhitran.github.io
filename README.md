# Portfolio Starter (HTML/CSS thuần)

Dự án tối giản để dựng **portfolio cá nhân** và deploy miễn phí bằng **GitHub Pages**.

## 1) Chỉnh nội dung
- Mở `index.html` và thay:
  - `Tên Bạn`, chức danh, mô tả ngắn
  - Email trong nút `Email tôi`
  - Link `cv.pdf` (đặt file CV cùng thư mục)
  - Thông tin từng dự án (tên, mô tả, tech tag, link demo/source)
- Thay ảnh:
  - `images/avatar.jpg`
  - `images/project1.jpg`, `images/project2.jpg`, `images/project3.jpg`

> Mẹo: ảnh ~1200px chiều ngang, dung lượng < 300KB để web tải nhanh.

## 2) Xem thử local
Chỉ cần mở file `index.html` bằng trình duyệt (double-click).

## 3) Deploy với GitHub Pages
1. Tạo tài khoản GitHub (nếu chưa có) và tạo **repo mới** tên `yourusername.github.io` *(đổi yourusername thành tên tài khoản GitHub của bạn)*.
2. Upload toàn bộ file/folder trong dự án này lên repo (kéo‑thả trên GitHub hoặc dùng Git).
3. Vào **Settings → Pages**:
   - *Build and deployment* → **Source: Deploy from branch**
   - **Branch: main** – **/ (root)** → **Save**
4. Sau 1–2 phút, truy cập `https://yourusername.github.io`.

### Cách khác (deploy từ repo thường)
- Bạn cũng có thể để repo tên bất kỳ.
- Vẫn bật **Pages** như trên.
- Nếu không dùng repo đặc biệt `yourusername.github.io`, URL sẽ là:
  `https://yourusername.github.io/<tên-repo>/`

## 4) Gắn domain riêng (tuỳ chọn)
- Mua domain → trỏ DNS bản ghi `CNAME` tới `yourusername.github.io`.
- Trong repo, tạo file `CNAME` chứa duy nhất tên domain của bạn, ví dụ:
  ```
  www.tenban.com
  ```

## 5) Nâng cấp sau này
- Thêm trang `projects.html`, `blog.html`.
- Dùng form liên hệ (Netlify Forms, Formspree).
- Dùng minify ảnh, lazyload, analytics…

Chúc bạn có portfolio xịn! ✨
