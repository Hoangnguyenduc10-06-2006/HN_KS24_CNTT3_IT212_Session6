## 1. Tầm quan trọng của thứ tự ưu tiên tính toán trong nghiệp vụ kế toán/tài chính

Trong các hệ thống e-commerce và tài chính, thứ tự áp dụng các loại chiết khấu, thuế và phí là cực kỳ quan trọng vì những lý do sau:

- **Tránh thất thoát tài chính và sai lệch thuế:** Thuế VAT (10%) phải được tính trên giá trị phân phối cuối cùng của hàng hóa (sau khi đã trừ hết giảm giá). Nếu tính thuế trước khi giảm giá, doanh nghiệp sẽ phải nộp thừa thuế cho nhà nước, hoặc ngược lại, tính sai sẽ vi phạm pháp luật.
- **Logics lũy tiến của chiết khấu:** Giảm giá sản phẩm (gốc) -> Giảm giá coupon (đơn hàng) -> Chiết khấu thành viên (khách hàng). Áp dụng sai thứ tự (ví dụ: tính % thành viên trước khi trừ coupon) sẽ làm phóng đại số tiền được giảm, gây thiệt hại cho doanh nghiệp.
- **Đảm bảo tính chính xác của điều kiện kiểm tra (Threshold):** Các điều kiện như "Miễn phí vận chuyển cho đơn trên 1,000,000 VND" hoặc "Coupon áp dụng cho đơn tối thiểu 500,000 VND" phải được xét tại đúng thời điểm (sau giảm giá sản phẩm) để đảm bảo tính công bằng và đúng thiết kế chương trình Marketing.

---

## 2. Cấu trúc Prompt Chain-of-thought (CoT) thiết kế

```text
Bạn là một chuyên gia phân tích nghiệp vụ (BA) và Kiến trúc sư phần mềm cấp cao. Hãy giải quyết bài toán tính toán giá trị đơn hàng cho hệ thống SpeedyCart bằng phương pháp Chain-of-Thought (Suy luận từng bước).

Bối cảnh và Quy tắc:
1. Tính tổng tiền gốc các mặt hàng.
2. Áp dụng Giảm giá trực tiếp trên từng sản phẩm.
3. Áp dụng Mã giảm giá (Coupon Code): Giảm 10% tổng đơn, tối đa 100,000 VND. Chỉ áp dụng nếu tổng đơn sau khi áp dụng bước 2 đạt tối thiểu 500,000 VND. (Lưu ý: Ca kiểm thử cụ thể dưới đây dùng coupon giảm thẳng 50,000 VND).
4. Áp dụng Chiết khấu thành viên (Loyalty): Gold giảm 5%, Platinum giảm 10% trên tổng tiền sau khi trừ coupon (bước 3).
5. Cộng Thuế VAT: 10% tính trên tổng tiền sau bước 4 (sau tất cả chiết khấu).
6. Cộng Phí vận chuyển (Shipping Fee): Mặc định 30,000 VND cho < 10km, mỗi km tiếp theo +5,000 VND. Miễn phí vận chuyển nếu tổng tiền sau chiết khấu và trước thuế (kết quả sau bước 4) > 1,000,000 VND.

Nhiệm vụ của bạn:
Bước 1: Phân tích logic nghiệp vụ và xác định thứ tự thực hiện chuẩn xác nhất từ 1 đến 6. Giải thích ngắn gọn tại sao chọn thứ tự đó.
Bước 2: Thiết lập công thức toán học chi tiết cho từng bước.
Bước 3: Thực hiện Dry-run (chạy thử bằng tay) từng bước bằng text với dữ liệu sau:
- Giỏ hàng: 2 sản phẩm A (giá 400,000 VND/sp, giảm 10% trực tiếp) và 1 sản phẩm B (giá 300,000 VND, không giảm).
- Khách hàng: Hạng Gold (giảm 5%).
- Coupon: Giảm thẳng 50,000 VND (điều kiện đơn đạt tối thiểu 500,000 VND).
- Khoảng cách giao hàng: 12km.
Bước 4: Từ kết quả phân tích, viết class Java `OrderCalculator` có phương thức `calculateTotal(Order order)`. Bắt buộc dùng kiểu dữ liệu `BigDecimal` với `RoundingMode.HALF_UP` cho tất cả các phép toán tiền tệ để tránh sai số dấu phẩy động.

```

---

## 3. Minh chứng chạy thực tế với AI (Text Block Log)

````text
[USER]: <Gửi nội dung prompt CoT ở trên>

[AI]:
Tôi sẽ thực hiện phân tích và giải quyết bài toán theo từng bước tư duy (Chain-of-Thought) như yêu cầu.

### Bước 1: Phân tích logic nghiệp vụ & Thứ tự thực hiện
Thứ tự tính toán bắt buộc phải tuân theo quy trình tuyến tính sau:
1. Tổng tiền gốc -> 2. Giảm giá sản phẩm -> 3. Mã giảm giá (Coupon) -> 4. Chiết khấu thành viên (Loyalty) -> 5. Phí vận chuyển (Xét điều kiện miễn phí trước khi tính thuế) -> 6. Thuế VAT (10% trên giá trị sau chiết khấu).
*Giải thích:* Chiết khấu sản phẩm làm thay đổi giá trị thực tế của giỏ hàng, là cơ sở để check điều kiện tối thiểu của Coupon. Chiết khấu thành viên áp dụng trên số tiền khách thực tế phải trả sau coupon. Điều kiện Free Ship dựa trên tổng tiền sau chiết khấu trước thuế. Thuế VAT tính cuối cùng trên tổng dịch vụ/hàng hóa phân phối.

### Bước 2: Công thức tính chi tiết
1. Tổng tiền gốc (Gross_Total) = Sum(Giá gốc * Số lượng)
2. Tổng sau giảm giá sản phẩm (Net_Product_Total) = Sum((Giá gốc - Giảm giá SP) * Số lượng)
3. Tổng sau Coupon (Post_Coupon_Total):
   - Nếu Net_Product_Total >= 500,000: Post_Coupon_Total = Net_Product_Total - Giá_Trị_Coupon
   - Ngược lại: Post_Coupon_Total = Net_Product_Total
4. Tổng sau Loyalty (Post_Loyalty_Total) = Post_Coupon_Total * (1 - % loyalty_discount)
5. Phí vận chuyển (Shipping_Fee):
   - Nếu Post_Loyalty_Total > 1,000,000: Shipping_Fee = 0
   - Ngược lại: Shipping_Fee = 30,000 + Max(0, Khoảng_cách - 10) * 5,000
6. Thuế VAT = Post_Loyalty_Total * 10%
7. Tổng số tiền cuối cùng (Final_Total) = Post_Loyalty_Total + Shipping_Fee + VAT

### Bước 3: Dry-run (Chạy thử bằng tay)
- Sản phẩm A: 2 * 400,000 = 800,000 VND. Giảm 10% -> Còn lại: 2 * (400,000 * 0.9) = 720,000 VND.
- Sản phẩm B: 1 * 300,000 = 300,000 VND. Không giảm -> Còn lại: 300,000 VND.

Chi tiết tính toán:
1. Gross_Total = 800,000 + 300,000 = 1,100,000 VND.
2. Net_Product_Total = 720,000 + 300,000 = 1,020,000 VND.
3. Áp dụng Coupon: Vì 1,020,000 >= 500,000 thỏa mãn điều kiện.
   Post_Coupon_Total = 1,020,000 - 50,000 = 970,000 VND.
4. Áp dụng Loyalty (Gold - 5%):
   Post_Loyalty_Total = 970,000 * (1 - 0.05) = 921,500 VND.
5. Tính Phí vận chuyển:
   Vì Post_Loyalty_Total = 921,500 VND <= 1,000,000 VND -> Không được miễn phí vận chuyển.
   Khoảng cách = 12km -> Phí vận chuyển = 30,000 + (12 - 10) * 5,000 = 40,000 VND.
6. Tính Thuế VAT (10% trên Post_Loyalty_Total):
   VAT = 921,500 * 0.10 = 92,150 VND.
7. Final_Total = 921,500 (Tiền hàng) + 40,000 (Ship) + 92,150 (VAT) = 1,053,650 VND.

### Bước 4: Triển khai Class Java OrderCalculator với BigDecimal

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.List;

public class OrderCalculator {

    public static class OrderItem {
        private BigDecimal originalPrice;
        private BigDecimal productDiscountPercent; // Ví dụ: 0.10 cho 10%
        private int quantity;

        public OrderItem(BigDecimal originalPrice, BigDecimal productDiscountPercent, int quantity) {
            this.originalPrice = originalPrice;
            this.productDiscountPercent = productDiscountPercent;
            this.quantity = quantity;
        }

        public BigDecimal getNetItemTotal() {
            BigDecimal discountAmount = originalPrice.multiply(productDiscountPercent);
            BigDecimal discountedPrice = originalPrice.subtract(discountAmount);
            return discountedPrice.multiply(BigDecimal.valueOf(quantity));
        }
    }

    public static class Order {
        private List<OrderItem> items;
        private BigDecimal couponDiscountAmount;
        private BigDecimal loyaltyDiscountPercent; // Ví dụ: 0.05 cho 5%
        private double shippingDistanceKm;

        public Order(List<OrderItem> items, BigDecimal couponDiscountAmount, BigDecimal loyaltyDiscountPercent, double shippingDistanceKm) {
            this.items = items;
            this.couponDiscountAmount = couponDiscountAmount;
            this.loyaltyDiscountPercent = loyaltyDiscountPercent;
            this.shippingDistanceKm = shippingDistanceKm;
        }
    }

    public BigDecimal calculateTotal(Order order) {
        // 1 & 2. Tính tổng tiền hàng sau khi giảm giá trực tiếp trên sản phẩm
        BigDecimal netProductTotal = BigDecimal.ZERO;
        for (OrderItem item : order.items) {
            netProductTotal = netProductTotal.add(item.getNetItemTotal());
        }

        // 3. Áp dụng mã giảm giá (Coupon) nếu đơn đạt tối thiểu 500,000 VND
        BigDecimal postCouponTotal = netProductTotal;
        if (netProductTotal.compareTo(new BigDecimal("500000")) >= 0) {
            postCouponTotal = postCouponTotal.subtract(order.couponDiscountAmount);
        }

        // 4. Áp dụng Chiết khấu thành viên (Loyalty Discount)
        BigDecimal loyaltyDiscountAmount = postCouponTotal.multiply(order.loyaltyDiscountPercent);
        BigDecimal postLoyaltyTotal = postCouponTotal.subtract(loyaltyDiscountAmount);

        // 5. Tính Phí vận chuyển (Shipping Fee)
        BigDecimal shippingFee = BigDecimal.ZERO;
        if (postLoyaltyTotal.compareTo(new BigDecimal("1000000")) <= 0) {
            shippingFee = new BigDecimal("30000");
            if (order.shippingDistanceKm > 10) {
                double extraKm = order.shippingDistanceKm - 10;
                BigDecimal extraFee = BigDecimal.valueOf(extraKm).multiply(new BigDecimal("5000"));
                shippingFee = shippingFee.add(extraFee);
            }
        }

        // 6. Tính thuế VAT (10% trên tổng tiền sau chiết khấu)
        BigDecimal vatAmount = postLoyaltyTotal.multiply(new BigDecimal("0.10"));

        // 7. Tổng số tiền cuối cùng cần thanh toán
        BigDecimal finalTotal = postLoyaltyTotal.add(shippingFee).add(vatAmount);

        return finalTotal.setScale(0, RoundingMode.HALF_UP); // Làm tròn thành tiền thực tế đơn vị VND
    }
}
````
