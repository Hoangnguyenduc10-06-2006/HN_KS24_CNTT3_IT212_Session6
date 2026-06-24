## 1. Cấu trúc Prompt học tập kiến thức kỹ thuật nâng cao

````text
Bạn là một chuyên gia đào tạo kỹ thuật phần mềm và là Chuyên gia Lập trình Phản ứng (Reactive Programming). Tôi muốn học cách tích hợp API bất đồng bộ sử dụng WebClient trong Spring Boot. Hãy hướng dẫn tôi theo các yêu cầu sau:

1. [Level-based Explanation]: Hãy giải thích cơ chế hoạt động bất đồng bộ (Asynchronous) và Không nghẽn (Non-blocking) của WebClient ở 2 cấp độ:
   - Cấp độ 1 (Beginner): Sử dụng phép ẩn dụ trực quan trong cuộc sống thực tế (ví dụ: cách đặt món ăn tại nhà hàng).
   - Cấp độ 2 (Senior Developer): Sử dụng các thuật ngữ chuyên sâu hệ thống (Event Loop, Reactive Streams, Non-blocking I/O, Mono/Flux).

2. [Comparative Analysis]: Hãy lập bảng so sánh chi tiết giữa RestTemplate (Blocking) và WebClient (Non-blocking) khi hệ thống phải xử lý 10,000 yêu cầu đồng thời (Concurrent requests) dựa trên các tiêu chí: Mô hình phân bổ Thread, Mức tiêu thụ tài nguyên (CPU/RAM), và Khả năng chịu tải tối đa của hệ thống.

3. [Practical Examples]: Hãy viết class Java Spring Boot `DeliveryIntegrationService` sử dụng WebClient để gửi thông tin đơn hàng sang bên thứ 3 (HTTP POST). Yêu cầu cấu hình kỹ thuật:
   - Cấu hình Connection Timeout và Read/Write Timeout là 5 giây.
   - Sử dụng HttpClient của thư viện Reactor Netty làm ngầm định.
   - Áp dụng cơ chế tự động Retry tối đa 3 lần với khoảng thời gian chờ tăng dần (Backoff) nếu gặp lỗi sập mạng hoặc Timeout trước khi ném ra ngoại lệ.
   - Tích hợp `@Slf4j` để ghi log chi tiết các trạng thái thành công, thất bại và các lượt thử lại (retry).
2. Minh chứng chạy thực tế với AI (Text Block Log)
Plaintext
[USER]: <Gửi nội dung prompt học tập ở trên>

[AI]:
Tôi sẽ giải thích chi tiết và cung cấp giải pháp kỹ thuật theo đúng các yêu cầu cấu trúc của bạn.

### 1. Level-based Explanation: Cơ chế Asynchronous & Non-blocking

#### Cấp độ 1 (Beginner) - Ẩn dụ Nhà hàng
* **Mô hình Nghẽn (Blocking - RestTemplate):** Giống như một nhà hàng nơi mỗi bàn ăn có một người phục vụ riêng. Người phục vụ nhận món, đi thẳng vào bếp và đứng đợi đầu bếp nấu xong (bị nghẽn). Trong lúc đứng đợi, người phục vụ đó không thể phục vụ hay lấy món cho bất kỳ bàn nào khác. Nếu có 100 bàn cùng gọi món, nhà hàng cần đúng 100 người phục vụ. Khi hết người phục vụ, các khách hàng đến sau phải đứng xếp hàng chờ ở cửa.
* **Mô hình Không nghẽn (Non-blocking - WebClient):** Giống như nhà hàng hiện đại. Chỉ cần 1 hoặc 2 người phục vụ cho toàn bộ nhà hàng. Người phục vụ đến bàn A ghi món, chuyển đơn vào bếp rồi ngay lập tức quay ra bàn B ghi món tiếp (không đứng đợi). Khi món ăn của bàn A nấu xong, nhà bếp sẽ lắc chuông (Event), người phục vụ quay lại lấy món và mang ra cho bàn A. Hệ thống này tốn rất ít nhân lực nhưng phục vụ được số lượng khách hàng cực lớn.

#### Cấp độ 2 (Senior Developer) - Kiến trúc Hệ thống
WebClient hoạt động dựa trên mô hình **Reactive Streams** chạy trên nền tảng máy chủ **Netty (Non-blocking I/O)**.
* **Event Loop:** Thay vì mô hình "Thread-per-request" (mỗi request chiếm một thread), Netty sử dụng một số lượng rất nhỏ các luồng (gọi là Event Loop Group) chạy liên tục.
* **Cơ chế hoạt động:** Khi WebClient kích hoạt một HTTP request, luồng Event Loop sẽ đăng ký kênh I/O (Channel) với hệ điều hành thông qua Selectors và lập tức quay trở lại để xử lý công việc khác. Khi hệ điều hành nhận được dữ liệu phản hồi từ API bên thứ ba, một ngắt I/O được kích hoạt, Event Loop nhận tín hiệu và đẩy luồng dữ liệu vào chuỗi xử lý (Pipeline).
* **Mono/Flux:** Dữ liệu trả về được đóng gói dưới dạng các luồng bất đồng bộ: `Mono` (đại diện cho 0 hoặc 1 phần tử) và `Flux` (đại diện cho luồng 0 đến N phần tử), cho phép lập trình viên thao tác theo mô hình tính toán lười (Lazy evaluation) và kiểm soát áp lực ngược (Backpressure).

---

### 2. Comparative Analysis: RestTemplate vs WebClient

Dưới đây là bảng so sánh khi hệ thống xử lý **10,000 yêu cầu đồng thời (Concurrent requests)**:

| Tiêu chí | RestTemplate (Blocking I/O) | WebClient (Non-blocking I/O) |
| :--- | :--- | :--- |
| **Mô hình luồng (Thread Model)** | **Thread-per-request**: Cần khởi tạo hoặc mượn 10,000 Threads từ Thread Pool để xử lý song song. | **Event Loop Model**: Chỉ cần số lượng Thread cố định bằng số lượng lõi CPU (ví dụ: 4 - 8 Threads). |
| **Tiêu thụ RAM** | **Cực cao**. Mỗi Thread trong Java tiêu tốn mặc định khoảng 1MB cho Stack Memory. 10,000 Threads có thể ngốn tới ~10GB RAM chỉ để duy trì luồng. | **Cực thấp**. Do chỉ sử dụng vài luồng cố định, dung lượng RAM tiêu hao cho việc duy trì Thread là không đáng kể. |
| **Tiêu thụ CPU** | **Hiệu suất thấp** do CPU phải liên tục thực hiện chuyển đổi ngữ cảnh (Context Switching) giữa 10,000 luồng. | **Hiệu suất cao**. CPU làm việc liên tục trên các luồng cố định, tối ưu hóa việc sử dụng bộ nhớ đệm (Cache). |
| **Giới hạn kết nối** | Dễ dẫn đến nghẽn mạch hệ thống (Thread Pool Exhaustion). Các request vượt ngưỡng sẽ bị từ chối hoặc Timeout. | Dễ dàng chịu tải tốt 10,000 requests. Giới hạn chỉ phụ thuộc vào băng thông mạng và file descriptors của Hệ điều hành. |

---

### 3. Practical Examples: Triển khai DeliveryIntegrationService

#### Dependency cần thiết (pom.xml):
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webflux</artifactId>
</dependency>
Mã nguồn Java Service:
Java
package com.speedycart.service;

import io.netty.channel.ChannelOption;
import io.netty.handler.timeout.ReadTimeoutHandler;
import io.netty.handler.timeout.WriteTimeoutHandler;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpHeaders;
import org.springframework.http.MediaType;
import org.springframework.http.client.reactive.ReactorClientHttpConnector;
import org.springframework.stereotype.Service;
import org.springframework.web.reactive.function.client.WebClient;
import reactor.core.publisher.Mono;
import reactor.netty.http.client.HttpClient;
import reactor.util.retry.Retry;

import java.time.Duration;
import java.util.Map;
import java.util.concurrent.TimeUnit;

@Slf4j
@Service
public class DeliveryIntegrationService {

    private final WebClient webClient;

    public DeliveryIntegrationService() {
        // Cấu hình HttpClient của Netty với Timeout 5 giây
        HttpClient httpClient = HttpClient.create()
                .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 5000) // Connection Timeout
                .doOnConnected(conn -> conn
                        .addHandlerLast(new ReadTimeoutHandler(5, TimeUnit.SECONDS))  // Read Timeout
                        .addHandlerLast(new WriteTimeoutHandler(5, TimeUnit.SECONDS))); // Write Timeout

        // Khởi tạo WebClient tích hợp HttpClient cấu hình trên
        this.webClient = WebClient.builder()
                .baseUrl("https://api.ghn.vn/v2/shipping") // Giả định endpoint đối tác GHN
                .defaultHeader(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE)
                .clientConnector(new ReactorClientHttpConnector(httpClient))
                .build();
    }

    /**
     * Gửi thông tin đơn hàng sang đối tác vận chuyển bất đồng bộ (Non-blocking POST)
     */
    public Mono<String> sendDeliveryRequest(Map<String, Object> orderPayload) {
        log.info("Bắt đầu chuẩn bị gửi đơn hàng sang hệ thống vận chuyển đối tác...");

        return this.webClient.post()
                .uri("/order/create")
                .bodyValue(orderPayload)
                .retrieve()
                .bodyToMono(String.class)
                // Cấu hình cơ chế Tự động Retry
                .retryWhen(Retry.backoff(3, Duration.ofSeconds(2)) // Retry tối đa 3 lần, bắt đầu từ khoảng chờ 2s
                        .filter(throwable -> isNetworkOrTimeoutError(throwable)) // Chỉ retry khi lỗi mạng/timeout
                        .doBeforeRetry(retrySignal -> log.warn("Phát hiện lỗi kết nối. Đang thực hiện thử lại lượt thứ {}/3...",
                                retrySignal.totalRetries() + 1))
                )
                .doOnSuccess(response -> log.info("Đồng bộ đơn hàng sang bên vận chuyển thành công! Phản hồi: {}", response))
                .doOnError(error -> log.error("Lỗi nghiêm trọng: Đồng bộ đơn hàng thất bại sau 3 lần thử lại. Chi tiết: {}", error.getMessage()))
                .onErrorResume(error -> Mono.error(new RuntimeException("Lỗi kết nối API vận chuyển bất đồng bộ.", error)));
    }

    /**
     * Kiểm tra xem lỗi có phải do hạ tầng mạng hoặc quá hạn thời gian hay không
     */
    private boolean isNetworkOrTimeoutError(Throwable throwable) {
        String msg = throwable.getMessage() != null ? throwable.getMessage().toLowerCase() : "";
        return throwable instanceof java.net.ConnectException
                || throwable instanceof io.netty.handler.timeout.TimeoutException
                || msg.contains("timeout")
                || msg.contains("connection");
    }
}
---
````
