# Session 11 - Bài 5: Xây dựng workflow tích hợp

## 1. Thiết kế luồng What & Why

### Mục tiêu chức năng

Tính điểm thưởng Loyalty Points cho đơn hàng trong đợt Sale cuối tuần, dựa trên số tiền mua hàng, ngày mua hàng và hạng khách hàng.

### Input

- `orderAmount`: tổng tiền đơn hàng, đơn vị VNĐ.
- `purchaseDate`: ngày mua hàng.
- `isVipCustomer`: khách hàng có thuộc hạng VIP hay không.

### Output

- `loyaltyPoints`: số điểm thưởng cuối cùng, kiểu số nguyên.

### Quy tắc tính điểm

- Cứ tiêu 100.000 VNĐ thì được 1 điểm.
- Nếu mua vào Thứ 7 hoặc Chủ Nhật thì điểm sau bước cơ bản được nhân đôi.
- Nếu khách hàng VIP thì cộng thêm 20% vào điểm cuối cùng sau khi đã tính ưu đãi cuối tuần.
- Nếu đơn hàng âm thì dữ liệu không hợp lệ và phải báo lỗi.
- Nếu đơn hàng dưới 100.000 VNĐ thì điểm cơ bản là 0.
- Điểm là số nguyên, phần lẻ sau khi cộng VIP được làm tròn xuống để tránh phát sinh điểm ảo.

### Sơ đồ xử lý

```text
Nhận orderAmount, purchaseDate, isVipCustomer
        |
        v
Kiểm tra orderAmount >= 0 và purchaseDate khác null
        |
        v
basePoints = orderAmount / 100000, lấy phần nguyên
        |
        v
Nếu purchaseDate là Thứ 7 hoặc Chủ Nhật
        |
        v
points = basePoints * 2
        |
        v
Nếu khách hàng VIP
        |
        v
points = points + 20%
        |
        v
Làm tròn xuống và trả về loyaltyPoints
```

## 2. Workflow/Mega-Prompt đã sử dụng

```text
Vai trò:
Bạn là AI Solution Architect kiêm Senior Java Developer phụ trách chuyển hóa yêu cầu kinh doanh thành mã nguồn production cho hệ thống TechShop.

Mục tiêu:
Từ yêu cầu thô về tính điểm thưởng Loyalty Points, hãy tạo trọn gói tài liệu logic ngắn, mã nguồn Java, Javadoc và Unit Test JUnit 5 bao phủ edge cases.

Ngữ cảnh nghiệp vụ:
Ban giám đốc TechShop muốn tung ra tính năng "Tính điểm thưởng" trong đợt Sale cuối tuần với 3 luật:
1. Cứ tiêu 100.000 VNĐ thì được 1 điểm thưởng.
2. Nếu mua hàng vào cuối tuần, tức Thứ 7 hoặc Chủ Nhật, thì tổng số điểm được nhân đôi.
3. Khách hàng VIP luôn được cộng thêm 20% vào số điểm cuối cùng sau khi đã tính các ưu đãi khác.

Ràng buộc kỹ thuật:
- Dùng Java 17.
- Tạo class LoyaltyPointCalculator.
- Method chính tên calculatePoints.
- Input gồm orderAmount, purchaseDate và isVipCustomer.
- orderAmount âm phải ném IllegalArgumentException.
- purchaseDate null phải ném IllegalArgumentException.
- Điểm trả về là số nguyên kiểu long.
- Phần lẻ sau khi cộng 20% VIP được làm tròn xuống.
- Code phải có Javadoc đầy đủ.
- Unit Test dùng JUnit 5.
- Test phải bao phủ: đơn hàng dưới 100.000, đúng 100.000, ngày thường, cuối tuần, VIP cuối tuần, đơn hàng âm, purchaseDate null.

Định dạng đầu ra:
1. Tóm tắt logic.
2. Mã nguồn Java trong code block.
3. Mã nguồn JUnit 5 trong code block.
4. Bảng test case và kết quả kỳ vọng.
```

## 3. Text log kiểm chứng thực tế

````text
Người dùng:
Vai trò:
Bạn là AI Solution Architect kiêm Senior Java Developer phụ trách chuyển hóa yêu cầu kinh doanh thành mã nguồn production cho hệ thống TechShop.

Mục tiêu:
Từ yêu cầu thô về tính điểm thưởng Loyalty Points, hãy tạo trọn gói tài liệu logic ngắn, mã nguồn Java, Javadoc và Unit Test JUnit 5 bao phủ edge cases.

Ngữ cảnh nghiệp vụ:
Ban giám đốc TechShop muốn tung ra tính năng "Tính điểm thưởng" trong đợt Sale cuối tuần với 3 luật:
1. Cứ tiêu 100.000 VNĐ thì được 1 điểm thưởng.
2. Nếu mua hàng vào cuối tuần, tức Thứ 7 hoặc Chủ Nhật, thì tổng số điểm được nhân đôi.
3. Khách hàng VIP luôn được cộng thêm 20% vào số điểm cuối cùng sau khi đã tính các ưu đãi khác.

Ràng buộc kỹ thuật:
- Dùng Java 17.
- Tạo class LoyaltyPointCalculator.
- Method chính tên calculatePoints.
- Input gồm orderAmount, purchaseDate và isVipCustomer.
- orderAmount âm phải ném IllegalArgumentException.
- purchaseDate null phải ném IllegalArgumentException.
- Điểm trả về là số nguyên kiểu long.
- Phần lẻ sau khi cộng 20% VIP được làm tròn xuống.
- Code phải có Javadoc đầy đủ.
- Unit Test dùng JUnit 5.
- Test phải bao phủ: đơn hàng dưới 100.000, đúng 100.000, ngày thường, cuối tuần, VIP cuối tuần, đơn hàng âm, purchaseDate null.

Định dạng đầu ra:
1. Tóm tắt logic.
2. Mã nguồn Java trong code block.
3. Mã nguồn JUnit 5 trong code block.
4. Bảng test case và kết quả kỳ vọng.

AI:
# 1. Tóm tắt logic

Hệ thống tính điểm thưởng dựa trên tổng tiền đơn hàng. Mỗi 100.000 VNĐ tạo ra 1 điểm cơ bản. Nếu đơn hàng phát sinh vào Thứ 7 hoặc Chủ Nhật, điểm cơ bản được nhân đôi. Nếu khách hàng là VIP, hệ thống cộng thêm 20% trên số điểm sau khi đã áp dụng ưu đãi cuối tuần. Kết quả cuối cùng là số nguyên kiểu long và phần lẻ được làm tròn xuống.

# 2. Mã nguồn Java

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.time.DayOfWeek;
import java.time.LocalDate;
import java.util.Objects;

/**
 * Calculates loyalty points for TechShop orders.
 *
 * <p>Business rules:</p>
 * <ul>
 *     <li>Every 100,000 VND spent grants 1 base point.</li>
 *     <li>Orders placed on Saturday or Sunday receive double points.</li>
 *     <li>VIP customers receive an extra 20% after all other promotions.</li>
 * </ul>
 */
public class LoyaltyPointCalculator {

    private static final BigDecimal AMOUNT_PER_POINT = BigDecimal.valueOf(100_000);
    private static final BigDecimal VIP_MULTIPLIER = BigDecimal.valueOf(1.2);

    /**
     * Calculates final loyalty points for an order.
     *
     * @param orderAmount total order amount in VND
     * @param purchaseDate date when the order is placed
     * @param isVipCustomer true if the customer is VIP
     * @return final loyalty points, rounded down to a whole number
     * @throws IllegalArgumentException if orderAmount is negative or purchaseDate is null
     */
    public long calculatePoints(BigDecimal orderAmount, LocalDate purchaseDate, boolean isVipCustomer) {
        Objects.requireNonNull(orderAmount, "Order amount must not be null");
        if (purchaseDate == null) {
            throw new IllegalArgumentException("Purchase date must not be null");
        }
        if (orderAmount.compareTo(BigDecimal.ZERO) < 0) {
            throw new IllegalArgumentException("Order amount must not be negative");
        }

        BigDecimal points = orderAmount.divideToIntegralValue(AMOUNT_PER_POINT);

        if (isWeekend(purchaseDate)) {
            points = points.multiply(BigDecimal.valueOf(2));
        }

        if (isVipCustomer) {
            points = points.multiply(VIP_MULTIPLIER);
        }

        return points.setScale(0, RoundingMode.DOWN).longValue();
    }

    private boolean isWeekend(LocalDate purchaseDate) {
        DayOfWeek dayOfWeek = purchaseDate.getDayOfWeek();
        return dayOfWeek == DayOfWeek.SATURDAY || dayOfWeek == DayOfWeek.SUNDAY;
    }
}
```

# 3. Mã nguồn JUnit 5

```java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import java.math.BigDecimal;
import java.time.LocalDate;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;

class LoyaltyPointCalculatorTest {

    private LoyaltyPointCalculator calculator;

    @BeforeEach
    void setUp() {
        calculator = new LoyaltyPointCalculator();
    }

    @Test
    @DisplayName("Should return 0 point when order amount is below 100,000 VND")
    void shouldReturnZeroWhenAmountBelowThreshold() {
        long points = calculator.calculatePoints(
                BigDecimal.valueOf(99_999),
                LocalDate.of(2026, 6, 29),
                false
        );

        assertEquals(0, points);
    }

    @Test
    @DisplayName("Should return 1 point when order amount is exactly 100,000 VND on weekday")
    void shouldReturnOnePointAtExactThreshold() {
        long points = calculator.calculatePoints(
                BigDecimal.valueOf(100_000),
                LocalDate.of(2026, 6, 29),
                false
        );

        assertEquals(1, points);
    }

    @Test
    @DisplayName("Should calculate base points on weekday for non-VIP customer")
    void shouldCalculateBasePointsOnWeekday() {
        long points = calculator.calculatePoints(
                BigDecimal.valueOf(550_000),
                LocalDate.of(2026, 6, 29),
                false
        );

        assertEquals(5, points);
    }

    @Test
    @DisplayName("Should double points on Saturday")
    void shouldDoublePointsOnSaturday() {
        long points = calculator.calculatePoints(
                BigDecimal.valueOf(500_000),
                LocalDate.of(2026, 7, 4),
                false
        );

        assertEquals(10, points);
    }

    @Test
    @DisplayName("Should double points on Sunday and add 20 percent for VIP")
    void shouldApplyWeekendAndVipBonus() {
        long points = calculator.calculatePoints(
                BigDecimal.valueOf(500_000),
                LocalDate.of(2026, 7, 5),
                true
        );

        assertEquals(12, points);
    }

    @Test
    @DisplayName("Should round down VIP fractional points")
    void shouldRoundDownVipFractionalPoints() {
        long points = calculator.calculatePoints(
                BigDecimal.valueOf(100_000),
                LocalDate.of(2026, 6, 29),
                true
        );

        assertEquals(1, points);
    }

    @Test
    @DisplayName("Should throw exception when order amount is negative")
    void shouldThrowExceptionWhenAmountIsNegative() {
        assertThrows(
                IllegalArgumentException.class,
                () -> calculator.calculatePoints(
                        BigDecimal.valueOf(-1),
                        LocalDate.of(2026, 6, 29),
                        false
                )
        );
    }

    @Test
    @DisplayName("Should throw exception when purchase date is null")
    void shouldThrowExceptionWhenPurchaseDateIsNull() {
        assertThrows(
                IllegalArgumentException.class,
                () -> calculator.calculatePoints(
                        BigDecimal.valueOf(100_000),
                        null,
                        false
                )
        );
    }
}
```

# 4. Bảng test case và kết quả kỳ vọng

| Test case | Input | Kết quả kỳ vọng |
|---|---|---|
| Đơn hàng dưới 100.000 | 99.999, ngày thường, không VIP | 0 |
| Đơn hàng đúng 100.000 | 100.000, ngày thường, không VIP | 1 |
| Đơn hàng ngày thường | 550.000, ngày thường, không VIP | 5 |
| Đơn hàng Thứ 7 | 500.000, Thứ 7, không VIP | 10 |
| Đơn hàng Chủ Nhật VIP | 500.000, Chủ Nhật, VIP | 12 |
| VIP có điểm lẻ | 100.000, ngày thường, VIP | 1 |
| Đơn hàng âm | -1 | Ném IllegalArgumentException |
| Ngày mua null | purchaseDate null | Ném IllegalArgumentException |
````
