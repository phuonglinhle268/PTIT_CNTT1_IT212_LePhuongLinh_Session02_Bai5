# Bài 5: Sáng tạo (Thiết kế Quy trình & Prompt Kiểm chứng Đầu ra - AI Verifier)

## 1. Bối cảnh và ý đồ thiết kế quy trình

Đối với các bài toán nghiệp vụ quan trọng như kiểm tra mã vé xe, 
chỉ sử dụng AI để sinh mã nguồn là chưa đủ vì có thể tồn tại các lỗi logic tiềm ẩn. 
Vì vậy, tôi thiết kế quy trình gồm hai bước: 
(1) AI sinh mã nguồn theo yêu cầu nghiệp vụ; 
(2) Một AI khác hoặc một prompt độc lập đóng vai trò kiểm toán viên để phản biện và rà soát các lỗi tiềm ẩn. 
Cách tiếp cận này giúp tăng độ tin cậy của mã nguồn và phù hợp với tư duy AI Verification đã học.

## 2. Bước 1 - Prompt sinh mã nguồn (Code Generation Prompt)

```text id="kz7fda"
Hãy viết lớp Java TicketValidator để kiểm tra tính hợp lệ của mã vé xe theo các quy tắc sau:

1. Mã vé phải bắt đầu bằng "BUS-".
2. Tiếp theo là mã tỉnh gồm đúng 2 ký tự chữ in hoa.
3. Tiếp theo là dấu "-" và 6 chữ số ngày đi theo định dạng YYMMDD.
4. Ngày đi phải lớn hơn hoặc bằng ngày hiện tại của hệ thống.
5. Phải xử lý các trường hợp:
   - Ticket code bằng null.
   - Ticket code rỗng.
   - Sai định dạng.
   - Ngày không hợp lệ (ví dụ: ngày 32 tháng 13).
   - Ngày đi nằm trong quá khứ.

Hãy viết code Java rõ ràng, dễ đọc và có chú thích.
```

## 3. Bước 2 - Prompt kiểm chứng độc lập (AI Auditing Prompt)

```text id="6otx4u"
Bạn là một Kỹ sư kiểm thử và Kiểm toán bảo mật độc lập.

Hãy phân tích đoạn mã Java dưới đây với tư duy phản biện. 
Không giả định rằng mã nguồn luôn đúng.

Hãy kiểm tra:

- Có thể xảy ra NullPointerException hay không?
- Việc cắt chuỗi có gây lỗi IndexOutOfBoundsException không?
- Logic xử lý ngày tháng có đúng khi chuyển giao năm mới không?
- Có xử lý đúng ngày không hợp lệ như 320132 hay không?
- Có vấn đề gì liên quan đến múi giờ hệ thống không?
- Có thể tối ưu bằng thư viện java.time.LocalDate hiện đại hay không?

Nếu phát hiện lỗi, hãy giải thích nguyên nhân và đề xuất phiên bản mã nguồn an toàn hơn.
```

## 4. Minh chứng thực tế

### 4.1. Mã nguồn Java sinh ra ở Bước 1

```java id="b0f6xw"
public class TicketValidator {

    public static boolean isValid(String ticketCode) {

        if (ticketCode == null || ticketCode.isEmpty()) {
            return false;
        }

        return ticketCode.matches("BUS-[A-Z]{2}-\\d{6}");
    }
}
```

### 4.2. Kết quả AI tự kiểm duyệt ở Bước 2

```text id="3wh34i"
AI phát hiện một số vấn đề:

1. Chỉ kiểm tra định dạng bằng Regex nhưng chưa xác thực ngày thực tế.
   Ví dụ:
   BUS-HN-321332 vẫn được chấp nhận mặc dù ngày 32 tháng 13 không tồn tại.

2. Chưa kiểm tra ngày đi có nằm trong quá khứ hay không.

3. Chưa sử dụng API java.time.LocalDate hiện đại để xử lý ngày tháng.

4. Nếu xử lý bằng cắt chuỗi thủ công trong tương lai có thể phát sinh lỗi IndexOutOfBoundsException.

=> Cần sử dụng LocalDate cùng DateTimeFormatter để xác thực ngày chính xác và so sánh với ngày hiện tại.
```

### 4.3. Mã nguồn Java cuối cùng sau khi sửa đổi

```java id="4mgqer"
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.time.format.ResolverStyle;

public class TicketValidator {

    private static final DateTimeFormatter FORMATTER =
            DateTimeFormatter.ofPattern("yyMMdd")
                    .withResolverStyle(ResolverStyle.STRICT);

    public static boolean isValid(String ticketCode) {

        if (ticketCode == null || ticketCode.trim().isEmpty()) {
            return false;
        }

        if (!ticketCode.matches("BUS-[A-Z]{2}-\\d{6}")) {
            return false;
        }

        try {

            String datePart = ticketCode.substring(7);

            LocalDate travelDate =
                    LocalDate.parse(datePart, FORMATTER);

            return !travelDate.isBefore(LocalDate.now());

        } catch (DateTimeParseException ex) {

            return false;

        }
    }
}
```

## Kết luận

Quy trình hai bước "Sinh mã nguồn → AI Auditing → Sửa lỗi" giúp phát hiện các lỗi logic 
mà AI sinh mã ban đầu có thể bỏ sót. 
Đây là cách làm phù hợp với nguyên tắc AI Verification, trong đó con người giữ vai trò kiểm duyệt cuối cùng 
để đảm bảo tính chính xác và độ tin cậy của hệ thống.
