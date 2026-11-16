---
name: dang-bai
description: Viết caption và hashtag theo file thương hiệu cho một video đã duyệt, gắn nhãn nội dung AI, rồi dùng bộ công cụ agent-browser-own-profile đăng lên TikTok, Instagram hoặc Facebook bằng tài khoản đã đăng nhập của chủ dự án. Lệnh đăng luôn dừng trước nút Đăng, chỉ đăng khi chủ dự án đồng ý trong khung chat. Đăng từng bài, không hàng loạt. Dùng khi người dùng nói "đăng bài", "đăng video", "đăng TikTok", "đăng Instagram", "đăng Facebook", hoặc gõ /dang-bai.
---

# Đăng bài có duyệt

Agent chuẩn bị mọi thứ tới sát nút Đăng, dừng lại cho chủ dự án duyệt. **Chỉ đăng khi chủ dự án đồng ý rõ ràng cho đúng bài đó.** Giống nhân viên soạn sẵn thư, sếp đọc xong gật đầu thì mới gửi.

## Trước khi làm

1. Đọc `.agents/rules/thuong-hieu.md`: tên thương hiệu, giọng văn, điều cấm, quy tắc gắn nhãn AI.
2. Đọc thông tin sản phẩm trong `du-lieu/` và kịch bản của video trong `kich-ban/`.
3. Hỏi đúng 1 câu nếu chưa rõ: "Bạn đăng video nào (file trong thư mục video/), lên kênh nào: TikTok, Instagram hay Facebook?"
4. Kiểm tra file video có thật trong `video/`. Không có thì dừng, báo chủ dự án.
5. Kiểm tra bộ công cụ: có file `cong-cu/agent-browser-own-profile/run.bat` (macOS: `run.sh`) và skill `.agents/skills/agent-browser-own-profile/SKILL.md`. Thiếu thì dừng, nhắc chủ dự án làm phần 1 của buổi 4 (cài Agent Browser).
6. Nhắc một lần: "Nên đăng thử trên tài khoản phụ trước khi đăng lên tài khoản chính."

## Bước 1. Viết caption và hashtag

1. Viết 2 phương án caption, mỗi phương án:
   - Dòng đầu là hook (lấy từ kịch bản), tối đa 12 chữ.
   - 2 tới 3 câu ngắn nói lợi ích, đúng giọng văn thương hiệu.
   - Một lời kêu gọi hành động (ví dụ: "Nhắn Mây Núi để đặt").
   - Dòng cuối: `Nội dung có sử dụng AI`.
2. Hashtag: 3 tới 5 cái, gồm tên thương hiệu, tên sản phẩm, 1 tới 2 hashtag chủ đề. Không dùng hashtag không liên quan để câu lượt xem.
3. Quy tắc:
   - Chỉ dùng giá, ưu đãi, con số có trong file sản phẩm. Không bịa lời khen, giải thưởng.
   - Không dùng từ bị cấm trong file thương hiệu.
4. Gọi agent `nguoi-soat` soát 2 phương án. Sửa theo bảng soát.
5. Lưu vào `kich-ban/dang-bai-<ten-san-pham>.md`. File trùng tên thì chép bản cũ vào `_backup/` trước.
6. **Duyệt caption:** cho chủ dự án xem 2 phương án, hỏi chọn phương án nào. Chưa chọn thì không làm tiếp.

## Bước 2. Chạy lệnh đăng, dừng trước nút Đăng

Dùng skill `agent-browser-own-profile`. Lệnh chạy bằng `cong-cu\agent-browser-own-profile\run.bat` (macOS: `cong-cu/agent-browser-own-profile/run.sh`). Đường dẫn file luôn là **đường dẫn tuyệt đối**. Mỗi lần một bài, một kênh.

| Kênh | Lệnh (lần đầu, KHÔNG có `--yes`) |
|---|---|
| TikTok | `tiktok-post --video "<đường dẫn tuyệt đối file .mp4>" --caption "<caption đã duyệt>"` |
| Instagram | `instagram-post --media "<đường dẫn tuyệt đối file .mp4 hoặc ảnh>" --caption "<caption đã duyệt>"` |
| Facebook | `facebook-post --text "<caption đã duyệt>" --image "<đường dẫn tuyệt đối ảnh poster trong anh/>"` |

1. Nói rõ cho chủ dự án lệnh sắp chạy làm gì, chờ cho phép chạy lệnh Terminal.
2. Lệnh báo "Trang yêu cầu đăng nhập": chạy `ab close`, rồi `login --site <tiktok-studio | instagram | facebook> --no-wait`. Báo chủ dự án tự đăng nhập trong cửa sổ Chrome vừa mở, **đóng hẳn cửa sổ đó** rồi báo lại. Không gõ, không đọc mật khẩu. Xong thì chạy lại lệnh đăng.
3. Lệnh đi tới nút Đăng, in "CẦN XÁC NHẬN" và **không bấm**. Đó là điểm dừng đúng.
4. Gặp "DỪNG: Trang đang hỏi xác minh" (captcha): dừng ngay, báo chủ dự án. Không tìm cách vượt qua.
5. Lỗi khác: đọc file nhật ký ở dòng "Nhật ký: ..." cuối lệnh trước khi đoán nguyên nhân.

Facebook: công cụ đăng bài chữ kèm một ảnh (poster làm ở buổi 3). Muốn đăng video, Reels lên Facebook thì báo chủ dự án tự đăng trên Meta Business Suite với caption đã duyệt, hoặc thử `/browser` của Antigravity.

## Bước 3. Điểm duyệt trước khi đăng

Báo chủ dự án bảng sau, rồi chờ:

| Mục | Nội dung |
|---|---|
| Kênh, tài khoản | ví dụ TikTok, tài khoản phụ |
| File | đường dẫn trong `video/` hoặc `anh/` |
| Caption | nguyên văn |
| Nhãn AI | caption có dòng `Nội dung có sử dụng AI`; nhắc chủ dự án bật thêm nhãn nội dung AI của nền tảng sau khi đăng nếu cần |

Câu chốt: "Bạn đồng ý đăng đúng bài này lên <kênh> không? Trả lời **Đồng ý đăng** thì tôi đăng. Muốn sửa gì thì nói tôi."

- Chủ dự án trả lời đồng ý rõ ràng: chạy lại **đúng lệnh ở Bước 2**, thêm `--yes`. Không đổi caption, không đổi file.
- Trả lời chưa rõ ("ừ", "chắc được") thì hỏi lại. Không dùng một lần đồng ý cho bài khác, kênh khác.

## Bước 4. Sau khi đăng

1. Hỏi chủ dự án link bài đăng (hoặc mở trang quản lý bài của kênh để lấy). Ghi vào cuối file `kich-ban/dang-bai-<ten-san-pham>.md`: ngày giờ, kênh, link.
2. Muốn đăng thêm kênh khác thì quay lại Bước 2 cho kênh đó. Mỗi kênh một lần duyệt riêng.

## Ranh giới

- Không tự thêm `--yes` khi chủ dự án chưa đồng ý đúng bài đó, kể cả khi được bảo "cứ đăng hết đi".
- Không đăng hàng loạt, không lên lịch nhiều bài một lúc, không like, comment, theo dõi tài khoản khác.
- Không lưu mật khẩu, cookie, mã đăng nhập vào file hay khung chat. Không chép hồ sơ Chrome của công cụ vào dự án.
- Không đăng video chưa qua `nguoi-cham-video` (buổi 4).
