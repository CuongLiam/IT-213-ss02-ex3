# Báo Cáo Tối Ưu Hóa: Xử Lý Edge Case & Dữ Liệu Thời Gian Động Trong AI Prompt

## 1. Phân Tích Bài Toán & Điểm Yếu Của LLM

Trong bài toán trích xuất dữ liệu đặt phòng (Booking) từ hệ thống khách sạn, đoạn văn bản (email) mang tính hội thoại cao và chứa các thông tin mâu thuẫn chồng chéo lên nhau. Các mô hình AI nếu không được hướng dẫn kỹ sẽ thường mắc phải 2 lỗi cơ bản:
- **Lỗi mâu thuẫn (Conflicting Information):** Nhận diện được "3 ngày" ở câu đầu và ghi ngay vào kết quả, bỏ qua câu lệnh điều chỉnh "rút xuống còn 2 ngày" ở phía sau.
- **Lỗi phi ngữ cảnh (Contextual Blindness):** Trích xuất y nguyên chữ "ngày mai" hoặc "lùi 1 ngày" vào kết quả, làm hỏng hệ thống phân tích ngày tháng (`LocalDate`) của Java. 

## 2. Chiến Lược Tối Ưu Prompt

Để xử lý triệt để hai nhóm lỗi này, đoạn Prompt đã được tái cấu trúc sử dụng các kỹ thuật cao cấp:

### A. Cung Cấp Ngữ Cảnh Động (Dynamic Context Injection)
Sử dụng tham số `{currentDate}` truyền vào từ mã nguồn Java (ví dụ: lấy từ `LocalDate.now()`). Việc này cấp cho AI một "điểm neo" thời gian để suy luận. 

### B. Thuật Toán Lập Luận Từng Bước (Chain-of-Thought / Step-by-Step Directives)
Prompt chỉ dẫn AI cách tính toán ngày tháng theo trình tự thời gian của sự kiện, ví dụ: Tính "ngày mai" trước, rồi mới áp dụng phép toán "lùi 1 ngày".

### C. Cơ Chế Ưu Tiên Tuyệt Đối (Absolute Precedence Rule)
Thêm điều khoản "Luôn luôn ưu tiên quyết định thay đổi cuối cùng" kèm theo chỉ báo các từ khóa (như "à mà không", "thôi"). Kỹ thuật này giúp bộ máy chú ý trọng tâm vào cuối câu thay vì đầu câu.

## 3. Cấu Trúc Các Tệp Tin

- `optimized_prompt.txt`
  Tệp chứa khuôn mẫu (template) Prompt nâng cao. Hãy đọc kỹ phần `QUY TẮC XỬ LÝ MÂU THUẪN` để thấy cách hướng dẫn AI tư duy phân tích theo chuỗi.
- `execution_log.txt`
  Tài liệu mô phỏng chạy thực tế. Phân tích log cho thấy khi gán `currentDate = 16/07/2026`, AI đã tự động phân tích "ngày mai" thành `17/07/2026`, sau đó "lùi 1 ngày" thành kết quả hoàn hảo `18/07/2026` với số đêm lưu trú là `2`.
  
## 4. Hướng Dẫn Tích Hợp

Trong mã nguồn Java, trước khi gọi `chatModel.call()`, lập trình viên cần truyền tham số cho Prompt Template:
1. Sinh chuỗi JSON Schema bằng `BeanOutputConverter`.
2. Lấy chuỗi ngày hôm nay thông qua `LocalDate.now().format(DateTimeFormatter.ofPattern("dd/MM/yyyy"))`.
3. Gắn tất cả các giá trị này vào bản đồ biến nội suy (variables map) của Prompt.
