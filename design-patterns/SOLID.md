# DRY, KISS, YAGNI, SOLID

> Đây là 5 nguyên tắc/cụm nguyên tắc rất nổi tiếng trong lập trình và thiết kế phần mềm. Chúng không phải design pattern, mà là **tư duy để viết code tốt hơn**. fileciteturn0file0

Mình giải thích theo kiểu đơn giản, dễ nhớ.

---

## Sơ đồ tổng quan

```mermaid
flowchart TD
    A[Tu duy viet code tot hon] --> B[DRY<br/>Don’t Repeat Yourself]
    A --> C[KISS<br/>Keep It Simple, Stupid]
    A --> D[YAGNI<br/>You Aren’t Gonna Need It]
    A --> E[SOLID<br/>5 nguyen tac OOP]

    E --> E1[S<br/>Single Responsibility Principle]
    E --> E2[O<br/>Open/Closed Principle]
    E --> E3[L<br/>Liskov Substitution Principle]
    E --> E4[I<br/>Interface Segregation Principle]
    E --> E5[D<br/>Dependency Inversion Principle]
```

---

# 1. DRY

## Viết tắt của

**Don’t Repeat Yourself**

## Ý nghĩa

**Đừng lặp lại cùng một logic ở nhiều nơi.**

Nếu một đoạn kiến thức, quy tắc, hay xử lý xuất hiện ở nhiều chỗ, sau này sửa sẽ rất mệt:

- sửa sót một nơi
- các nơi khác lệch nhau
- dễ sinh bug

### Minh hoạ nhanh

```mermaid
flowchart LR
    A[Logic giam 10%] --> B[Noi A]
    A --> C[Noi B]
    A --> D[Noi C]
    B --> E[Sua 1 noi]
    C --> F[Quen sua]
    D --> G[Lech logic]
```

---

## Ví dụ không DRY

```java
public double calculatePriceA(double price) {
    return price * 0.9;
}

public double calculatePriceB(double price) {
    return price * 0.9;
}
```

Hai nơi cùng lặp logic giảm 10%.

---

## Cách DRY hơn

```java
public double applyDiscount(double price) {
    return price * 0.9;
}
```

Rồi các chỗ khác gọi lại method này.

---

## Lợi ích

- dễ sửa
- dễ bảo trì
- ít bug hơn
- code gọn hơn

---

## Nhưng cần cẩn thận

DRY **không có nghĩa** là cứ thấy hơi giống là ép gộp lại.

Nếu gộp quá sớm, code có thể:

- khó hiểu
- quá trừu tượng
- khó thay đổi

Nên hiểu đúng là:

**đừng lặp lại tri thức/logic một cách vô ích.**

---

# 2. KISS

## Viết tắt của

**Keep It Simple, Stupid**

## Ý nghĩa

**Hãy giữ mọi thứ đơn giản nhất có thể.**

Đừng làm code phức tạp hơn mức cần thiết.

### Minh hoạ nhanh

```mermaid
flowchart TD
    A[Co bai toan] --> B{Cach nao de hieu hon?}
    B -->|Co| C[Chon cach don gian]
    B -->|Khong| D[Chi tang do phuc tap khi that su can]
```

---

## Ví dụ

Nếu chỉ cần:

```java
if (age >= 18) {
    return true;
}
return false;
```

thì có thể viết đơn giản hơn:

```java
return age >= 18;
```

---

## Tư tưởng của KISS

Khi giải quyết vấn đề:

- chọn cách dễ hiểu hơn
- ít lớp hơn nếu chưa cần nhiều lớp
- ít logic vòng vo hơn
- ít “mánh kỹ thuật” hơn

---

## Dấu hiệu code không KISS

- đọc 5 phút vẫn không hiểu
- dùng quá nhiều abstraction không cần thiết
- tạo quá nhiều class cho bài toán nhỏ
- tối ưu sớm quá mức
- code “thông minh” nhưng khó maintain

---

## KISS không có nghĩa là code sơ sài

Nó có nghĩa là:

**đủ tốt, rõ ràng, dễ hiểu, không phức tạp thừa.**

---

# 3. YAGNI

## Viết tắt của

**You Aren’t Gonna Need It**

## Ý nghĩa

**Đừng viết thứ mà hiện tại chưa cần.**

Rất nhiều người có xu hướng nghĩ:

- “mai mốt chắc sẽ cần”
- “thêm sẵn luôn cho chắc”
- “lỡ sau này mở rộng”

Kết quả:

- code phình to
- nhiều phần không dùng tới
- tăng độ phức tạp
- tốn thời gian vô ích

### Minh hoạ nhanh

```mermaid
flowchart LR
    A[Nhu cau hien tai: chi can tien mat] --> B[Code vua du]
    A --> C[Doan truoc tuong lai]
    C --> D[Factory]
    C --> E[Strategy]
    C --> F[Paypal]
    C --> G[Stripe]
    C --> H[Crypto]
    D --> I[Do phuc tap tang]
    E --> I
    F --> I
    G --> I
    H --> I
```

---

## Ví dụ

Bạn chỉ cần hỗ trợ 1 loại thanh toán là tiền mặt, nhưng lại ngồi xây:

- `PaymentFactory`
- `PaymentStrategy`
- `PaypalPayment`
- `StripePayment`
- `CryptoPayment`

trong khi hệ thống hiện tại chỉ có:

```java
cashPayment.pay();
```

Thì rất có thể bạn đang vi phạm YAGNI.

---

## Tư tưởng của YAGNI

- chỉ làm cái đang thực sự cần
- khi nào có yêu cầu thật thì mở rộng sau
- đừng “đoán trước tương lai” quá nhiều

---

## Lợi ích

- tiết kiệm thời gian
- code gọn hơn
- đỡ phức tạp
- tập trung vào nhu cầu thật

---

# 4. SOLID

SOLID là bộ 5 nguyên tắc thiết kế hướng đối tượng.

Nó giúp code:

- dễ mở rộng
- dễ bảo trì
- ít phụ thuộc chặt
- sạch hơn

SOLID gồm:

- S = Single Responsibility Principle
- O = Open/Closed Principle
- L = Liskov Substitution Principle
- I = Interface Segregation Principle
- D = Dependency Inversion Principle

## Sơ đồ SOLID

```mermaid
mindmap
  root((SOLID))
    S[Single Responsibility Principle]
    O[Open/Closed Principle]
    L[Liskov Substitution Principle]
    I[Interface Segregation Principle]
    D[Dependency Inversion Principle]
```

---

## 4.1. S — Single Responsibility Principle

### Ý nghĩa

**Một class chỉ nên có một lý do để thay đổi.**

Nói đơn giản:

**một class nên tập trung vào một trách nhiệm chính.**

---

### Ví dụ chưa tốt

```java
public class UserService {
    public void saveUser() { }
    public void sendEmail() { }
    public void generateReport() { }
}
```

Class này làm quá nhiều việc:

- lưu user
- gửi mail
- tạo báo cáo

Nếu mail thay đổi, report thay đổi, database thay đổi, class này đều phải sửa.

---

### Tốt hơn

```java
public class UserService {
    public void saveUser() { }
}

public class EmailService {
    public void sendEmail() { }
}

public class ReportService {
    public void generateReport() { }
}
```

---

### Ý chính

Mỗi class nên làm **một việc chính** cho rõ ràng.

### Minh hoạ nhanh

```mermaid
flowchart LR
    A[UserService lam moi thu] --> B[Kho bao tri]
    C[UserService] --> D[Luu user]
    E[EmailService] --> F[Gui mail]
    G[ReportService] --> H[Tao bao cao]
```

---

## 4.2. O — Open/Closed Principle

### Ý nghĩa

**Mở để mở rộng, đóng để sửa đổi.**

Tức là:

- khi có yêu cầu mới, nên ưu tiên **thêm code mới**
- thay vì sửa lung tung code cũ đã ổn định

---

### Ví dụ chưa tốt

```java
public class PaymentService {
    public void pay(String type) {
        if (type.equals("CARD")) {
            System.out.println("Pay by card");
        } else if (type.equals("PAYPAL")) {
            System.out.println("Pay by PayPal");
        }
    }
}
```

Muốn thêm `BANK_TRANSFER`, lại phải sửa class này.

---

### Tốt hơn với interface

```java
public interface PaymentMethod {
    void pay();
}
```

```java
public class CardPayment implements PaymentMethod {
    public void pay() {
        System.out.println("Pay by card");
    }
}
```

```java
public class PaypalPayment implements PaymentMethod {
    public void pay() {
        System.out.println("Pay by PayPal");
    }
}
```

Muốn thêm cách thanh toán mới thì tạo class mới, ít đụng code cũ hơn.

### Minh hoạ nhanh

```mermaid
flowchart TD
    A[PaymentMethod] --> B[CardPayment]
    A --> C[PaypalPayment]
    A --> D[BankTransferPayment]
    D --> E[Them moi ma khong sua logic cu nhieu]
```

---

## 4.3. L — Liskov Substitution Principle

### Ý nghĩa

**Class con phải có thể thay thế class cha mà không làm chương trình sai.**

Nghe hơi học thuật, nhưng hiểu đơn giản là:

nếu `B` kế thừa `A`, thì ở nơi dùng `A`, thay bằng `B` vẫn phải chạy hợp lý.

---

### Ví dụ kinh điển sai

`Rectangle` và `Square`

Nếu viết:

- `Square extends Rectangle`

nhưng setter width/height của `Square` làm hành vi khác mong đợi, thì chỗ dùng `Rectangle` có thể bị sai logic.

---

### Ý chính

Đừng kế thừa chỉ vì “nghe có vẻ đúng ngoài đời”.
Phải xem hành vi có thực sự thay thế được không.

---

### Cách nhớ

**Con phải dùng được như cha mà không gây bất ngờ.**

### Minh hoạ nhanh

```mermaid
flowchart LR
    A[Code dung Rectangle] --> B{Thay bang Square co on khong?}
    B -->|Khong| C[Vi pham LSP]
    B -->|Co| D[Tuan thu LSP]
```

---

## 4.4. I — Interface Segregation Principle

### Ý nghĩa

**Không nên ép class implement những method mà nó không cần.**

Tức là:

- interface nên nhỏ, vừa đủ
- đừng tạo interface quá to

---

### Ví dụ chưa tốt

```java
public interface Worker {
    void work();
    void eat();
}
```

Nếu có `RobotWorker`, robot không ăn, nhưng vẫn bị ép implement `eat()`.

---

### Tốt hơn

```java
public interface Workable {
    void work();
}
```

```java
public interface Eatable {
    void eat();
}
```

Rồi ai cần gì thì implement cái đó.

---

### Ý chính

**Tách interface theo nhu cầu thật, đừng nhồi quá nhiều vào một interface.**

### Minh hoạ nhanh

```mermaid
flowchart TD
    A[Worker qua to] --> B[work]
    A --> C[eat]
    D[Workable] --> E[RobotWorker]
    F[Eatable] --> G[HumanWorker]
```

---

## 4.5. D — Dependency Inversion Principle

### Ý nghĩa

**Code cấp cao không nên phụ thuộc trực tiếp vào code cấp thấp. Cả hai nên phụ thuộc vào abstraction.**

Nghe khó, nhưng hiểu đơn giản là:

- đừng gắn chặt class này vào class cụ thể khác
- hãy phụ thuộc vào interface / abstraction

---

### Ví dụ chưa tốt

```java
public class OrderService {
    private MySqlDatabase database = new MySqlDatabase();
}
```

`OrderService` bị khóa cứng vào `MySqlDatabase`.

Nếu muốn đổi sang PostgreSQL hay MockDatabase để test sẽ rất phiền.

---

### Tốt hơn

```java
public interface Database {
    void save();
}
```

```java
public class MySqlDatabase implements Database {
    public void save() {
        System.out.println("Saved to MySQL");
    }
}
```

```java
public class OrderService {
    private Database database;

    public OrderService(Database database) {
        this.database = database;
    }
}
```

Bây giờ `OrderService` chỉ phụ thuộc vào `Database`, không phụ thuộc cụ thể vào MySQL.

### Minh hoạ nhanh

```mermaid
flowchart LR
    A[OrderService] --> B[Database]
    C[MySqlDatabase] --> B
    D[PostgreSqlDatabase] --> B
    E[MockDatabase] --> B
```

---

# 5. Mối liên hệ giữa DRY, KISS, YAGNI, SOLID

Chúng thường đi cùng nhau.

## DRY

Nhắc bạn:

- đừng lặp logic

## KISS

Nhắc bạn:

- giữ code đơn giản

## YAGNI

Nhắc bạn:

- đừng làm trước thứ chưa cần

## SOLID

Nhắc bạn:

- thiết kế OOP sao cho dễ mở rộng và ít phụ thuộc

## Sơ đồ liên hệ

```mermaid
flowchart TD
    A[Viet code tot hon] --> B[DRY<br/>Khong lap logic]
    A --> C[KISS<br/>Giu don gian]
    A --> D[YAGNI<br/>Chua can thi dung lam]
    A --> E[SOLID<br/>Thiet ke de mo rong]
```

---

# 6. Cách nhớ nhanh

## DRY

**Đừng lặp lại.**

## KISS

**Đơn giản thôi.**

## YAGNI

**Chưa cần thì đừng làm.**

## SOLID

**Thiết kế class/interface cho sạch và dễ mở rộng.**

### Ghi nhớ bằng sơ đồ

```mermaid
flowchart LR
    A[DRY] --> A1[Khong lap lai]
    B[KISS] --> B1[Don gian]
    C[YAGNI] --> C1[Chua can thi chua lam]
    D[SOLID] --> D1[Thiet ke sach va de mo rong]
```

---

# 7. Ví dụ tổng hợp rất dễ hiểu

Giả sử bạn đang viết chức năng gửi thông báo.

## Code tệ

- 1 class làm hết
- có `if/else` cho mọi loại thông báo
- lặp logic format message
- thêm sẵn 10 loại thông báo chưa dùng
- phụ thuộc chặt vào email service cụ thể

## Code tốt hơn

- tách trách nhiệm rõ
- dùng abstraction hợp lý
- không lặp logic format
- chỉ làm loại thông báo hiện cần
- code đơn giản, dễ hiểu

Tức là đã áp dụng:

- DRY
- KISS
- YAGNI
- SOLID

### So sánh trực quan

```mermaid
flowchart LR
    subgraph Bad[Code te]
        B1[1 class lam het]
        B2[if else cho moi loai]
        B3[Lap format message]
        B4[Them san 10 loai chua dung]
        B5[Phu thuoc chat vao email service]
    end

    subgraph Good[Code tot hon]
        G1[Tach trach nhiem ro]
        G2[Abstraction hop ly]
        G3[Khong lap logic]
        G4[Chi lam cai dang can]
        G5[Don gian de hieu]
    end
```

---

# 8. Sai lầm người mới hay gặp

## a) Lạm dụng DRY

Thấy hơi giống nhau là ép gộp, khiến code khó hiểu.

## b) Hiểu KISS thành “làm sơ sài”

Không phải. KISS là đơn giản nhưng vẫn đúng và sạch.

## c) Bỏ qua YAGNI

Code trước rất nhiều thứ “biết đâu sau này cần”, cuối cùng không dùng.

## d) Học SOLID như thuộc lòng lý thuyết

Quan trọng là hiểu bản chất, không phải đọc thuộc 5 chữ cái.

## e) Áp dụng cứng nhắc

Đây là nguyên tắc định hướng, không phải luật tuyệt đối.

### Cảnh báo nhanh

```mermaid
flowchart TD
    A[Sai lam pho bien] --> B[Lam dung y nghia]
    A --> C[Lam qua muc]
    A --> D[Hoc thuoc long]
    A --> E[Ap dung cung nhac]
```

---

# 9. Bảng tóm tắt siêu ngắn

| Nguyên tắc | Ý nghĩa ngắn |
| --- | --- |
| DRY | Đừng lặp lại logic |
| KISS | Giữ code đơn giản |
| YAGNI | Chưa cần thì đừng làm |
| SRP | Một class, một trách nhiệm chính |
| OCP | Thêm mới thay vì sửa cũ |
| LSP | Class con thay được class cha |
| ISP | Interface nhỏ, đừng ép implement thừa |
| DIP | Phụ thuộc abstraction, không phụ thuộc cụ thể |

---

# 10. Kết luận ngắn gọn

- **DRY**: đừng copy-paste logic khắp nơi
- **KISS**: chọn cách đơn giản, dễ hiểu
- **YAGNI**: đừng xây thứ chưa cần
- **SOLID**: thiết kế OOP sao cho dễ mở rộng, dễ bảo trì

---

## Gói gọn trong một câu

```mermaid
flowchart LR
    A[DRY] --> E[Khong lap]
    B[KISS] --> F[Khong phuc tap thua]
    C[YAGNI] --> G[Khong lam truoc nhu cau]
    D[SOLID] --> H[Thiet ke de mo rong va de bao tri]
```

Nếu bạn muốn, mình có thể làm tiếp cho bạn một phần **“so sánh DRY vs KISS vs YAGNI vs SOLID bằng ví dụ Java duy nhất”** để bạn thấy chúng áp dụng cùng nhau như thế nào.
