# Bài 4: Thực hành Viết Unit Test

## Phác thảo các kịch bản kiểm thử biên cần thiết

### Đối với TransactionParser

| # | Test Case | Mô tả | Expected |
|---|-----------|-------|----------|
| TC1 | JSON null | Input là null | List rỗng, log warn |
| TC2 | JSON rỗng | Input là `""` | List rỗng, log warn |
| TC3 | JSON malformed | Chuỗi JSON không đúng cú pháp (thiếu ngoặc, dư dấu phẩy) | List rỗng, log error |
| TC4 | JSON không phải mảng | Input là object `{}` | List rỗng, log error |
| TC5 | Mảng rỗng | Input là `[]` | List rỗng, log info |
| TC6 | Giao dịch chuẩn | JSON đúng định dạng, đầy đủ field | List 1 phần tử đúng |
| TC7 | Thiếu id | Giao dịch không có trường `id` | Bỏ qua, log warn |
| TC8 | Id rỗng | `"id": ""` | Bỏ qua, log warn |
| TC9 | Amount là chuỗi chữ | `"amount": "abc"` | Bỏ qua, log warn |
| TC10 | Amount âm | `"amount": -50000` | Bỏ qua, log warn |
| TC11 | Amount bằng 0 | `"amount": 0` | Bỏ qua, log warn |
| TC12 | Amount chứa ký tự đặc biệt | `"amount": "$100"` | Bỏ qua, log warn |
| TC13 | Status không hợp lệ | `"status": "PENDING"` | Bỏ qua, log warn |
| TC14 | Status sai case | `"status": "success"` | Bỏ qua, log warn |
| TC15 | Status null | `"status": null` | Bỏ qua, log warn |
| TC16 | Date sai định dạng | `"transactionDate": "2025/03/15"` | Bỏ qua, log warn |
| TC17 | Date null | `"transactionDate": null` | Bỏ qua, log warn |
| TC18 | Hỗn hợp nhiều loại lỗi | Mảng chứa cả giao dịch đúng và sai | Chỉ trả về các giao dịch đúng |
| TC19 | Amount là số trong chuỗi | `"amount": "150000"` | Parse thành công |
| TC20 | Nhiều giao dịch đúng | Mảng 5 giao dịch chuẩn | List 5 phần tử |

### Đối với LedgerBalanceCalculator

| # | Test Case | Mô tả | Expected |
|---|-----------|-------|----------|
| TC21 | Danh sách null | accounts = null | 0, log warn |
| TC22 | Danh sách rỗng | accounts = [] | 0, log info |
| TC23 | Branch null | branch = null | 0, log warn |
| TC24 | Branch rỗng | branch = "" | 0, log warn |
| TC25 | Account trong list bị null | Một phần tử null | Bỏ qua, log warn |
| TC26 | Balance âm | Account có balance âm | Bỏ qua (balance > 0) |
| TC27 | Balance = 0 | Account có balance = 0 | Bỏ qua (balance > 0) |
| TC28 | activeOnly = true, status = ACTIVE | Account active, branch khớp | Tính vào tổng |
| TC29 | activeOnly = true, status = INACTIVE | Account inactive, branch khớp | Bỏ qua |
| TC30 | activeOnly = false | Lấy tất cả account branch khớp | Tính vào tổng |
| TC31 | Branch không khớp | Account thuộc branch khác | Bỏ qua |
| TC32 | Hỗn hợp | Nhiều account, một số khớp, một số không | Chỉ tính các account khớp |

---

## Nội dung Prompt kiểm thử logic

```
## Vai trò
Bạn là Senior QA Engineer chuyên viết unit test cho hệ thống ngân hàng SecureBank.

## Nhiệm vụ
Viết bộ unit test hoàn chỉnh bằng JUnit 5 kết hợp Mockito để kiểm thử hai class:
1. TransactionParser (com.securebank.parser)
2. LedgerBalanceCalculator (com.securebank.calculator)

## Chi tiết TransactionParser
TransactionParser có constructor nhận ObjectMapper (Jackson). Phương thức chính:
- List<TransactionDTO> parseTransactions(String rawJson)

TransactionDTO là record:
- String id
- BigDecimal amount
- String status
- LocalDateTime localDateTime

Logic xử lý:
- Nếu rawJson null/blank -> trả về empty list
- Nếu JSON malformed -> trả về empty list, log error
- Nếu không phải JSON array -> trả về empty list, log error
- Với từng phần tử: bỏ qua nếu thiếu id, id rỗng, amount <= 0, amount không parse được, status không phải SUCCESS/FAILED, date sai format
- Các giao dịch hợp lệ được add vào result list

## Chi tiết LedgerBalanceCalculator
Phương thức chính:
- BigDecimal calculateBranchBalance(List<Account> accounts, String branch, boolean activeOnly)

Logic xử lý:
- accounts null -> BigDecimal.ZERO
- branch null/blank -> BigDecimal.ZERO
- Account null -> skip
- Branch không khớp -> skip
- activeOnly = true -> chỉ lấy account có status = "ACTIVE"
- Chỉ tính account có balance > 0
- Dùng BigDecimal để tính tổng

## Yêu cầu kiểm thử (phải bao phủ):
1. TransactionParser: JSON null, JSON rỗng, JSON malformed, JSON không phải mảng, JSON đúng, amount âm, amount là chuỗi "abc", status sai, date sai, hỗn hợp lỗi.
2. LedgerBalanceCalculator: list null, list rỗng, account null, balance âm, activeOnly=true/false, branch mismatch, hỗn hợp.
3. Sử dụng @Mock, @InjectMocks, @ExtendWith(MockitoExtension.class).
4. Code sạch, có comment bằng tiếng Việt cho từng test method.

Xuất mã nguồn JUnit 5 hoàn chỉnh.
```

---

## Minh chứng chạy thực tế - Phản hồi của AI

```java
package com.securebank.parser;

import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Nested;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

@ExtendWith(MockitoExtension.class)
@DisplayName("Unit Test cho TransactionParser")
class TransactionParserTest {

    @Mock
    private ObjectMapper objectMapper;

    @InjectMocks
    private TransactionParser transactionParser;

    private ObjectMapper realMapper;

    @BeforeEach
    void setUp() {
        realMapper = new ObjectMapper();
        transactionParser = new TransactionParser(realMapper);
    }

    @Nested
    @DisplayName("Kiểm thử đầu vào không hợp lệ")
    class InvalidInputTests {

        @Test
        @DisplayName("Input null -> trả về list rỗng")
        void givenNullInput_whenParse_thenReturnEmptyList() {
            List<TransactionDTO> result = transactionParser.parseTransactions(null);
            assertTrue(result.isEmpty());
        }

        @Test
        @DisplayName("Input chuỗi rỗng -> trả về list rỗng")
        void givenEmptyString_whenParse_thenReturnEmptyList() {
            List<TransactionDTO> result = transactionParser.parseTransactions("");
            assertTrue(result.isEmpty());
        }

        @Test
        @DisplayName("Input chuỗi khoảng trắng -> trả về list rỗng")
        void givenBlankString_whenParse_thenReturnEmptyList() {
            List<TransactionDTO> result = transactionParser.parseTransactions("   ");
            assertTrue(result.isEmpty());
        }

        @Test
        @DisplayName("JSON malformed (thiếu dấu ngoặc) -> trả về list rỗng")
        void givenMalformedJson_whenParse_thenReturnEmptyList() {
            String malformedJson = "[{\"id\": \"TXN001\"";
            List<TransactionDTO> result = transactionParser.parseTransactions(malformedJson);
            assertTrue(result.isEmpty());
        }

        @Test
        @DisplayName("JSON là object, không phải array -> trả về list rỗng")
        void givenJsonObject_whenParse_thenReturnEmptyList() {
            String jsonObject = "{\"key\": \"value\"}";
            List<TransactionDTO> result = transactionParser.parseTransactions(jsonObject);
            assertTrue(result.isEmpty());
        }
    }

    @Nested
    @DisplayName("Kiểm thử dữ liệu biên của từng trường")
    class EdgeCaseTests {

        @Test
        @DisplayName("Giao dịch thiếu id -> bỏ qua")
        void givenTransactionMissingId_whenParse_thenSkip() {
            String json = """
                    [{
                        "amount": 100000,
                        "status": "SUCCESS",
                        "transactionDate": "2025-03-15T10:30:00"
                    }]
                    """;
            List<TransactionDTO> result = transactionParser.parseTransactions(json);
            assertTrue(result.isEmpty());
        }

        @Test
        @DisplayName("Giao dịch có id rỗng -> bỏ qua")
        void givenTransactionWithEmptyId_whenParse_thenSkip() {
            String json = """
                    [{
                        "id": "",
                        "amount": 100000,
                        "status": "SUCCESS",
                        "transactionDate": "2025-03-15T10:30:00"
                    }]
                    """;
            List<TransactionDTO> result = transactionParser.parseTransactions(json);
            assertTrue(result.isEmpty());
        }

        @Test
        @DisplayName("Amount là chuỗi 'abc' -> bỏ qua")
        void givenTransactionWithNonNumericAmount_whenParse_thenSkip() {
            String json = """
                    [{
                        "id": "TXN001",
                        "amount": "abc",
                        "status": "SUCCESS",
                        "transactionDate": "2025-03-15T10:30:00"
                    }]
                    """;
            List<TransactionDTO> result = transactionParser.parseTransactions(json);
            assertTrue(result.isEmpty());
        }

        @Test
        @DisplayName("Amount là số âm -> bỏ qua")
        void givenTransactionWithNegativeAmount_whenParse_thenSkip() {
            String json = """
                    [{
                        "id": "TXN001",
                        "amount": -50000,
                        "status": "SUCCESS",
                        "transactionDate": "2025-03-15T10:30:00"
                    }]
                    """;
            List<TransactionDTO> result = transactionParser.parseTransactions(json);
            assertTrue(result.isEmpty());
        }

        @Test
        @DisplayName("Amount bằng 0 -> bỏ qua")
        void givenTransactionWithZeroAmount_whenParse_thenSkip() {
            String json = """
                    [{
                        "id": "TXN001",
                        "amount": 0,
                        "status": "SUCCESS",
                        "transactionDate": "2025-03-15T10:30:00"
                    }]
                    """;
            List<TransactionDTO> result = transactionParser.parseTransactions(json);
            assertTrue(result.isEmpty());
        }

        @Test
        @DisplayName("Status không hợp lệ (PENDING) -> bỏ qua")
        void givenTransactionWithInvalidStatus_whenParse_thenSkip() {
            String json = """
                    [{
                        "id": "TXN001",
                        "amount": 100000,
                        "status": "PENDING",
                        "transactionDate": "2025-03-15T10:30:00"
                    }]
                    """;
            List<TransactionDTO> result = transactionParser.parseTransactions(json);
            assertTrue(result.isEmpty());
        }

        @Test
        @DisplayName("Status sai case (success thường) -> bỏ qua")
        void givenTransactionWithLowercaseStatus_whenParse_thenSkip() {
            String json = """
                    [{
                        "id": "TXN001",
                        "amount": 100000,
                        "status": "success",
                        "transactionDate": "2025-03-15T10:30:00"
                    }]
                    """;
            List<TransactionDTO> result = transactionParser.parseTransactions(json);
            assertTrue(result.isEmpty());
        }

        @Test
        @DisplayName("Date sai định dạng -> bỏ qua")
        void givenTransactionWithInvalidDate_whenParse_thenSkip() {
            String json = """
                    [{
                        "id": "TXN001",
                        "amount": 100000,
                        "status": "SUCCESS",
                        "transactionDate": "2025/03/15 10:30:00"
                    }]
                    """;
            List<TransactionDTO> result = transactionParser.parseTransactions(json);
            assertTrue(result.isEmpty());
        }
    }

    @Nested
    @DisplayName("Kiểm thử dữ liệu hợp lệ")
    class ValidDataTests {

        @Test
        @DisplayName("Mảng JSON rỗng -> trả về list rỗng")
        void givenEmptyArray_whenParse_thenReturnEmptyList() {
            String json = "[]";
            List<TransactionDTO> result = transactionParser.parseTransactions(json);
            assertTrue(result.isEmpty());
        }

        @Test
        @DisplayName("Một giao dịch hợp lệ -> trả về list 1 phần tử")
        void givenSingleValidTransaction_whenParse_thenReturnOneRecord() {
            String json = """
                    [{
                        "id": "TXN001",
                        "amount": 150000.00,
                        "status": "SUCCESS",
                        "transactionDate": "2025-03-15T10:30:00"
                    }]
                    """;
            List<TransactionDTO> result = transactionParser.parseTransactions(json);
            assertEquals(1, result.size());
            assertEquals("TXN001", result.get(0).id());
            assertEquals(new BigDecimal("150000.00"), result.get(0).amount());
            assertEquals("SUCCESS", result.get(0).status());
            assertEquals(LocalDateTime.of(2025, 3, 15, 10, 30, 0), result.get(0).localDateTime());
        }

        @Test
        @DisplayName("Nhiều giao dịch hợp lệ -> trả về đúng số lượng")
        void givenMultipleValidTransactions_whenParse_thenReturnAll() {
            String json = """
                    [
                        {"id": "TXN001", "amount": 100000, "status": "SUCCESS", "transactionDate": "2025-03-15T10:30:00"},
                        {"id": "TXN002", "amount": 200000, "status": "FAILED", "transactionDate": "2025-03-15T11:00:00"},
                        {"id": "TXN003", "amount": 300000, "status": "SUCCESS", "transactionDate": "2025-03-15T12:00:00"}
                    ]
                    """;
            List<TransactionDTO> result = transactionParser.parseTransactions(json);
            assertEquals(3, result.size());
        }

        @Test
        @DisplayName("Hỗn hợp: 2 đúng, 2 sai -> chỉ lấy 2 đúng")
        void givenMixedValidAndInvalid_whenParse_thenReturnOnlyValid() {
            String json = """
                    [
                        {"id": "TXN001", "amount": 100000, "status": "SUCCESS", "transactionDate": "2025-03-15T10:30:00"},
                        {"id": "", "amount": 200000, "status": "SUCCESS", "transactionDate": "2025-03-15T11:00:00"},
                        {"id": "TXN003", "amount": -50000, "status": "FAILED", "transactionDate": "2025-03-15T12:00:00"},
                        {"id": "TXN004", "amount": 300000, "status": "SUCCESS", "transactionDate": "2025-03-15T13:00:00"}
                    ]
                    """;
            List<TransactionDTO> result = transactionParser.parseTransactions(json);
            assertEquals(2, result.size());
            assertEquals("TXN001", result.get(0).id());
            assertEquals("TXN004", result.get(1).id());
        }

        @Test
        @DisplayName("Amount là số trong chuỗi -> parse thành công")
        void givenAmountAsNumericString_whenParse_thenSuccess() {
            String json = """
                    [{
                        "id": "TXN001",
                        "amount": "150000",
                        "status": "SUCCESS",
                        "transactionDate": "2025-03-15T10:30:00"
                    }]
                    """;
            List<TransactionDTO> result = transactionParser.parseTransactions(json);
            assertEquals(1, result.size());
            assertEquals(new BigDecimal("150000"), result.get(0).amount());
        }
    }
}
```

```java
package com.securebank.calculator;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Nested;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.Arrays;
import java.util.Collections;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

@ExtendWith(MockitoExtension.class)
@DisplayName("Unit Test cho LedgerBalanceCalculator")
class LedgerBalanceCalculatorTest {

    private LedgerBalanceCalculator calculator;
    private Account accountHcmActive;
    private Account accountHcmInactive;
    private Account accountHnActive;
    private Account accountHnNegativeBalance;
    private Account accountHnZeroBalance;

    @BeforeEach
    void setUp() {
        calculator = new LedgerBalanceCalculator();

        accountHcmActive = new Account("ACC001", "HCM", "ACTIVE", new BigDecimal("1000000"));
        accountHcmInactive = new Account("ACC002", "HCM", "INACTIVE", new BigDecimal("500000"));
        accountHnActive = new Account("ACC003", "HN", "ACTIVE", new BigDecimal("2000000"));
        accountHnNegativeBalance = new Account("ACC004", "HN", "ACTIVE", new BigDecimal("-100000"));
        accountHnZeroBalance = new Account("ACC005", "HN", "ACTIVE", BigDecimal.ZERO);
    }

    @Nested
    @DisplayName("Kiểm thử danh sách null/rỗng và branch null/rỗng")
    class NullAndEmptyTests {

        @Test
        @DisplayName("Danh sách null -> trả về 0")
        void givenNullList_whenCalculate_thenReturnZero() {
            BigDecimal result = calculator.calculateBranchBalance(null, "HCM", true);
            assertEquals(BigDecimal.ZERO, result);
        }

        @Test
        @DisplayName("Danh sách rỗng -> trả về 0")
        void givenEmptyList_whenCalculate_thenReturnZero() {
            BigDecimal result = calculator.calculateBranchBalance(
                    Collections.emptyList(), "HCM", true);
            assertEquals(BigDecimal.ZERO, result);
        }

        @Test
        @DisplayName("Branch null -> trả về 0")
        void givenNullBranch_whenCalculate_thenReturnZero() {
            List<Account> accounts = Collections.singletonList(accountHcmActive);
            BigDecimal result = calculator.calculateBranchBalance(accounts, null, true);
            assertEquals(BigDecimal.ZERO, result);
        }

        @Test
        @DisplayName("Branch rỗng -> trả về 0")
        void givenEmptyBranch_whenCalculate_thenReturnZero() {
            List<Account> accounts = Collections.singletonList(accountHcmActive);
            BigDecimal result = calculator.calculateBranchBalance(accounts, "", true);
            assertEquals(BigDecimal.ZERO, result);
        }
    }

    @Nested
    @DisplayName("Kiểm thử lọc theo activeOnly")
    class ActiveOnlyFilterTests {

        @Test
        @DisplayName("activeOnly=true, tài khoản ACTIVE -> tính vào tổng")
        void givenActiveOnlyTrueAndActiveAccount_whenCalculate_thenInclude() {
            List<Account> accounts = Collections.singletonList(accountHcmActive);
            BigDecimal result = calculator.calculateBranchBalance(accounts, "HCM", true);
            assertEquals(new BigDecimal("1000000"), result);
        }

        @Test
        @DisplayName("activeOnly=true, tài khoản INACTIVE -> bỏ qua")
        void givenActiveOnlyTrueAndInactiveAccount_whenCalculate_thenExclude() {
            List<Account> accounts = Collections.singletonList(accountHcmInactive);
            BigDecimal result = calculator.calculateBranchBalance(accounts, "HCM", true);
            assertEquals(BigDecimal.ZERO, result);
        }

        @Test
        @DisplayName("activeOnly=true, hỗn hợp ACTIVE và INACTIVE -> chỉ tính ACTIVE")
        void givenActiveOnlyTrueAndMixedStatus_whenCalculate_thenOnlyActive() {
            List<Account> accounts = Arrays.asList(accountHcmActive, accountHcmInactive);
            BigDecimal result = calculator.calculateBranchBalance(accounts, "HCM", true);
            assertEquals(new BigDecimal("1000000"), result);
        }

        @Test
        @DisplayName("activeOnly=false, tất cả đều được tính")
        void givenActiveOnlyFalse_whenCalculate_thenIncludeAll() {
            List<Account> accounts = Arrays.asList(accountHcmActive, accountHcmInactive);
            BigDecimal result = calculator.calculateBranchBalance(accounts, "HCM", false);
            assertEquals(new BigDecimal("1500000"), result);
        }
    }

    @Nested
    @DisplayName("Kiểm thử balance biên")
    class BalanceEdgeCaseTests {

        @Test
        @DisplayName("Tài khoản có balance âm -> bỏ qua")
        void givenNegativeBalance_whenCalculate_thenExclude() {
            List<Account> accounts = Collections.singletonList(accountHnNegativeBalance);
            BigDecimal result = calculator.calculateBranchBalance(accounts, "HN", false);
            assertEquals(BigDecimal.ZERO, result);
        }

        @Test
        @DisplayName("Tài khoản có balance = 0 -> bỏ qua (balance > 0)")
        void givenZeroBalance_whenCalculate_thenExclude() {
            List<Account> accounts = Collections.singletonList(accountHnZeroBalance);
            BigDecimal result = calculator.calculateBranchBalance(accounts, "HN", false);
            assertEquals(BigDecimal.ZERO, result);
        }
    }

    @Nested
    @DisplayName("Kiểm thử branch mismatch")
    class BranchMismatchTests {

        @Test
        @DisplayName("Branch không khớp -> không tính")
        void givenBranchMismatch_whenCalculate_thenExclude() {
            List<Account> accounts = Collections.singletonList(accountHcmActive);
            BigDecimal result = calculator.calculateBranchBalance(accounts, "HN", true);
            assertEquals(BigDecimal.ZERO, result);
        }

        @Test
        @DisplayName("Account trong list bị null -> bỏ qua")
        void givenNullAccountInList_whenCalculate_thenSkip() {
            List<Account> accounts = Arrays.asList(accountHcmActive, null);
            BigDecimal result = calculator.calculateBranchBalance(accounts, "HCM", true);
            assertEquals(new BigDecimal("1000000"), result);
        }
    }

    @Nested
    @DisplayName("Kiểm thử tổng hợp nhiều tình huống")
    class ComprehensiveTests {

        @Test
        @DisplayName("Hỗn hợp nhiều loại tài khoản -> tính đúng tổng")
        void givenMixedAccounts_whenCalculate_thenCorrectTotal() {
            Account acc1 = new Account("ACC1", "HCM", "ACTIVE", new BigDecimal("1000000"));
            Account acc2 = new Account("ACC2", "HCM", "INACTIVE", new BigDecimal("500000"));
            Account acc3 = new Account("ACC3", "HN", "ACTIVE", new BigDecimal("2000000"));
            Account acc4 = new Account("ACC4", "HCM", "ACTIVE", new BigDecimal("-100000"));
            Account acc5 = new Account("ACC5", "HCM", "ACTIVE", BigDecimal.ZERO);
            Account acc6 = new Account("ACC6", "HCM", "ACTIVE", new BigDecimal("3000000"));

            List<Account> accounts = Arrays.asList(acc1, acc2, acc3, acc4, acc5, acc6);

            // activeOnly = true, branch = HCM => chỉ acc1 và acc6
            BigDecimal result = calculator.calculateBranchBalance(accounts, "HCM", true);
            assertEquals(new BigDecimal("4000000"), result);
        }
    }
}
```
