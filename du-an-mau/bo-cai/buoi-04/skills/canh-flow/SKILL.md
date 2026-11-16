---
name: canh-flow
description: Dùng Agent Browser (bộ công cụ agent-browser-own-profile) điều khiển Google Flow trên Chrome đã đăng nhập của chủ dự án, nạp cặp ảnh đầu cảnh và cuối cảnh làm ở buổi 3, dán mô tả chuyển động, tạo clip cảnh nhân vật cử động, để ráp vào video. Hỏi trước mỗi lần bấm tạo vì tốn lượt. Dùng khi người dùng nói "làm cảnh Flow", "cho nhân vật cử động", "tạo clip từ ảnh", "dùng Flow", hoặc gõ /canh-flow. Không dùng để dựng cả video (việc đó của dung-video).
---

# Cảnh nhân vật cử động bằng Google Flow

Google Flow nhận **ảnh đầu cảnh** và **ảnh cuối cảnh**, tự tạo chuyển động ở giữa thành một clip ngắn. Skill này để Agent Browser làm thay phần bấm, chọn, dán trên trang Flow; chủ dự án duyệt mô tả trước khi tạo và duyệt clip sau khi tạo.

## 0. Kiểm tra trước khi làm

1. Có bộ công cụ `cong-cu/agent-browser-own-profile/run.bat` (macOS: `run.sh`) và skill `.agents/skills/agent-browser-own-profile/SKILL.md`. Thiếu thì dừng, nhắc chủ dự án làm phần cài Agent Browser của buổi 4.
2. Đọc `anh/danh-sach-anh.md`: lấy các cặp `anh/canh/canh-NN-dau.png`, `canh-NN-cuoi.png` đã duyệt.
3. Đọc kịch bản trong `kich-ban/` và phiếu nhân vật `anh/nhan-vat/phieu-nhan-vat.md`: hành động, chuyển động máy quay, thời lượng của từng cảnh.
4. Hỏi đúng 1 câu nếu chưa rõ: "Làm cảnh Flow cho cảnh nào?" Mặc định chỉ làm cảnh có người cử động (thường là cảnh mở đầu), không làm mọi cảnh.

## 1. Viết mô tả chuyển động, chờ duyệt

Mỗi cảnh một mô tả ngắn, tiếng Anh hoặc tiếng Việt, gồm:

- Hành động của nhân vật, lấy từ kịch bản (ví dụ: cầm ly cà phê lên, ngửi hương, mỉm cười).
- Chuyển động máy quay, lấy từ cột chuyển động máy của kịch bản.
- Câu giữ nguyên: giữ khuôn mặt, trang phục, ánh sáng như ảnh gốc; không thêm chữ, không thêm logo; khung dọc 9:16.

Lưu vào `kich-ban/mo-ta-flow-<ten-san-pham>.md`, file trùng tên thì chép bản cũ vào `_backup/` trước. Cho chủ dự án xem, **chờ đồng ý** rồi mới mở Flow.

## 2. Mở Flow bằng Agent Browser

Lệnh chạy bằng `cong-cu\agent-browser-own-profile\run.bat` (gọi tắt là RUN). Nói rõ lệnh làm gì trước khi xin chạy.

1. `RUN check --site flow`. Báo "Trang yêu cầu đăng nhập": chạy `RUN ab close`, rồi `RUN login --site flow --no-wait`, nhờ chủ dự án tự đăng nhập tài khoản Google trong cửa sổ Chrome vừa mở, **đóng hẳn cửa sổ** rồi báo lại.
2. Flow chưa có lệnh dựng sẵn, nên đi từng bước bằng `ab` trên cùng hồ sơ Chrome:
   - `RUN ab open https://flow.google.com/`
   - `RUN ab snapshot -i` để xem các nút, ô nhập (mỗi cái có mã `@eN`).
   - Tạo dự án mới hoặc mở dự án có sẵn theo ý chủ dự án; chọn chế độ tạo video từ khung hình (frames to video, tên trên trang có thể khác).
   - Nạp ảnh: tìm ô chọn file, `RUN ab upload @eN "<đường dẫn tuyệt đối ảnh đầu cảnh>"`, làm tương tự cho ảnh cuối cảnh.
   - Dán mô tả đã duyệt: `RUN ab fill @eN "<mô tả>"`.
   - Chọn khung dọc 9:16 nếu trang có tùy chọn.
   - Sau mỗi thao tác chạy lại `RUN ab snapshot -i` để chắc trang đã đổi đúng.
3. **Dừng trước nút tạo** (Generate, Tạo, mũi tên gửi). Báo chủ dự án: cảnh nào, ảnh nào, mô tả nào, tốn một lượt tạo theo gói tài khoản. Chỉ bấm khi chủ dự án đồng ý cho đúng cảnh đó.
4. Gặp captcha, xác minh, thông báo hết lượt hay yêu cầu nâng cấp gói: dừng, báo chủ dự án. Không tìm cách vượt qua, không bấm nâng cấp, không nhập thông tin thanh toán.

## 3. Lấy clip về dự án

1. Chờ Flow tạo xong (thường vài phút); `RUN ab snapshot -i` để xem kết quả. Cho chủ dự án xem trên cửa sổ Chrome, chọn bản ưng nhất.
2. Bấm tải về bản đã chọn. File thường nằm trong thư mục Downloads của máy, ngoài dự án: nhờ chủ dự án kéo file vào `anh/flow/` và đặt tên `canh-NN.mp4` (NN là số cảnh hai chữ số). Không tự đọc, ghi thư mục Downloads.
3. Ghi vào cuối `anh/danh-sach-anh.md`: cảnh, file clip, mô tả đã dùng, ngày tạo, trạng thái "đã duyệt" khi chủ dự án duyệt.

## 4. Ráp vào video

Báo chủ dự án bước tiếp: gõ `/dung-video` để dựng lại video. Skill `dung-video` tự dùng `anh/flow/canh-NN.mp4` làm hình chính cho cảnh có clip, các cảnh khác vẫn dùng ảnh.

## Ranh giới

- Nhân vật là người hư cấu đã khóa ở buổi 3. Không đưa ảnh người thật chưa được đồng ý, không yêu cầu "giống người nổi tiếng".
- Mỗi lần bấm tạo phải có đồng ý của chủ dự án; không tạo hàng loạt.
- Clip tạo bằng AI phải gắn nhãn nội dung AI khi đăng.
- Không lưu mật khẩu, cookie vào file hay khung chat. Không chép hồ sơ Chrome của công cụ vào dự án.
- Tên nút, tên chế độ trên Flow thay đổi theo bản cập nhật: luôn đọc `ab snapshot -i` trước khi bấm, không bấm theo trí nhớ.
