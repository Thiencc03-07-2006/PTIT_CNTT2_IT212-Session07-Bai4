# Đáp án lựa chọn: **B**

Phương án **B** là prompt tối ưu nhất vì nó mô tả rõ:

* Vai trò (Senior QA Engineer)
* Mục tiêu (viết unit test)
* Công nghệ (JUnit 5)
* Kỹ thuật kiểm thử (Parameterized Test)
* Các trường hợp biên cần bao phủ
* Định dạng đầu ra

Đây là một prompt gần với cách các nhóm QA và SDET thực tế sử dụng khi yêu cầu AI sinh bộ kiểm thử tự động.

---

# 1. Phân tích theo các kỹ năng đặt Prompt kiểm thử logic

## 1. Xác định rõ vai trò (Role)

Prompt B quy định:

```text
Hãy đóng vai trò là một chuyên gia kiểm thử phần mềm (Senior QA Engineer)
```

Điều này khiến AI tập trung vào:

* phân tích test coverage
* boundary testing
* negative testing
* edge case testing

thay vì chỉ sinh vài test đơn giản.

---

## 2. Xác định rõ công nghệ (Technology Constraint)

Prompt B yêu cầu:

```java
JUnit 5
```

và

```java
Assertions
```

Do đó AI không sinh:

* JUnit 4
* TestNG
* Spock
* Mockito không cần thiết

---

## 3. Chỉ định kỹ thuật kiểm thử

Prompt B yêu cầu:

```java
@ParameterizedTest
```

và

```java
@ValueSource
```

Lợi ích:

* giảm lặp code
* tăng khả năng mở rộng test
* dễ bảo trì

Ví dụ:

```java
@ParameterizedTest
@ValueSource(strings = {
    "Abc@1234",
    "Test#2024"
})
```

thay vì viết nhiều hàm test giống nhau.

---

## 4. Bao phủ Edge Cases

Đây là phần quan trọng nhất.

Prompt B chỉ rõ:

### Null

```java
null
```

### Empty String

```java
""
```

### Chứa khoảng trắng

```java
"Abc @123"
```

### Quá ngắn

```java
"Ab@1234"
```

7 ký tự

### Quá dài

21 ký tự

### Thiếu chữ hoa

```java
abc@1234
```

### Thiếu chữ thường

```java
ABC@1234
```

### Thiếu số

```java
Abc@defg
```

### Thiếu ký tự đặc biệt

```java
Abcd1234
```

Nhờ đó AI tạo được bộ test có độ bao phủ cao.

---

## 5. Định dạng đầu ra rõ ràng

Prompt B yêu cầu:

```text
Mã nguồn Java JUnit 5 hoàn chỉnh
+
Giải thích tiếng Việt
```

Giảm nguy cơ AI trả lời lan man hoặc chỉ mô tả bằng văn bản.

---

# 2. Loại trừ phương án A

Prompt A:

```text
Hãy viết unit test cho class PasswordValidator của tôi
```

## Nhược điểm

### Thiếu Edge Cases

AI phải tự đoán:

* có cần test null không?
* có cần test khoảng trắng không?
* có cần test boundary length không?

---

### Không yêu cầu Parameterized Test

AI thường sinh:

```java
@Test
void test1(){}

@Test
void test2(){}
```

rất dài dòng.

---

### Không yêu cầu Coverage

Dễ bỏ sót:

* mật khẩu 7 ký tự
* mật khẩu 21 ký tự
* thiếu chữ số
* thiếu ký tự đặc biệt

---

### Không xác định framework

AI có thể sinh:

* JUnit 4
* JUnit 5
* TestNG

không nhất quán.

---

# 3. Loại trừ phương án C

Prompt C:

```text
Hãy viết lại PasswordValidator bằng regex ngắn hơn
để tôi không phải viết unit test
```

## Sai mục tiêu

Đề bài yêu cầu:

```text
Viết unit test
```

Prompt C lại:

```text
Sửa production code
```

---

## Tư duy nguy hiểm

Dù regex ngắn hơn vẫn phải kiểm thử.

Ví dụ:

```java
^(?=.*[A-Z])(?=.*[a-z])(?=.*\\d)(?=.*[@#$%]).{8,20}$
```

vẫn có thể chứa lỗi.

---

## Đi ngược nguyên tắc QA

Kiểm thử không thể bị thay thế bằng:

```text
Tôi tin code đúng
```

---

# 4. Mã nguồn JUnit 5 Test Class

Giả sử lớp cần kiểm thử:

```java
public class PasswordValidator {
    public boolean isValid(String password) {
        // implementation
    }
}
```

Bộ test đầy đủ:

```java
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullAndEmptySource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.*;

class PasswordValidatorTest {

    private final PasswordValidator validator =
            new PasswordValidator();

    @ParameterizedTest
    @ValueSource(strings = {
            "Abc@1234",
            "Password#1",
            "Java$2024",
            "Strong@Pass9"
    })
    @DisplayName("Valid passwords")
    void shouldAcceptValidPasswords(String password) {
        assertTrue(
                validator.isValid(password)
        );
    }

    @ParameterizedTest
    @NullAndEmptySource
    @DisplayName("Null or empty password")
    void shouldRejectNullOrEmptyPassword(
            String password
    ) {
        assertFalse(
                validator.isValid(password)
        );
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Ab@1234",
            "A1@bcde"
    })
    @DisplayName("Too short passwords")
    void shouldRejectTooShortPasswords(
            String password
    ) {
        assertFalse(
                validator.isValid(password)
        );
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Abcdef@12345678901234"
    })
    @DisplayName("Too long passwords")
    void shouldRejectTooLongPasswords(
            String password
    ) {
        assertFalse(
                validator.isValid(password)
        );
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "abc@1234",
            "password#1"
    })
    @DisplayName("Missing uppercase letter")
    void shouldRejectPasswordWithoutUppercase(
            String password
    ) {
        assertFalse(
                validator.isValid(password)
        );
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "ABC@1234",
            "PASSWORD#1"
    })
    @DisplayName("Missing lowercase letter")
    void shouldRejectPasswordWithoutLowercase(
            String password
    ) {
        assertFalse(
                validator.isValid(password)
        );
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Abc@Defg",
            "Password#X"
    })
    @DisplayName("Missing digit")
    void shouldRejectPasswordWithoutDigit(
            String password
    ) {
        assertFalse(
                validator.isValid(password)
        );
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Abcd1234",
            "Password1"
    })
    @DisplayName("Missing special character")
    void shouldRejectPasswordWithoutSpecialCharacter(
            String password
    ) {
        assertFalse(
                validator.isValid(password)
        );
    }

    @ParameterizedTest
    @ValueSource(strings = {
            "Abc @1234",
            "Pass word#1",
            "Java $2024"
    })
    @DisplayName("Password contains whitespace")
    void shouldRejectPasswordContainingWhitespace(
            String password
    ) {
        assertFalse(
                validator.isValid(password)
        );
    }

    @Test
    @DisplayName("Boundary length = 8")
    void shouldAcceptPasswordLength8() {

        assertTrue(
                validator.isValid("Ab@12345")
        );
    }

    @Test
    @DisplayName("Boundary length = 20")
    void shouldAcceptPasswordLength20() {

        assertTrue(
                validator.isValid("Abcdefghij@12345678")
        );
    }
}
```

# Kết luận

| Phương án | Đánh giá                                                                                   |
| --------- | ------------------------------------------------------------------------------------------ |
| A         | Quá chung chung, dễ thiếu test case quan trọng                                             |
| B         | ✅ Tốt nhất: xác định vai trò, framework, kỹ thuật Parameterized Test và toàn bộ Edge Cases |
| C         | Sai mục tiêu, không giải quyết yêu cầu kiểm thử                                            |

**Đáp án cuối cùng: B.**
