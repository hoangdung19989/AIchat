# Hướng dẫn triển khai OnLuyen AI Tutor

Đây là hướng dẫn để bạn đưa ứng dụng này lên mạng Internet để học sinh có thể truy cập và sử dụng.

Chúng tôi khuyến nghị sử dụng **Vercel** vì đây là nền tảng miễn phí, tốc độ cao, hỗ trợ React cực tốt và cho phép cấu hình API Key bảo mật hơn GitHub Pages.

---

## Bước 1: Chuẩn bị mã nguồn (GitHub)

1.  **Tạo Repository:** Truy cập [GitHub](https://github.com) và tạo một kho lưu trữ (Repository) mới. Đặt tên tùy ý (ví dụ: `onluyen-ai`).
2.  **Đẩy code lên:** Mở terminal tại thư mục dự án trên máy tính của bạn và chạy các lệnh sau:
    ```bash
    git init
    git add .
    git commit -m "Initial commit"
    git branch -M main
    git remote add origin <ĐƯỜNG_LINK_GITHUB_CUA_BAN>
    git push -u origin main
    ```

## Bước 2: Triển khai lên Vercel

1.  **Đăng ký:** Truy cập [Vercel.com](https://vercel.com) và đăng nhập bằng tài khoản GitHub của bạn.
2.  **Tạo dự án mới:**
    *   Bấm nút **"Add New..."** > **"Project"**.
    *   Trong danh sách "Import Git Repository", tìm dự án `onluyen-ai` bạn vừa tạo và bấm **Import**.
3.  **Cấu hình (Quan trọng):**
    *   Tại trang cấu hình (Configure Project), tìm mục **Environment Variables** (Biến môi trường).
    *   Điền thông tin sau để kết nối với Gemini AI:
        *   **Key:** `API_KEY` (hoặc `VITE_API_KEY` / `REACT_APP_API_KEY` tùy vào cấu hình build tool của bạn, mặc định code này dùng `process.env.API_KEY` nên ta đặt là `API_KEY` nhưng cần đảm bảo bundler expose nó).
            *   *Lưu ý:* Nếu dùng Vite mặc định, bạn có thể cần đổi tên biến trong code thành `import.meta.env.VITE_API_KEY` và đặt tên biến trên Vercel là `VITE_API_KEY`.
            *   *Cách đơn giản nhất:* Trên Vercel, cứ đặt tên là `API_KEY` và dán mã của bạn vào.
        *   **Value:** Dán mã khóa API lấy từ Google AI Studio.
    *   Bấm **Add**.
4.  **Triển khai:** Bấm nút **Deploy**.
5.  **Hoàn tất:** Chờ khoảng 1 phút. Khi màn hình chúc mừng hiện ra, bấm vào hình ảnh giao diện để đến trang web chính thức.

## Bước 3: Bảo mật API Key

Vì ứng dụng chạy trực tiếp trên trình duyệt (Client-side), bạn cần giới hạn tên miền để tránh bị người khác sử dụng trộm API Key.

1.  Truy cập [Google Cloud Console Credentials](https://console.cloud.google.com/apis/credentials).
2.  Chọn API Key bạn đang sử dụng.
3.  Tại mục **Application restrictions**, chọn **Websites**.
4.  Tại mục **Website restrictions**, thêm đường dẫn trang web Vercel của bạn vào (Ví dụ: `https://onluyen-ai.vercel.app/*`).
5.  Bấm **Save**.

Bây giờ, bạn có thể copy đường link (VD: `https://onluyen-ai.vercel.app`) và gửi cho học sinh để bắt đầu học tập!
