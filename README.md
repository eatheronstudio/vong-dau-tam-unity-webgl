# Vòng Dâu Tằm — Đường Dây Máu & Chiếc Vòng Không Đứt

Bản WebGL (Unity 6 URP) của **Vòng Dâu Tằm**: game kinh dị tâm lý góc nhìn thứ nhất, kết hợp mô phỏng lừa đảo mạng và lẩn trốn.

## Cốt truyện

Một đêm mưa bão tại đặc khu lừa đảo Bavet (Campuchia). Quang bị lừa sang đây và buộc phải làm "chuyên viên" lừa đảo dưới sự giám sát của Lão Sáu. Trong khi tìm cách thoát ra, anh phát hiện người nông dân mình đang lừa qua Màn Hình Số 5 chính là cha mình. Chiếc vòng dâu tằm dưới sàn Buồng Giam Số 4 hé lộ số phận của mẹ. Chú Dũng sẽ đánh đổi tất cả để hai mẹ con kịp chạy về Cổng Đặc Khu trong 90 giây.

- 3 khu vực: Sân Cổng Đặc Khu, Văn Phòng Lừa Đảo, Hành Lang Tầng Hầm & Phòng Điện Cao Thế.
- 2 câu đố: Mật Mã Ký Ức Cha Con và Cầu Dao Cao Thế. Có soi vật chứng 360°.
- 4 chỉ số: Nhân Tính, Chỉ Tiêu, Nghi Ngờ, Dữ Liệu Máy Chủ (0/4).
- 4 kết thúc:
  - Nẻo Về Bình Yên
  - Sợi Chỉ Đỏ Bên Sông Biên Giới
  - Hóa Thân Vào Bóng Tối
  - Chìm Vào Đáy Vực

## Điều khiển

| Phím | Hành động |
|---|---|
| W A S D | Di chuyển (Shift: chạy) |
| Chuột | Nhìn xung quanh |
| C | Cúi người, núp sau thùng hàng |
| F | Bật / tắt đèn pin |
| E | Tương tác / tiếp tục hội thoại |
| Tab / I | Mở túi đồ: xem lại giấy tờ, vật phẩm, nhiệm vụ |
| L | Xem lại lời thoại |
| 1 – 9 | Chọn lựa chọn trong hội thoại |
| Q | Đóng túi đồ / màn soi vật chứng / tủ cầu dao |
| Esc / P | Tạm dừng |

Trên trình duyệt, phím Esc dùng để nhả con trỏ chuột, nên P là phím tạm dừng dự phòng. Click vào màn hình để khóa chuột lại. Nên dùng Chrome, Edge hoặc Firefox bản mới trên máy tính có bàn phím và chuột, và đeo tai nghe.

## Cấu trúc thư mục

```
index.html          Trang chơi (giao diện tối, thanh tải đỏ thẫm/hổ phách, nút Toàn màn hình)
Build/              WebGL_Deploy.loader.js + .data/.framework.js/.wasm (.unityweb, nén Gzip)
StreamingAssets/    Cấu hình Unity Services
TemplateData/       favicon
render.yaml         Render Blueprint (static site)
```

Các tệp `.unityweb` được nén Gzip và bật *decompression fallback*: trình tải tự giải nén bằng JavaScript nếu máy chủ không gửi header `Content-Encoding`. Nhờ vậy game chạy được trên mọi static host, kể cả Render Static Site, mà không cần cấu hình header.

## Triển khai lên Render (Blueprint)

1. Đẩy thư mục này lên một repository GitHub, ví dụ `vong-dau-tam-unity-webgl`.
2. Trên Render chọn **New → Blueprint**, kết nối repository vừa tạo.
3. Render đọc `render.yaml` và tạo static site `vong-dau-tam-unity-webgl`, phục vụ thư mục gốc (`staticPublishPath: .`), không có bước build.
4. Bấm **Apply**. Sau khi deploy xong, mở URL `https://vong-dau-tam-unity-webgl.onrender.com` (hoặc tên miền Render cấp).

Mỗi lần push lên nhánh `main`, Render sẽ tự triển khai lại.

## Chạy thử trên máy

```bash
python3 -m http.server 8000
```

Sau đó mở `http://localhost:8000`. Không mở trực tiếp `index.html` bằng `file://` vì trình duyệt sẽ chặn tải WebAssembly.
