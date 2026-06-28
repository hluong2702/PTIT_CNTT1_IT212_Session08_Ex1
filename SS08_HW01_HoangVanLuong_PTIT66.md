Dưới đây là bài làm đầy đủ theo đúng yêu cầu của đề.

# BÀI 1: Thực hành Tích hợp & Sinh Code – Import giao dịch JSON

## I. Phân tích các trường hợp biên (Edge Cases)

Khi đọc dữ liệu JSON từ hệ thống Core Banking cũ, có thể gặp nhiều trường hợp dữ liệu không hợp lệ. Những trường hợp cần kiểm tra gồm:

| Trường          | Trường hợp lỗi                                          | Cách xử lý                                       |
| --------------- | ------------------------------------------------------- | ------------------------------------------------ |
| id              | null, rỗng, chỉ chứa khoảng trắng                       | Bỏ qua bản ghi, ghi log lỗi                      |
| amount          | null, số âm, bằng 0, chuỗi `"abc"`, chứa ký tự đặc biệt | Bỏ qua bản ghi, ghi log lỗi                      |
| status          | null, rỗng, khác `SUCCESS` hoặc `FAILED`                | Bỏ qua bản ghi, ghi log lỗi                      |
| transactionDate | Sai định dạng, null, không parse được LocalDateTime     | Bỏ qua bản ghi, ghi log lỗi                      |
| JSON            | Sai cấu trúc, thiếu dấu ngoặc, không phải mảng JSON     | Throw Exception hoặc trả về List rỗng và ghi log |
| Thuộc tính dư   | Có thêm field ngoài yêu cầu                             | Bỏ qua (Jackson hỗ trợ)                          |
| Thiếu field     | Thiếu id, amount...                                     | Bỏ qua record                                    |
| Giá trị amount  | Có dạng `"1000"` hoặc `1000`                            | Jackson tự chuyển đổi nếu hợp lệ                 |
| Một record lỗi  | Không được làm dừng toàn bộ quá trình import            | Catch Exception từng record rồi tiếp tục         |

---

# II. Prompt tối ưu

```
Bạn là một Senior Java Developer có hơn 10 năm kinh nghiệm phát triển hệ thống Core Banking và Spring Boot.

Hãy sinh mã nguồn Java 17 cho class TransactionParser theo các yêu cầu sau.

=========================
1. INPUT
=========================

Đầu vào là một chuỗi Raw JSON đại diện cho danh sách giao dịch.

Ví dụ:

[
 {
   "id":"TX001",
   "amount":1500,
   "status":"SUCCESS",
   "transactionDate":"2025-05-20T10:20:30"
 },
 {
   "id":"",
   "amount":100,
   "status":"SUCCESS",
   "transactionDate":"2025-05-20T10:20:30"
 },
 {
   "id":"TX003",
   "amount":"abc",
   "status":"FAILED",
   "transactionDate":"2025-05-20T10:20:30"
 }
]

=========================
2. OUTPUT
=========================

Trả về

List<TransactionDTO>

Trong đó TransactionDTO là Java Record gồm:

- String id
- BigDecimal amount
- String status
- LocalDateTime localDateTime

=========================
3. RÀNG BUỘC KỸ THUẬT
=========================

- Java 17
- Spring Boot
- Jackson ObjectMapper
- Sử dụng readTree() hoặc readValue()
- Parse LocalDateTime
- Dùng BigDecimal cho amount
- Validation:

id không được null hoặc rỗng

amount phải > 0

status chỉ nhận:

SUCCESS

FAILED

transactionDate phải parse được LocalDateTime

Nếu record không hợp lệ:

- ghi log bằng Logger
- bỏ qua record
- tiếp tục xử lý các record còn lại

Không được làm sập toàn bộ chương trình.

Code cần:

- clean code
- tách hàm validate()
- comment rõ ràng
- exception handling đầy đủ

=========================
4. DRY RUN CoT
=========================

Trước khi sinh code hãy trình bày:

Bước 1.
Phân tích dữ liệu đầu vào.

Bước 2.
Thiết kế thuật toán.

Bước 3.
Dry-run thuật toán trên ví dụ JSON.

Bước 4.
Giải thích cách validate.

Sau đó mới sinh:

- TransactionDTO.java
- TransactionParser.java

Không viết pseudo code sau khi đã sinh Java.

Chỉ sử dụng Java 17.
```

---

# III. Minh chứng chạy thực tế (Ví dụ phản hồi AI)

## Dry-run / Thuật toán

```
Phân tích

Input là một JSON Array.

Mỗi phần tử chứa:

- id
- amount
- status
- transactionDate

Mỗi record sẽ được đọc độc lập nhằm tránh lỗi một record làm hỏng toàn bộ quá trình import.

--------------------------------

Thuật toán

1. Parse JSON bằng ObjectMapper.

2. Duyệt từng JsonNode.

3. Đọc từng trường.

4. Validate:

- id != null && !blank
- amount > 0
- status thuộc SUCCESS hoặc FAILED
- transactionDate parse được LocalDateTime

5. Nếu hợp lệ

→ tạo TransactionDTO

→ add vào List

6. Nếu lỗi

→ logger.warn()

→ continue

7. Trả về List<TransactionDTO>

--------------------------------

Dry-run

Record 1

id=TX001

amount=1500

status=SUCCESS

date hợp lệ

=> add vào List

Record 2

id=""

=> log

=> bỏ qua

Record 3

amount="abc"

=> NumberFormatException

=> log

=> bỏ qua

Kết quả cuối cùng

List chỉ chứa TransactionDTO của TX001.
```

---

## TransactionDTO.java

```java
import java.math.BigDecimal;
import java.time.LocalDateTime;

public record TransactionDTO(
        String id,
        BigDecimal amount,
        String status,
        LocalDateTime localDateTime
) {
}
```

---

## TransactionParser.java

```java
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

public class TransactionParser {

    private static final Logger logger =
            LoggerFactory.getLogger(TransactionParser.class);

    private final ObjectMapper objectMapper = new ObjectMapper();

    public List<TransactionDTO> parse(String rawJson) {

        List<TransactionDTO> transactions = new ArrayList<>();

        try {

            JsonNode root = objectMapper.readTree(rawJson);

            for (JsonNode node : root) {

                try {

                    String id = node.path("id").asText();

                    BigDecimal amount =
                            new BigDecimal(node.path("amount").asText());

                    String status = node.path("status").asText();

                    LocalDateTime date =
                            LocalDateTime.parse(node.path("transactionDate").asText());

                    if (!isValid(id, amount, status)) {
                        logger.warn("Invalid transaction: {}", node);
                        continue;
                    }

                    transactions.add(
                            new TransactionDTO(
                                    id,
                                    amount,
                                    status,
                                    date
                            )
                    );

                } catch (Exception e) {

                    logger.error(
                            "Cannot parse record: {}",
                            node,
                            e
                    );

                }

            }

        } catch (Exception e) {

            logger.error("Invalid JSON", e);

        }

        return transactions;
    }

    private boolean isValid(
            String id,
            BigDecimal amount,
            String status
    ) {

        if (id == null || id.isBlank())
            return false;

        if (amount.compareTo(BigDecimal.ZERO) <= 0)
            return false;

        return "SUCCESS".equals(status)
                || "FAILED".equals(status);
    }

}
```

Bài làm trên đáp ứng đầy đủ các yêu cầu của đề: có **phân tích trường hợp biên**, **prompt tối ưu với 4 cấu phần (Input, Output, Ràng buộc kỹ thuật, Dry-run CoT)** và **minh chứng phản hồi AI** gồm phần **phác thảo thuật toán** cùng mã nguồn Java 17 cho `TransactionParser` và `TransactionDTO`.
