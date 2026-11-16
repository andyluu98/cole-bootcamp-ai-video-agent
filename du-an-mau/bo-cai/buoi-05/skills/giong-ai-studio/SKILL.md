---
name: giong-ai-studio
description: Dùng Agent Browser (bộ công cụ agent-browser-own-profile) mở trang tạo giọng của Google AI Studio trên Chrome đã đăng nhập của chủ dự án, dán lời đọc từ kịch bản, chọn giọng và cách đọc, tạo giọng hay hơn để thay giọng VieNeu trong video VideoMotion đã dựng. Hỏi trước mỗi lần bấm tạo. Dùng khi người dùng nói "làm giọng AI Studio", "giọng hay hơn", "đổi giọng video", "lồng tiếng lại", hoặc gõ /giong-ai-studio.
---

# Làm lại giọng đọc bằng Google AI Studio

Video dựng bằng VideoMotion ở buổi 3 có giọng VieNeu chạy trên máy. Skill này tạo giọng mới trên trang tạo giọng của Google AI Studio (đọc tự nhiên, có cảm xúc), rồi nhờ `dung-video` thay giọng và căn lại phụ đề.

## 0. Kiểm tra trước khi làm

1. Có bộ công cụ `cong-cu/agent-browser-own-profile/run.bat` (macOS: `run.sh`). Thiếu thì dừng, nhắc chủ dự án làm phần cài Agent Browser của buổi 4.
2. Hỏi đúng 1 câu nếu chưa rõ: "Làm lại giọng cho video nào (thư mục video/<slug>/)?"
3. Đọc `video/<slug>/script.json` (lời đọc từng cảnh, VideoMotion tạo ở buổi 3). Không có thì lấy lời thoại trong kịch bản ở `kich-ban/`.
4. Đọc `.agents/rules/thuong-hieu.md`: giọng văn, đối tượng khách hàng, để chọn cách đọc.

## 1. Chuẩn bị lời đọc, chờ duyệt

1. Ghép lời đọc thành một đoạn, giữ **đúng nguyên văn** lời thoại, mỗi cảnh một dòng. Không thêm ý, không bịa số liệu.
2. Đề xuất cách đọc một câu, ví dụ: "Giọng nữ miền Nam, ấm, hào hứng vừa phải, tốc độ hơi nhanh".
3. Lưu vào `kich-ban/loi-doc-ai-studio-<slug>.md` (trùng tên thì chép bản cũ vào `_backup/`). Cho chủ dự án xem, **chờ đồng ý**.

## 2. Tạo giọng trên AI Studio bằng Agent Browser

Lệnh chạy bằng `cong-cu\agent-browser-own-profile\run.bat` (gọi tắt là RUN). Nói rõ lệnh làm gì trước khi xin chạy.

1. `RUN check --site aistudio`. Báo "Trang yêu cầu đăng nhập": chạy `RUN ab close`, rồi `RUN login --site aistudio --no-wait`, nhờ chủ dự án tự đăng nhập tài khoản Google trong cửa sổ vừa mở, **đóng hẳn cửa sổ** rồi báo lại.
2. Đi từng bước bằng `ab`:
   - `RUN ab open https://aistudio.google.com/generate-speech`
   - `RUN ab snapshot -i` xem các ô, nút (mã `@eN`).
   - Dán cách đọc vào ô hướng dẫn phong cách (nếu có) và lời đọc vào ô văn bản: `RUN ab fill @eN "<nội dung>"`.
   - Chọn giọng đọc theo ý chủ dự án (trang có danh sách giọng mẫu, nghe thử được).
3. **Dừng trước nút chạy** (Run, Generate). Báo chủ dự án nội dung và giọng đã chọn. Bấm khi chủ dự án đồng ý.
4. Nghe thử trên cửa sổ Chrome cùng chủ dự án. Chưa ưng thì sửa cách đọc hoặc đổi giọng rồi tạo lại, mỗi lần đều hỏi.
5. Gặp captcha, xác minh, hết lượt dùng: dừng, báo chủ dự án. Không vượt qua.

## 3. Lấy file giọng về dự án

1. Bấm tải về file âm thanh. File về thư mục Downloads của máy, ngoài dự án: nhờ chủ dự án kéo vào `du-lieu/giong/` và đặt tên `giong-ai-studio-<slug>.wav` (giữ đuôi gốc nếu không phải .wav). Không tự đọc, ghi thư mục Downloads.
2. Kiểm tra file có thật trong `du-lieu/giong/`.

## 4. Thay giọng trong video

Gọi `/dung-video` với yêu cầu: "Thay giọng của video/<slug> bằng file du-lieu/giong/giong-ai-studio-<slug>.wav, căn lại mốc cảnh và phụ đề theo giọng mới, giữ giọng cũ trong _backup/, xuất bản mới". Sau đó gọi agent `nguoi-cham-video` chấm lại tiêu chí phụ đề và âm lượng.

## Ranh giới

- Lời đọc giữ đúng nguyên văn kịch bản đã duyệt.
- Không dùng giọng giả người thật (ca sĩ, người nổi tiếng, người quen) khi chưa được đồng ý.
- Giọng tạo bằng AI: bật nhãn nội dung AI khi đăng.
- Điều khoản dùng giọng cho quảng cáo thương mại theo điều khoản của Google AI Studio tại thời điểm dùng; chủ dự án tự đọc và chịu trách nhiệm.
- Không lưu mật khẩu, cookie vào file hay khung chat.
