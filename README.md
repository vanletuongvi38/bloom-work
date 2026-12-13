# Bloomwork

Hòn đảo làm việc chibi 3D: mỗi ngôi nhà là một không gian làm việc, đảo nở hoa dần theo công sức của bạn.
Mỗi nhà có việc cần làm, trang ghi chú, đoạn trích, link, flashcard, âm thanh nền và Pomodoro.

## Đưa lên GitHub Pages

```bash
cd bloomwork
git init
git add .
git commit -m "Bloomwork"
git branch -M main
git remote add origin https://github.com/<tên-bạn>/bloomwork.git
git push -u origin main
```

Sau đó vào **Settings → Pages**, chọn Source: **Deploy from a branch**, Branch: **main** / **(root)**, rồi bấm Save.
Khoảng 1 phút sau, đảo có ở `https://<tên-bạn>.github.io/bloomwork/`.

## Đồng bộ dữ liệu giữa các máy (Supabase)

1. Tạo project miễn phí ở supabase.com.
2. Mở **SQL Editor**, dán nội dung `setup.sql`, bấm **Run**.
3. Vào **Project Settings → API**, chép **Project URL** và **anon public key**.
4. Mở đảo, bấm nút **Đồng bộ** dưới tiêu đề, dán hai giá trị trên, nhập email và mật khẩu, bấm **Tạo tài khoản** (lần đầu) hoặc **Đăng nhập**.
5. Tùy chọn: **Authentication → Sign In / Providers → Email**, tắt *Confirm email* để khỏi xác nhận qua thư. Sau khi đã tạo tài khoản, tắt luôn *Allow new users to sign up* để không ai khác tạo được tài khoản trên kho của bạn.

Muốn khỏi dán lại trên mỗi máy: mở `index.html`, tìm dòng `const CLOUD_CFG={url:'',key:''}` và điền URL cùng anon key vào. Anon key được phép công khai; dữ liệu vẫn được bảo vệ bằng đăng nhập và Row Level Security trong `setup.sql`.

Chưa nối Supabase thì dữ liệu lưu trong trình duyệt của từng máy.

## Cài lên điện thoại như app

Sau khi đảo đã lên GitHub Pages (link `https://...github.io/...`):

- **Android (Chrome):** mở link → menu ⋮ → **Cài đặt ứng dụng** (hoặc **Thêm vào màn hình chính**).
- **iPhone/iPad (Safari):** mở link → nút **Chia sẻ** → **Thêm vào MH chính**.
- **Máy tính (Chrome/Edge):** bấm biểu tượng cài đặt ở cuối thanh địa chỉ.

App có icon riêng, mở toàn màn hình, và vẫn mở được khi mất mạng (dữ liệu đồng bộ lại khi có mạng nếu bạn dùng Supabase).
Khi bạn đẩy bản mới lên GitHub, mở app một lần khi có mạng là app tự cập nhật.
