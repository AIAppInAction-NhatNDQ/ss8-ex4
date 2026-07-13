BÀI 4: Thực hành Viết Unit Test

PHẦN 1: PHÁC THẢO CÁC KỊCH BẢN KIỂM THỬ BIÊN

1. ĐỐI VỚI TRANSACTIONPARSER:
   a) Chuỗi JSON rỗng hoặc null -> trả về danh sách rỗng, không ném ngoại lệ.
   b) Chuỗi JSON bị lỗi định dạng (malformed) -> trả về danh sách rỗng, log lỗi.
   c) JSON chứa số tiền âm -> bỏ qua dòng đó, trả về danh sách rỗng hoặc chỉ chứa các dòng hợp lệ.
   d) JSON chứa amount là chuỗi "abc" -> bỏ qua.
   e) JSON chứa status "PENDING" -> bỏ qua.
   f) JSON chứa transactionDate sai định dạng -> bỏ qua.
   g) JSON đúng định dạng hoàn toàn -> trả về danh sách đúng số lượng, dữ liệu chính xác.
   h) JSON chứa hỗn hợp dòng tốt và dòng xấu -> chỉ giữ lại dòng tốt.
   i) JSON có id null hoặc rỗng -> bỏ qua.

2. ĐỐI VỚI LEDGERBALANCECALCULATOR:
   a) Danh sách Account null -> trả về 0, không ném NullPointerException.
   b) Danh sách Account rỗng -> trả về 0.
   c) Danh sách chứa tài khoản có balance âm -> bỏ qua tài khoản đó.
   d) Danh sách chứa tài khoản null -> bỏ qua, không gây lỗi.
   e) activeOnly = true: chỉ tính tài khoản có status "ACTIVE" và balance > 0.
   f) activeOnly = false: tính tất cả tài khoản có balance > 0 không phân biệt status.
   g) Tất cả tài khoản đều balance = 0 hoặc âm -> trả về 0.
   h) Kiểm tra tính đúng đắn: so sánh kết quả với giá trị tính tay.

PHẦN 2: NỘI DUNG PROMPT KIỂM THỬ LOGIC

--- BẮT ĐẦU PROMPT ---

Bạn là Senior QA Engineer chuyên viết unit test cho hệ thống ngân hàng SecureBank. Hãy tạo bộ unit test hoàn chỉnh cho 2 class sau:

[Công nghệ sử dụng]
- JUnit 5 (phiên bản mới nhất)
- Mockito để mock dependencies (nếu có)
- AssertJ để assert kết quả (tùy chọn)

[Class 1: TransactionParser]
Vị trí: com.securebank.parser.TransactionParser
Phương thức cần test: List<TransactionDTO> parse(String rawJson)
TransactionDTO là record: record TransactionDTO(String id, BigDecimal amount, String status, LocalDateTime localDateTime)

Yêu cầu test cases cho TransactionParser:
1. Test JSON null -> trả về danh sách rỗng.
2. Test JSON chuỗi rỗng "" -> trả về danh sách rỗng.
3. Test JSON malformed (thiếu dấu ngoặc) -> trả về danh sách rỗng.
4. Test JSON với amount âm: [{"id":"T1","amount":-100,"status":"SUCCESS","transactionDate":"2024-01-01T10:00:00"}] -> trả về danh sách rỗng.
5. Test JSON với amount là chuỗi "abc" -> trả về danh sách rỗng.
6. Test JSON với status "PENDING" -> trả về danh sách rỗng.
7. Test JSON với transactionDate sai định dạng "2024/01/01" -> trả về danh sách rỗng.
8. Test JSON đúng định dạng với 3 giao dịch hợp lệ -> trả về danh sách có 3 phần tử, kiểm tra từng field.
9. Test JSON hỗn hợp: 2 dòng tốt, 2 dòng xấu -> trả về danh sách có 2 phần tử đúng.
10. Test JSON với id null -> bỏ qua dòng đó.

[Class 2: LedgerBalanceCalculator]
Vị trí: com.securebank.calculator.LedgerBalanceCalculator
Phương thức cần test: double calculateTotalBalanceByBranch(List<Account> accounts, String branchCode, boolean filterActiveOnly)
Account là POJO: id, branch, status, balance (có getter)

Yêu cầu test cases cho LedgerBalanceCalculator:
1. Test accounts list null -> trả về 0.0.
2. Test accounts list rỗng -> trả về 0.0.
3. Test accounts chứa phần tử null -> bỏ qua phần tử null, trả về kết quả đúng.
4. Test tất cả accounts có balance âm -> trả về 0.0.
5. Test activeOnly = true: chỉ tính accounts có status "ACTIVE" và balance > 0.
6. Test activeOnly = false: tính tất cả accounts có balance > 0 không phân biệt status.
7. Test với branchCode khớp một phần accounts -> chỉ tính accounts thuộc branch đó.
8. Test tính đúng đắn: tạo 5 accounts với số liệu cụ thể, tính tay kết quả và so sánh.

[Ràng buộc đầu ra]
1. Mã nguồn JUnit 5 sạch, có đầy đủ import.
2. Sử dụng @DisplayName để mô tả test case bằng tiếng Việt.
3. Sử dụng @Test cho mỗi phương thức kiểm thử.
4. Code có chú thích bằng tiếng Việt để dễ đọc.
5. TransactionParserTest không cần mock (không có dependency), LedgerBalanceCalculatorTest cũng không cần mock (chỉ tính toán thuần túy).

--- KẾT THÚC PROMPT ---

PHẦN 3: MINH CHỨNG PHẢN HỒI CỦA AI

--- BẮT ĐẦU PHẢN HỒI CỦA AI ---

TransactionParserTest.java:

package com.securebank.parser;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

@DisplayName("Unit Test cho TransactionParser")
class TransactionParserTest {

    private TransactionParser transactionParser;

    @BeforeEach
    void setUp() {
        transactionParser = new TransactionParser();
    }

    @Test
    @DisplayName("Test JSON null tra ve danh sach rong")
    void testParseWithNullJson() {
        List<TransactionDTO> result = transactionParser.parse(null);
        assertNotNull(result);
        assertTrue(result.isEmpty());
    }

    @Test
    @DisplayName("Test JSON chuoi rong tra ve danh sach rong")
    void testParseWithEmptyJson() {
        List<TransactionDTO> result = transactionParser.parse("");
        assertNotNull(result);
        assertTrue(result.isEmpty());
    }

    @Test
    @DisplayName("Test JSON malformed thieu dau ngoac tra ve danh sach rong")
    void testParseWithMalformedJson() {
        String malformedJson = "[{\"id\":\"T1\", \"amount\":100}";
        List<TransactionDTO> result = transactionParser.parse(malformedJson);
        assertNotNull(result);
        assertTrue(result.isEmpty());
    }

    @Test
    @DisplayName("Test JSON voi amount am bo qua dong do")
    void testParseWithNegativeAmount() {
        String json = "[{\"id\":\"T1\",\"amount\":-100,\"status\":\"SUCCESS\",\"transactionDate\":\"2024-01-01T10:00:00\"}]";
        List<TransactionDTO> result = transactionParser.parse(json);
        assertNotNull(result);
        assertTrue(result.isEmpty());
    }

    @Test
    @DisplayName("Test JSON voi amount la chuoi abc bo qua dong do")
    void testParseWithInvalidAmountString() {
        String json = "[{\"id\":\"T1\",\"amount\":\"abc\",\"status\":\"SUCCESS\",\"transactionDate\":\"2024-01-01T10:00:00\"}]";
        List<TransactionDTO> result = transactionParser.parse(json);
        assertNotNull(result);
        assertTrue(result.isEmpty());
    }

    @Test
    @DisplayName("Test JSON voi status PENDING khong hop le bo qua")
    void testParseWithInvalidStatus() {
        String json = "[{\"id\":\"T1\",\"amount\":100,\"status\":\"PENDING\",\"transactionDate\":\"2024-01-01T10:00:00\"}]";
        List<TransactionDTO> result = transactionParser.parse(json);
        assertNotNull(result);
        assertTrue(result.isEmpty());
    }

    @Test
    @DisplayName("Test JSON voi transactionDate sai dinh dang bo qua")
    void testParseWithInvalidDate() {
        String json = "[{\"id\":\"T1\",\"amount\":100,\"status\":\"SUCCESS\",\"transactionDate\":\"2024/01/01 10:00\"}]";
        List<TransactionDTO> result = transactionParser.parse(json);
        assertNotNull(result);
        assertTrue(result.isEmpty());
    }

    @Test
    @DisplayName("Test JSON dung dinh dang voi 3 giao dich hop le")
    void testParseWithValidJson() {
        String json = "[" +
                "{\"id\":\"T1\",\"amount\":1000,\"status\":\"SUCCESS\",\"transactionDate\":\"2024-01-01T10:00:00\"}," +
                "{\"id\":\"T2\",\"amount\":2000,\"status\":\"FAILED\",\"transactionDate\":\"2024-01-02T11:00:00\"}," +
                "{\"id\":\"T3\",\"amount\":3000,\"status\":\"SUCCESS\",\"transactionDate\":\"2024-01-03T12:00:00\"}" +
                "]";
        List<TransactionDTO> result = transactionParser.parse(json);
        assertNotNull(result);
        assertEquals(3, result.size());

        TransactionDTO first = result.get(0);
        assertEquals("T1", first.id());
        assertEquals(new BigDecimal("1000"), first.amount());
        assertEquals("SUCCESS", first.status());
        assertEquals(LocalDateTime.of(2024, 1, 1, 10, 0, 0), first.localDateTime());

        TransactionDTO second = result.get(1);
        assertEquals("T2", second.id());
        assertEquals("FAILED", second.status());

        TransactionDTO third = result.get(2);
        assertEquals("T3", third.id());
        assertEquals("SUCCESS", third.status());
    }

    @Test
    @DisplayName("Test JSON hon hop 2 dong tot 2 dong xau chi giu lai 2 dong tot")
    void testParseWithMixedValidAndInvalid() {
        String json = "[" +
                "{\"id\":\"T1\",\"amount\":1000,\"status\":\"SUCCESS\",\"transactionDate\":\"2024-01-01T10:00:00\"}," +
                "{\"id\":\"T2\",\"amount\":-500,\"status\":\"SUCCESS\",\"transactionDate\":\"2024-01-02T11:00:00\"}," +
                "{\"id\":\"\",\"amount\":2000,\"status\":\"SUCCESS\",\"transactionDate\":\"2024-01-03T12:00:00\"}," +
                "{\"id\":\"T4\",\"amount\":3000,\"status\":\"FAILED\",\"transactionDate\":\"2024-01-04T13:00:00\"}" +
                "]";
        List<TransactionDTO> result = transactionParser.parse(json);
        assertNotNull(result);
        assertEquals(2, result.size());
        assertEquals("T1", result.get(0).id());
        assertEquals("T4", result.get(1).id());
    }

    @Test
    @DisplayName("Test JSON voi id null bo qua dong do")
    void testParseWithNullId() {
        String json = "[{\"amount\":100,\"status\":\"SUCCESS\",\"transactionDate\":\"2024-01-01T10:00:00\"}]";
        List<TransactionDTO> result = transactionParser.parse(json);
        assertNotNull(result);
        assertTrue(result.isEmpty());
    }
}

LedgerBalanceCalculatorTest.java:

package com.securebank.calculator;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import java.util.Arrays;
import java.util.Collections;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

@DisplayName("Unit Test cho LedgerBalanceCalculator")
class LedgerBalanceCalculatorTest {

    private LedgerBalanceCalculator calculator;

    @BeforeEach
    void setUp() {
        calculator = new LedgerBalanceCalculator();
    }

    @Test
    @DisplayName("Test danh sach accounts null tra ve 0")
    void testCalculateWithNullAccounts() {
        double result = calculator.calculateTotalBalanceByBranch(null, "BR001", false);
        assertEquals(0.0, result);
    }

    @Test
    @DisplayName("Test danh sach accounts rong tra ve 0")
    void testCalculateWithEmptyAccounts() {
        double result = calculator.calculateTotalBalanceByBranch(Collections.emptyList(), "BR001", false);
        assertEquals(0.0, result);
    }

    @Test
    @DisplayName("Test danh sach chua phan tu null bo qua phan tu null")
    void testCalculateWithNullAccountInList() {
        List<Account> accounts = Arrays.asList(
                new Account("A1", "BR001", "ACTIVE", 1000),
                null,
                new Account("A2", "BR001", "ACTIVE", 2000)
        );
        double result = calculator.calculateTotalBalanceByBranch(accounts, "BR001", true);
        assertEquals(3000.0, result);
    }

    @Test
    @DisplayName("Test tat ca accounts co balance am tra ve 0")
    void testCalculateWithAllNegativeBalances() {
        List<Account> accounts = Arrays.asList(
                new Account("A1", "BR001", "ACTIVE", -100),
                new Account("A2", "BR001", "ACTIVE", -200)
        );
        double result = calculator.calculateTotalBalanceByBranch(accounts, "BR001", true);
        assertEquals(0.0, result);
    }

    @Test
    @DisplayName("Test activeOnly=true chi tinh account ACTIVE va balance > 0")
    void testCalculateWithActiveOnlyTrue() {
        List<Account> accounts = Arrays.asList(
                new Account("A1", "BR001", "ACTIVE", 1000),
                new Account("A2", "BR001", "INACTIVE", 2000),
                new Account("A3", "BR001", "ACTIVE", -500)
        );
        double result = calculator.calculateTotalBalanceByBranch(accounts, "BR001", true);
        assertEquals(1000.0, result);
    }

    @Test
    @DisplayName("Test activeOnly=false tinh tat ca balance > 0 khong phan biet status")
    void testCalculateWithActiveOnlyFalse() {
        List<Account> accounts = Arrays.asList(
                new Account("A1", "BR001", "ACTIVE", 1000),
                new Account("A2", "BR001", "INACTIVE", 2000),
                new Account("A3", "BR001", "ACTIVE", -500)
        );
        double result = calculator.calculateTotalBalanceByBranch(accounts, "BR001", false);
        assertEquals(3000.0, result);
    }

    @Test
    @DisplayName("Test loc theo branchCode chi tinh account thuoc chi nhanh do")
    void testCalculateWithBranchFilter() {
        List<Account> accounts = Arrays.asList(
                new Account("A1", "BR001", "ACTIVE", 1000),
                new Account("A2", "BR002", "ACTIVE", 2000),
                new Account("A3", "BR001", "ACTIVE", 3000)
        );
        double result = calculator.calculateTotalBalanceByBranch(accounts, "BR001", true);
        assertEquals(4000.0, result);
    }

    @Test
    @DisplayName("Test tinh dung dan voi so lieu cu the")
    void testCalculateCorrectness() {
        // BR001 co A1(1000, ACTIVE), A3(-300, ACTIVE), A4(500, INACTIVE) -> activeOnly=true: 1000; activeOnly=false: 1500
        // BR002 co A2(2000, ACTIVE)
        List<Account> accounts = Arrays.asList(
                new Account("A1", "BR001", "ACTIVE", 1000),
                new Account("A2", "BR002", "ACTIVE", 2000),
                new Account("A3", "BR001", "ACTIVE", -300),
                new Account("A4", "BR001", "INACTIVE", 500)
        );

        double resultActiveTrue = calculator.calculateTotalBalanceByBranch(accounts, "BR001", true);
        assertEquals(1000.0, resultActiveTrue, "Chi tinh A1 vi balance > 0 va ACTIVE");

        double resultActiveFalse = calculator.calculateTotalBalanceByBranch(accounts, "BR001", false);
        assertEquals(1500.0, resultActiveFalse, "Tinh A1 (1000) + A4 (500) vi balance > 0");
    }
}

--- KẾT THÚC PHẢN HỒI CỦA AI ---