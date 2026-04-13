# Factory Method trong Java

---

## Mục lục

1. [Factory Method là gì?](#1-factory-method-là-gì)
2. [Ý tưởng cốt lõi](#2-ý-tưởng-cốt-lõi)
3. [Factory Method dùng để làm gì](#3-factory-method-dùng-để-làm-gì)
4. [Ví dụ đời thường dễ hiểu](#4-ví-dụ-đời-thường-dễ-hiểu)
5. [Vì sao cần Factory Method](#5-vì-sao-cần-factory-method)
6. [Cấu trúc của Factory Method](#6-cấu-trúc-của-factory-method)
7. [Ví dụ chuẩn, dễ hiểu](#7-ví-dụ-chuẩn-dễ-hiểu)
8. [Điều quan trọng ở đây là gì](#8-điều-quan-trọng-ở-đây-là-gì)
9. [Giải thích đúng bản chất](#9-giải-thích-đúng-bản-chất)
10. [Phiên bản dễ gặp hơn trong thực tế](#10-phiên-bản-dễ-gặp-hơn-trong-thực-tế)
11. [Phân biệt Simple Factory và Factory Method](#11-phân-biệt-simple-factory-và-factory-method)
12. [Ví dụ khác: Notification](#12-ví-dụ-khác-notification)
13. [Vì sao ví dụ này “đúng chất” Factory Method hơn](#13-vì-sao-ví-dụ-này-đúng-chất-factory-method-hơn)
14. [Ưu điểm](#14-ưu-điểm-của-factory-method)
15. [Nhược điểm](#15-nhược-điểm)
16. [Khi nào nên dùng](#16-khi-nào-nên-dùng)
17. [Khi nào không nên dùng](#17-khi-nào-không-nên-dùng)
18. [So sánh với `new`](#18-so-sánh-với-new)
19. [So sánh với Singleton](#19-so-sánh-với-singleton)
20. [So sánh với Abstract Factory](#20-so-sánh-với-abstract-factory)
21. [Ví dụ thực tế: Dialog và Button](#21-ví-dụ-rất-thực-tế-dialog-và-button)
22. [Điểm “ăn tiền” của Factory Method](#22-đây-là-điểm-ăn-tiền-của-factory-method)
23. [Hình dung cực ngắn](#23-hình-dung-cực-ngắn)
24. [Mẫu code ngắn gọn dễ nhớ](#24-một-mẫu-code-ngắn-gọn-dễ-nhớ)
25. [Cách nhớ nhanh](#25-cách-nhớ-nhanh)
26. [Sai lầm người mới hay gặp](#26-sai-lầm-người-mới-hay-gặp)
27. [Kết luận dễ nhớ](#27-kết-luận-dễ-nhớ)
28. [Công thức nhớ 1 câu](#28-công-thức-nhớ-1-câu)

---

## 1. Factory Method là gì?

Factory Method trong Java là một **mẫu thiết kế tạo đối tượng**.

Nói thật đơn giản: thay vì viết `new` trực tiếp ở nhiều nơi, ta **giao việc tạo object cho một method riêng**.

---

## 2. Ý tưởng cốt lõi

Giả sử bạn có nhiều loại đối tượng cùng họ, ví dụ:

- `Dog`
- `Cat`
- `Bird`

Tất cả đều là `Animal`.

Nếu code kiểu thông thường:

```java
Animal a = new Dog();
```

thì chỗ dùng object phải biết rõ nó đang tạo `Dog`, `Cat` hay `Bird`.

Factory Method giúp chuyển phần đó thành:

```java
Animal a = factory.createAnimal();
```

Tức là:

- nơi sử dụng **không cần quan tâm tạo cụ thể bằng cách nào**
- chỉ cần biết nó sẽ nhận được một `Animal`

### Sơ đồ ý tưởng

```mermaid
flowchart LR
    A[Client] --> B[Factory Method]
    B --> C[Concrete Product]
    C --> D[Product Interface]
```

---

## 3. Factory Method dùng để làm gì

Nó hữu ích khi:

- bạn không muốn code phụ thuộc chặt vào class cụ thể
- quá trình tạo object có thể thay đổi
- có nhiều loại object cùng chung interface/cha
- muốn tách phần **tạo object** khỏi phần **sử dụng object**

---

## 4. Ví dụ đời thường dễ hiểu

Hãy tưởng tượng bạn gọi đồ uống ở quán.

Bạn chỉ nói:

- “cho tôi một cà phê”
- “cho tôi một trà sữa”

Bạn **không tự pha**.

Quầy pha chế chính là “factory”.

Bạn chỉ nhận sản phẩm cuối cùng.

Trong code cũng vậy:

- code client chỉ yêu cầu object
- factory quyết định tạo object nào

### Mermaid minh họa

```mermaid
flowchart TD
    A[Khách hàng] --> B[Yêu cầu đồ uống]
    B --> C[Quầy pha chế / Factory]
    C --> D[Cà phê]
    C --> E[Trà sữa]
```

---

## 5. Vì sao cần Factory Method

Nếu không dùng Factory Method, code thường như này:

```java
if (type.equals("car")) {
    vehicle = new Car();
} else if (type.equals("bike")) {
    vehicle = new Bike();
} else if (type.equals("truck")) {
    vehicle = new Truck();
}
```

### Vấn đề

- code tạo object nằm rải rác
- thêm loại mới phải sửa nhiều nơi
- client biết quá nhiều về class cụ thể

Factory Method gom logic tạo object về một chỗ.

---

## 6. Cấu trúc của Factory Method

Thông thường sẽ có:

- **Product**: interface hoặc class cha
- **ConcreteProduct**: các class con cụ thể
- **Creator**: class khai báo factory method
- **ConcreteCreator**: class con override factory method để tạo object cụ thể

### Sơ đồ lớp

```mermaid
classDiagram
    class Product {
        <<interface>>
        +operation()
    }

    class ConcreteProductA {
        +operation()
    }

    class ConcreteProductB {
        +operation()
    }

    class Creator {
        <<abstract>>
        +factoryMethod() Product
    }

    class ConcreteCreatorA {
        +factoryMethod() Product
    }

    class ConcreteCreatorB {
        +factoryMethod() Product
    }

    Product <|.. ConcreteProductA
    Product <|.. ConcreteProductB
    Creator <|-- ConcreteCreatorA
    Creator <|-- ConcreteCreatorB
```

Nghe hơi lý thuyết, nên xem ví dụ sẽ dễ hơn.

---

## 7. Ví dụ chuẩn, dễ hiểu

### Bước 1: Tạo `Product`

```java
public interface Animal {
    void speak();
}
```

### Bước 2: Tạo các `ConcreteProduct`

```java
public class Dog implements Animal {
    @Override
    public void speak() {
        System.out.println("Gau gau");
    }
}
```

```java
public class Cat implements Animal {
    @Override
    public void speak() {
        System.out.println("Meo meo");
    }
}
```

### Bước 3: Tạo `Creator`

```java
public abstract class AnimalFactory {
    public abstract Animal createAnimal();
}
```

Đây là nơi khai báo **factory method**:

```java
createAnimal()
```

### Bước 4: Tạo `ConcreteCreator`

```java
public class DogFactory extends AnimalFactory {
    @Override
    public Animal createAnimal() {
        return new Dog();
    }
}
```

```java
public class CatFactory extends AnimalFactory {
    @Override
    public Animal createAnimal() {
        return new Cat();
    }
}
```

### Bước 5: Sử dụng

```java
public class Main {
    public static void main(String[] args) {
        AnimalFactory dogFactory = new DogFactory();
        Animal dog = dogFactory.createAnimal();
        dog.speak();

        AnimalFactory catFactory = new CatFactory();
        Animal cat = catFactory.createAnimal();
        cat.speak();
    }
}
```

### Kết quả output

```text
Gau gau
Meo meo
```

### Luồng hoạt động

```mermaid
sequenceDiagram
    participant Client
    participant DogFactory
    participant Dog

    Client->>DogFactory: createAnimal()
    DogFactory->>Dog: new Dog()
    Dog-->>DogFactory: instance
    DogFactory-->>Client: Animal
    Client->>Dog: speak()
```

---

## 8. Điều quan trọng ở đây là gì

Client không viết:

```java
Dog dog = new Dog();
Cat cat = new Cat();
```

mà viết:

```java
Animal animal = factory.createAnimal();
```

Tức là client chỉ làm việc với:

- `Animal`
- `AnimalFactory`

chứ không phụ thuộc trực tiếp quá nhiều vào class cụ thể.

---

## 9. Giải thích đúng bản chất

Factory Method không chỉ là “tạo object trong một method”.

Điểm quan trọng hơn là:

- định nghĩa **một cách chuẩn để tạo object**
- nhưng để **class con quyết định tạo object nào**

Nghĩa là:

- lớp cha nói: “muốn tạo thì gọi method này”
- lớp con nói: “tôi sẽ tạo ra loại cụ thể này”

---

## 10. Phiên bản dễ gặp hơn trong thực tế

Nhiều người mới học thường viết kiểu này:

```java
public class AnimalFactory {
    public Animal createAnimal(String type) {
        if (type.equalsIgnoreCase("dog")) {
            return new Dog();
        } else if (type.equalsIgnoreCase("cat")) {
            return new Cat();
        }
        throw new IllegalArgumentException("Unknown animal");
    }
}
```

### Dùng

```java
AnimalFactory factory = new AnimalFactory();

Animal a1 = factory.createAnimal("dog");
Animal a2 = factory.createAnimal("cat");

a1.speak();
a2.speak();
```

### Output

```text
Gau gau
Meo meo
```

---

## 11. Phân biệt Simple Factory và Factory Method

### Đây có phải Factory Method không?

Cách này **gần giống factory**, nhưng chính xác hơn thường được gọi là **Simple Factory** hơn là Factory Method chuẩn GoF.

Vì:

- nó dùng một class factory duy nhất
- bên trong dùng `if/else` hoặc `switch` để chọn loại object
- không có creator/concrete creator rõ ràng

Nó vẫn rất hữu ích và dễ hiểu cho người mới.

### So sánh nhanh

| Tiêu chí | Simple Factory | Factory Method |
|---|---|---|
| Cách tổ chức | 1 factory chung | Nhiều factory con |
| Cách chọn object | `if/else`, `switch` | Override method |
| Mức độ OOP | Vừa phải | Rõ hơn, chuẩn mẫu thiết kế hơn |
| Độ dễ hiểu | Dễ cho người mới | Khó hơn một chút |
| Dễ mở rộng | Trung bình | Tốt hơn |

---

## 12. Ví dụ khác: Notification

Giả sử bạn có hệ thống gửi thông báo:

- Email
- SMS
- Push Notification

### Product

```java
public interface Notification {
    void send();
}
```

### ConcreteProduct

```java
public class EmailNotification implements Notification {
    @Override
    public void send() {
        System.out.println("Send email");
    }
}
```

```java
public class SmsNotification implements Notification {
    @Override
    public void send() {
        System.out.println("Send SMS");
    }
}
```

### Creator

```java
public abstract class NotificationFactory {
    public abstract Notification createNotification();

    public void notifyUser() {
        Notification notification = createNotification();
        notification.send();
    }
}
```

Chú ý đoạn này rất hay:

```java
public void notifyUser() {
    Notification notification = createNotification();
    notification.send();
}
```

Ở đây class cha dùng factory method bên trong logic chung.

### ConcreteCreator

```java
public class EmailNotificationFactory extends NotificationFactory {
    @Override
    public Notification createNotification() {
        return new EmailNotification();
    }
}
```

```java
public class SmsNotificationFactory extends NotificationFactory {
    @Override
    public Notification createNotification() {
        return new SmsNotification();
    }
}
```

### Sử dụng

```java
public class Main {
    public static void main(String[] args) {
        NotificationFactory factory1 = new EmailNotificationFactory();
        factory1.notifyUser();

        NotificationFactory factory2 = new SmsNotificationFactory();
        factory2.notifyUser();
    }
}
```

### Output

```text
Send email
Send SMS
```

### Sơ đồ luồng hoạt động

```mermaid
flowchart LR
    A[Client] --> B[NotificationFactory]
    B --> C[createNotification()]
    C --> D[EmailNotification]
    C --> E[SmsNotification]
    D --> F[send()]
    E --> F[send()]
```

---

## 13. Vì sao ví dụ này “đúng chất” Factory Method hơn

Vì lớp cha `NotificationFactory` không biết chính xác tạo loại thông báo nào, nhưng nó biết quy trình chung:

- tạo notification
- gọi `send()`

Còn lớp con quyết định:

- tạo `EmailNotification`
- hay `SmsNotification`

Đây chính là tinh thần của Factory Method:  
**đẩy việc tạo đối tượng xuống lớp con**.

---

## 14. Ưu điểm của Factory Method

### a) Giảm phụ thuộc vào class cụ thể

Client làm việc với interface/abstract class thay vì class cụ thể.

### b) Dễ mở rộng

Muốn thêm loại mới, thường chỉ cần thêm:

- một product mới
- một factory mới

Ít phải sửa code cũ hơn.

### c) Tách phần tạo object khỏi phần sử dụng

Code rõ ràng hơn, dễ bảo trì hơn.

### d) Tuân theo Open/Closed Principle

Mở để mở rộng, đóng để sửa đổi.

---

## 15. Nhược điểm

### a) Nhiều class hơn

Chỉ để tạo object mà phải thêm abstract class, subclass, interface... nên code dài hơn.

### b) Có thể hơi over-engineering

Với bài toán nhỏ, dùng Factory Method có thể làm code phức tạp không cần thiết.

### c) Khó hiểu với người mới

Vì phải hiểu:

- interface
- abstract class
- kế thừa
- đa hình

---

## 16. Khi nào nên dùng

Nên dùng khi:

- có nhiều class cùng chung interface
- object cần tạo có thể thay đổi theo ngữ cảnh
- bạn muốn code client không gắn cứng với `new SomeClass()`
- muốn dễ mở rộng thêm loại mới

### Ví dụ phù hợp

- tạo loại document (`PdfDocument`, `WordDocument`)
- tạo loại button theo hệ điều hành
- tạo parser theo loại file
- tạo notification theo kênh gửi
- tạo payment method

---

## 17. Khi nào không nên dùng

Không nên dùng khi:

- chỉ có 1 loại object
- số loại object rất ít và hầu như không đổi
- bài toán nhỏ, đơn giản
- chỉ cần gọi `new` là đủ rõ ràng

---

## 18. So sánh với `new`

### Không dùng Factory Method

```java
Payment payment = new CreditCardPayment();
payment.pay();
```

### Dùng Factory Method

```java
PaymentFactory factory = new CreditCardPaymentFactory();
Payment payment = factory.createPayment();
payment.pay();
```

Khác biệt lớn nhất không phải là “ít code hơn”, mà là:

- code client không phụ thuộc trực tiếp vào `CreditCardPayment`
- sau này đổi loại payment dễ hơn

---

## 19. So sánh với Singleton

Bạn vừa học Singleton, nên nối tiếp sẽ rất dễ.

### Singleton

Trả lời câu hỏi:  
**“Lớp này chỉ nên có mấy object?”**

Đáp án:

- chỉ 1 object duy nhất

### Factory Method

Trả lời câu hỏi:  
**“Tạo object bằng cách nào để linh hoạt và ít phụ thuộc?”**

Đáp án:

- tạo qua factory method thay vì `new` trực tiếp

### Tóm gọn

- **Singleton**: kiểm soát **số lượng instance**
- **Factory Method**: kiểm soát **cách tạo instance**

### Bảng so sánh

| Mẫu thiết kế | Mục tiêu chính |
|---|---|
| Singleton | Đảm bảo chỉ có một instance |
| Factory Method | Tạo object linh hoạt, ít phụ thuộc |
| Abstract Factory | Tạo cả một họ object liên quan |

---

## 20. So sánh với Abstract Factory

Đây là chỗ hay bị nhầm.

### Factory Method

Tạo **một loại sản phẩm** thông qua method.

Ví dụ:

- tạo `Button`

### Abstract Factory

Tạo **cả một họ sản phẩm liên quan**.

Ví dụ:

- `Button`
- `Checkbox`
- `Textbox`

đều theo cùng một theme như:

- Windows
- Mac
- Dark theme

### Nói ngắn

- Factory Method: tạo **một sản phẩm**
- Abstract Factory: tạo **một nhóm sản phẩm**

### Mermaid so sánh

```mermaid
flowchart TD
    A[Factory Patterns] --> B[Factory Method]
    A --> C[Abstract Factory]
    B --> D[Tạo 1 loại sản phẩm]
    C --> E[Tạo cả họ sản phẩm]
```

---

## 21. Ví dụ rất thực tế: Dialog và Button

### Product

```java
public interface Button {
    void render();
}
```

### ConcreteProduct

```java
public class WindowsButton implements Button {
    @Override
    public void render() {
        System.out.println("Render Windows button");
    }
}
```

```java
public class HtmlButton implements Button {
    @Override
    public void render() {
        System.out.println("Render HTML button");
    }
}
```

### Creator

```java
public abstract class Dialog {
    public abstract Button createButton();

    public void renderWindow() {
        Button button = createButton();
        button.render();
    }
}
```

### ConcreteCreator

```java
public class WindowsDialog extends Dialog {
    @Override
    public Button createButton() {
        return new WindowsButton();
    }
}
```

```java
public class WebDialog extends Dialog {
    @Override
    public Button createButton() {
        return new HtmlButton();
    }
}
```

### Dùng

```java
public class Main {
    public static void main(String[] args) {
        Dialog dialog = new WindowsDialog();
        dialog.renderWindow();

        dialog = new WebDialog();
        dialog.renderWindow();
    }
}
```

### Output

```text
Render Windows button
Render HTML button
```

### Sơ đồ hoạt động

```mermaid
sequenceDiagram
    participant Client
    participant Dialog
    participant WindowsDialog
    participant WindowsButton

    Client->>WindowsDialog: renderWindow()
    WindowsDialog->>WindowsDialog: createButton()
    WindowsDialog->>WindowsButton: new WindowsButton()
    WindowsButton-->>WindowsDialog: button
    WindowsDialog->>WindowsButton: render()
```

---

## 22. Đây là điểm “ăn tiền” của Factory Method

Nhìn vào:

```java
Button button = createButton();
```

Lớp cha không biết cụ thể là `WindowsButton` hay `HtmlButton`.

Nhưng nó vẫn làm việc được vì cả hai đều là `Button`.

Đó là **đa hình + đóng gói logic khởi tạo**.

---

## 23. Hình dung cực ngắn

Factory Method giống như:

- bạn gọi món theo **menu**
- bếp quyết định cách làm cụ thể
- bạn chỉ nhận đúng món thuộc loại đã yêu cầu

Client chỉ cần:

- “tôi cần một `Product`”

Factory sẽ lo:

- “phải tạo `ConcreteProduct` nào”

---

## 24. Một mẫu code ngắn gọn dễ nhớ

```java
interface Product {
    void use();
}

class ProductA implements Product {
    public void use() {
        System.out.println("Using Product A");
    }
}

class ProductB implements Product {
    public void use() {
        System.out.println("Using Product B");
    }
}

abstract class Creator {
    public abstract Product createProduct();
}

class CreatorA extends Creator {
    public Product createProduct() {
        return new ProductA();
    }
}

class CreatorB extends Creator {
    public Product createProduct() {
        return new ProductB();
    }
}

public class Main {
    public static void main(String[] args) {
        Creator creator = new CreatorA();
        Product p1 = creator.createProduct();
        p1.use();

        creator = new CreatorB();
        Product p2 = creator.createProduct();
        p2.use();
    }
}
```

### Output

```text
Using Product A
Using Product B
```

---

## 25. Cách nhớ nhanh

Factory Method =

- có **interface/class cha cho sản phẩm**
- có **các sản phẩm cụ thể**
- có **method tạo object**
- method đó thường nằm trong **abstract creator**
- **class con quyết định tạo sản phẩm nào**

### Công thức cấu trúc

```text
Product -> ConcreteProduct
Creator -> factoryMethod()
ConcreteCreator -> override factoryMethod()
Client -> dùng Product thông qua Creator
```

---

## 26. Sai lầm người mới hay gặp

### a) Nghĩ rằng cứ có method tạo object là Factory Method

Không hẳn. Nếu chỉ là:

```java
public User createUser() {
    return new User();
}
```

thì đó chưa chắc là Factory Method đúng nghĩa.

### b) Lạm dụng cho bài toán quá nhỏ

Tạo thêm quá nhiều class trong khi chỉ cần `new`.

### c) Nhầm với Abstract Factory

Factory Method tạo 1 sản phẩm; Abstract Factory tạo cả họ sản phẩm.

### d) Nhầm với Singleton

Factory Method không giới hạn số lượng object.

---

## 27. Kết luận dễ nhớ

Factory Method trong Java là mẫu thiết kế giúp **đóng gói việc tạo object vào một method**, đồng thời cho phép **lớp con quyết định sẽ tạo loại object cụ thể nào**.

Nó giúp:

- giảm phụ thuộc vào class cụ thể
- dễ mở rộng
- rõ ràng hơn trong việc quản lý khởi tạo object

Nhưng đổi lại:

- nhiều class hơn
- có thể hơi nặng với bài toán nhỏ

---

## 28. Công thức nhớ 1 câu

**Đừng `new` trực tiếp ở client khi việc tạo object có thể thay đổi; hãy để factory method tạo giúp bạn.**

---

## Tóm tắt siêu ngắn

- Factory Method là mẫu thiết kế tạo object
- Client không nên phụ thuộc quá chặt vào class cụ thể
- Class cha định nghĩa cách tạo
- Class con quyết định tạo object nào
- Phù hợp khi có nhiều loại object cùng họ
- Không nên lạm dụng cho bài toán quá nhỏ

---

## Gợi ý học tiếp

Sau Factory Method, nên học tiếp:

1. **Abstract Factory**
2. **Builder**
3. **Prototype**
4. **Singleton** (so sánh lại để nhớ chắc hơn)
