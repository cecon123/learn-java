# Abstract Factory trong Java

> **Factory Method** tạo **một** sản phẩm.  
> **Abstract Factory** tạo **một họ sản phẩm**.

Abstract Factory trong Java là mẫu thiết kế dùng để **tạo ra cả một nhóm object liên quan với nhau**, mà không cần chỉ rõ class cụ thể.

---

## Mục lục

- [1. Ý tưởng cốt lõi](#1-ý-tưởng-cốt-lõi)
- [2. Hình dung đời thường](#2-hình-dung-đời-thường)
- [3. Khi nào cần Abstract Factory](#3-khi-nào-cần-abstract-factory)
- [4. Cấu trúc cơ bản](#4-cấu-trúc-cơ-bản)
- [5. Ví dụ chuẩn: GUI Windows và Mac](#5-ví-dụ-chuẩn-gui-windows-và-mac)
- [6. Điều hay ở ví dụ này](#6-điều-hay-ở-ví-dụ-này)
- [7. Vì sao gọi là “Abstract Factory”](#7-vì-sao-gọi-là-abstract-factory)
- [8. So với Factory Method](#8-so-với-factory-method)
- [9. Cách nhớ cực nhanh](#9-cách-nhớ-cực-nhanh)
- [10. Ví dụ khác: Furniture](#10-ví-dụ-khác-furniture)
- [11. Lợi ích lớn nhất của Abstract Factory](#11-lợi-ích-lớn-nhất-của-abstract-factory)
- [12. Nhược điểm](#12-nhược-điểm)
- [13. Khi nào nên dùng](#13-khi-nào-nên-dùng)
- [14. Khi nào không nên dùng](#14-khi-nào-không-nên-dùng)
- [15. So sánh nhanh 3 mẫu bạn vừa học](#15-so-sánh-nhanh-3-mẫu-bạn-vừa-học)
- [16. Bảng so sánh rất dễ nhớ](#16-bảng-so-sánh-rất-dễ-nhớ)
- [17. Mối quan hệ giữa Factory Method và Abstract Factory](#17-mối-quan-hệ-giữa-factory-method-và-abstract-factory)
- [18. Ví dụ thực tế dễ hiểu hơn](#18-ví-dụ-thực-tế-dễ-hiểu-hơn)
- [19. Sai lầm người mới hay gặp](#19-sai-lầm-người-mới-hay-gặp)
- [20. Một mẫu code ngắn gọn dễ nhớ](#20-một-mẫu-code-ngắn-gọn-dễ-nhớ)
- [21. Công thức nhớ 1 câu](#21-công-thức-nhớ-1-câu)
- [22. Kết luận](#22-kết-luận)
- [23. Chốt cực ngắn để nhớ](#23-chốt-cực-ngắn-để-nhớ)

---

## 1. Ý tưởng cốt lõi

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

### Mermaid: nhìn nhanh ý tưởng “một họ sản phẩm”

```mermaid
flowchart TB
    A[Chọn factory] --> B{Loại giao diện}
    B -->|Windows| C[WindowsFactory]
    B -->|Mac| D[MacFactory]
    C --> E[WindowsButton]
    C --> F[WindowsCheckbox]
    D --> G[MacButton]
    D --> H[MacCheckbox]
```

---

## 2. Hình dung đời thường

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

Abstract Factory giống như một “nhà cung cấp bộ sản phẩm đồng bộ”.

### Mermaid: ví dụ combo nội thất

```mermaid
flowchart LR
    A[Nhà cung cấp bộ sản phẩm] --> B[Modern Set]
    A --> C[Classic Set]
    B --> B1[Ghế hiện đại]
    B --> B2[Bàn hiện đại]
    B --> B3[Tủ hiện đại]
    C --> C1[Ghế cổ điển]
    C --> C2[Bàn cổ điển]
    C --> C3[Tủ cổ điển]
```

---

## 3. Khi nào cần Abstract Factory

Dùng khi:

- bạn có **nhiều loại sản phẩm liên quan**
- các sản phẩm đó tạo thành **một họ**
- bạn muốn đảm bảo chúng **đi cùng nhau**
- bạn muốn đổi cả bộ chỉ bằng cách đổi factory

---

## 4. Cấu trúc cơ bản

Abstract Factory thường có:

- **Abstract Products**: interface cho từng loại sản phẩm
- **Concrete Products**: các sản phẩm cụ thể
- **Abstract Factory**: interface tạo các loại sản phẩm
- **Concrete Factory**: factory cụ thể tạo ra cả bộ sản phẩm cùng họ

### Mermaid: cấu trúc tổng quát chuẩn GitHub

```mermaid
classDiagram
    class AbstractFactory {
        +createProductA()
        +createProductB()
    }

    class ConcreteFactory1
    class ConcreteFactory2

    class AbstractProductA
    class AbstractProductB

    class ProductA1
    class ProductA2
    class ProductB1
    class ProductB2

    AbstractFactory <|.. ConcreteFactory1
    AbstractFactory <|.. ConcreteFactory2

    AbstractProductA <|.. ProductA1
    AbstractProductA <|.. ProductA2
    AbstractProductB <|.. ProductB1
    AbstractProductB <|.. ProductB2

    ConcreteFactory1 ..> ProductA1 : creates
    ConcreteFactory1 ..> ProductB1 : creates
    ConcreteFactory2 ..> ProductA2 : creates
    ConcreteFactory2 ..> ProductB2 : creates
```

---

## 5. Ví dụ chuẩn: GUI Windows và Mac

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

---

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

---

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

---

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

---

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

---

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

---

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

### Mermaid: luồng tạo object trong ví dụ GUI

```mermaid
sequenceDiagram
    participant Main
    participant Factory as GUIFactory
    participant App as Application
    participant Button
    participant Checkbox

    Main->>Factory: chọn WindowsFactory / MacFactory
    Main->>App: new Application(factory)
    App->>Factory: createButton()
    Factory-->>App: Button cụ thể
    App->>Factory: createCheckbox()
    Factory-->>App: Checkbox cụ thể
    Main->>App: paint()
    App->>Button: paint()
    App->>Checkbox: paint()
```

---

## 6. Điều hay ở ví dụ này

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

## 7. Vì sao gọi là “Abstract Factory”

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

## 8. So với Factory Method

Đây là phần rất quan trọng vì 2 mẫu này dễ nhầm.

### Factory Method

Tạo **một sản phẩm**

Ví dụ:

```java
Button createButton();
```

Mỗi class con quyết định tạo một loại button.

---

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

### Mermaid: so sánh nhanh

```mermaid
flowchart LR
    A[Factory Method] --> A1[Tạo 1 sản phẩm]
    B[Abstract Factory] --> B1[Tạo 1 họ sản phẩm]
    B1 --> B2[Button]
    B1 --> B3[Checkbox]
    B1 --> B4[TextBox]
```

---

## 9. Cách nhớ cực nhanh

### Factory Method

“Cho tôi một món.”

### Abstract Factory

“Cho tôi cả combo cùng style.”

---

## 10. Ví dụ khác: Furniture

Giả sử bạn có 2 phong cách nội thất:

- Modern
- Victorian

Và 2 loại sản phẩm:

- Chair
- Sofa

---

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

---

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

---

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

---

### Abstract Factory

```java
public interface FurnitureFactory {
    Chair createChair();
    Sofa createSofa();
}
```

---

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

---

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

---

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

### Mermaid: ví dụ Furniture

```mermaid
classDiagram
    class FurnitureFactory {
        <<interface>>
        +createChair()
        +createSofa()
    }
    class ModernFurnitureFactory
    class VictorianFurnitureFactory
    class Chair {
        <<interface>>
        +sitOn()
    }
    class Sofa {
        <<interface>>
        +lieOn()
    }
    class ModernChair
    class ModernSofa
    class VictorianChair
    class VictorianSofa

    FurnitureFactory <|.. ModernFurnitureFactory
    FurnitureFactory <|.. VictorianFurnitureFactory
    Chair <|.. ModernChair
    Chair <|.. VictorianChair
    Sofa <|.. ModernSofa
    Sofa <|.. VictorianSofa

    ModernFurnitureFactory ..> ModernChair : creates
    ModernFurnitureFactory ..> ModernSofa : creates
    VictorianFurnitureFactory ..> VictorianChair : creates
    VictorianFurnitureFactory ..> VictorianSofa : creates
```

---

## 11. Lợi ích lớn nhất của Abstract Factory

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

## 12. Nhược điểm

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

## 13. Khi nào nên dùng

Nên dùng khi:

- có nhiều họ sản phẩm liên quan
- cần đảm bảo các object sinh ra tương thích với nhau
- muốn đổi cả bộ cấu hình/sản phẩm theo ngữ cảnh
- hệ thống có nhiều theme, nhiều platform, nhiều “family”

Ví dụ:

- giao diện Windows/Mac/Linux
- light theme/dark theme
- adapter cho nhiều database
- nhiều loại widget theo hệ điều hành
- nhiều bộ parser/serializer theo định dạng

---

## 14. Khi nào không nên dùng

Không nên dùng khi:

- chỉ có một loại sản phẩm
- không có khái niệm “họ sản phẩm”
- số lượng class ít, bài toán nhỏ
- việc dùng factory làm code rườm rà hơn lợi ích mang lại

---

## 15. So sánh nhanh 3 mẫu bạn vừa học

### Singleton

Giải quyết:

- một lớp có bao nhiêu object?

Trả lời:

- chỉ một object duy nhất

---

### Factory Method

Giải quyết:

- tạo một object như thế nào cho linh hoạt?

Trả lời:

- dùng method tạo object, thường để lớp con quyết định

---

### Abstract Factory

Giải quyết:

- tạo cả một nhóm object liên quan như thế nào?

Trả lời:

- dùng một factory tạo ra cả họ sản phẩm đồng bộ

---

## 16. Bảng so sánh rất dễ nhớ

| Mẫu thiết kế | Mục tiêu |
| --- | --- |
| Singleton | Đảm bảo chỉ có 1 instance |
| Factory Method | Tạo 1 sản phẩm linh hoạt |
| Abstract Factory | Tạo cả họ sản phẩm liên quan |

---

## 17. Mối quan hệ giữa Factory Method và Abstract Factory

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

### Mermaid: mối quan hệ giữa 2 mẫu

```mermaid
flowchart TD
    A[Abstract Factory] --> B[createButton()]
    A --> C[createCheckbox()]
    A --> D[createTextBox()]
    B --> E[Factory Method cho Button]
    C --> F[Factory Method cho Checkbox]
    D --> G[Factory Method cho TextBox]
```

---

## 18. Ví dụ thực tế dễ hiểu hơn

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

### Mermaid: ví dụ e-commerce đa thị trường

```mermaid
flowchart LR
    A[MarketFactory] --> B[Invoice]
    A --> C[PaymentProcessor]
    A --> D[TaxCalculator]

    E[VietnamFactory] --> E1[VietnamInvoice]
    E --> E2[VietnamPaymentProcessor]
    E --> E3[VietnamTaxCalculator]

    F[JapanFactory] --> F1[JapanInvoice]
    F --> F2[JapanPaymentProcessor]
    F --> F3[JapanTaxCalculator]
```

---

## 19. Sai lầm người mới hay gặp

### a) Nghĩ rằng nhiều factory là Abstract Factory

Không phải. Phải có ý tưởng **họ sản phẩm liên quan**.

### b) Nhầm với Factory Method

Nếu chỉ tạo một object, đó thường chưa phải Abstract Factory.

### c) Lạm dụng

Bài toán nhỏ mà tạo quá nhiều interface và class.

### d) Không thấy “family”

Nếu sản phẩm không liên quan nhau, Abstract Factory không còn hợp lý.

---

## 20. Một mẫu code ngắn gọn dễ nhớ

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

---

## 21. Công thức nhớ 1 câu

**Factory Method tạo một món; Abstract Factory tạo cả bộ món cùng style.**

---

## 22. Kết luận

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

## 23. Chốt cực ngắn để nhớ

- **Singleton**: 1 object duy nhất
- **Factory Method**: tạo 1 object linh hoạt
- **Abstract Factory**: tạo cả nhóm object liên quan

Nếu bạn muốn, bước tiếp theo hợp lý nhất là **Builder**, vì nó cũng thuộc nhóm tạo object và rất hay bị so sánh với Factory.
