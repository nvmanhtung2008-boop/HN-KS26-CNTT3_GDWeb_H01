# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 02
- **Họ tên:**Nguyễn Văn Mạnh Tùng
- **Lớp:**HN-KS26-CNTT3
- **Link repository:**https://github.com/nvmanhtung2008-boop/HN-KS26-CNTT3_GDWeb_H01.git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://share.gemini.google/0Ff27ABgxoRo

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file luami/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 |Dòng 3–4: width: 100%; height: 300px; (trong img) | Ở mọi bề rộng (390px, 768px, 1280px), ảnh bị ép cứng chiều cao 300px nên bị kéo giãn, méo sai tỷ lệ gốc.| Đổi thành max-width: 100%; height: auto; để ảnh tự co giãn và giữ đúng tỷ lệ.|
| 2 | Dòng 18: @media (min-width: 768)| Ở bề rộng từ 768px trở lên, media query sai cú pháp (thiếu đơn vị px) nên trình duyệt bỏ qua: header vẫn xếp dọc và màn 768px vẫn chỉ hiện 1 thẻ/hàng.|Thêm đơn vị px thành @media (min-width: 768px). |
| 3 | Dòng 12–27: đặt @media (min-width: 1024px) trước @media (min-width: 768px)|Ở bề rộng từ 1024px trở lên (như 1280px), khối 768px viết sau ghi đè flex-basis của khối 1024px, khiến trang chỉ hiện 2 thẻ/hàng thay vì 3 thẻ/hàng. | Đảo thứ tự tăng dần theo mobile-first: đặt @media (min-width: 768px) trước, rồi mới đến @media (min-width: 1024px).   |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1| 351px| Không|
| 768px | 2|333.6px |Không |
| 1280px | 3|368px | Không|

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Không có sai lệch; số thẻ mỗi hàng (1 / 2 / 3) đạt yêu cầu, chiều rộng thẻ khớp với container và không bị cuộn ngang ở cả 3 kích thước màn hình.