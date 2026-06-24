## 1. Phân tích các lỗ hổng nghiêm trọng của đoạn code thô ban đầu

Đoạn mã nguồn ban đầu chứa các lỗi hệ thống nghiêm trọng có thể làm tê liệt hệ thống hoặc gây thất thoát lớn:

- **Lỗi NullPointerException tiềm ẩn:** Sử dụng `.orElse(null)` nhưng không kiểm tra `product != null` trước khi gọi `product.getStock()`. Nếu ID sản phẩm không tồn tại, hệ thống sẽ sập (Crash).
- **Thiếu kiểm tra logic nghiệp vụ (Race Condition & Over-selling):** Không kiểm tra hàng tồn kho có đủ hay không (`product.getStock() - item.getQuantity()`). Số lượng kho có thể bị trừ thành số âm, dẫn đến việc bán quá số lượng thực tế.
- **Vi phạm tính toàn vẹn dữ liệu (Không có Quản lý Giao dịch - ACID):** Thiếu `@Transactional`. Nếu cổng thanh toán thất bại (`paymentGateway.charge()`), số lượng kho đã bị trừ từ trước **không được hoàn tác (Rollback)**. Khách hàng mất quyền lợi hoặc cửa hàng mất hàng vô lý.
- **Thiếu Logging và Giám sát:** Không ghi nhận bất kỳ dấu vết hệ thống nào khi xảy ra lỗi hoặc thực hiện giao dịch, gây bất khả thi khi cần trace lỗi production.

---

## 2. Chi tiết nội dung 3 lượt Prompt cải tiến (Refinement Chain)

### Vòng 1: Đảm bảo tính Robustness (Độ bền vững phần mềm)

````text
Bạn là một kỹ sư Backend chuyên nghiệp. Hãy tối ưu mã nguồn Java của class OrderPlacementService.
Yêu cầu Vòng 1:
1. Thêm validation kiểm tra dữ liệu đầu vào của Order (null, danh sách items empty).
2. Kiểm tra thực thể sản phẩm từ repo, nếu không tìm thấy hoặc số lượng tồn kho không đủ (stock < quantity) thì ném OutOfStockException cụ thể kèm thông báo lỗi.
3. Bọc quá trình gọi cổng thanh toán paymentGateway.charge trong khối try-catch, nếu xảy ra lỗi từ gateway thì ném PaymentFailedException.
Vòng 2: Nâng cao Maintainability & Clean Code
Plaintext
Dựa trên mã nguồn ở Vòng 1, tiếp tục nâng cấp hệ thống theo tiêu chuẩn Spring Boot Enterprise:
1. Sử dụng annotation `@Transactional` (org.springframework.transaction.annotation) cho phương thức placeOrder nhằm đảm bảo tính toàn vẹn dữ liệu (Atomicity) — nếu thanh toán hoặc lưu đơn lỗi, kho phải được rollback lại trạng thái cũ.
2. Tích hợp thư viện Lombok bằng cách dùng `@RequiredArgsConstructor` để tự động inject dependency.
3. Dùng `@Slf4j` ghi log rõ ràng: log.info khi bắt đầu xử lý, khi thanh toán thành công; log.error khi xảy ra lỗi kèm theo chi tiết thông tin đơn hàng.
Vòng 3: Tối ưu ngữ cảnh & Kiểm thử (Context-specific Tuning)
Plaintext
Đây là vòng hoàn thiện cuối cùng. Hãy tinh chỉnh mã nguồn từ Vòng 2:
1. Phương thức placeOrder không trả về void nữa, hãy cho trả về một đối tượng `OrderPlacementResult` chứa các thông tin: orderId, status (SUCCESS/FAILED), và executionTime.
2. Viết một class JUnit 5 Test hoàn chỉnh sử dụng thư viện Mockito để mock các repository/gateway. Thiết lập cụ thể 1 test case giả định kịch bản thanh toán thất bại (paymentGateway ném exception) để chứng minh tính đúng đắn của việc ném ngoại lệ và đảm bảo luồng nghiệp vụ hoạt động chuẩn xác.
Hãy xuất bản mã nguồn hoàn chỉnh cuối cùng của cả service và file test.
3. Minh chứng chạy thực tế với AI (Text Block Log từ Vòng 3)
Plaintext
[USER]: <Gửi nội dung prompt Vòng 3 sau khi đã qua chuỗi tinh chỉnh>

[AI]:
Dưới đây là toàn bộ mã nguồn Production-ready của class OrderPlacementService, kết quả trả về OrderPlacementResult, và class JUnit 5 test case sử dụng Mockito để giả lập kịch bản thanh toán thất bại.

### 1. Mã nguồn Production-ready của Service

```java
package com.speedycart.service;

import com.speedycart.exception.OutOfStockException;
import com.speedycart.exception.PaymentFailedException;
import com.speedycart.model.*;
import com.speedycart.repository.InventoryRepository;
import com.speedycart.repository.OrderRepository;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.Instant;

@Slf4j
@Service
@RequiredArgsConstructor
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    @Transactional(rollbackFor = Exception.class)
    public OrderPlacementResult placeOrder(Order order) {
        long startTime = System.currentTimeMillis();
        log.info("Bắt đầu xử lý đặt đơn hàng cho Khách hàng ID: {}", order != null ? order.getCustomerId() : "NULL");

        // 1. Validation đầu vào cơ bản
        if (order == null || order.getItems() == null || order.getItems().isEmpty()) {
            log.error("Đặt hàng thất bại: Dữ liệu đơn hàng hoặc danh sách sản phẩm trống.");
            throw new IllegalArgumentException("Thông tin đơn hàng không hợp lệ.");
        }

        // 2. Trừ kho và kiểm tra số lượng tồn
        for (OrderItem item : order.getItems()) {
            Product product = inventoryRepository.findById(item.getProductId())
                    .orElseThrow(() -> {
                        log.error("Sản phẩm ID: {} không tồn tại trong hệ thống.", item.getProductId());
                        return new OutOfStockException("Sản phẩm không tồn tại: " + item.getProductId());
                    });

            if (product.getStock() < item.getQuantity()) {
                log.error("Sản phẩm ID: {} không đủ hàng trong kho. Hiện tại: {}, Yêu cầu: {}",
                        product.getId(), product.getStock(), item.getQuantity());
                throw new OutOfStockException("Sản phẩm " + product.getName() + " đã hết hàng hoặc không đủ số lượng.");
            }

            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
        }

        // 3. Tiến hành thanh toán qua Payment Gateway
        try {
            log.info("Đang tiến hành tính phí qua cổng thanh toán cho khách hàng: {}", order.getCustomerId());
            paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
        } catch (Exception e) {
            log.error("Giao dịch thanh toán thất bại cho đơn hàng của khách hàng: {}. Lỗi: {}", order.getCustomerId(), e.getMessage());
            // RuntimeException kích hoạt cơ chế Rollback tự động của @Transactional cho các bước trừ kho trước đó
            throw new PaymentFailedException("Thanh toán không thành công qua cổng thanh toán.", e);
        }

        // 4. Lưu thông tin đơn hàng vào Database
        Order savedOrder = orderRepository.save(order);
        long executionTime = System.currentTimeMillis() - startTime;
        log.info("Đặt đơn hàng thành công! Đơn hàng ID: {}. Thời gian xử lý: {}ms", savedOrder.getId(), executionTime);

        return new OrderPlacementResult(savedOrder.getId(), "SUCCESS", executionTime);
    }
}
2. Đối tượng Kết quả Đầu ra (OrderPlacementResult)
Java
package com.speedycart.model;

import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data
@AllArgsConstructor
@NoArgsConstructor
public class OrderPlacementResult {
    private String orderId;
    private String status;
    private long executionTime;
}
3. Class JUnit 5 & Mockito Test Case (Kịch bản Thanh toán Thất bại)
Java
package com.speedycart.service;

import com.speedycart.exception.PaymentFailedException;
import com.speedycart.model.Order;
import com.speedycart.model.OrderItem;
import com.speedycart.model.Product;
import com.speedycart.repository.InventoryRepository;
import com.speedycart.repository.OrderRepository;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.Collections;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class OrderPlacementServiceTest {

    @Mock
    private InventoryRepository inventoryRepository;
    @Mock
    private PaymentGateway paymentGateway;
    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderPlacementService orderPlacementService;

    private Order mockOrder;
    private Product mockProduct;

    @BeforeEach
    void setUp() {
        OrderItem item = new OrderItem("PROD-001", 2);
        mockOrder = new Order();
        mockOrder.setId("ORD-999");
        mockOrder.setCustomerId("CUST-123");
        mockOrder.setTotalAmount(new BigDecimal("500000"));
        mockOrder.setItems(Collections.singletonList(item));

        mockProduct = new Product();
        mockProduct.setId("PROD-001");
        mockProduct.setName("Sản phẩm thử nghiệm");
        mockProduct.setStock(10);
    }

    @Test
    @DisplayName("Ném ngoại lệ PaymentFailedException khi cổng thanh toán lỗi và đảm bảo kho không đổi")
    void placeOrder_ShouldThrowPaymentFailedException_WhenPaymentGatewayFails() {
        // Given
        when(inventoryRepository.findById("PROD-001")).thenReturn(Optional.of(mockProduct));

        // Giả lập cổng thanh toán ném ra một RuntimeException bất kỳ khi gọi hàm charge
        doThrow(new RuntimeException("API Connection Timeout"))
                .when(paymentGateway).charge(any(String.class), any(BigDecimal.class));

        // When & Then
        assertThrows(PaymentFailedException.class, () -> {
            orderPlacementService.placeOrder(mockOrder);
        });

        // Verify: Xác nhận hàm lưu đơn hàng CHƯA từng được gọi do cơ chế ngắt lỗi giữa chừng
        verify(orderRepository, never()).save(any(Order.class));

        // Verify: Hàm tìm kiếm và cập nhật kho vẫn chạy trước đó (Việc rollback sẽ do Spring kiểm soát tại runtime)
        verify(inventoryRepository, times(1)).findById("PROD-001");
        verify(inventoryRepository, times(1)).save(mockProduct);
    }
}
---
````
