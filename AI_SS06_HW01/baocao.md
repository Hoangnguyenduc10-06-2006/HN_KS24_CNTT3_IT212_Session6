### 1. Phân tích bối cảnh và lý do cần thiết kế prompt đa chiều

- **Bối cảnh bài toán:** Giỏ hàng (Shopping Cart) là tính năng cốt lõi có tần suất tương tác I/O cao nhất trong một hệ thống Thương mại điện tử (E-commerce). Việc lạm dụng Cơ sở dữ liệu quan hệ (RDBMS) truyền thống để lưu trữ các trạng thái thay đổi liên tục này sẽ tạo ra "nút thắt cổ chai" (Bottleneck) về I/O do cơ chế ghi đĩa cứng có tính chất ACID nghiêm ngặt, dẫn đến nghẽn Connection Pool và tăng độ trễ (Latency) toàn trang web.
- **Lý do cần thiết kế prompt đa chiều:** Bài toán này không thuần túy là việc gõ mã nguồn mà là một bài toán đánh đổi kiến trúc (Architectural Trade-offs). Nếu chỉ sử dụng prompt thô, AI sẽ đưa ra một phương án phiến diện (như khuyên dùng `@Cacheable` mặc định). Việc áp dụng prompt đa chiều giúp:
  1. **Multiple Options:** Ép AI mở rộng lăng kính công nghệ sang nhiều tầng kiến trúc (Client-side, Memory-side, Disk-side).
  2. **Trade-offs:** Định lượng hóa ưu nhược điểm để đưa ra quyết định dựa trên tài nguyên thực tế của doanh nghiệp.
  3. **What-if Scenario (Kịch bản giả định):** Chuẩn bị sẵn phương án phòng vệ thảm họa (Disaster Recovery), đảm bảo hệ thống có tính sẵn sàng cao (High Availability), không làm mất giỏ hàng của khách gây sụt giảm doanh thu.

---

### 2. Nội dung Prompt tối ưu thiết kế (Bộ khung 5 thành phần kết hợp)

```text
Vai trò: Bạn là một Chuyên gia Kiến trúc Hệ thống (Principal System Architect) chuyên trách mảng hạ tầng xử lý dữ liệu quy mô lớn cho các nền tảng Thương mại điện tử.

Ngữ cảnh: Hệ thống E-commerce "SpeedyCart" của chúng tôi đang gặp tình trạng nghẽn I/O và tăng độ trễ trang web (High Latency) nghiêm trọng do luồng ghi trực tiếp giỏ hàng tạm thời (Shopping Cart) của khách hàng xuống hệ quản trị CSDL quan hệ (MySQL). Chúng tôi cần chuyển đổi sang một kiến trúc lưu trữ tối ưu và linh hoạt hơn.

Nhiệm vụ & Các kỹ thuật yêu cầu:
1. (Multiple Options): Hãy đề xuất ít nhất 3 phương án công nghệ khác nhau để lưu trữ dữ liệu giỏ hàng tạm thời này (Gợi ý: SQL Database truyền thống, In-memory Cache như Redis, và Client-side Storage như Cookie/Local Storage).
2. (Trade-offs): Hãy lập bảng so sánh chi tiết giữa 3 phương án trên dựa trên các tiêu chí nghiêm ngặt: Tốc độ đọc/ghi (I/O Performance), Tính đồng nhất dữ liệu (Consistency), Khả năng chịu lỗi/mất mát dữ liệu (Fault Tolerance), và Độ phức tạp khi triển khai (Complexity).
3. (What-if Scenario): Chuyện gì sẽ xảy ra (What-if) nếu cụm máy chủ Redis chọn làm giải pháp chính đột ngột bị sập nguồn hoặc crash? Hãy đề xuất giải pháp kỹ thuật kết hợp cấu hình cơ chế lưu vết bền vững (Persistence RDB/AOF) của Redis và giải pháp Fallback đồng bộ/bất đồng bộ ghi tạm xuống SQL để đảm bảo dữ liệu giỏ hàng không bị bốc hơi hoàn toàn.
4. (Implementation): Cung cấp đoạn mã nguồn cấu hình kết nối Redis (Sử dụng Spring Data Redis - RedisTemplate) bằng Java Spring Boot tuân thủ nguyên tắc Thread-safe, có thiết lập đầy đủ cơ chế Serializer (Jackson2JsonRedisSerializer) để chuẩn hóa dữ liệu lưu trữ dưới dạng JSON.

Định dạng đầu ra: Trả lời bằng tiếng Việt, phân chia các tiêu mục rõ ràng, mã nguồn Java đặt trong khối mã Markdown chuyên biệt.
```

---

### 3. [MINH CHỨNG CHẠY THỰC TẾ TRÊN AI]

#### Phản hồi từ Principal System Architect (AI Phản hồi):

##### Phần 1: Đề xuất và So sánh các phương án lưu trữ (Multiple Options & Trade-offs)

| Tiêu chí so sánh           | Phương án 1: SQL Database                              | Phương án 2: In-memory Redis Cache                                    | Phương án 3: Client-side Storage                                          |
| :------------------------- | :----------------------------------------------------- | :-------------------------------------------------------------------- | :------------------------------------------------------------------------ |
| **Tốc độ đọc/ghi**         | Chậm (Bị giới hạn bởi I/O đĩa cứng và khóa dòng/bảng). | Cực kỳ nhanh (< 1ms, xử lý hoàn toàn trên RAM).                       | Nhanh ở phía Client, không tốn tài nguyên I/O của Server.                 |
| **Tính đồng nhất dữ liệu** | Tuyệt đối (Tuân thủ tính chất ACID nghiêm ngặt).       | Đồng nhất cuối cùng (Eventual Consistency) nếu có đồng bộ xuống DB.   | Kém (Người dùng đổi thiết bị hoặc xóa cache trình duyệt sẽ mất giỏ hàng). |
| **Khả năng chịu lỗi**      | Rất cao (Dữ liệu lưu đĩa cứng, có log phục hồi).       | Trung bình đến Cao (Phụ thuộc vào cấu hình RDB/AOF).                  | Thấp (Dữ liệu nằm hoàn toàn ở máy khách, dễ bị tổn thương).               |
| **Độ phức tạp triển khai** | Rất thấp (Hệ thống đã có sẵn mô hình CSDL).            | Trung bình (Cần thiết lập cụm Redis Cluster và quản lý vòng đời key). | Thấp (Xử lý thông qua JS/Web Storage API ở phía Frontend).                |

##### Phần 2: Phân tích kịch bản What-if (Thảm họa sập cụm máy chủ Redis)

**1. Hiện tượng xảy ra:** Toàn bộ dữ liệu giỏ hàng chưa kịp đồng bộ xuống đĩa cứng sẽ biến mất. Mọi API gọi đến giỏ hàng từ Gateway sẽ ném lỗi `RedisConnectionFailureException`, làm tê liệt tính năng mua sắm của SpeedyCart.

**2. Giải pháp khắc phục toàn diện:**

- **Cấu hình Redis Persistence bền vững cao:**
  - **AOF (Append Only File) với cấu hình `appendfsync everysec`:** Ghi nhận mọi lệnh ghi vào file log mỗi giây một lần. Khi sập nguồn, tối đa chỉ mất 1 giây dữ liệu.
  - **RDB (Redis Database Snapshot):** Chụp ảnh snapshot định kỳ (ví dụ: 5 phút/lần) để làm phương án khôi phục nhanh (Fast Recovery).
- **Cơ chế chiến lược thoát hiểm Fallback (Ghi xuống SQL tạm thời):**
  Chúng ta áp dụng mô hình kiến trúc **Cache-Aside kết hợp Circuit Breaker (Resilience4j)**. Khi hệ thống phát hiện Redis sập, mạch sẽ chuyển sang chế độ **Open**, tự động chuyển hướng (Fallback) toàn bộ lệnh đọc/ghi giỏ hàng trực tiếp xuống một bảng đệm trong MySQL Database. Khi Redis hồi phục, một Worker chạy ngầm sẽ quét bảng đệm này để đồng bộ ngược lại dữ liệu vào Redis và chuyển mạch về **Closed**.

##### Phần 3: Mã nguồn cấu hình Java Spring Boot RedisTemplate an toàn

```java
package com.speedycart.config;

import com.fasterxml.jackson.annotation.JsonAutoDetect;
import com.fasterxml.jackson.annotation.PropertyAccessor;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.jsontype.impl.LaissezFaireSubTypeValidator;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.Jackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.StringRedisSerializer;

/**
 * Cấu hình kết nối và tuần tự hóa dữ liệu cho RedisTemplate trong hệ thống SpeedyCart.
 * Đảm bảo tính Thread-safe và tối ưu hóa lưu trữ dưới định dạng JSON trực quan.
 */
@Configuration
public class RedisConfig {

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory connectionFactory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(connectionFactory);

        // 1. Cấu hình Serializer cho Key: Sử dụng chuỗi String thuần túy, dễ quản lý và tra cứu qua Redis-CLI
        StringRedisSerializer stringRedisSerializer = new StringRedisSerializer();
        template.setKeySerializer(stringRedisSerializer);
        template.setHashKeySerializer(stringRedisSerializer);

        // 2. Cấu hình Serializer cho Value: Sử dụng Jackson JSON để ép kiểu đối tượng giỏ hàng thành chuỗi JSON string
        ObjectMapper objectMapper = new ObjectMapper();
        objectMapper.setVisibility(PropertyAccessor.ALL, JsonAutoDetect.Visibility.ANY);
        // Kích hoạt nhận diện kiểu dữ liệu đa hình an toàn để Jackson tự rebuild đúng Object DTO khi đọc lên
        objectMapper.activateDefaultTyping(LaissezFaireSubTypeValidator.instance, ObjectMapper.DefaultTyping.NON_FINAL);

        Jackson2JsonRedisSerializer<Object> jackson2JsonRedisSerializer = new Jackson2JsonRedisSerializer<>(objectMapper, Object.class);

        template.setValueSerializer(jackson2JsonRedisSerializer);
        template.setHashValueSerializer(jackson2JsonRedisSerializer);

        // 3. Kích hoạt và hoàn thiện các thuộc tính cấu hình nội bộ
        template.afterPropertiesSet();
        return template;
    }
}
```
