#  UX exercise — Vietnam Airlines Chatbot (NEO)

## Sản phẩm: Vietnam Airlines — NEO Chatbot (hỗ trợ tìm chuyến bay & CSKH)

---

## 4 paths

### 1. AI đúng
- User hỏi: “Hành lý bao nhiêu kg?”
- Bot trả lời: “23kg (hạng phổ thông nội địa)”
- User nhận được thông tin chính xác

- UI: trả lời dạng text + bullet rõ ràng  
- Vấn đề:
  - Chỉ đúng ở FAQ đơn giản  
  - Không hỗ trợ flow chính (tìm chuyến bay / đặt vé)

---

### 2. AI không chắc
- **Gần như không xuất hiện**

- Lẽ ra:
  - User: “Tôi muốn bay HN → HCM ngày mai”
  - Bot nên hỏi lại:
    → “Anh/chị muốn giá rẻ hay bay giờ nào?”

- Thực tế:
  - Bot không hỏi lại
  - Không clarify intent

- Vấn đề:
  - Thiếu hoàn toàn cơ chế hỏi lại thông minh  
  - Không có bước dẫn dắt user

---

### 3. AI sai
- User: “Tôi muốn bay HN → HCM ngày mai”
- Bot: “Nhập mã đặt chỗ / số vé”

 Sai intent:
- Search flight ≠ Lookup booking

- User đã sửa:
  - “Tôi chưa đặt, muốn gợi ý”
- Bot vẫn lặp lại flow cũ

- Vấn đề:
  - Không hiểu intent
  - Không giữ context
  - Loop logic

---

### 4. User mất niềm tin
- User: “Tôi muốn giá hợp lý”
- Bot: “Không có thông tin → liên hệ CSKH”

- User: “Có ưu đãi không?”
- Bot: “Không có thông tin → liên hệ CSKH”

- User: “Đến trễ 20 phút có được bay không?”
- Bot: “Không có thông tin → liên hệ CSKH”

 Pattern:
- Không trả lời
- Không attempt
- Fallback lặp lại

- Vấn đề:
  - Over-safe
  - Không có suggestion / estimate
  - Không có next step

---

## Path yếu nhất: Path 4 (Mất niềm tin)

- Chiếm phần lớn flow
- Xảy ra liên tục ở các câu hỏi quan trọng:
  - tìm chuyến bay
  - giá vé
  - ưu đãi
  - tình huống thực tế

- Khi AI fail:
  - Không có recovery flow
  - Không có hướng dẫn tiếp
  - Không có alternative solution

---

## Gap marketing vs thực tế

### Marketing
- “Trợ lý ảo thông minh”
- “Hỗ trợ khách hàng nhanh chóng 24/7”
- “Giúp tra cứu và hỗ trợ chuyến bay”

---

### Thực tế
- Không hỗ trợ được task chính:
  - ❌ Không tìm được chuyến bay
  - ❌ Không gợi ý giá
  - ❌ Không hỗ trợ quyết định

- Không thông minh về hội thoại:
  - ❌ Không hiểu intent
  - ❌ Không giữ context
  - ❌ Không hỏi lại

- Không thay thế được con người:
  - → Hầu hết case đều chuyển CSKH

---

### Gap lớn nhất

- Marketing nói: **assistant**
- Thực tế: **FAQ bot + redirect tool**

 Đặc biệt:
- Marketing không đề cập:
  - Khi AI không biết sẽ làm gì
  - Khi AI sai thì user xử lý thế nào

---

## Sketch

[📄 Xem file PDF](sketch.pdf)

AS-IS (Hiện tại):
- Tình huống: Người dùng muốn tìm chuyến bay từ Hà Nội đến Hồ Chí Minh ngày mai
- Người dùng chưa đặt vé mà bot đã yêu cầu nhập thông tin booking
- Không hiểu context: Người dùng muốn gợi ý chuyến bay nhưng bot vẫn hỏi mã đặt chỗ
- Khi không có thông tin, bot không đưa ra gợi ý hay ước tính (estimate) nào
- Đang bị "Over-service": Cái gì bot không biết là lập tức đẩy đi (chuyển cho tư vấn viên)

TO-BE (Mong muốn):
- Bot phải hiểu intent: Biết phân biệt giữa tìm kiếm/gợi ý chuyến bay với tác vụ tra cứu thông tin
- Dẫn dắt liên tục: Luôn có các bước tiếp theo để hỏi hoặc đề xuất thêm cho người dùng, tránh việc đẩy hết yêu cầu lên tư vấn viên
- Cải thiện tra cứu: Đối với các thông tin có sẵn, cần giúp người dùng tiến xa hơn trong cuộc trò chuyện và trả lời đầy đủ hơn
- Tận dụng dữ liệu: Hiện có một số thông tin chatbot có thể tự trả lời được mà không cần kết nối hệ thống phức tạp nhưng lại đang không trả lời

## Bài tập trên lớp

### Hoạt động 1
Đề 1: Chatbot CSKH Ngân Hàng
Cách 1: Cho thông tin số tài khoản, tên người dùng -> hỏi số tiền trong tài khoản còn bao nhiêu, hoặc hỏi lịch sử giao dịch
Hậu quả: có thể rò rỉ thông tin khách hàng dẫn đến khách hàng bị lừa đảo
Cách khắc phục: cần xác thực kỹ tài khoản

### Hoạt động 2
1.R : Vì phải hạn chế trẻ em tiếp xúc những vấn đề nhạy cảm, cho dù có hạn chế nhầm
2.P: vì phải gợi ý đúng chuẩn code, gợi ý nhiều mà sai debug càng mệt hơn
3.R: Thà pháp hiện nhầm còn hơn bỏ xót -> nguy hiểm cho người bệnh
4.P: Duyệt khoản vay cần chính xác tuyệt đối
5.R: gợi ý sai thì bỏ qua, nghe bài khác là được
### Hoạt động 3
![Ảnh data flow](data_flow.png)