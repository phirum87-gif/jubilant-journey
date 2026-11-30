# Quy trình làm video bằng AI từ ảnh/video thô

Shop chỉ cần gửi ảnh và video thô. Claude làm các bước còn lại; bước nào đăng ra ngoài hoặc tốn credit đều chờ shop duyệt.

## Các bước

| # | Việc | Ai làm | Cần duyệt? |
|---|---|---|---|
| 1 | Gửi ảnh/video thô (mỗi mẫu: 3–5 ảnh rõ, nền sạch, đủ góc trước/bên/trong nón, cận tem) | Shop | |
| 2 | Chọn sản phẩm, viết 3 câu móc 3 giây + kịch bản 15–30 giây | Claude | ✅ |
| 3 | Storyboard từng cảnh: hình, chữ trên màn hình, giọng đọc, nhạc | Claude | ✅ |
| 4 | Tạo cảnh AI (Kling: ảnh nón thật → video; bối cảnh kệ nón trong cửa hàng) | Claude | ✅ (tốn credit) |
| 5 | Lồng tiếng (ElevenLabs hoặc giọng chủ shop), ghép phụ đề | Claude | ✅ |
| 6 | Viết caption + hashtag cho từng kênh, đối chiếu bảng giá | Claude | ✅ |
| 7 | Đăng/hẹn giờ: Facebook, YouTube (Claude); TikTok đăng rồi shop mở app công khai + gắn giỏ; Shopee Video shop tự đăng | Claude + Shop | ✅ |
| 8 | Thứ 6 xem lượt xem, đơn → làm thêm video giống video tốt nhất | Claude | |

## Nguyên tắc để video "chân thật" mà không sai sự thật

- Nón trong video là nón thật của shop, giữ đúng màu, kiểu, tem.
- Bối cảnh AI (kệ nón, cửa hàng) chỉ làm nền; không nói "cửa hàng rộng X m²", "hàng ngàn mẫu" nếu không đúng.
- Ưu tiên quay thật cửa hàng Bích Lâm ở Cần Thơ làm cảnh mở đầu, AI dùng cho cảnh cận sản phẩm.
- Bật nhãn "Nội dung do AI tạo".
- Không nói công dụng vượt sự thật (xem danh sách câu cấm trong `kich-ban-video/mau-kich-ban.md`).
- Dùng "Combo 2 nón", không dùng "mua 1 tặng 1".

## Gắn giỏ hàng

| Kênh | Cách gắn |
|---|---|
| TikTok | Trong app TikTok: sửa video → Thêm liên kết → Sản phẩm (Claude chưa gắn được qua API) |
| Shopee Video | Khi đăng trong app Shopee, chọn sản phẩm |
| Facebook | Caption có link Shopee/TikTok Shop + Zalo 0939484086 |
| YouTube Shorts | Mô tả có link Shopee/TikTok Shop + Zalo |
