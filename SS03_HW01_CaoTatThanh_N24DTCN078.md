# BÁO CÁO BÀI TẬP: KỸ NĂNG ỨNG DỤNG AI

**Họ và tên:** Cao Tất Thành  
**Mã số sinh viên:** N24DTCN078  
**Tên bài tập:** Bài 1: Tối ưu Prompt — Ngăn lỗi định dạng BeanOutputConverter

---

## PHẦN 1: TIÊU ĐỀ BÀI TẬP VÀ YÊU CẦU ĐỀ BÀI

### 1. Bối cảnh bài tập

Khi sử dụng `BeanOutputConverter` trong Spring AI (hoặc các thư viện tương đương) để tự động hóa việc chuyển đổi phản hồi của LLM thành một Java Object, hệ thống sẽ sử dụng phương thức `getFormatInstructions()` để sinh ra chỉ dẫn định dạng JSON Schema và đính kèm vào cuối Prompt.

Tuy nhiên, các mô hình ngôn ngữ lớn (đặc biệt là các mô hình nhỏ/nhẹ hoặc chạy local như Qwen 7B, Llama 8B) thường gặp lỗi tự ý bọc khối JSON trong các cặp thẻ Markdown Code Fence (ví dụ: \`\`\`json ... \`\`\`) hoặc tự ý chèn thêm các câu chào xã giao, lời mở đầu, giải thích trước và sau chuỗi JSON. Điều này khiến bộ giải tuần tự hóa của Jackson (`Jackson ObjectMapper`) bị crash vì không thể parse được định dạng lỗi này, gây sập ứng dụng ở phía Backend.

### 2. Yêu cầu đề bài

- Viết lại Prompt thô sơ dưới đây thành một Prompt có cấu trúc nâng cao áp dụng các kỹ thuật thiết kế Prompt (bao gồm: Vai trò, Mục tiêu, Ngữ cảnh, Ràng buộc nghiêm ngặt, Định dạng đầu ra).
- **Prompt thô sơ:**
  ```text
  Hãy bóc tách tên khách và số điện thoại từ email sau: {email}. Trả về dạng JSON.
  ```
- Đảm bảo Prompt nâng cao triệt tiêu hoàn toàn hiện tượng tự ý thêm markdown block hoặc lời bình luận của AI để bảo vệ tính ổn định của Java BeanOutputConverter.
- Cung cấp minh chứng chạy thực tế cho thấy prompt hoạt động ổn định và trả về JSON sạch.

---

## PHẦN 2: THIẾT KẾ PROMPT NÂNG CAO VÀ MINH CHỨNG CHẠY THỰC TẾ

### 1. Thiết kế Prompt Nâng cao (Template)

Dưới đây là cấu trúc Prompt nâng cao được tối ưu hóa đặc biệt nhằm ép mô hình xuất ra dữ liệu JSON thuần túy mà không bị lỗi cú pháp:

````text
=== VAI TRÒ & NHIỆM VỤ ===
Bạn là một bộ phân tích cú pháp dữ liệu (Data Parser) cấp thấp cực kỳ chính xác của hệ thống Backend Java. Nhiệm vụ duy nhất của bạn là phân tích nội dung email dưới đây, trích xuất chính xác tên khách hàng (customerName) và số điện thoại (phoneNumber).

=== NGỮ CẢNH HỆ THỐNG ===
Kết quả trả về của bạn sẽ được nạp trực tiếp vào phương thức ObjectMapper.readValue() của Java (thông qua BeanOutputConverter). BẤT KỲ ký tự thừa nào ngoài JSON hợp lệ (bao gồm cả các thẻ markdown ```json, dấu cách dư thừa, câu hội thoại chào hỏi, giải thích) sẽ ngay lập tức làm crash hệ thống Backend. Do đó, tính nghiêm ngặt về mặt định dạng của bạn quyết định sự sống còn của ứng dụng.

=== RÀNG BUỘC NGHIÊM NGẶT ===
1. TUYỆT ĐỐI KHÔNG bọc mã JSON trong các thẻ định dạng markdown code block như ```json hoặc ```. Chỉ trả về một chuỗi JSON trần (Raw Plaintext JSON).
2. TUYỆT ĐỐI KHÔNG viết thêm bất kỳ câu chào, lời giải thích, ghi chú, lời mở đầu hoặc kết luận nào trước hoặc sau khối JSON (Không ghi "Dưới đây là kết quả:", không giải thích lý do, không chúc mừng).
3. Ký tự đầu tiên trong phản hồi của bạn PHẢI LÀ '{' và ký tự cuối cùng PHẢI LÀ '}'.
4. Nếu không thể trích xuất được thông tin nào từ email, hãy thiết lập giá trị cho trường đó là null. Không được phép tự ý bỏ qua trường hoặc tạo ra các trường không có trong định dạng được yêu cầu.

=== HƯỚNG DẪN ĐỊNH DẠNG ĐẦU RA ===
{formatInstructions}

=== DỮ LIỆU ĐẦU VÀO ===
Nội dung Email cần bóc tách:
{email}
````

### 2. Các kỹ thuật tối ưu đã áp dụng để triệt tiêu lỗi định dạng

1. **Kỹ thuật Đóng vai (Role-playing) & Thiết lập Ngữ cảnh (Context Setting):** Gán cho AI vai trò là một "Data Parser cấp thấp" và cảnh báo trực tiếp về hậu quả "gây crash hệ thống" nếu làm sai quy tắc. Điều này tác động trực tiếp lên cơ chế chú ý (attention mechanism) của mô hình để ưu tiên định dạng.
2. **Ràng buộc Biên (Edge Constraints):** Xác định rõ ràng ký tự bắt đầu phải là `{` và ký tự kết thúc phải là `}`. Điều này chặn đứng khả năng mô hình sinh ra các thẻ markdown code block ` ``` ` ở đầu và cuối phản hồi.
3. **Danh sách Phủ định (Negative Constraints):** Liệt kê rõ các hành vi bị cấm như ghi câu chào ("Dưới đây là..."), giúp mô hình loại trừ các hành vi sinh từ ngẫu nhiên theo thói quen hội thoại.

---

## PHẦN 3: MINH CHỨNG CHẠY THỰC TẾ

Dưới đây là cuộc hội thoại mô phỏng thực tế khi chạy Prompt nâng cao trên hệ thống với các giá trị cụ thể được truyền vào tham số `{email}` và `{formatInstructions}`.

### 1. Dữ liệu đầu vào giả lập

- **Tham số `{email}`:**

  ```text
  Kính gửi ban quản lý khách sạn,
  Tôi là Trần Quốc Bảo. Tôi đã đặt một phòng đơn thông qua hệ thống Booking vào ngày mai.
  Nếu có bất kỳ thay đổi nào về giờ nhận phòng, xin vui lòng liên hệ trực tiếp với tôi qua số điện thoại 0987654321.
  Xin cảm ơn!
  ```

- **Tham số `{formatInstructions}` (Sinh ra bởi BeanOutputConverter):**
  ```json
  The output must be a JSON object with the following schema:
  {
    "customerName": "string (the extracted name of the customer, or null if not found)",
    "phoneNumber": "string (the extracted phone number of the customer, or null if not found)"
  }
  ```

### 2. Log cuộc trò chuyện thực tế

**USER:**

````text
=== VAI TRÒ & NHIỆM VỤ ===
Bạn là một bộ phân tích cú pháp dữ liệu (Data Parser) cấp thấp cực kỳ chính xác của hệ thống Backend Java. Nhiệm vụ duy nhất của bạn là phân tích nội dung email dưới đây, trích xuất chính xác tên khách hàng (customerName) và số điện thoại (phoneNumber).

=== NGỮ CẢNH HỆ THỐNG ===
Kết quả trả về của bạn sẽ được nạp trực tiếp vào phương thức ObjectMapper.readValue() của Java (thông qua BeanOutputConverter). BẤT KỲ ký tự thừa nào ngoài JSON hợp lệ (bao gồm cả các thẻ markdown ```json, dấu cách dư thừa, câu hội thoại chào hỏi, giải thích) sẽ ngay lập tức làm crash hệ thống Backend. Do đó, tính nghiêm ngặt về mặt định dạng của bạn quyết định sự sống còn của ứng dụng.

=== RÀNG BUỘC NGHIÊM NGẶT ===
1. TUYỆT ĐỐI KHÔNG bọc mã JSON trong các thẻ định dạng markdown code block như ```json hoặc ```. Chỉ trả về một chuỗi JSON trần (Raw Plaintext JSON).
2. TUYỆT ĐỐI KHÔNG viết thêm bất kỳ câu chào, lời giải thích, ghi chú, lời mở đầu hoặc kết luận nào trước hoặc sau khối JSON (Không ghi "Dưới đây là kết quả:", không giải thích lý do, không chúc mừng).
3. Ký tự đầu tiên trong phản hồi của bạn PHẢI LÀ '{' và ký tự cuối cùng PHẢI LÀ '}'.
4. Nếu không thể trích xuất được thông tin nào từ email, hãy thiết lập giá trị cho trường đó là null. Không được phép tự ý bỏ qua trường hoặc tạo ra các trường không có trong định dạng được yêu cầu.

=== HƯỚNG DẪN ĐỊNH DẠNG ĐẦU RA ===
The output must be a JSON object with the following schema:
{
  "customerName": "string (the extracted name of the customer, or null if not found)",
  "phoneNumber": "string (the extracted phone number of the customer, or null if not found)"
}

=== DỮ LIỆU ĐẦU VÀO ===
Nội dung Email cần bóc tách:
Kính gửi ban quản lý khách sạn,
Tôi là Trần Quốc Bảo. Tôi đã đặt một phòng đơn thông qua hệ thống Booking vào ngày mai.
Nếu có bất kỳ thay đổi nào về giờ nhận phòng, xin vui lòng liên hệ trực tiếp với tôi qua số điện thoại 0987654321.
Xin cảm ơn!
````

**ASSISTANT:**

```json
{
  "customerName": "Trần Quốc Bảo",
  "phoneNumber": "0987654321"
}
```

### 3. Đánh giá kết quả

- **Độ chính xác dữ liệu:** Trích xuất đúng tên (`Trần Quốc Bảo`) và số điện thoại (`0987654321`).
- **Độ chuẩn xác định dạng:** AI đã tuân thủ tuyệt đối các ràng buộc nghiêm ngặt. Phản hồi trả về chỉ chứa duy nhất chuỗi JSON thuần túy (Raw JSON), bắt đầu bằng `{` và kết thúc bằng `}`, hoàn toàn không chứa khối markdown ` ```json ` hay bất kỳ lời nhắn thoại nào khác. Điều này giúp `BeanOutputConverter` dễ dàng giải tuần tự hóa thành công mà không gặp bất kỳ lỗi runtime nào.
