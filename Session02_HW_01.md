# Bài 1: Phân tích & Lựa chọn — Cấu hình đa môi trường (Profiles)

## 1. Lựa chọn phương án tối ưu nhất
**Phương án tối ưu nhất là Phương án B.**

### Lý do lựa chọn (Dựa trên cơ chế Spring Profiles, tính đóng gói và dễ bảo trì):
- **Tận dụng đúng cơ chế Spring Profiles:** Spring Boot cung cấp tính năng Profiles (`application-{profile}.properties`) để cô lập cấu hình cho từng môi trường riêng biệt. Việc tách cấu hình local (Ollama) vào `application-local.properties` và cấu hình cloud (OpenRouter/Gemini) vào `application-cloud.properties` giúp ứng dụng tự động nạp đúng cấu hình tương ứng khi profile đó được kích hoạt (thông qua `spring.profiles.active`).
- **Tránh xung đột Bean (NoUniqueBeanDefinitionException):** Nhờ việc cô lập cấu hình, khi chạy ở profile `local`, Spring AI chỉ nhìn thấy các thuộc tính của Ollama và tự động khởi tạo duy nhất Bean `OllamaChatModel`. Tương tự với profile `cloud`, nó chỉ khởi tạo `OpenAiChatModel`. Ứng dụng sẽ có đúng 1 Bean `ChatModel` trong ApplicationContext, giúp việc Inject (tiêm phụ thuộc) diễn ra trơn tru mà không cần viết code xử lý `@Qualifier`.
- **Tính đóng gói và dễ bảo trì:** Cấu hình của môi trường nào nằm gọn ở file của môi trường đó. Khi cần sửa đổi hoặc thêm môi trường mới (ví dụ: staging, prod), lập trình viên chỉ cần tạo thêm file properties tương ứng mà không sợ ảnh hưởng đến các cấu hình hiện tại. Điều này giúp mã nguồn rõ ràng, an toàn và dễ bảo trì hơn.

---

## 2. Phân tích các điểm hạn chế và lỗi của các phương án còn lại

### Phương án A (Gộp chung cấu hình vào application.properties)
**Hạn chế & Lỗi kỹ thuật:**
- **Lỗi xung đột Bean (Conflict) / Xảy ra ngoại lệ:** Khi khai báo cấu hình của cả Ollama và OpenAI trong cùng một file properties, cơ chế Auto-configuration của Spring AI sẽ quét và cố gắng khởi tạo cả 2 Bean là `OllamaChatModel` và `OpenAiChatModel`. Khi ứng dụng (ví dụ ở Controller) thực hiện Inject interface `ChatModel`, Spring sẽ không biết phải chọn Bean nào vì có tới 2 ứng cử viên hợp lệ, dẫn đến lỗi khởi động ứng dụng: `NoUniqueBeanDefinitionException`.
- **Kém bảo mật và dư thừa:** Dù đang chạy local, ứng dụng vẫn nạp cả API Key của OpenRouter vào bộ nhớ, gây dư thừa và tiềm ẩn rủi ro lộ lọt cấu hình không cần thiết.

### Phương án C (Tự thiết lập key cấu hình riêng)
**Hạn chế & Lỗi kỹ thuật:**
- **Không sử dụng được cơ chế Auto-configuration của Spring AI:** Phương án này sử dụng các key tự bịa ra như `spring.ai.ollama.url`, `spring.ai.openai.url` hay `spring.ai.active-model-type`. Auto-configuration của Spring AI chỉ nhận diện các key chuẩn được định nghĩa sẵn (ví dụ: `spring.ai.ollama.base-url`). Do dùng sai key chuẩn, Spring AI sẽ hoàn toàn bỏ qua cấu hình này và không khởi tạo bất kỳ `ChatModel` nào.
- **Vi phạm yêu cầu đề bài:** Vì Spring AI không tự động khởi tạo Bean, lập trình viên sẽ bắt buộc phải tự viết mã nguồn Java (tạo class mang annotation `@Configuration` và `@Bean`, đọc giá trị properties tự chế thông qua `@Value`) để khởi tạo thủ công. Điều này vi phạm trực tiếp yêu cầu *"không cần sửa đổi bất kỳ dòng mã nguồn Java nào"* của đề bài.
