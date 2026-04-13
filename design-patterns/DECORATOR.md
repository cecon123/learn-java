# Decorator Pattern trong Java

Decorator trong Java là mẫu thiết kế dùng để **gắn thêm chức năng cho object một cách linh hoạt**, **không cần sửa class gốc**.

Nói rất dễ hiểu:

> **Decorator = “bọc thêm áo” cho object.**

Object gốc vẫn là object đó, nhưng sau khi bọc thêm decorator thì nó có thêm hành vi mới.

---

## Mục lục

1. [Ý tưởng cốt lõi](#1-ý-tưởng-cốt-lõi)
2. [Hình dung đời thường](#2-hình-dung-đời-thường)
3. [Khi nào cần Decorator](#3-khi-nào-cần-decorator)
4. [Vấn đề nếu không dùng Decorator](#4-vấn-đề-nếu-không-dùng-decorator)
5. [Cấu trúc của Decorator](#5-cấu-trúc-của-decorator)
6. [Ví dụ kinh điển: Coffee](#6-ví-dụ-kinh-điển-coffee)
7. [Kết quả](#7-kết-quả)
8. [Điều hay ở ví dụ này](#8-điều-hay-ở-ví-dụ-này)
9. [Bản chất của Decorator](#9-bản-chất-của-decorator)
10. [Điểm cực quan trọng](#10-điểm-cực-quan-trọng)
11. [Ví dụ dễ hiểu hơn: Notification](#11-ví-dụ-dễ-hiểu-hơn-notification)
12. [Điều gì đang xảy ra](#12-điều-gì-đang-xảy-ra)
13. [Lợi ích lớn nhất của Decorator](#13-lợi-ích-lớn-nhất-của-decorator)
14. [Nhược điểm](#14-nhược-điểm)
15. [Decorator khác kế thừa thế nào](#15-decorator-khác-kế-thừa-thế-nào)
16. [Decorator khác Adapter thế nào](#16-decorator-khác-adapter-thế-nào)
17. [Decorator khác Bridge thế nào](#17-decorator-khác-bridge-thế-nào)
18. [Decorator khác Proxy thế nào](#18-decorator-khác-proxy-thế-nào)
19. [Ví dụ thực tế trong Java IO](#19-ví-dụ-thực-tế-trong-java-io)
20. [Ví dụ khác: Text formatting](#20-ví-dụ-khác-text-formatting)
21. [Thứ tự bọc có thể quan trọng](#21-thứ-tự-bọc-có-thể-quan-trọng)
22. [Khi nào nên dùng Decorator](#22-khi-nào-nên-dùng-decorator)
23. [Khi nào không nên dùng](#23-khi-nào-không-nên-dùng)
24. [Sai lầm người mới hay gặp](#24-sai-lầm-người-mới-hay-gặp)
25. [Mẫu code ngắn gọn dễ nhớ](#25-mẫu-code-ngắn-gọn-dễ-nhớ)
26. [Công thức nhớ 1 câu](#26-công-thức-nhớ-1-câu)
27. [Chốt cực ngắn](#27-chốt-cực-ngắn)
28. [Bảng nhớ nhanh đến hiện tại](#28-bảng-nhớ-nhanh-đến-hiện-tại)
29. [Kết luận](#29-kết-luận)

---

## Sơ đồ nhìn nhanh

```mermaid
flowchart TD
    A[ConcreteComponent\nObject gốc] --> B[Decorator A\nBọc thêm chức năng A]
    B --> C[Decorator B\nBọc thêm chức năng B]
    C --> D[Client gọi cùng interface]
```

```mermaid
classDiagram
    class Component {
        <<interface>>
        +operation()
    }

    class ConcreteComponent {
        +operation()
    }

    class Decorator {
        <<abstract>>
        -component: Component
        +operation()
    }

    class ConcreteDecoratorA {
        +operation()
    }

    class ConcreteDecoratorB {
        +operation()
    }

    Component <|.. ConcreteComponent
    Component <|.. Decorator
    Decorator <|-- ConcreteDecoratorA
    Decorator <|-- ConcreteDecoratorB
    Decorator o--> Component
```

```mermaid
flowchart LR
    Client -->|operation()| D2[ConcreteDecoratorB]
    D2 -->|super.operation()| D1[ConcreteDecoratorA]
    D1 -->|super.operation()| C[ConcreteComponent]
```

---

## 1. Ý tưởng cốt lõi

Giả sử bạn có một ly cà phê cơ bản:

- cà phê đen

Bạn muốn thêm:

- sữa
- đường
- kem

Một cách làm dở là tạo rất nhiều class:

- `SimpleCoffee`
- `MilkCoffee`
- `SugarCoffee`
- `MilkSugarCoffee`
- `MilkSugarCreamCoffee`

Số class sẽ tăng rất nhanh.

Decorator giải quyết bằng cách:

- có object gốc
- bọc thêm từng lớp chức năng bên ngoài

Ví dụ:

- cà phê gốc
- bọc thêm sữa
- bọc thêm đường
- bọc thêm kem

---

## 2. Hình dung đời thường

Rất giống việc mặc đồ:

- bạn mặc áo thun
- khoác thêm áo sơ mi
- khoác thêm áo khoác
- quàng thêm khăn

Bạn vẫn là bạn, nhưng được “trang bị thêm”.

Decorator cũng như vậy:

- object gốc giữ nguyên
- các decorator bọc bên ngoài để thêm chức năng

---

## 3. Khi nào cần Decorator

Dùng khi:

- muốn thêm chức năng cho object **tại runtime**
- không muốn sửa class gốc
- không muốn tạo quá nhiều class con bằng kế thừa
- muốn kết hợp nhiều tính năng theo nhiều cách khác nhau

---

## 4. Vấn đề nếu không dùng Decorator

Nếu dùng kế thừa thuần túy, bạn dễ bị nổ class.

Ví dụ với text:

- `PlainText`
- `BoldText`
- `ItalicText`
- `UnderlineText`
- `BoldItalicText`
- `BoldUnderlineText`
- `ItalicUnderlineText`
- `BoldItalicUnderlineText`

Số lượng class tăng theo số tổ hợp tính năng.

Decorator giúp tránh điều đó.

---

## 5. Cấu trúc của Decorator

Decorator thường có 4 phần:

### a) Component

Interface hoặc abstract class chung.

### b) ConcreteComponent

Object gốc thật sự.

### c) Decorator

Lớp bọc chung, giữ tham chiếu đến `Component`.

### d) ConcreteDecorator

Các lớp bọc cụ thể, thêm hành vi mới.

### Tóm tắt vai trò

| Thành phần | Vai trò |
| --- | --- |
| Component | Giao diện chung để client làm việc thống nhất |
| ConcreteComponent | Object gốc, chứa hành vi cơ bản |
| Decorator | Lớp bọc nền, giữ tham chiếu tới component |
| ConcreteDecorator | Bọc thêm tính năng cụ thể |

---

## 6. Ví dụ kinh điển: Coffee

Đây là ví dụ dễ hiểu nhất.

### Bước 1: Component

```java
public interface Coffee {
    String getDescription();
    double getCost();
}
```

### Bước 2: ConcreteComponent

```java
public class SimpleCoffee implements Coffee {
    @Override
    public String getDescription() {
        return "Ca phe";
    }

    @Override
    public double getCost() {
        return 2.0;
    }
}
```

### Bước 3: Decorator base

```java
public abstract class CoffeeDecorator implements Coffee {
    protected Coffee decoratedCoffee;

    public CoffeeDecorator(Coffee coffee) {
        this.decoratedCoffee = coffee;
    }

    @Override
    public String getDescription() {
        return decoratedCoffee.getDescription();
    }

    @Override
    public double getCost() {
        return decoratedCoffee.getCost();
    }
}
```

Điểm quan trọng nhất là:

```java
protected Coffee decoratedCoffee;
```

Decorator giữ một `Coffee` ở bên trong, rồi ủy quyền lời gọi cho object đó.

### Bước 4: ConcreteDecorator

#### Thêm sữa

```java
public class MilkDecorator extends CoffeeDecorator {
    public MilkDecorator(Coffee coffee) {
        super(coffee);
    }

    @Override
    public String getDescription() {
        return decoratedCoffee.getDescription() + ", sua";
    }

    @Override
    public double getCost() {
        return decoratedCoffee.getCost() + 0.5;
    }
}
```

#### Thêm đường

```java
public class SugarDecorator extends CoffeeDecorator {
    public SugarDecorator(Coffee coffee) {
        super(coffee);
    }

    @Override
    public String getDescription() {
        return decoratedCoffee.getDescription() + ", duong";
    }

    @Override
    public double getCost() {
        return decoratedCoffee.getCost() + 0.2;
    }
}
```

#### Thêm kem

```java
public class CreamDecorator extends CoffeeDecorator {
    public CreamDecorator(Coffee coffee) {
        super(coffee);
    }

    @Override
    public String getDescription() {
        return decoratedCoffee.getDescription() + ", kem";
    }

    @Override
    public double getCost() {
        return decoratedCoffee.getCost() + 0.7;
    }
}
```

### Bước 5: Dùng

```java
public class Main {
    public static void main(String[] args) {
        Coffee coffee = new SimpleCoffee();
        System.out.println(coffee.getDescription() + " - $" + coffee.getCost());

        coffee = new MilkDecorator(coffee);
        System.out.println(coffee.getDescription() + " - $" + coffee.getCost());

        coffee = new SugarDecorator(coffee);
        System.out.println(coffee.getDescription() + " - $" + coffee.getCost());
    }
}
```

### Luồng bọc của ví dụ Coffee

```mermaid
flowchart LR
    A[SimpleCoffee] --> B[MilkDecorator]
    B --> C[SugarDecorator]
    C --> D[Client đọc getDescription/getCost]
```

---

## 7. Kết quả

```java
Ca phe - $2.0
Ca phe, sua - $2.5
Ca phe, sua, duong - $2.7
```

---

## 8. Điều hay ở ví dụ này

Ta không cần tạo class như:

- `MilkCoffee`
- `SugarCoffee`
- `MilkSugarCoffee`

Ta chỉ cần:

- `SimpleCoffee`
- `MilkDecorator`
- `SugarDecorator`

Rồi bọc chúng lại theo nhu cầu.

---

## 9. Bản chất của Decorator

Decorator không thay object gốc bằng object loại hoàn toàn khác.

Nó:

- giữ cùng interface
- bọc object cũ
- thêm hành vi trước hoặc sau khi gọi object cũ

Nói đơn giản:

> **Decorator vẫn “giả vờ” là cùng loại với object gốc, nhưng được nâng cấp thêm tính năng.**

---

## 10. Điểm cực quan trọng

Decorator và object gốc phải cùng chung interface.

Ví dụ:

- `SimpleCoffee` implements `Coffee`
- `MilkDecorator` cũng implements `Coffee`

Nhờ vậy client có thể dùng cả hai theo cùng một cách.

---

## 11. Ví dụ dễ hiểu hơn: Notification

Giả sử có hệ thống thông báo cơ bản:

### Component

```java
public interface Notifier {
    void send(String message);
}
```

### ConcreteComponent

```java
public class BasicNotifier implements Notifier {
    @Override
    public void send(String message) {
        System.out.println("Gui thong bao: " + message);
    }
}
```

### Decorator base

```java
public abstract class NotifierDecorator implements Notifier {
    protected Notifier wrapped;

    public NotifierDecorator(Notifier notifier) {
        this.wrapped = notifier;
    }

    @Override
    public void send(String message) {
        wrapped.send(message);
    }
}
```

### ConcreteDecorator: SMS

```java
public class SMSDecorator extends NotifierDecorator {
    public SMSDecorator(Notifier notifier) {
        super(notifier);
    }

    @Override
    public void send(String message) {
        super.send(message);
        System.out.println("Gui them SMS: " + message);
    }
}
```

### ConcreteDecorator: Email

```java
public class EmailDecorator extends NotifierDecorator {
    public EmailDecorator(Notifier notifier) {
        super(notifier);
    }

    @Override
    public void send(String message) {
        super.send(message);
        System.out.println("Gui them Email: " + message);
    }
}
```

### Dùng

```java
public class Main {
    public static void main(String[] args) {
        Notifier notifier = new BasicNotifier();

        notifier = new SMSDecorator(notifier);
        notifier = new EmailDecorator(notifier);

        notifier.send("Don hang da duoc xac nhan");
    }
}
```

---

## 12. Điều gì đang xảy ra

Khi gọi:

```java
notifier.send(...)
```

thì luồng sẽ như sau:

- `EmailDecorator.send()`
- gọi `SMSDecorator.send()`
- gọi `BasicNotifier.send()`

Tức là các decorator bọc lồng nhau như các lớp vỏ.

```mermaid
sequenceDiagram
    participant Client
    participant EmailDecorator
    participant SMSDecorator
    participant BasicNotifier

    Client->>EmailDecorator: send(message)
    EmailDecorator->>SMSDecorator: super.send(message)
    SMSDecorator->>BasicNotifier: super.send(message)
    BasicNotifier-->>SMSDecorator: gui thong bao co ban
    SMSDecorator-->>EmailDecorator: gui them SMS
    EmailDecorator-->>Client: gui them Email
```

---

## 13. Lợi ích lớn nhất của Decorator

### a) Thêm chức năng linh hoạt

Có thể thêm hoặc bỏ decorator khi chạy.

### b) Tránh bùng nổ class do kế thừa

Không cần mọi tổ hợp class con.

### c) Tuân theo Open/Closed Principle

Mở để mở rộng, không cần sửa class cũ.

### d) Có thể kết hợp nhiều tính năng

Bọc nhiều decorator chồng lên nhau.

---

## 14. Nhược điểm

### a) Nhiều object nhỏ

Có thể tạo ra chuỗi object bọc nhau khá dài.

### b) Debug khó hơn một chút

Vì hành vi đến từ nhiều lớp bọc.

### c) Dễ rối nếu decorator quá nhiều

Nhất là khi thứ tự bọc có ảnh hưởng kết quả.

---

## 15. Decorator khác kế thừa thế nào

### Kế thừa

Thêm chức năng bằng cách tạo subclass.

Ví dụ:

- `MilkCoffee extends SimpleCoffee`

Vấn đề:

- cứng
- khó kết hợp nhiều biến thể
- số class tăng nhanh

### Decorator

Thêm chức năng bằng cách bọc object.

Ví dụ:

- `new MilkDecorator(new SimpleCoffee())`

Linh hoạt hơn rất nhiều.

### So sánh nhanh

| Tiêu chí | Kế thừa | Decorator |
| --- | --- | --- |
| Cách mở rộng | Tạo subclass | Bọc object |
| Mức linh hoạt | Thấp hơn | Cao hơn |
| Kết hợp nhiều tính năng | Khó | Dễ |
| Nguy cơ nổ class | Cao | Thấp hơn nhiều |

---

## 16. Decorator khác Adapter thế nào

Cặp này rất hay bị nhầm.

### Adapter

Mục tiêu:

- đổi interface để tương thích

Ví dụ:

- từ `playMp3()` sang `play()`

### Decorator

Mục tiêu:

- giữ nguyên interface nhưng thêm hành vi

Ví dụ:

- vẫn là `send()`
- nhưng gửi thêm SMS, Email, log...

### Tóm gọn

- Adapter = đổi cách giao tiếp
- Decorator = giữ cách giao tiếp, thêm chức năng

---

## 17. Decorator khác Bridge thế nào

### Bridge

Tách abstraction và implementation thành 2 chiều độc lập.

### Decorator

Bọc thêm chức năng lên một object.

### Tóm gọn

- Bridge = tách cấu trúc
- Decorator = tăng tính năng

---

## 18. Decorator khác Proxy thế nào

Decorator và Proxy nhìn ngoài khá giống vì đều:

- implement cùng interface
- giữ tham chiếu tới object thật

Nhưng mục tiêu khác nhau.

### Decorator

Thêm chức năng mới.

Ví dụ:

- thêm log
- thêm cache
- thêm formatting

### Proxy

Kiểm soát truy cập đến object thật.

Ví dụ:

- lazy loading
- kiểm tra quyền
- remote access

### Tóm gọn

- Decorator = enhance
- Proxy = control access

---

## 19. Ví dụ thực tế trong Java IO

Đây là nơi Decorator xuất hiện rất nổi tiếng.

Ví dụ:

```java
InputStream input = new FileInputStream("data.txt");
InputStream buffered = new BufferedInputStream(input);
DataInputStream dataInput = new DataInputStream(buffered);
```

Ở đây:

- `FileInputStream` là nguồn gốc
- `BufferedInputStream` bọc thêm khả năng buffer
- `DataInputStream` bọc thêm khả năng đọc kiểu dữ liệu

Đây là ví dụ Decorator rất điển hình trong Java chuẩn.

---

## 20. Ví dụ khác: Text formatting

Giả sử bạn có văn bản cơ bản.

### Component

```java
public interface Text {
    String render();
}
```

### ConcreteComponent

```java
public class PlainText implements Text {
    private String content;

    public PlainText(String content) {
        this.content = content;
    }

    @Override
    public String render() {
        return content;
    }
}
```

### Decorator base

```java
public abstract class TextDecorator implements Text {
    protected Text text;

    public TextDecorator(Text text) {
        this.text = text;
    }

    @Override
    public String render() {
        return text.render();
    }
}
```

### ConcreteDecorator

#### Bold

```java
public class BoldDecorator extends TextDecorator {
    public BoldDecorator(Text text) {
        super(text);
    }

    @Override
    public String render() {
        return "<b>" + text.render() + "</b>";
    }
}
```

#### Italic

```java
public class ItalicDecorator extends TextDecorator {
    public ItalicDecorator(Text text) {
        super(text);
    }

    @Override
    public String render() {
        return "<i>" + text.render() + "</i>";
    }
}
```

### Dùng

```java
public class Main {
    public static void main(String[] args) {
        Text text = new PlainText("Hello");
        text = new BoldDecorator(text);
        text = new ItalicDecorator(text);

        System.out.println(text.render());
    }
}
```

Kết quả:

```java
<i><b>Hello</b></i>
```

### Minh họa chuỗi bọc Text

```mermaid
flowchart LR
    A[PlainText Hello] --> B[BoldDecorator]
    B --> C[ItalicDecorator]
    C --> D[render\n<i><b>Hello</b></i>]
```

---

## 21. Thứ tự bọc có thể quan trọng

Ví dụ:

```java
new ItalicDecorator(new BoldDecorator(text))
```

khác với:

```java
new BoldDecorator(new ItalicDecorator(text))
```

Trong vài trường hợp, kết quả sẽ khác.

Đây là điểm cần lưu ý khi dùng Decorator.

---

## 22. Khi nào nên dùng Decorator

Nên dùng khi:

- muốn thêm chức năng linh hoạt cho object
- muốn tránh tạo nhiều subclass
- muốn kết hợp nhiều tính năng theo nhiều cách
- muốn thêm hành vi mà không sửa class gốc

Ví dụ:

- logging
- caching
- validation
- encryption
- formatting
- stream processing

---

## 23. Khi nào không nên dùng

Không nên dùng khi:

- object rất đơn giản
- chỉ có một biến thể nhỏ, kế thừa là đủ
- số lượng decorator ít đến mức không cần thiết
- chuỗi decorator làm hệ thống khó hiểu hơn lợi ích nhận được

---

## 24. Sai lầm người mới hay gặp

### a) Nhầm Decorator với Adapter

Decorator không đổi interface.

### b) Nhầm Decorator với kế thừa bình thường

Decorator dùng composition, không phải chỉ là subclass.

### c) Quên gọi object được bọc

Ví dụ trong `send()` hay `getCost()` quên gọi `wrapped.send()` hoặc `decoratedCoffee.getCost()`.

### d) Làm decorator không cùng interface với component

Khi đó client không thể dùng thống nhất được.

---

## 25. Mẫu code ngắn gọn dễ nhớ

```java
interface Component {
    void operation();
}

class ConcreteComponent implements Component {
    @Override
    public void operation() {
        System.out.println("Chuc nang goc");
    }
}

abstract class Decorator implements Component {
    protected Component component;

    public Decorator(Component component) {
        this.component = component;
    }

    @Override
    public void operation() {
        component.operation();
    }
}

class ConcreteDecoratorA extends Decorator {
    public ConcreteDecoratorA(Component component) {
        super(component);
    }

    @Override
    public void operation() {
        super.operation();
        System.out.println("Them chuc nang A");
    }
}

class ConcreteDecoratorB extends Decorator {
    public ConcreteDecoratorB(Component component) {
        super(component);
    }

    @Override
    public void operation() {
        super.operation();
        System.out.println("Them chuc nang B");
    }
}

public class Main {
    public static void main(String[] args) {
        Component component = new ConcreteComponent();
        component = new ConcreteDecoratorA(component);
        component = new ConcreteDecoratorB(component);

        component.operation();
    }
}
```

---

## 26. Công thức nhớ 1 câu

> **Decorator giữ nguyên interface, nhưng bọc thêm hành vi mới cho object.**

---

## 27. Chốt cực ngắn

- Adapter: đổi interface
- Bridge: tách 2 chiều thay đổi
- Decorator: bọc thêm tính năng

---

## 28. Bảng nhớ nhanh đến hiện tại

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

---

## 29. Kết luận

Decorator trong Java là mẫu thiết kế rất mạnh khi bạn muốn:

- thêm hành vi mà không sửa class gốc
- kết hợp nhiều chức năng linh hoạt
- tránh bùng nổ subclass

Nó đặc biệt hữu ích trong những hệ thống cần:

- log
- cache
- format
- validate
- mở rộng stream hoặc request/response pipeline

Bước tiếp theo hợp lý trong nhóm structural patterns thường là **Facade**, vì nó khá dễ học sau Adapter, Bridge, Decorator.

---

## Tóm tắt siêu nhanh

```mermaid
mindmap
  root((Decorator))
    Muc tieu
      Them chuc nang linh hoat
      Khong sua class goc
      Giu nguyen interface
    Cau truc
      Component
      ConcreteComponent
      Decorator
      ConcreteDecorator
    Uu diem
      Giam no class
      Mo rong tai runtime
      Ket hop tinh nang de
    Luu y
      Thu tu boc quan trong
      Debug kho hon
      De nham voi Adapter va Proxy
```
