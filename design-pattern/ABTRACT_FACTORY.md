# Abstract Factory trong Java

---

## Mục lục

1. [Abstract Factory là gì?](#1-abstract-factory-là-gì)
2. [Ý tưởng cốt lõi](#2-ý-tưởng-cốt-lõi)
3. [Hình dung đời thường](#3-hình-dung-đời-thường)
4. [Khi nào cần Abstract Factory](#4-khi-nào-cần-abstract-factory)
5. [Cấu trúc cơ bản](#5-cấu-trúc-cơ-bản)
6. [Sơ đồ tổng quan bằng Mermaid](#6-sơ-đồ-tổng-quan-bằng-mermaid)
7. [Ví dụ chuẩn: GUI Windows và Mac](#7-ví-dụ-chuẩn-gui-windows-và-mac)
8. [Điều hay ở ví dụ này](#8-điều-hay-ở-ví-dụ-này)
9. [Vì sao gọi là “Abstract Factory”](#9-vì-sao-gọi-là-abstract-factory)
10. [So với Factory Method](#10-so-với-factory-method)
11. [Cách nhớ cực nhanh](#11-cách-nhớ-cực-nhanh)
12. [Ví dụ khác: Furniture](#12-ví-dụ-khác-furniture)
13. [Lợi ích lớn nhất](#13-lợi-ích-lớn-nhất-của-abstract-factory)
14. [Nhược điểm](#14-nhược-điểm)
15. [Khi nào nên dùng](#15-khi-nào-nên-dùng)
16. [Khi nào không nên dùng](#16-khi-nào-không-nên-dùng)
17. [So sánh nhanh 3 mẫu đã học](#17-so-sánh-nhanh-3-mẫu-bạn-vừa-học)
18. [Bảng so sánh rất dễ nhớ](#18-bảng-so-sánh-rất-dễ-nhớ)
19. [Mối quan hệ giữa Factory Method và Abstract Factory](#19-mối-quan-hệ-giữa-factory-method-và-abstract-factory)
20. [Ví dụ thực tế hơn](#20-ví-dụ-thực-tế-dễ-hiểu-hơn)
21. [Sai lầm người mới hay gặp](#21-sai-lầm-người-mới-hay-gặp)
22. [Mẫu code ngắn gọn dễ nhớ](#22-một-mẫu-code-ngắn-gọn-dễ-nhớ)
23. [Công thức nhớ 1 câu](#23-công-thức-nhớ-1-câu)
24. [Kết luận](#24-kết-luận)
25. [Chốt cực ngắn để nhớ](#25-chốt-cực-ngắn-để-nhớ)

---

## 1. Abstract Factory là gì?

**Abstract Factory trong Java là mẫu thiết kế dùng để tạo ra cả một nhóm object liên quan với nhau mà không cần chỉ rõ class cụ thể.**

Nói thật dễ hiểu:

- **Factory Method**: tạo **một** sản phẩm
- **Abstract Factory**: tạo **một họ sản phẩm**

---

## 2. Ý tưởng cốt lõi

Giả sử bạn đang làm giao diện cho 2 nền tảng:

- Windows
- Mac

Mỗi nền tảng có nhiều thành phần giao diện:

- Button
- Checkbox

Ta muốn:

- nếu chọn **Windows**, thì tạo ra `WindowsButton` và `WindowsCheckbox`
- nếu chọn **Mac**, thì tạo ra `MacButton` và `MacCheckbox`

Điểm quan trọng là các sản phẩm phải **đồng bộ cùng một họ**.

Abstract Factory giúp làm việc đó.

---

## 3. Hình dung đời thường

Hãy tưởng tượng bạn mua **combo nội thất** theo phong cách.

### Bộ hiện đại

- ghế hiện đại
- bàn hiện đại
- tủ hiện đại

### Bộ cổ điển

- ghế cổ điển
- bàn cổ điển
- tủ cổ điển

Bạn không muốn bị trộn kiểu như:

- ghế hiện đại
- bàn cổ điển
- tủ hiện đại

Abstract Factory giống như một **nhà cung cấp bộ sản phẩm đồng bộ**.

---

## 4. Khi nào cần Abstract Factory

Dùng khi:

- bạn có **nhiều loại sản phẩm liên quan**
- các sản phẩm đó tạo thành **một họ**
- bạn muốn đảm bảo chúng **đi cùng nhau**
- bạn muốn đổi cả bộ chỉ bằng cách đổi factory

---

## 5. Cấu trúc cơ bản

Abstract Factory thường có:

- **Abstract Products**: interface cho từng loại sản phẩm
- **Concrete Products**: các sản phẩm cụ thể
- **Abstract Factory**: interface tạo các loại sản phẩm
- **Concrete Factory**: factory cụ thể tạo ra cả bộ sản phẩm cùng họ

---

## 6. Sơ đồ tổng quan bằng Mermaid

### 6.1. Sơ đồ quan hệ lớp

```mermaid
classDiagram
    class Button {
        <<interface>>
        +paint()
    }

    class Checkbox {
        <<interface>>
        +paint()
    }

    class WindowsButton
    class MacButton
    class WindowsCheckbox
    class MacCheckbox

    Button <|.. WindowsButton
    Button <|.. MacButton
    Checkbox <|.. WindowsCheckbox
    Checkbox <|.. MacCheckbox

    class GUIFactory {
        <<interface>>
        +createButton() Button
        +createCheckbox() Checkbox
    }

    class WindowsFactory
    class MacFactory

    GUIFactory <|.. WindowsFactory
    GUIFactory <|.. MacFactory

    WindowsFactory ..> WindowsButton : creates
    WindowsFactory ..> WindowsCheckbox : creates
    MacFactory ..> MacButton : creates
    MacFactory ..> MacCheckbox : creates

    class Application {
        -Button button
        -Checkbox checkbox
        +Application(factory)
        +paint()
    }

    Application --> GUIFactory
    Application --> Button
    Application --> Checkbox
```

### 6.2. Sơ đồ luồng hoạt động

```mermaid
flowchart TD
    A[Main chọn OS hoặc cấu hình] --> B{Factory nào?}
    B -->|Windows| C[WindowsFactory]
    B -->|Mac| D[MacFactory]

    C --> E[createButton -> WindowsButton]
    C --> F[createCheckbox -> WindowsCheckbox]

    D --> G[createButton -> MacButton]
    D --> H[createCheckbox -> MacCheckbox]

    E --> I[Application dùng Button]
    F --> I
    G --> I
    H --> I

    I --> J[Client chỉ làm việc với abstraction]
```

### 6.3. Cách nhớ bằng hình ảnh

```mermaid
flowchart LR
    A[Abstract Factory] --> B[Factory cho cả combo]
    B --> C[Button]
    B --> D[Checkbox]
    B --> E[TextBox]

    C --> F[WindowsButton hoặc MacButton]
    D --> G[WindowsCheckbox hoặc MacCheckbox]
    E --> H[WindowsTextBox hoặc MacTextBox]
```

---

## 7. Ví dụ chuẩn: GUI Windows và Mac

### Bước 1: Tạo các loại sản phẩm trừu tượng

#### Button

```java
public interface Button {
    void paint();
}
```

#### Checkbox

```java
public interface Checkbox {
    void paint();
}
```

### Bước 2: Tạo sản phẩm cụ thể cho Windows

```java
public class WindowsButton implements Button {
    @Override
    public void paint() {
        System.out.println("Render Windows Button");
    }
}
```

```java
public class WindowsCheckbox implements Checkbox {
    @Override
    public void paint() {
        System.out.println("Render Windows Checkbox");
    }
}
```

### Bước 3: Tạo sản phẩm cụ thể cho Mac

```java
public class MacButton implements Button {
    @Override
    public void paint() {
        System.out.println("Render Mac Button");
    }
}
```

```java
public class MacCheckbox implements Checkbox {
    @Override
    public void paint() {
        System.out.println("Render Mac Checkbox");
    }
}
```

### Bước 4: Tạo Abstract Factory

```java
public interface GUIFactory {
    Button createButton();
    Checkbox createCheckbox();
}
```

Đây là điểm mấu chốt.

Factory này không chỉ tạo 1 sản phẩm, mà tạo được **nhiều sản phẩm liên quan**:

- button
- checkbox

### Bước 5: Tạo Concrete Factory

#### WindowsFactory

```java
public class WindowsFactory implements GUIFactory {
    @Override
    public Button createButton() {
        return new WindowsButton();
    }

    @Override
    public Checkbox createCheckbox() {
        return new WindowsCheckbox();
    }
}
```

#### MacFactory

```java
public class MacFactory implements GUIFactory {
    @Override
    public Button createButton() {
        return new MacButton();
    }

    @Override
    public Checkbox createCheckbox() {
        return new MacCheckbox();
    }
}
```

### Bước 6: Client sử dụng

```java
public class Application {
    private Button button;
    private Checkbox checkbox;

    public Application(GUIFactory factory) {
        button = factory.createButton();
        checkbox = factory.createCheckbox();
    }

    public void paint() {
        button.paint();
        checkbox.paint();
    }
}
```

### Bước 7: Main

```java
public class Main {
    public static void main(String[] args) {
        GUIFactory factory;

        String os = "Windows";

        if (os.equalsIgnoreCase("Windows")) {
            factory = new WindowsFactory();
        } else {
            factory = new MacFactory();
        }

        Application app = new Application(factory);
        app.paint();
    }
}
```

### Output minh họa

Khi `os = "Windows"`:

```text
Render Windows Button
Render Windows Checkbox
```

Khi `os = "Mac"`:

```text
Render Mac Button
Render Mac Checkbox
```

### Giải thích rất trực quan

- `Main` quyết định chọn factory nào
- `Application` nhận factory
- `Application` gọi factory để tạo các object cần thiết
- các object được tạo ra luôn cùng **một họ**
- `Application` không cần biết đang dùng Windows hay Mac

---

## 8. Điều hay ở ví dụ này

`Application` không cần biết:

- `WindowsButton`
- `MacButton`
- `WindowsCheckbox`
- `MacCheckbox`

Nó chỉ biết:

- `Button`
- `Checkbox`
- `GUIFactory`

Nghĩa là client làm việc với **abstraction**, không phụ thuộc class cụ thể.

---

## 9. Vì sao gọi là “Abstract Factory”

Vì factory này là **factory trừu tượng** mô tả cách tạo ra **một bộ sản phẩm**.

Ví dụ:

```java
public interface GUIFactory {
    Button createButton();
    Checkbox createCheckbox();
}
```

Đây chưa nói rõ tạo button nào, checkbox nào.

Factory cụ thể sẽ quyết định:

- `WindowsFactory` tạo bộ Windows
- `MacFactory` tạo bộ Mac

---

## 10. So với Factory Method

Đây là phần rất quan trọng vì 2 mẫu này dễ nhầm.

### Factory Method

Tạo **một sản phẩm**

Ví dụ:

```java
Button createButton();
```

Mỗi class con quyết định tạo một loại button.

### Abstract Factory

Tạo **một họ sản phẩm**

Ví dụ:

```java
Button createButton();
Checkbox createCheckbox();
TextBox createTextBox();
```

Một factory tạo ra cả bộ:

- WindowsButton
- WindowsCheckbox
- WindowsTextBox

hoặc cả bộ:

- MacButton
- MacCheckbox
- MacTextBox

### So sánh siêu nhanh

| Tiêu chí | Factory Method | Abstract Factory |
| --- | --- | --- |
| Mục tiêu | Tạo 1 sản phẩm | Tạo 1 họ sản phẩm |
| Mức độ | Nhỏ hơn | Lớn hơn |
| Số sản phẩm tạo ra | Một loại | Nhiều loại liên quan |
| Trường hợp dùng | Chọn implementation cho 1 object | Chọn cả bộ object đồng bộ |

---

## 11. Cách nhớ cực nhanh

### Factory Method

**“Cho tôi một món.”**

### Abstract Factory

**“Cho tôi cả combo cùng style.”**

---

## 12. Ví dụ khác: Furniture

Giả sử bạn có 2 phong cách nội thất:

- Modern
- Victorian

Và 2 loại sản phẩm:

- Chair
- Sofa

### Abstract Products

```java
public interface Chair {
    void sitOn();
}
```

```java
public interface Sofa {
    void lieOn();
}
```

### Concrete Products - Modern

```java
public class ModernChair implements Chair {
    @Override
    public void sitOn() {
        System.out.println("Sit on modern chair");
    }
}
```

```java
public class ModernSofa implements Sofa {
    @Override
    public void lieOn() {
        System.out.println("Lie on modern sofa");
    }
}
```

### Concrete Products - Victorian

```java
public class VictorianChair implements Chair {
    @Override
    public void sitOn() {
        System.out.println("Sit on victorian chair");
    }
}
```

```java
public class VictorianSofa implements Sofa {
    @Override
    public void lieOn() {
        System.out.println("Lie on victorian sofa");
    }
}
```

### Abstract Factory

```java
public interface FurnitureFactory {
    Chair createChair();
    Sofa createSofa();
}
```

### Concrete Factories

```java
public class ModernFurnitureFactory implements FurnitureFactory {
    @Override
    public Chair createChair() {
        return new ModernChair();
    }

    @Override
    public Sofa createSofa() {
        return new ModernSofa();
    }
}
```

```java
public class VictorianFurnitureFactory implements FurnitureFactory {
    @Override
    public Chair createChair() {
        return new VictorianChair();
    }

    @Override
    public Sofa createSofa() {
        return new VictorianSofa();
    }
}
```

### Client

```java
public class FurnitureStore {
    private Chair chair;
    private Sofa sofa;

    public FurnitureStore(FurnitureFactory factory) {
        chair = factory.createChair();
        sofa = factory.createSofa();
    }

    public void testFurniture() {
        chair.sitOn();
        sofa.lieOn();
    }
}
```

### Main

```java
public class Main {
    public static void main(String[] args) {
        FurnitureFactory factory = new ModernFurnitureFactory();
        FurnitureStore store = new FurnitureStore(factory);
        store.testFurniture();
    }
}
```

### Output minh họa

Khi dùng `ModernFurnitureFactory`:

```text
Sit on modern chair
Lie on modern sofa
```

Khi dùng `VictorianFurnitureFactory`:

```text
Sit on victorian chair
Lie on victorian sofa
```

### Mermaid cho ví dụ Furniture

```mermaid
classDiagram
    class Chair {
        <<interface>>
        +sitOn()
    }
    class Sofa {
        <<interface>>
        +lieOn()
    }

    class ModernChair
    class VictorianChair
    class ModernSofa
    class VictorianSofa

    Chair <|.. ModernChair
    Chair <|.. VictorianChair
    Sofa <|.. ModernSofa
    Sofa <|.. VictorianSofa

    class FurnitureFactory {
        <<interface>>
        +createChair() Chair
        +createSofa() Sofa
    }

    class ModernFurnitureFactory
    class VictorianFurnitureFactory

    FurnitureFactory <|.. ModernFurnitureFactory
    FurnitureFactory <|.. VictorianFurnitureFactory
```

---

## 13. Lợi ích lớn nhất của Abstract Factory

### a) Đảm bảo sản phẩm cùng họ

Không bị lẫn:

- `WindowsButton` + `MacCheckbox`
- `ModernChair` + `VictorianSofa`

### b) Dễ thay cả bộ

Chỉ cần đổi factory:

```java
FurnitureFactory factory = new VictorianFurnitureFactory();
```

là toàn bộ sản phẩm đổi theo.

### c) Giảm phụ thuộc vào class cụ thể

Client chỉ cần biết interface.

### d) Dễ mở rộng theo họ sản phẩm

Muốn thêm họ mới, ví dụ `ArtDeco`, chỉ cần thêm:

- `ArtDecoChair`
- `ArtDecoSofa`
- `ArtDecoFurnitureFactory`

---

## 14. Nhược điểm

### a) Số lượng class tăng nhiều

Mỗi họ sản phẩm cần nhiều class.

### b) Khó mở rộng theo loại sản phẩm mới

Ví dụ hiện có:

- Button
- Checkbox

Nếu muốn thêm `TextBox`, bạn phải sửa:

- `GUIFactory`
- `WindowsFactory`
- `MacFactory`
- thêm các `TextBox` cụ thể

Tức là:

- thêm **họ mới** thì dễ
- thêm **loại sản phẩm mới** thì mệt hơn

Đây là nhược điểm kinh điển của Abstract Factory.

---

## 15. Khi nào nên dùng

Nên dùng khi:

- có nhiều họ sản phẩm liên quan
- cần đảm bảo các object sinh ra tương thích với nhau
- muốn đổi cả bộ cấu hình hoặc sản phẩm theo ngữ cảnh
- hệ thống có nhiều theme, nhiều platform, nhiều “family”

Ví dụ:

- giao diện Windows, Mac, Linux
- light theme, dark theme
- adapter cho nhiều database
- nhiều loại widget theo hệ điều hành
- nhiều bộ parser hoặc serializer theo định dạng

---

## 16. Khi nào không nên dùng

Không nên dùng khi:

- chỉ có một loại sản phẩm
- không có khái niệm “họ sản phẩm”
- số lượng class ít, bài toán nhỏ
- việc dùng factory làm code rườm rà hơn lợi ích mang lại

---

## 17. So sánh nhanh 3 mẫu bạn vừa học

### Singleton

Giải quyết:

- một lớp có bao nhiêu object?

Trả lời:

- chỉ một object duy nhất

### Factory Method

Giải quyết:

- tạo một object như thế nào cho linh hoạt?

Trả lời:

- dùng method tạo object, thường để lớp con quyết định

### Abstract Factory

Giải quyết:

- tạo cả một nhóm object liên quan như thế nào?

Trả lời:

- dùng một factory tạo ra cả họ sản phẩm đồng bộ

---

## 18. Bảng so sánh rất dễ nhớ

| Mẫu thiết kế | Mục tiêu |
| --- | --- |
| Singleton | Đảm bảo chỉ có 1 instance |
| Factory Method | Tạo 1 sản phẩm linh hoạt |
| Abstract Factory | Tạo cả họ sản phẩm liên quan |

---

## 19. Mối quan hệ giữa Factory Method và Abstract Factory

Abstract Factory thường **bên trong có nhiều factory method**.

Ví dụ:

```java
public interface GUIFactory {
    Button createButton();
    Checkbox createCheckbox();
}
```

Mỗi method như:

- `createButton()`
- `createCheckbox()`

có thể xem là một factory method.

Nên có thể hiểu:

- **Factory Method** là tạo 1 sản phẩm
- **Abstract Factory** là gom nhiều factory method lại để tạo một họ sản phẩm

### Mermaid minh họa mối quan hệ

```mermaid
flowchart TD
    A[Abstract Factory] --> B[Factory Method 1: createButton]
    A --> C[Factory Method 2: createCheckbox]
    A --> D[Factory Method 3: createTextBox]
    B --> E[Tạo 1 sản phẩm]
    C --> F[Tạo 1 sản phẩm]
    D --> G[Tạo 1 sản phẩm]
    E --> H[Cả nhóm thành 1 họ sản phẩm]
    F --> H
    G --> H
```

---

## 20. Ví dụ thực tế dễ hiểu hơn

Giả sử bạn viết app thương mại điện tử hỗ trợ 2 thị trường:

- Việt Nam
- Nhật Bản

Mỗi thị trường có bộ thành phần riêng:

- hóa đơn
- phương thức thanh toán
- cách tính thuế

Khi đó có thể có:

```java
public interface MarketFactory {
    Invoice createInvoice();
    PaymentProcessor createPaymentProcessor();
    TaxCalculator createTaxCalculator();
}
```

### VietnamFactory tạo:

- `VietnamInvoice`
- `VietnamPaymentProcessor`
- `VietnamTaxCalculator`

### JapanFactory tạo:

- `JapanInvoice`
- `JapanPaymentProcessor`
- `JapanTaxCalculator`

Đây là Abstract Factory rất thực tế.

### Hình dung nhanh

```mermaid
flowchart LR
    A[MarketFactory] --> B[Invoice]
    A --> C[PaymentProcessor]
    A --> D[TaxCalculator]

    E[VietnamFactory] --> F[VietnamInvoice]
    E --> G[VietnamPaymentProcessor]
    E --> H[VietnamTaxCalculator]

    I[JapanFactory] --> J[JapanInvoice]
    I --> K[JapanPaymentProcessor]
    I --> L[JapanTaxCalculator]
```

---

## 21. Sai lầm người mới hay gặp

### a) Nghĩ rằng nhiều factory là Abstract Factory

Không phải. Phải có ý tưởng **họ sản phẩm liên quan**.

### b) Nhầm với Factory Method

Nếu chỉ tạo một object, đó thường chưa phải Abstract Factory.

### c) Lạm dụng

Bài toán nhỏ mà tạo quá nhiều interface và class.

### d) Không thấy “family”

Nếu sản phẩm không liên quan nhau, Abstract Factory không còn hợp lý.

---

## 22. Một mẫu code ngắn gọn dễ nhớ

```java
interface Button {
    void paint();
}

interface Checkbox {
    void paint();
}

class WinButton implements Button {
    public void paint() {
        System.out.println("Windows Button");
    }
}

class WinCheckbox implements Checkbox {
    public void paint() {
        System.out.println("Windows Checkbox");
    }
}

class MacButton implements Button {
    public void paint() {
        System.out.println("Mac Button");
    }
}

class MacCheckbox implements Checkbox {
    public void paint() {
        System.out.println("Mac Checkbox");
    }
}

interface GUIFactory {
    Button createButton();
    Checkbox createCheckbox();
}

class WinFactory implements GUIFactory {
    public Button createButton() {
        return new WinButton();
    }

    public Checkbox createCheckbox() {
        return new WinCheckbox();
    }
}

class MacFactory implements GUIFactory {
    public Button createButton() {
        return new MacButton();
    }

    public Checkbox createCheckbox() {
        return new MacCheckbox();
    }
}

public class Main {
    public static void main(String[] args) {
        GUIFactory factory = new WinFactory();

        Button button = factory.createButton();
        Checkbox checkbox = factory.createCheckbox();

        button.paint();
        checkbox.paint();
    }
}
```

### Output

```text
Windows Button
Windows Checkbox
```

Nếu đổi:

```java
GUIFactory factory = new MacFactory();
```

thì output sẽ là:

```text
Mac Button
Mac Checkbox
```

---

## 23. Công thức nhớ 1 câu

**Factory Method tạo một món; Abstract Factory tạo cả bộ món cùng style.**

---

## 24. Kết luận

Abstract Factory trong Java là mẫu thiết kế giúp bạn tạo ra **cả một họ đối tượng liên quan với nhau**, mà client chỉ làm việc với interface, không phụ thuộc vào class cụ thể.

Nó đặc biệt hữu ích khi:

- có nhiều họ sản phẩm
- cần các sản phẩm tương thích nhau
- muốn đổi cả bộ chỉ bằng cách đổi factory

Nhưng đổi lại:

- code nhiều hơn
- số lượng class tăng
- khó thêm loại sản phẩm mới

---

## 25. Chốt cực ngắn để nhớ

- **Singleton**: 1 object duy nhất
- **Factory Method**: tạo 1 object linh hoạt
- **Abstract Factory**: tạo cả nhóm object liên quan

---

## Tóm tắt một màn hình

> **Abstract Factory = tạo cả bộ sản phẩm cùng họ, cùng style, cùng ngữ cảnh.**
>
> Ví dụ:
>
> - WindowsFactory → WindowsButton + WindowsCheckbox
> - MacFactory → MacButton + MacCheckbox
> - ModernFurnitureFactory → ModernChair + ModernSofa
> - VietnamFactory → VietnamInvoice + VietnamPaymentProcessor + VietnamTaxCalculator

---

## Gợi ý học tiếp

Bước tiếp theo hợp lý nhất là **Builder**, vì nó cũng thuộc nhóm tạo object và rất hay bị so sánh với Factory.
