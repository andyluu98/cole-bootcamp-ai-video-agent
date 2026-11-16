---
name: quy-trinh-video
description: Quy trình tổng chạy bằng một câu lệnh, đi từ thương hiệu, sản phẩm, hook, kịch bản, ảnh, video tới đăng bài. Có 3 điểm duyệt (sau kịch bản, sau ảnh, trước khi đăng), mỗi bước đều gọi agent soát hoặc chấm. Dùng khi người dùng nói "làm trọn một video", "chạy cả quy trình", "từ sản phẩm ra video rồi đăng", hoặc gõ /quy-trinh-video.
---

# Quy trình video một câu lệnh

Skill này không tự làm từng việc. Nó gọi lần lượt các skill đã cài từ buổi 1 tới buổi 5, giống quản đốc cầm danh sách việc: xong khâu nào thì cho người kiểm tra khâu đó, tới điểm duyệt thì đưa chủ dự án xem.

## Câu lệnh mẫu

```
/quy-trinh-video
Làm video cho sản phẩm trong du-lieu/TEN-FILE-SAN-PHAM.md, đăng lên TIKTOK.
```

## Trước khi chạy

1. Kiểm tra đã cài đủ các skill và agent sau, ở trong dự án (`.agents/skills`, `.agents/agents`) hoặc global (`~/.gemini/config/skills`, `~/.gemini/config/agents`); chỉ đọc để kiểm tra, không ghi gì ra ngoài dự án. Kiểm tra thêm MCP `chatgpt-image` đã nối, có `cong-cu/VideoMotion` (buổi 3) và `cong-cu/agent-browser-own-profile` (buổi 4) trong dự án. Thiếu cái nào thì dừng, báo tên cái đang thiếu và buổi học có nó:

| Buổi | Skill | Agent soát, chấm |
|---|---|---|
| 1 | `file-thuong-hieu`, `hook-video-3-giay` | `nguoi-soat` |
| 2 | `kich-ban-video`, `mo-ta-hinh-canh` (tự tạo ở buổi 2) | `nguoi-cham-kich-ban` |
| 3 | `hinh-anh-nhan-vat`, `dung-video` | `nguoi-soat-anh` |
| 4 | `canh-flow`, `agent-browser-own-profile` | `nguoi-cham-video` |
| 5 | `giong-ai-studio`, `dang-bai`, `quy-trinh-video` | `dao-dien` |

2. Hỏi đúng 1 câu nếu câu lệnh chưa nói: "Video cho sản phẩm nào (file trong du-lieu/), đăng lên kênh nào?"
3. Trình bày kế hoạch 7 bước bên dưới, chờ chủ dự án đồng ý rồi mới chạy.
4. Tạo file nhật ký `kich-ban/quy-trinh-<ten-san-pham>.md`. Xong mỗi bước ghi một dòng: giờ, bước, file đã tạo, kết quả soát. Nhờ vậy dừng giữa chừng thì lần sau làm tiếp được từ bước còn dở.

## 7 bước

| Bước | Việc | Gọi skill | Gọi agent | Kết quả |
|---|---|---|---|---|
| 1 | Thương hiệu | đọc `.agents/rules/thuong-hieu.md`; file còn là mẫu mà chủ dự án có thương hiệu riêng thì hỏi có muốn chạy `file-thuong-hieu` không | | đã nắm màu, giọng, điều cấm |
| 2 | Sản phẩm | đọc file sản phẩm trong `du-lieu/` | | thiếu giá, ưu đãi thì hỏi, không bịa |
| 3 | Hook | `hook-video-3-giay` | `nguoi-soat` | `kich-ban/hook-<ten>.md` |
| 4 | Kịch bản | `kich-ban-video` (dùng hook tốt nhất) | `nguoi-cham-kich-ban` | file kịch bản trong `kich-ban/` |
| | **Điểm duyệt 1** | | `dao-dien` tổng hợp | chủ dự án duyệt kịch bản |
| 4b | Mô tả hình | `mo-ta-hinh-canh` | `nguoi-soat` | `kich-ban/mo-ta-hinh-canh-<ten>.md` |
| 5 | Ảnh, nhân vật | `hinh-anh-nhan-vat` (đọc file mô tả hình của bước 4b) | `nguoi-soat-anh` | ảnh trong `anh/` |
| | **Điểm duyệt 2** | | `dao-dien` tổng hợp | chủ dự án duyệt ảnh |
| 5b | Cảnh động (tùy chọn) | `canh-flow`, chỉ khi chủ dự án muốn, hỏi trước mỗi lần tạo | | clip trong `anh/flow/` |
| 6 | Video | `dung-video` | `nguoi-cham-video` | video MP4 trong `video/` |
| 6b | Giọng hay hơn (tùy chọn) | `giong-ai-studio`, chỉ khi chủ dự án muốn | `nguoi-cham-video` | video có giọng AI Studio |
| 7 | Đăng | `dang-bai` | `nguoi-soat` (soát caption) | lệnh đăng dừng ở CẦN XÁC NHẬN |
| | **Điểm duyệt 3** | | `dao-dien` tổng hợp | chủ dự án trả lời "Đồng ý đăng" cho đúng bài |

## Cách chạy từng bước

1. Gọi skill của bước đó, làm đúng theo hướng dẫn trong skill.
2. Xong thì gọi agent soát, chấm của bước đó. Agent báo lỗi thì sửa theo bảng soát, tối đa 2 vòng. Sau 2 vòng vẫn chưa đạt thì dừng, hỏi chủ dự án.
3. Ghi một dòng vào file nhật ký.
4. Sang bước tiếp theo. Bước nào cần dùng kết quả bước trước thì lấy đúng file đã lưu, không viết lại.

## Ba điểm duyệt (bắt buộc dừng)

Tới mỗi điểm duyệt:
1. Gọi agent `dao-dien` đọc kết quả các bước vừa xong và kết quả soát, viết báo cáo ngắn.
2. Đưa báo cáo cho chủ dự án, hỏi: "Bạn duyệt để làm tiếp, hay cần sửa chỗ nào?"
3. Chỉ chạy tiếp khi chủ dự án trả lời rõ là đồng ý. Im lặng, "để xem", "chắc được" đều coi là chưa duyệt.

| Điểm duyệt | Vì sao dừng ở đây |
|---|---|
| 1. Sau kịch bản | Sửa chữ thì rẻ. Kịch bản sai mà đi tiếp thì phải làm lại cả ảnh lẫn video. |
| 2. Sau ảnh | Tạo ảnh tốn lượt dùng ChatGPT. Ảnh lệch nhân vật, sai màu thì sửa trước khi dựng. |
| 3. Trước khi đăng | Bài đăng đi ra ngoài, người khác thấy. Chỉ đăng khi chủ dự án đồng ý đúng bài đó. |

## Dùng lại cho sản phẩm khác

Chỉ cần đổi tên file sản phẩm trong câu lệnh. Thương hiệu, nhân vật, phong cách giữ nguyên nên video thứ hai đồng bộ với video thứ nhất. Sản phẩm thuộc thương hiệu khác thì chạy `file-thuong-hieu` trước.

## Ranh giới

- Không bỏ qua điểm duyệt nào, kể cả khi chủ dự án bảo "chạy một mạch luôn". Có thể rút gọn báo cáo, không bỏ bước hỏi.
- Không đăng khi chủ dự án chưa đồng ý đúng bài đó. Không đăng hàng loạt.
- Không xóa file. Bản cũ chép vào `_backup/` trước khi sửa, theo `AGENTS.md`.
- Khi chạy theo lịch (không có chủ dự án ngồi trước máy): chỉ làm tới Điểm duyệt 1 rồi dừng, ghi nhật ký, chờ chủ dự án vào duyệt.
