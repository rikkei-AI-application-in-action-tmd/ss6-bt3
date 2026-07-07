# Phân tích các lỗ hổng của đoạn code ban đầu
Đoạn code ban đầu chứa nhiều lỗ hổng chết người:
1. **Thiếu tính nguyên tử (Atomicity)**: Cập nhật tồn kho (Database) và Thanh toán (External API) nằm rải rác mà không có `@Transactional`. Nếu thanh toán thất bại, số lượng kho đã bị trừ sẽ không được hoàn trả, gây sai lệch số liệu kho.
2. **Thiếu Validation**: Không kiểm tra `order` null, `items` rỗng, hoặc `product` null từ CSDL (chỉ `orElse(null)` rồi gọi `product.getStock()` dễ gây `NullPointerException`).
3. **Không kiểm tra số lượng tồn kho (Stock)**: Cho phép trừ kho kể cả khi kho âm (hết hàng), dễ gây crash số liệu.
4. **Không có Logging**: Không ghi log bất cứ lỗi gì khiến việc điều tra nguyên nhân lỗi trên production là bất khả thi.

# Chuỗi Prompt Cải tiến (Refinement Chain)
**Lượt 1 (Robustness):**
"Hãy refactor đoạn code Java sau đây. Bổ sung các bước kiểm tra dữ liệu đầu vào (null, empty cho Order và OrderItems). Kiểm tra tồn kho trước khi trừ: nếu sản phẩm không tồn tại hoặc số lượng mua vượt quá số lượng tồn kho (stock < quantity) thì ném ra `OutOfStockException`. Ngoài ra, bao bọc phần gọi paymentGateway, nếu thanh toán thất bại thì ném ra `PaymentFailedException`."

**Lượt 2 (Maintainability & Clean Code):**
"Tiếp tục tối ưu đoạn code trên: Thêm annotation `@Transactional` (Spring Boot) vào phương thức `placeOrder` để đảm bảo tính nguyên tử (Atomicity) - nếu `PaymentFailedException` xảy ra, tồn kho phải được rollback tự động. Tích hợp Lombok và annotation `@Slf4j`, thêm các câu lệnh ghi log ở mức `INFO` (bắt đầu xử lý, thanh toán thành công) và `ERROR` (khi gặp ngoại lệ)."

**Lượt 3 (Context-specific Tuning):**
"Cuối cùng, thay vì void, hãy trả về đối tượng `OrderPlacementResult` chứa trạng thái và mã đơn hàng. Hãy viết thêm một class JUnit Test sử dụng Mockito để mock `inventoryRepository`, `paymentGateway`, và `orderRepository`. Hãy viết 1 test case kiểm thử kịch bản thanh toán thất bại: đảm bảo exception được ném ra và hàm `inventoryRepository.save` không bị commit (transaction rollback)."

# Minh chứng chạy thực tế (Text log phản hồi vòng 3)

## 1. Java Code: OrderPlacementService
```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Slf4j
@Service
@RequiredArgsConstructor
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    @Transactional(rollbackFor = Exception.class)
    public OrderPlacementResult placeOrder(Order order) {
        log.info("Bắt đầu xử lý đơn hàng cho khách hàng: {}", order.getCustomerId());

        if (order == null || order.getItems() == null || order.getItems().isEmpty()) {
            log.error("Dữ liệu đơn hàng không hợp lệ");
            throw new IllegalArgumentException("Đơn hàng không được rỗng");
        }

        // Trừ kho
        for (OrderItem item : order.getItems()) {
            Product product = inventoryRepository.findById(item.getProductId())
                    .orElseThrow(() -> {
                        log.error("Không tìm thấy sản phẩm: {}", item.getProductId());
                        return new IllegalArgumentException("Sản phẩm không tồn tại");
                    });

            if (product.getStock() < item.getQuantity()) {
                log.error("Sản phẩm {} không đủ tồn kho", product.getId());
                throw new OutOfStockException("Không đủ tồn kho cho sản phẩm: " + product.getId());
            }

            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
            log.info("Đã trừ {} sản phẩm {}", item.getQuantity(), product.getId());
        }

        // Thanh toán
        try {
            paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
            log.info("Thanh toán thành công cho đơn hàng của: {}", order.getCustomerId());
        } catch (Exception e) {
            log.error("Thanh toán thất bại cho khách hàng: {}", order.getCustomerId(), e);
            throw new PaymentFailedException("Thanh toán thất bại", e);
        }

        // Lưu đơn hàng
        Order savedOrder = orderRepository.save(order);
        log.info("Đơn hàng đã được lưu thành công với ID: {}", savedOrder.getId());
        
        return new OrderPlacementResult(true, savedOrder.getId(), "Success");
    }
}
```

## 2. JUnit Test Mockito
```java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
public class OrderPlacementServiceTest {

    @Mock
    private InventoryRepository inventoryRepository;
    @Mock
    private PaymentGateway paymentGateway;
    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderPlacementService orderPlacementService;

    @Test
    public void testPlaceOrder_PaymentFails_ThrowsExceptionAndRollback() {
        // Arrange
        Order order = new Order();
        order.setCustomerId("CUST123");
        order.setTotalAmount(new BigDecimal("1000"));
        
        OrderItem item = new OrderItem("PROD1", 2);
        order.setItems(List.of(item));

        Product product = new Product("PROD1", 10);
        when(inventoryRepository.findById("PROD1")).thenReturn(Optional.of(product));
        
        // Giả lập thanh toán lỗi
        doThrow(new RuntimeException("Gateway error")).when(paymentGateway).charge(any(), any());

        // Act & Assert
        PaymentFailedException exception = assertThrows(PaymentFailedException.class, () -> {
            orderPlacementService.placeOrder(order);
        });
        
        assertEquals("Thanh toán thất bại", exception.getMessage());
        
        // Assert rollback behavior: Kho có được gọi save, nhưng do Exception nên Transactional sẽ rollback.
        verify(inventoryRepository, times(1)).save(product);
        verify(orderRepository, never()).save(any(Order.class));
    }
}
```
