# Hướng dẫn trang web LUMEN 3D (GitHub Pages)

## Các file trong kho
- `index.html` – giao diện trang web (không cần sửa)
- `data/san-pham.json` – toàn bộ sản phẩm và thông tin shop
- `anh/` – ảnh sản phẩm
- `logo.png`, `anh-bia.png` – logo và ảnh xem trước khi chia sẻ link

## Đưa trang lên lần đầu (làm 1 lần)
1. Vào github.com, đăng nhập, bấm **+** → **New repository**.
2. Tên kho: `lumen3d`, chọn **Public**, bấm **Create repository**.
3. Bấm **uploading an existing file**, kéo thả TẤT CẢ file và thư mục trong gói này (giữ nguyên thư mục `data` và `anh`), bấm **Commit changes**.
4. Vào **Settings → Pages**. Ở "Branch" chọn `main` và `/ (root)`, bấm **Save**.
5. Đợi 1–2 phút, trang sẽ ở: `https://<tên-tài-khoản>.github.io/lumen3d/`

## Tạo mã truy cập để chỉnh sửa (làm 1 lần)
1. Vào https://github.com/settings/personal-access-tokens/new
2. Đặt tên: `LUMEN 3D web`, thời hạn: 1 năm (hết hạn thì tạo lại).
3. **Repository access** → **Only select repositories** → chọn `lumen3d`.
4. **Permissions** → **Contents** → **Read and write**.
5. Bấm **Generate token**, chép mã (bắt đầu bằng `github_pat_...`). Không gửi mã này cho ai.

## Chỉnh sửa sản phẩm hằng ngày
1. Mở trang web, kéo xuống cuối bấm **Quản lý** (hoặc thêm `#quan-ly` vào cuối link).
2. Lần đầu: điền tài khoản GitHub, tên kho `lumen3d`, dán mã truy cập → **Vào chỉnh sửa**. Máy sẽ nhớ cho lần sau.
3. Thanh chỉnh sửa hiện ở dưới màn hình:
   - **+ Sản phẩm**: thêm sản phẩm mới, chọn ảnh từ máy/điện thoại (ảnh được tự thu nhỏ và tải lên ngay).
   - Trên mỗi sản phẩm: **Sửa**, **↑ ↓** để đổi thứ tự.
   - Trong khung Sửa: đổi tên, giá, kích thước, mô tả, link Shopee riêng, tick **Nổi bật** hoặc **Ẩn khỏi trang**, hoặc **Xoá sản phẩm**.
   - **Thông tin shop**: tiêu đề, câu giới thiệu, link Shopee, Facebook, số Zalo, điện thoại, email. Bỏ tick "sản phẩm mẫu" khi đã có hàng thật.
4. Bấm **Lưu lên web**. Khoảng 1–2 phút sau khách tải lại trang sẽ thấy bản mới.
5. Sửa nhầm chưa lưu thì bấm **Bỏ thay đổi**. Đã lưu rồi vẫn khôi phục được: vào kho trên GitHub → file `data/san-pham.json` → **History** để xem và lấy lại bản cũ.

## Gắn tên miền riêng (khi đã mua, ví dụ lumen3d.vn)
1. Trong **Settings → Pages → Custom domain** gõ `lumen3d.vn`, bấm **Save**.
2. Ở trang quản lý tên miền (Mắt Bão, PA Việt Nam, Tenten…), thêm bản ghi:
   - 4 bản ghi **A** cho `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - 1 bản ghi **CNAME** cho `www` trỏ về `<tên-tài-khoản>.github.io`
3. Đợi vài giờ, quay lại **Settings → Pages** tick **Enforce HTTPS**.

## Lưu ý
- Đăng nhập Quản lý chỉ trên máy của mình. Dùng máy lạ thì bấm **Quản lý → Đăng xuất** khi xong.
- Ảnh đẹp nhất: dọc 4:5, nền sáng, sản phẩm ở giữa.
