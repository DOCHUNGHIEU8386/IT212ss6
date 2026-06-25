# BÀI 2: THỰC HÀNH XÂY DỰNG THUẬT TOÁN KHUYẾN MÃI PHỨC TẠP (CHAIN-OF-THOUGHT)

# 1. Tầm quan trọng của thứ tự ưu tiên tính toán trong nghiệp vụ tài chính

Trong các hệ thống thương mại điện tử, kế toán và thanh toán trực tuyến, thứ tự áp dụng các quy tắc giảm giá, thuế và phí vận chuyển ảnh hưởng trực tiếp đến số tiền cuối cùng khách hàng phải thanh toán.

Nếu thực hiện sai thứ tự:

* Khách hàng có thể bị tính thiếu hoặc thừa tiền.
* Hệ thống có thể thất thoát doanh thu.
* Vi phạm quy định kế toán và thuế.
* Gây tranh chấp với khách hàng.
* Khó kiểm toán và đối soát sau này.

Do đó cần xác định rõ trình tự xử lý nghiệp vụ trước khi triển khai thuật toán hoặc viết mã nguồn.

---

# 2. Prompt CoT (Chain-of-Thought) được thiết kế

## Role

Bạn là Senior Software Architect có kinh nghiệm xây dựng hệ thống thanh toán cho các nền tảng thương mại điện tử lớn.

## Context

Hệ thống SpeedyCart cần tính tổng tiền cuối cùng của đơn hàng.

Các quy tắc nghiệp vụ:

1. Tính tổng tiền gốc của giỏ hàng.
2. Áp dụng giảm giá trực tiếp trên sản phẩm.
3. Áp dụng Coupon:

    * Giảm 10% tổng đơn.
    * Tối đa 100.000 VND.
    * Chỉ áp dụng nếu đơn hàng sau giảm giá sản phẩm đạt ít nhất 500.000 VND.
4. Áp dụng giảm giá thành viên:

    * Gold: giảm 5%.
    * Platinum: giảm 10%.
5. Tính VAT 10%.
6. Tính phí vận chuyển:

    * Dưới hoặc bằng 10 km: 30.000 VND.
    * Mỗi km vượt quá 10 km cộng thêm 5.000 VND.
    * Miễn phí vận chuyển nếu tổng tiền sau chiết khấu và trước VAT lớn hơn 1.000.000 VND.

## Task

Thực hiện suy luận theo từng bước (Chain-of-Thought) để:

### Bước 1

Xác định thứ tự thực hiện đúng của toàn bộ quy tắc nghiệp vụ.

### Bước 2

Giải thích lý do tại sao phải thực hiện theo thứ tự đó.

### Bước 3

Liệt kê công thức tính toán cho từng bước.

### Bước 4

Thực hiện Dry-run bằng văn bản với dữ liệu:

* 2 sản phẩm A:

    * Giá gốc: 400.000 VND
    * Giảm giá trực tiếp: 10%
* 1 sản phẩm B:

    * Giá gốc: 300.000 VND
    * Không giảm giá
* Coupon:

    * Giảm 50.000 VND
    * Điều kiện tối thiểu 500.000 VND
* Thành viên Gold:

    * Giảm 5%
* Khoảng cách giao hàng:

    * 12 km

### Bước 5

Sinh class Java:

```java
public class OrderCalculator {
    public BigDecimal calculateTotal(Order order)
}
```

Yêu cầu:

* Dùng BigDecimal.
* Không dùng double hoặc float.
* Có comment giải thích từng bước.
* Mã nguồn chuẩn production.

## Expected Output

1. Thứ tự xử lý chuẩn.
2. Công thức tính.
3. Dry-run chi tiết.
4. Kết quả cuối cùng.
5. Class Java hoàn chỉnh.

## Format

Trình bày bằng Markdown.
Giải thích từng bước rõ ràng.
-----------------------------

# 3. Minh chứng chạy thực tế (Mẫu phản hồi AI)

# Phân tích thứ tự xử lý

Thứ tự đúng:

1. Tính tổng tiền gốc.
2. Trừ giảm giá sản phẩm.
3. Áp dụng Coupon.
4. Áp dụng giảm giá thành viên.
5. Tính phí vận chuyển.
6. Tính VAT.
7. Tính tổng thanh toán.

Lý do:

* Coupon phải áp dụng sau khi đã xác định giá thực tế của sản phẩm.
* Giảm giá thành viên được tính trên số tiền còn lại sau coupon.
* VAT luôn tính trên số tiền sau tất cả chiết khấu.
* Phí vận chuyển phụ thuộc vào tổng tiền sau giảm giá.

---

# Công thức

## Tổng tiền gốc

```text
Subtotal = Σ(Price × Quantity)
```

## Sau giảm giá sản phẩm

```text
AfterProductDiscount =
Subtotal - ProductDiscount
```

## Sau Coupon

```text
AfterCoupon =
AfterProductDiscount - CouponValue
```

## Sau giảm giá thành viên

```text
AfterLoyalty =
AfterCoupon - LoyaltyDiscount
```

## VAT

```text
VAT =
AfterLoyalty × 10%
```

## Shipping

```text
Nếu <= 10km:
Shipping = 30.000

Nếu >10km:
Shipping =
30.000 + (Distance - 10) × 5.000
```

## Tổng cuối cùng

```text
FinalTotal =
AfterLoyalty + VAT + Shipping
```

---

# Dry-run

## Bước 1: Tính tổng tiền gốc

Sản phẩm A:

```text
400.000 × 2 = 800.000
```

Sản phẩm B:

```text
300.000 × 1 = 300.000
```

Tổng:

```text
1.100.000
```

---

## Bước 2: Giảm giá sản phẩm

Sản phẩm A giảm 10%

```text
800.000 × 10%
= 80.000
```

Sau giảm:

```text
1.100.000 - 80.000
= 1.020.000
```

---

## Bước 3: Coupon

Đơn hàng đạt điều kiện tối thiểu 500.000

Giảm:

```text
50.000
```

Sau coupon:

```text
1.020.000 - 50.000
= 970.000
```

---

## Bước 4: Thành viên Gold

```text
970.000 × 5%
= 48.500
```

Sau giảm:

```text
970.000 - 48.500
= 921.500
```

---

## Bước 5: Tính phí vận chuyển

Khoảng cách:

```text
12 km
```

Vượt:

```text
2 km
```

Phí:

```text
30.000 + (2 × 5.000)
= 40.000
```

---

## Bước 6: VAT

```text
921.500 × 10%
= 92.150
```

---

## Bước 7: Tổng thanh toán

```text
921.500
+ 92.150
+ 40.000
= 1.053.650
```

# Kết quả cuối cùng

```text
1.053.650 VND
```

---

# Java OrderCalculator

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class OrderCalculator {

    private static final BigDecimal VAT_RATE =
            new BigDecimal("0.10");

    private static final BigDecimal GOLD_DISCOUNT =
            new BigDecimal("0.05");

    public BigDecimal calculateTotal(Order order) {

        BigDecimal subtotal =
                calculateSubtotal(order);

        BigDecimal productDiscount =
                calculateProductDiscount(order);

        BigDecimal afterProductDiscount =
                subtotal.subtract(productDiscount);

        BigDecimal couponValue =
                calculateCoupon(order, afterProductDiscount);

        BigDecimal afterCoupon =
                afterProductDiscount.subtract(couponValue);

        BigDecimal loyaltyDiscount =
                afterCoupon.multiply(GOLD_DISCOUNT);

        BigDecimal afterLoyalty =
                afterCoupon.subtract(loyaltyDiscount);

        BigDecimal shippingFee =
                calculateShipping(order.getDistanceKm(),
                        afterLoyalty);

        BigDecimal vat =
                afterLoyalty.multiply(VAT_RATE);

        return afterLoyalty
                .add(vat)
                .add(shippingFee)
                .setScale(0, RoundingMode.HALF_UP);
    }

    private BigDecimal calculateSubtotal(Order order) {
        return order.getItems()
                .stream()
                .map(i -> i.getPrice()
                        .multiply(BigDecimal.valueOf(i.getQuantity())))
                .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    private BigDecimal calculateProductDiscount(Order order) {
        return order.getItems()
                .stream()
                .map(i -> i.getPrice()
                        .multiply(i.getDiscountPercent())
                        .multiply(BigDecimal.valueOf(i.getQuantity())))
                .reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    private BigDecimal calculateCoupon(
            Order order,
            BigDecimal currentAmount) {

        if (currentAmount.compareTo(
                new BigDecimal("500000")) >= 0) {

            return new BigDecimal("50000");
        }

        return BigDecimal.ZERO;
    }

    private BigDecimal calculateShipping(
            int distanceKm,
            BigDecimal amountBeforeVat) {

        if (amountBeforeVat.compareTo(
                new BigDecimal("1000000")) > 0) {

            return BigDecimal.ZERO;
        }

        if (distanceKm <= 10) {
            return new BigDecimal("30000");
        }

        int extraKm = distanceKm - 10;

        return new BigDecimal("30000")
                .add(new BigDecimal(extraKm * 5000));
    }
}
```

# Kết luận

Thuật toán phải tuân thủ đúng thứ tự:

```text
Tổng tiền gốc
→ Giảm giá sản phẩm
→ Coupon
→ Giảm giá thành viên
→ Phí vận chuyển
→ VAT
→ Tổng thanh toán
```

Với dữ liệu kiểm thử đã cho, kết quả cuối cùng là:

```text
1.053.650 VND
```
 