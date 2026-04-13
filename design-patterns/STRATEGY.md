# STRATEGY Pattern trong Java

> Tài liệu này được biên soạn lại từ nội dung bạn cung cấp, giữ **đầy đủ ý**, bổ sung **Mermaid tối ưu cho GitHub**, và trình bày lại để dễ đọc, dễ học, dễ tra cứu.

---

## Mục lục

1. [Ý tưởng cốt lõi](#1-ý-tưởng-cốt-lõi)  
2. [Hình dung đời thường](#2-hình-dung-đời-thường)  
3. [Khi nào cần Strategy](#3-khi-nào-cần-strategy)  
4. [Cấu trúc của Strategy](#4-cấu-trúc-của-strategy)  
5. [Ví dụ cơ bản nhất: Payment](#5-ví-dụ-cơ-bản-nhất-payment)  
6. [Điều hay ở ví dụ này](#6-điều-hay-ở-ví-dụ-này)  
7. [Bản chất của Strategy](#7-bản-chất-của-strategy)  
8. [Vấn đề nếu không dùng Strategy](#8-vấn-đề-nếu-không-dùng-strategy)  
9. [Ví dụ rất thực tế: Discount](#9-ví-dụ-rất-thực-tế-discount)  
10. [Lợi ích lớn nhất của Strategy](#10-lợi-ích-lớn-nhất-của-strategy)  
11. [Nhược điểm](#11-nhược-điểm)  
12. [Strategy khác Template Method thế nào](#12-strategy-khác-template-method-thế-nào)  
13. [Strategy khác State thế nào](#13-strategy-khác-state-thế-nào)  
14. [Strategy khác Observer thế nào](#14-strategy-khác-observer-thế-nào)  
15. [Strategy khác Command thế nào](#15-strategy-khác-command-thế-nào)  
16. [Ví dụ rất thực tế: Sort strategy](#16-ví-dụ-rất-thực-tế-sort-strategy)  
17. [Strategy trong Java hiện đại](#17-strategy-trong-java-hiện-đại)  
18. [Ví dụ lambda dễ hiểu](#18-ví-dụ-lambda-dễ-hiểu)  
19. [Khi nào nên dùng Strategy](#19-khi-nào-nên-dùng-strategy)  
20. [Khi nào không nên dùng](#20-khi-nào-không-nên-dùng)  
21. [Dấu hiệu nhận biết Strategy rất nhanh](#21-dấu-hiệu-nhận-biết-strategy-rất-nhanh)  
22. [Sai lầm người mới hay gặp](#22-sai-lầm-người-mới-hay-gặp)  
23. [Mẫu code ngắn gọn dễ nhớ](#23-mẫu-code-ngắn-gọn-dễ-nhớ)  
24. [Công thức nhớ 1 câu](#24-công-thức-nhớ-1-câu)  
25. [Chốt cực ngắn](#25-chốt-cực-ngắn)  
26. [Bảng nhớ nhanh đến hiện tại](#26-bảng-nhớ-nhanh-đến-hiện-tại)  
27. [Kết luận](#27-kết-luận)  

---

## Tóm tắt một câu

**Strategy trong Java là mẫu thiết kế dùng để đóng gói nhiều cách xử lý khác nhau thành các class riêng, rồi cho phép thay đổi cách xử lý đó linh hoạt khi chạy chương trình.**

Nói rất dễ hiểu:

**Strategy = tách “cách làm” ra thành từng chiến lược riêng.**

---

## Sơ đồ tổng quan

```mermaid
flowchart TD
    A[Client] --> B[Context]
    B -->|gọi qua interface| C[Strategy]
    C --> D[ConcreteStrategyA]
    C --> E[ConcreteStrategyB]
    C --> F[ConcreteStrategyC]
```

---

## 1. Ý tưởng cốt lõi

Giả sử bạn có một ứng dụng thanh toán, và người dùng có thể trả bằng:

- thẻ tín dụng
- PayPal
- chuyển khoản

Nếu viết hết vào một class:

```java
if (paymentType.equals("CARD")) {
    ...
} else if (paymentType.equals("PAYPAL")) {
    ...
} else if (paymentType.equals("BANK")) {
    ...
}
```

thì code sẽ:

- dài
- khó mở rộng
- dễ rối khi thêm cách thanh toán mới

Strategy nói rằng:

- mỗi cách thanh toán là một **strategy**
- class chính chỉ cần gọi strategy hiện tại
- muốn đổi cách xử lý thì chỉ cần thay strategy

---

## 2. Hình dung đời thường

Ví dụ bạn đi từ nhà đến công ty.

Có nhiều cách đi:

- xe máy
- ô tô
- xe buýt
- đi bộ

Mục tiêu vẫn là:

- đến công ty

Nhưng **chiến lược thực hiện** khác nhau.

Trong ví dụ này:

- mục tiêu = “di chuyển”
- strategy = “đi bằng gì”

Bạn có thể đổi chiến lược tùy tình huống:

- trời mưa đi ô tô
- kẹt xe đi xe máy
- muốn tiết kiệm đi xe buýt

Đó chính là Strategy.

### Mermaid minh họa đời thường

```mermaid
flowchart LR
    A[Mục tiêu: đến công ty] --> B{Chọn chiến lược}
    B --> C[Đi xe máy]
    B --> D[Đi ô tô]
    B --> E[Đi xe buýt]
    B --> F[Đi bộ]
```

---

## 3. Khi nào cần Strategy

Dùng khi:

- có nhiều cách khác nhau để làm cùng một việc
- muốn tránh `if/else` hoặc `switch` dài
- muốn thay đổi hành vi lúc runtime
- muốn tách từng thuật toán/hành vi ra riêng cho sạch code

Ví dụ rất hợp:

- thanh toán
- sắp xếp
- nén file
- tìm đường
- xác thực
- tính thuế
- format dữ liệu
- discount / pricing rules

---

## 4. Cấu trúc của Strategy

Strategy thường có 3 phần chính:

### a) Strategy

Interface chung cho các thuật toán.

### b) ConcreteStrategy

Các cách cài đặt cụ thể.

### c) Context

Class sử dụng strategy.

### Mermaid cấu trúc chuẩn

```mermaid
classDiagram
    class Strategy {
        <<interface>>
        +execute()
    }

    class ConcreteStrategyA {
        +execute()
    }

    class ConcreteStrategyB {
        +execute()
    }

    class Context {
        -strategy: Strategy
        +setStrategy(strategy)
        +doWork()
    }

    Strategy <|.. ConcreteStrategyA
    Strategy <|.. ConcreteStrategyB
    Context --> Strategy
```

---

## 5. Ví dụ cơ bản nhất: Payment

### Bước 1: Strategy

```java
public interface PaymentStrategy {
    void pay(int amount);
}
```

### Bước 2: Concrete Strategies

#### Thanh toán bằng thẻ

```java
public class CreditCardPayment implements PaymentStrategy {
    private String cardNumber;

    public CreditCardPayment(String cardNumber) {
        this.cardNumber = cardNumber;
    }

    @Override
    public void pay(int amount) {
        System.out.println("Paid " + amount + " using Credit Card: " + cardNumber);
    }
}
```

#### Thanh toán bằng PayPal

```java
public class PayPalPayment implements PaymentStrategy {
    private String email;

    public PayPalPayment(String email) {
        this.email = email;
    }

    @Override
    public void pay(int amount) {
        System.out.println("Paid " + amount + " using PayPal: " + email);
    }
}
```

### Bước 3: Context

```java
public class ShoppingCart {
    private PaymentStrategy paymentStrategy;

    public void setPaymentStrategy(PaymentStrategy paymentStrategy) {
        this.paymentStrategy = paymentStrategy;
    }

    public void checkout(int amount) {
        if (paymentStrategy == null) {
            throw new IllegalStateException("Payment strategy is not set");
        }
        paymentStrategy.pay(amount);
    }
}
```

### Bước 4: Dùng

```java
public class Main {
    public static void main(String[] args) {
        ShoppingCart cart = new ShoppingCart();

        cart.setPaymentStrategy(new CreditCardPayment("1234-5678"));
        cart.checkout(100);

        cart.setPaymentStrategy(new PayPalPayment("cat@gmail.com"));
        cart.checkout(200);
    }
}
```

### Mermaid luồng Payment

```mermaid
sequenceDiagram
    participant Client
    participant ShoppingCart
    participant PaymentStrategy
    participant ConcreteStrategy

    Client->>ShoppingCart: setPaymentStrategy(...)
    Client->>ShoppingCart: checkout(amount)
    ShoppingCart->>PaymentStrategy: pay(amount)
    PaymentStrategy-->>ConcreteStrategy: thực thi strategy hiện tại
```

---

## 6. Điều hay ở ví dụ này

`ShoppingCart` không cần biết chi tiết:

- xử lý thẻ thế nào
- xử lý PayPal thế nào

Nó chỉ biết:

```java
paymentStrategy.pay(amount);
```

Nghĩa là:

- logic thanh toán được tách ra ngoài
- cart chỉ dùng strategy hiện tại

---

## 7. Bản chất của Strategy

Strategy giúp bạn trả lời câu hỏi:

> **“Cùng một việc này, có nhiều cách làm khác nhau. Làm sao để thay đổi cách làm đó mà không sửa code chính?”**

Câu trả lời là:

- đóng gói mỗi cách làm thành một strategy riêng
- context dùng strategy thông qua interface

---

## 8. Vấn đề nếu không dùng Strategy

Ví dụ không dùng Strategy:

```java
public class PaymentService {
    public void pay(String type, int amount) {
        if (type.equals("CARD")) {
            System.out.println("Pay by card: " + amount);
        } else if (type.equals("PAYPAL")) {
            System.out.println("Pay by PayPal: " + amount);
        } else if (type.equals("BANK")) {
            System.out.println("Pay by bank transfer: " + amount);
        }
    }
}
```

Vấn đề:

- thêm loại mới phải sửa class cũ
- class này ôm quá nhiều logic
- dễ vi phạm Open/Closed Principle

Strategy giải quyết bằng cách đẩy từng cách xử lý ra class riêng.

### Mermaid so sánh nhanh

```mermaid
flowchart TD
    A[Không dùng Strategy] --> B[if else ngày càng dài]
    B --> C[Khó mở rộng]
    B --> D[Khó bảo trì]
    B --> E[Dễ sửa nhầm code cũ]

    F[Dùng Strategy] --> G[Mỗi cách làm là một class]
    G --> H[Dễ mở rộng]
    G --> I[Dễ bảo trì]
    G --> J[Giảm phụ thuộc]
```

---

## 9. Ví dụ rất thực tế: Discount

Giả sử bạn có nhiều cách giảm giá:

- không giảm
- giảm theo phần trăm
- giảm số tiền cố định

### Strategy

```java
public interface DiscountStrategy {
    double applyDiscount(double price);
}
```

### Concrete Strategies

```java
public class NoDiscount implements DiscountStrategy {
    @Override
    public double applyDiscount(double price) {
        return price;
    }
}
```

```java
public class PercentageDiscount implements DiscountStrategy {
    private double percent;

    public PercentageDiscount(double percent) {
        this.percent = percent;
    }

    @Override
    public double applyDiscount(double price) {
        return price - (price * percent / 100);
    }
}
```

```java
public class FixedDiscount implements DiscountStrategy {
    private double amount;

    public FixedDiscount(double amount) {
        this.amount = amount;
    }

    @Override
    public double applyDiscount(double price) {
        return price - amount;
    }
}
```

### Context

```java
public class PriceCalculator {
    private DiscountStrategy discountStrategy;

    public PriceCalculator(DiscountStrategy discountStrategy) {
        this.discountStrategy = discountStrategy;
    }

    public double calculate(double price) {
        return discountStrategy.applyDiscount(price);
    }
}
```

### Dùng

```java
public class Main {
    public static void main(String[] args) {
        PriceCalculator calc1 = new PriceCalculator(new NoDiscount());
        System.out.println(calc1.calculate(1000));

        PriceCalculator calc2 = new PriceCalculator(new PercentageDiscount(10));
        System.out.println(calc2.calculate(1000));

        PriceCalculator calc3 = new PriceCalculator(new FixedDiscount(200));
        System.out.println(calc3.calculate(1000));
    }
}
```

### Mermaid luồng Discount

```mermaid
flowchart LR
    A[PriceCalculator] --> B[DiscountStrategy]
    B --> C[NoDiscount]
    B --> D[PercentageDiscount]
    B --> E[FixedDiscount]
```

---

## 10. Lợi ích lớn nhất của Strategy

### a) Thay đổi hành vi dễ dàng

Bạn có thể đổi strategy lúc chạy.

### b) Tránh `if/else` dài

Mỗi thuật toán là một class riêng.

### c) Dễ mở rộng

Muốn thêm cách xử lý mới chỉ cần thêm strategy mới.

### d) Mỗi class đơn giản hơn

Context không cần ôm toàn bộ logic.

### e) Tuân theo Open/Closed Principle

Mở để mở rộng, hạn chế sửa code cũ.

---

## 11. Nhược điểm

### a) Số lượng class tăng

Mỗi thuật toán là một class.

### b) Client phải biết chọn strategy nào

Tức là nơi dùng phải có logic lựa chọn chiến lược.

### c) Có thể hơi quá tay với bài toán nhỏ

Nếu chỉ có 1-2 cách đơn giản, có thể chưa cần Strategy.

---

## 12. Strategy khác Template Method thế nào

Đây là cặp rất hay bị nhầm.

### Strategy

- dùng **composition**
- thay đổi toàn bộ cách làm bằng cách thay object strategy

### Template Method

- dùng **inheritance**
- class cha định nghĩa khung xử lý, class con override từng bước

### Tóm gọn

- Strategy = thay “bộ não” bằng object khác
- Template Method = giữ khung chung, thay một vài bước qua kế thừa

### Mermaid so sánh

```mermaid
flowchart LR
    A[Strategy] --> B[Composition]
    A --> C[Đổi toàn bộ cách làm bằng object khác]

    D[Template Method] --> E[Inheritance]
    D --> F[Giữ khung chung, override từng bước]
```

---

## 13. Strategy khác State thế nào

Hai mẫu này nhìn rất giống nhau về mặt code.

### Strategy

Mục tiêu:

- chọn **một cách làm** phù hợp

Ví dụ:

- thanh toán kiểu gì
- sắp xếp kiểu gì
- nén kiểu gì

### State

Mục tiêu:

- object thay đổi hành vi theo **trạng thái bên trong**

Ví dụ:

- đơn hàng: NEW, PAID, SHIPPED
- máy bán hàng: có tiền, hết hàng, đang xử lý

### Tóm gọn

- Strategy = chọn thuật toán
- State = hành vi phụ thuộc trạng thái

### Mermaid so sánh Strategy vs State

```mermaid
flowchart TD
    A[Strategy] --> B[Chọn cách làm]
    B --> C[Thuật toán phù hợp]

    D[State] --> E[Đổi theo trạng thái nội bộ]
    E --> F[Hành vi thay đổi theo state]
```

---

## 14. Strategy khác Observer thế nào

### Observer

- một object thay đổi
- nhiều object khác được thông báo

### Strategy

- một object muốn làm việc gì đó
- nó dùng một thuật toán/hành vi cụ thể

### Tóm gọn

- Observer = thông báo sự kiện
- Strategy = chọn cách xử lý

---

## 15. Strategy khác Command thế nào

### Strategy

Đóng gói **thuật toán / cách làm**

### Command

Đóng gói **một yêu cầu / hành động**

Ví dụ:

- Strategy: “sắp xếp theo quicksort hay mergesort”
- Command: “nhấn nút Save thì thực hiện lệnh lưu file”

---

## 16. Ví dụ rất thực tế: Sort strategy

Giả sử bạn có thể chọn nhiều cách sắp xếp.

### Strategy

```java
public interface SortStrategy {
    void sort(int[] array);
}
```

### Concrete Strategies

```java
import java.util.Arrays;

public class BubbleSortStrategy implements SortStrategy {
    @Override
    public void sort(int[] array) {
        System.out.println("Sorting using Bubble Sort");
        Arrays.sort(array); // demo cho gọn
    }
}
```

```java
import java.util.Arrays;

public class QuickSortStrategy implements SortStrategy {
    @Override
    public void sort(int[] array) {
        System.out.println("Sorting using Quick Sort");
        Arrays.sort(array); // demo cho gọn
    }
}
```

### Context

```java
public class Sorter {
    private SortStrategy strategy;

    public Sorter(SortStrategy strategy) {
        this.strategy = strategy;
    }

    public void setStrategy(SortStrategy strategy) {
        this.strategy = strategy;
    }

    public void sortArray(int[] array) {
        strategy.sort(array);
    }
}
```

### Dùng

```java
public class Main {
    public static void main(String[] args) {
        Sorter sorter = new Sorter(new BubbleSortStrategy());
        sorter.sortArray(new int[]{5, 2, 9, 1});

        sorter.setStrategy(new QuickSortStrategy());
        sorter.sortArray(new int[]{8, 3, 7, 4});
    }
}
```

### Mermaid luồng Sort

```mermaid
flowchart LR
    A[Sorter] --> B[SortStrategy]
    B --> C[BubbleSortStrategy]
    B --> D[QuickSortStrategy]
```

---

## 17. Strategy trong Java hiện đại

Trong Java 8+, Strategy còn dễ viết hơn nhờ lambda, nếu interface chỉ có một method.

Ví dụ:

```java
public interface PaymentStrategy {
    void pay(int amount);
}
```

Ta có thể viết:

```java
PaymentStrategy card = amount -> System.out.println("Pay by card: " + amount);
PaymentStrategy paypal = amount -> System.out.println("Pay by PayPal: " + amount);
```

Dùng:

```java
card.pay(100);
paypal.pay(200);
```

Điều này làm Strategy rất tự nhiên trong Java hiện đại.

---

## 18. Ví dụ lambda dễ hiểu

```java
public class Main {
    public static void main(String[] args) {
        PaymentStrategy cardStrategy = amount ->
                System.out.println("Paid " + amount + " using card");

        PaymentStrategy paypalStrategy = amount ->
                System.out.println("Paid " + amount + " using PayPal");

        ShoppingCart cart = new ShoppingCart();

        cart.setPaymentStrategy(cardStrategy);
        cart.checkout(300);

        cart.setPaymentStrategy(paypalStrategy);
        cart.checkout(500);
    }
}
```

---

## 19. Khi nào nên dùng Strategy

Nên dùng khi:

- có nhiều biến thể của cùng một hành vi
- muốn đổi hành vi lúc runtime
- muốn tránh `if/else` lớn
- muốn tách thuật toán ra khỏi context

Ví dụ:

- thanh toán
- định giá
- route planning
- search algorithm
- compression
- filter/sort behavior
- validation rules

---

## 20. Khi nào không nên dùng

Không nên dùng khi:

- chỉ có một cách xử lý duy nhất
- khác biệt giữa các cách quá nhỏ
- việc tạo quá nhiều strategy làm code rườm rà hơn lợi ích đạt được

---

## 21. Dấu hiệu nhận biết Strategy rất nhanh

Hãy tự hỏi:

> **“Có phải cùng một việc này có nhiều cách làm khác nhau, và mình muốn đổi qua lại giữa chúng không?”**

Nếu có, Strategy là ứng viên rất mạnh.

### Checklist nhận biết nhanh

- Có nhiều cách để giải quyết cùng một bài toán?
- Muốn thay đổi cách xử lý mà không sửa code chính?
- Context chỉ nên “dùng”, không nên “biết hết chi tiết”?
- `if/else` đang dài dần theo số biến thể?

Nếu câu trả lời là “có” cho nhiều ý trên, Strategy rất đáng cân nhắc.

---

## 22. Sai lầm người mới hay gặp

### a) Nhầm Strategy với State

Code giống nhau, nhưng mục đích khác nhau.

### b) Dồn logic chọn strategy vào context quá nhiều

Làm context lại phình to.

### c) Tạo strategy cho bài toán quá nhỏ

Gây over-engineering.

### d) Strategy giữ quá nhiều state không cần thiết

Làm nó bớt “gọn” như một thuật toán có thể thay thế.

---

## 23. Mẫu code ngắn gọn dễ nhớ

```java
interface Strategy {
    void execute();
}

class ConcreteStrategyA implements Strategy {
    @Override
    public void execute() {
        System.out.println("Execute strategy A");
    }
}

class ConcreteStrategyB implements Strategy {
    @Override
    public void execute() {
        System.out.println("Execute strategy B");
    }
}

class Context {
    private Strategy strategy;

    public Context(Strategy strategy) {
        this.strategy = strategy;
    }

    public void setStrategy(Strategy strategy) {
        this.strategy = strategy;
    }

    public void doWork() {
        strategy.execute();
    }
}

public class Main {
    public static void main(String[] args) {
        Context context = new Context(new ConcreteStrategyA());
        context.doWork();

        context.setStrategy(new ConcreteStrategyB());
        context.doWork();
    }
}
```

### Mermaid cho mẫu code tối giản

```mermaid
classDiagram
    class Strategy {
        <<interface>>
        +execute()
    }

    class ConcreteStrategyA {
        +execute()
    }

    class ConcreteStrategyB {
        +execute()
    }

    class Context {
        -strategy: Strategy
        +setStrategy(strategy)
        +doWork()
    }

    Strategy <|.. ConcreteStrategyA
    Strategy <|.. ConcreteStrategyB
    Context --> Strategy
```

---

## 24. Công thức nhớ 1 câu

**Strategy tách nhiều cách xử lý khác nhau thành các class riêng, rồi cho phép thay đổi chúng linh hoạt.**

---

## 25. Chốt cực ngắn

- Observer: một thay đổi, nhiều nơi được báo
- Strategy: một việc, nhiều cách làm
- State: một object, nhiều trạng thái hành vi

---

## 26. Bảng nhớ nhanh đến hiện tại

| Mẫu | Ý tưởng chính |
| --- | --- |
| Singleton | Chỉ có 1 object duy nhất |
| Factory Method | Tạo 1 loại object linh hoạt |
| Abstract Factory | Tạo cả họ object liên quan |
| Builder | Tạo object từng bước |
| Prototype | Sao chép object từ mẫu có sẵn |
| Adapter | Chuyển interface không tương thích |
| Bridge | Tách abstraction và implementation |
| Decorator | Bọc thêm chức năng cho object |
| Facade | Đơn giản hóa hệ thống phức tạp |
| Proxy | Đại diện và kiểm soát truy cập |
| Composite | Biểu diễn cấu trúc cây |
| Flyweight | Chia sẻ trạng thái chung để tiết kiệm bộ nhớ |
| Observer | Một thay đổi, nhiều nơi được thông báo |
| Strategy | Một việc, nhiều cách làm |

---

## 27. Kết luận

Strategy trong Java là một mẫu thiết kế rất phổ biến và rất thực dụng. Nó đặc biệt hữu ích khi bạn có nhiều cách khác nhau để xử lý cùng một bài toán và muốn:

- thay đổi linh hoạt
- mở rộng dễ
- giảm `if/else`
- tách logic cho sạch

Điểm cốt lõi cần nhớ là:

> **Đừng nhét mọi cách làm vào một class; hãy tách từng cách làm thành strategy riêng và cho context dùng chúng qua interface.**

Bước tiếp theo rất hợp lý là **State**, vì nó cực dễ nhầm với Strategy và học liền mạch nhất.

---

## Phụ lục: bản nhắc siêu ngắn

```text
Một việc -> nhiều cách làm -> đóng gói từng cách làm thành strategy riêng -> context gọi qua interface -> đổi hành vi linh hoạt.
```

---

## Nguồn nội dung gốc

Nội dung gốc được biên soạn lại từ tài liệu bạn cung cấp. fileciteturn0file0
