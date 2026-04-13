# Visitor Pattern trong Java

> **Visitor** trong Java là mẫu thiết kế dùng để **tách một thao tác ra khỏi cấu trúc object mà thao tác đó làm việc trên**.

Nói thật dễ hiểu:

> **Visitor = mang “người đi xử lý” tới từng object, thay vì nhét logic xử lý vào chính object đó.**

---

## Mục lục

- [1. Ý tưởng cốt lõi](#1-ý-tưởng-cốt-lõi)
- [2. Hình dung đời thường](#2-hình-dung-đời-thường)
- [3. Khi nào cần Visitor](#3-khi-nào-cần-visitor)
- [4. Vấn đề nếu không dùng Visitor](#4-vấn-đề-nếu-không-dùng-visitor)
- [5. Ý tưởng hoạt động của Visitor](#5-ý-tưởng-hoạt-động-của-visitor)
- [6. Cấu trúc của Visitor](#6-cấu-trúc-của-visitor)
- [7. Ví dụ cơ bản nhất: Shape và Visitor](#7-ví-dụ-cơ-bản-nhất-shape-và-visitor)
- [8. Điều gì đang xảy ra](#8-điều-gì-đang-xảy-ra)
- [9. Điểm quan trọng nhất của Visitor](#9-đây-là-điểm-quan-trọng-nhất-của-visitor)
- [10. Double dispatch hiểu thật đơn giản](#10-double-dispatch-hiểu-thật-đơn-giản)
- [11. Ví dụ thực tế hơn: Tài liệu](#11-ví-dụ-thực-tế-hơn-tài-liệu)
- [12. Khi nào Visitor phát huy mạnh nhất](#12-khi-nào-visitor-phát-huy-mạnh-nhất)
- [13. Visitor khác Strategy thế nào](#13-visitor-khác-strategy-thế-nào)
- [14. Visitor khác Iterator thế nào](#14-visitor-khác-iterator-thế-nào)
- [15. Visitor khác Composite thế nào](#15-visitor-khác-composite-thế-nào)
- [16. Visitor khác Command thế nào](#16-visitor-khác-command-thế-nào)
- [17. Lợi ích của Visitor](#17-lợi-ích-của-visitor)
- [18. Nhược điểm rất quan trọng của Visitor](#18-nhược-điểm-rất-quan-trọng-của-visitor)
- [19. Một cách nhớ rất hay](#19-một-cách-nhớ-rất-hay)
- [20. Ví dụ cực thực tế: AST trong compiler](#20-ví-dụ-cực-thực-tế-ast-trong-compiler)
- [21. Visitor có thể trả về giá trị không](#21-visitor-có-thể-trả-về-giá-trị-không)
- [22. Khi nào nên dùng Visitor](#22-khi-nào-nên-dùng-visitor)
- [23. Khi nào không nên dùng](#23-khi-nào-không-nên-dùng)
- [24. Sai lầm người mới hay gặp](#24-sai-lầm-người-mới-hay-gặp)
- [25. Mẫu code ngắn gọn dễ nhớ](#25-mẫu-code-ngắn-gọn-dễ-nhớ)
- [26. Công thức nhớ 1 câu](#26-công-thức-nhớ-1-câu)
- [27. Chốt cực ngắn](#27-chốt-cực-ngắn)
- [28. Bảng nhớ nhanh đến hiện tại](#28-bảng-nhớ-nhanh-đến-hiện-tại)
- [29. Kết luận](#29-kết-luận)

---

## 1. Ý tưởng cốt lõi

Giả sử bạn có một cấu trúc gồm nhiều loại phần tử:

- `Circle`
- `Rectangle`
- `Text`

Và bạn muốn làm nhiều việc khác nhau lên chúng:

- vẽ
- xuất ra XML
- tính diện tích
- kiểm tra hợp lệ

Nếu nhét tất cả logic đó vào từng class, mỗi class sẽ ngày càng phình to.

Ví dụ `Circle` có thể phải chứa:

- `draw()`
- `exportToXml()`
- `calculateArea()`
- `validate()`

Visitor nói rằng:

- giữ object dữ liệu tương đối gọn
- đưa logic xử lý ra các class visitor riêng

### Sơ đồ ý tưởng tổng quát

```mermaid
flowchart LR
    A[Circle / Rectangle / Text] --> B[accept(visitor)]
    B --> C[Visitor tương ứng]
    C --> D1[Vẽ]
    C --> D2[Export XML]
    C --> D3[Tính diện tích]
    C --> D4[Validate]
```

---

## 2. Hình dung đời thường

Ví dụ bệnh viện có nhiều loại bệnh nhân/khoa hồ sơ:

- khám tổng quát
- xét nghiệm
- chụp X-quang

Và có nhiều người đến “xử lý” hồ sơ:

- bác sĩ khám
- kế toán tính phí
- nhân viên bảo hiểm kiểm tra quyền lợi

Hồ sơ bệnh nhân vẫn vậy, nhưng mỗi “visitor” đến sẽ làm một việc khác nhau trên cùng hồ sơ.

Đó là tư duy của Visitor.

### Hình dung nhanh

```mermaid
flowchart TB
    H[Hồ sơ bệnh nhân] --> V1[Bác sĩ khám]
    H --> V2[Kế toán tính phí]
    H --> V3[Bảo hiểm kiểm tra quyền lợi]
```

---

## 3. Khi nào cần Visitor

Dùng khi:

- bạn có một cấu trúc object ổn định
- nhưng thường xuyên muốn thêm **thao tác mới** lên cấu trúc đó
- không muốn sửa hàng loạt class mỗi lần thêm thao tác
- muốn gom logic theo từng loại xử lý thay vì rải ra trong từng object

Ví dụ rất hợp:

- cây AST trong compiler
- hệ thống tài liệu/shape
- export nhiều định dạng
- thống kê trên cây cấu trúc
- kiểm tra, validate, transform dữ liệu

---

## 4. Vấn đề nếu không dùng Visitor

Không dùng Visitor, bạn có thể có:

```java
class Circle {
    void draw() {}
    void exportXml() {}
    void exportJson() {}
    void validate() {}
}
```

```java
class Rectangle {
    void draw() {}
    void exportXml() {}
    void exportJson() {}
    void validate() {}
}
```

Vấn đề:

- mỗi class chứa rất nhiều hành vi không thật sự thuộc “bản chất” của nó
- thêm thao tác mới như `print()`, `compress()`, `calculateCost()` phải sửa mọi class
- code bị phân tán

Visitor giúp gom các thao tác cùng loại vào một chỗ.

### So sánh trực quan

```mermaid
flowchart LR
    subgraph Không dùng Visitor
        A1[Circle<br/>draw/export/validate]
        A2[Rectangle<br/>draw/export/validate]
    end

    subgraph Dùng Visitor
        B1[Circle]
        B2[Rectangle]
        V1[DrawVisitor]
        V2[ExportVisitor]
        V3[ValidationVisitor]
        B1 --> V1
        B1 --> V2
        B1 --> V3
        B2 --> V1
        B2 --> V2
        B2 --> V3
    end
```

---

## 5. Ý tưởng hoạt động của Visitor

Mỗi phần tử sẽ có method kiểu:

```java
accept(visitor)
```

Khi đó:

- phần tử nhận visitor
- rồi gọi ngược lại đúng method của visitor dành cho loại của mình

Ví dụ:

- `Circle.accept(visitor)` sẽ gọi `visitor.visitCircle(this)`
- `Rectangle.accept(visitor)` sẽ gọi `visitor.visitRectangle(this)`

Điểm này rất quan trọng.

### Luồng chạy cốt lõi

```mermaid
sequenceDiagram
    participant Client
    participant Circle
    participant Visitor

    Client->>Circle: accept(visitor)
    Circle->>Visitor: visitCircle(this)
    Visitor-->>Client: xử lý Circle xong
```

---

## 6. Cấu trúc của Visitor

Visitor pattern thường có:

### a) Visitor

Interface khai báo các method `visit(...)` cho từng loại phần tử.

### b) ConcreteVisitor

Các visitor cụ thể, mỗi visitor là một loại xử lý.

### c) Element

Interface cho các phần tử, thường có `accept(visitor)`.

### d) ConcreteElement

Các phần tử cụ thể như `Circle`, `Rectangle`.

### Sơ đồ cấu trúc

```mermaid
classDiagram
    class Element {
        +accept(visitor)
    }

    class ConcreteElementA
    class ConcreteElementB

    class Visitor {
        +visitElementA(a)
        +visitElementB(b)
    }

    class ConcreteVisitor1
    class ConcreteVisitor2

    Element <|.. ConcreteElementA
    Element <|.. ConcreteElementB
    Visitor <|.. ConcreteVisitor1
    Visitor <|.. ConcreteVisitor2
    ConcreteElementA ..> Visitor : accept()
    ConcreteElementB ..> Visitor : accept()
```

---

## 7. Ví dụ cơ bản nhất: Shape và Visitor

### Bước 1: Element

```java
public interface Shape {
    void accept(ShapeVisitor visitor);
}
```

### Bước 2: Concrete Elements

```java
public class Circle implements Shape {
    private double radius;

    public Circle(double radius) {
        this.radius = radius;
    }

    public double getRadius() {
        return radius;
    }

    @Override
    public void accept(ShapeVisitor visitor) {
        visitor.visitCircle(this);
    }
}
```

```java
public class Rectangle implements Shape {
    private double width;
    private double height;

    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }

    public double getWidth() {
        return width;
    }

    public double getHeight() {
        return height;
    }

    @Override
    public void accept(ShapeVisitor visitor) {
        visitor.visitRectangle(this);
    }
}
```

### Bước 3: Visitor

```java
public interface ShapeVisitor {
    void visitCircle(Circle circle);
    void visitRectangle(Rectangle rectangle);
}
```

### Bước 4: Concrete Visitor - Draw

```java
public class DrawVisitor implements ShapeVisitor {
    @Override
    public void visitCircle(Circle circle) {
        System.out.println("Drawing circle with radius " + circle.getRadius());
    }

    @Override
    public void visitRectangle(Rectangle rectangle) {
        System.out.println("Drawing rectangle " + rectangle.getWidth() + " x " + rectangle.getHeight());
    }
}
```

### Bước 5: Concrete Visitor - Area

```java
public class AreaVisitor implements ShapeVisitor {
    @Override
    public void visitCircle(Circle circle) {
        double area = Math.PI * circle.getRadius() * circle.getRadius();
        System.out.println("Circle area = " + area);
    }

    @Override
    public void visitRectangle(Rectangle rectangle) {
        double area = rectangle.getWidth() * rectangle.getHeight();
        System.out.println("Rectangle area = " + area);
    }
}
```

### Bước 6: Dùng

```java
import java.util.Arrays;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Shape> shapes = Arrays.asList(
                new Circle(2),
                new Rectangle(3, 4)
        );

        ShapeVisitor drawVisitor = new DrawVisitor();
        ShapeVisitor areaVisitor = new AreaVisitor();

        for (Shape shape : shapes) {
            shape.accept(drawVisitor);
        }

        System.out.println("-----");

        for (Shape shape : shapes) {
            shape.accept(areaVisitor);
        }
    }
}
```

### Minh họa quan hệ Shape

```mermaid
classDiagram
    class Shape {
        <<interface>>
        +accept(visitor)
    }

    class Circle {
        -radius: double
        +getRadius()
        +accept(visitor)
    }

    class Rectangle {
        -width: double
        -height: double
        +getWidth()
        +getHeight()
        +accept(visitor)
    }

    class ShapeVisitor {
        <<interface>>
        +visitCircle(circle)
        +visitRectangle(rectangle)
    }

    class DrawVisitor
    class AreaVisitor

    Shape <|.. Circle
    Shape <|.. Rectangle
    ShapeVisitor <|.. DrawVisitor
    ShapeVisitor <|.. AreaVisitor
    Circle ..> ShapeVisitor : accept()
    Rectangle ..> ShapeVisitor : accept()
```

---

## 8. Điều gì đang xảy ra

Khi gọi:

```java
shape.accept(drawVisitor);
```

nếu `shape` là `Circle`, thì sẽ chạy:

```java
drawVisitor.visitCircle(this);
```

nếu `shape` là `Rectangle`, thì sẽ chạy:

```java
drawVisitor.visitRectangle(this);
```

Nhờ vậy visitor biết chính xác kiểu phần tử mà nó đang xử lý.

### Luồng quyết định method

```mermaid
flowchart TD
    A[shape.accept(drawVisitor)] --> B{shape là gì?}
    B -->|Circle| C[drawVisitor.visitCircle(this)]
    B -->|Rectangle| D[drawVisitor.visitRectangle(this)]
```

---

## 9. Đây là điểm quan trọng nhất của Visitor

Visitor tận dụng cái gọi là **double dispatch**.

Nói đơn giản:

- không chỉ biết “đang gọi visitor nào”
- mà còn biết “đang xử lý loại element nào”

Kết quả là:

- `Circle` đi vào `visitCircle`
- `Rectangle` đi vào `visitRectangle`

chứ không phải chỉ gọi chung chung một method.

---

## 10. Double dispatch hiểu thật đơn giản

Java bình thường thường là:

- chọn method theo kiểu object nhận lời gọi tại runtime
- còn overload thường chọn theo compile-time

Visitor lách bài toán này bằng cách:

1. `element.accept(visitor)`
2. trong `accept`, element gọi lại đúng `visitor.visitXxx(this)`

Tức là cả:

- loại visitor
- loại element

đều được xác định đúng.

Bạn không cần nhớ sâu phần này, chỉ cần hiểu:

> **Visitor giúp chạy đúng logic theo cả loại phần tử lẫn loại xử lý.**

### Sơ đồ double dispatch

```mermaid
flowchart LR
    A[Client gọi element.accept(visitor)] --> B[Element cụ thể]
    B --> C[visitor.visitElementCuThe(this)]
    C --> D[Chạy đúng logic tương ứng]
```

---

## 11. Ví dụ thực tế hơn: Tài liệu

Giả sử bạn có các loại tài liệu:

- `Paragraph`
- `ImageElement`
- `Table`

Và bạn muốn thêm thao tác:

- export HTML
- export Markdown
- thống kê số lượng

Visitor cực hợp.

### Element

```java
public interface DocumentElement {
    void accept(DocumentVisitor visitor);
}
```

### Concrete Elements

```java
public class Paragraph implements DocumentElement {
    private String text;

    public Paragraph(String text) {
        this.text = text;
    }

    public String getText() {
        return text;
    }

    @Override
    public void accept(DocumentVisitor visitor) {
        visitor.visitParagraph(this);
    }
}
```

```java
public class ImageElement implements DocumentElement {
    private String fileName;

    public ImageElement(String fileName) {
        this.fileName = fileName;
    }

    public String getFileName() {
        return fileName;
    }

    @Override
    public void accept(DocumentVisitor visitor) {
        visitor.visitImage(this);
    }
}
```

### Visitor

```java
public interface DocumentVisitor {
    void visitParagraph(Paragraph paragraph);
    void visitImage(ImageElement image);
}
```

### HTML Export Visitor

```java
public class HtmlExportVisitor implements DocumentVisitor {
    @Override
    public void visitParagraph(Paragraph paragraph) {
        System.out.println("<p>" + paragraph.getText() + "</p>");
    }

    @Override
    public void visitImage(ImageElement image) {
        System.out.println("<img src='" + image.getFileName() + "' />");
    }
}
```

### Minh họa hệ tài liệu

```mermaid
classDiagram
    class DocumentElement {
        <<interface>>
        +accept(visitor)
    }

    class Paragraph {
        -text: String
        +getText()
        +accept(visitor)
    }

    class ImageElement {
        -fileName: String
        +getFileName()
        +accept(visitor)
    }

    class DocumentVisitor {
        <<interface>>
        +visitParagraph(paragraph)
        +visitImage(image)
    }

    class HtmlExportVisitor

    DocumentElement <|.. Paragraph
    DocumentElement <|.. ImageElement
    DocumentVisitor <|.. HtmlExportVisitor
```

---

## 12. Khi nào Visitor phát huy mạnh nhất

Visitor mạnh nhất khi:

- cấu trúc element ít thay đổi
- nhưng thao tác trên element thay đổi thường xuyên

Ví dụ:

- AST trong compiler: node types khá ổn định
- nhưng có thể thêm nhiều pass như:
  - type checking
  - optimization
  - code generation
  - pretty print

Lúc này mỗi pass là một visitor rất hợp lý.

---

## 13. Visitor khác Strategy thế nào

### Strategy

Đóng gói một cách làm để context chọn một trong nhiều cách.

### Visitor

Đóng gói thao tác áp dụng lên nhiều loại phần tử khác nhau.

### Tóm gọn

- Strategy = “chọn cách làm cho một bài toán”
- Visitor = “đem một thao tác đi xử lý nhiều loại object”

### So sánh nhanh

```mermaid
flowchart LR
    A[Strategy] --> A1[1 bài toán]
    A --> A2[Nhiều cách giải]

    B[Visitor] --> B1[1 thao tác]
    B --> B2[Áp lên nhiều loại element]
```

---

## 14. Visitor khác Iterator thế nào

### Iterator

Dùng để đi qua từng phần tử.

### Visitor

Dùng để làm việc gì đó với từng phần tử.

Hai mẫu này hay đi cùng nhau:

- Iterator: đi qua các phần tử
- Visitor: xử lý trên các phần tử đó

### Tóm gọn

- Iterator = đi qua
- Visitor = làm gì

---

## 15. Visitor khác Composite thế nào

### Composite

Dùng để tổ chức cấu trúc cây.

### Visitor

Dùng để thêm thao tác trên các phần tử trong cấu trúc đó.

Hai mẫu này cũng hay đi cùng nhau:

- Composite tạo cây
- Visitor xử lý cây

Ví dụ:

- cây biểu thức toán học
- visitor để tính giá trị, in biểu thức, optimize

### Kết hợp thường gặp

```mermaid
flowchart TD
    A[Composite tạo cây] --> B[Visitor duyệt và xử lý cây]
    B --> C1[Tính giá trị]
    B --> C2[In biểu thức]
    B --> C3[Optimize]
```

---

## 16. Visitor khác Command thế nào

### Command

Đóng gói một hành động để gọi sau.

### Visitor

Đóng gói một thao tác áp lên nhiều loại element.

### Tóm gọn

- Command = object hóa hành động
- Visitor = object hóa thao tác trên cấu trúc object

---

## 17. Lợi ích của Visitor

### a) Thêm thao tác mới dễ

Muốn thêm xử lý mới, chỉ cần thêm visitor mới.

Ví dụ:

- hôm nay có `DrawVisitor`
- mai thêm `ExportXmlVisitor`
- kia thêm `ValidationVisitor`

Không cần sửa `Circle`, `Rectangle` nhiều.

### b) Gom logic cùng loại vào một chỗ

Toàn bộ logic export nằm ở visitor export.  
Toàn bộ logic tính toán nằm ở visitor area.

### c) Element gọn hơn

Element tập trung vào dữ liệu/chức năng cốt lõi hơn là mọi thao tác phụ.

### Tóm tắt lợi ích

```mermaid
mindmap
  root((Visitor))
    Thêm thao tác mới dễ
    Gom logic cùng loại
    Element gọn hơn
    Phù hợp AST
    Phù hợp export/validate/report
```

---

## 18. Nhược điểm rất quan trọng của Visitor

Đây là điểm phải nhớ kỹ.

Visitor **rất tốt khi thêm thao tác mới**, nhưng lại **khó khi thêm loại element mới**.

Ví dụ bạn đang có:

- `Circle`
- `Rectangle`

Nếu thêm:

- `Triangle`

thì bạn phải sửa:

- interface `ShapeVisitor`
- tất cả concrete visitors: `DrawVisitor`, `AreaVisitor`, ...

Tức là:

- thêm **visitor mới** thì dễ
- thêm **element mới** thì mệt

Đây là nhược điểm kinh điển của Visitor.

### Trade-off quan trọng

```mermaid
quadrantChart
    title Trade-off của Visitor
    x-axis Khó thêm thao tác --> Dễ thêm thao tác
    y-axis Dễ thêm element --> Khó thêm element
    quadrant-1 Cân nhắc
    quadrant-2 Không hợp lắm
    quadrant-3 Ít lợi ích
    quadrant-4 Visitor mạnh nhất
    Visitor:[0.85, 0.85]
```

> Lưu ý: biểu đồ này chỉ để ghi nhớ trade-off, không phải thước đo chính xác.

---

## 19. Một cách nhớ rất hay

Visitor phù hợp khi:

- **loại phần tử ổn định**
- **loại thao tác thay đổi thường xuyên**

Nếu ngược lại:

- phần tử thay đổi liên tục
- thao tác ít thay đổi

thì Visitor thường không hợp lắm.

### Công thức nhớ

```mermaid
flowchart TD
    A[Element ổn định?] -->|Có| B[Thao tác thay đổi thường xuyên?]
    A -->|Không| X[Không nên ưu tiên Visitor]
    B -->|Có| C[Visitor rất phù hợp]
    B -->|Không| D[Cân nhắc pattern khác]
```

---

## 20. Ví dụ cực thực tế: AST trong compiler

Giả sử có các node:

- `NumberNode`
- `AddNode`
- `MultiplyNode`

Bạn có thể cần nhiều xử lý:

- tính giá trị biểu thức
- in ra chuỗi
- tối ưu biểu thức
- sinh mã máy

Mỗi xử lý là một visitor.

Đây là nơi Visitor được dùng rất nhiều.

### Element

```java
public interface Expr {
    void accept(ExprVisitor visitor);
}
```

### Concrete Elements

```java
public class NumberNode implements Expr {
    private int value;

    public NumberNode(int value) {
        this.value = value;
    }

    public int getValue() {
        return value;
    }

    @Override
    public void accept(ExprVisitor visitor) {
        visitor.visitNumber(this);
    }
}
```

```java
public class AddNode implements Expr {
    private Expr left;
    private Expr right;

    public AddNode(Expr left, Expr right) {
        this.left = left;
        this.right = right;
    }

    public Expr getLeft() {
        return left;
    }

    public Expr getRight() {
        return right;
    }

    @Override
    public void accept(ExprVisitor visitor) {
        visitor.visitAdd(this);
    }
}
```

### Visitor

```java
public interface ExprVisitor {
    void visitNumber(NumberNode number);
    void visitAdd(AddNode add);
}
```

### Concrete Visitor: Print

```java
public class PrintVisitor implements ExprVisitor {
    @Override
    public void visitNumber(NumberNode number) {
        System.out.print(number.getValue());
    }

    @Override
    public void visitAdd(AddNode add) {
        System.out.print("(");
        add.getLeft().accept(this);
        System.out.print(" + ");
        add.getRight().accept(this);
        System.out.print(")");
    }
}
```

### Minh họa AST + Visitor

```mermaid
flowchart TD
    A[AddNode] --> B[NumberNode]
    A --> C[NumberNode]
    V[PrintVisitor] --> A
    V --> B
    V --> C
```

---

## 21. Visitor có thể trả về giá trị không?

Có.

Trong ví dụ đơn giản, ta hay viết `void visit...()` để dễ hiểu.

Nhưng thực tế có thể thiết kế visitor trả về giá trị, ví dụ:

- `double`
- `String`
- `boolean`

hoặc dùng generic:

```java
public interface Visitor<R> {
    R visitCircle(Circle circle);
    R visitRectangle(Rectangle rectangle);
}
```

Tuy nhiên với người mới học, phiên bản `void` là dễ hiểu nhất.

---

## 22. Khi nào nên dùng Visitor

Nên dùng khi:

- có cấu trúc object ổn định
- muốn thêm nhiều loại xử lý mới
- muốn tránh rải logic xử lý khắp các element
- đang làm cây AST, tài liệu, shape, cấu trúc phân cấp

Ví dụ:

- compiler/interpreter
- document export
- statistics/reporting trên cấu trúc cây
- validation nhiều loại node

---

## 23. Khi nào không nên dùng

Không nên dùng khi:

- các loại element thay đổi thường xuyên
- số lượng element mới tăng liên tục
- bài toán nhỏ, ít thao tác
- dùng Visitor làm code khó hiểu hơn lợi ích đạt được

---

## 24. Sai lầm người mới hay gặp

### a) Nhầm Visitor với Strategy

Visitor không phải chọn một thuật toán cho một context, mà là áp dụng một thao tác lên nhiều loại element.

### b) Không hiểu `accept()` để làm gì

`accept()` là chìa khóa để đưa visitor vào đúng method `visitXxx`.

### c) Dùng Visitor cho hệ quá nhỏ

Dẫn tới code dài dòng.

### d) Quên nhược điểm khi thêm element mới

Đây là trade-off lớn nhất của pattern này.

---

## 25. Mẫu code ngắn gọn dễ nhớ

```java
interface Visitor {
    void visitElementA(ElementA a);
    void visitElementB(ElementB b);
}

interface Element {
    void accept(Visitor visitor);
}

class ElementA implements Element {
    @Override
    public void accept(Visitor visitor) {
        visitor.visitElementA(this);
    }
}

class ElementB implements Element {
    @Override
    public void accept(Visitor visitor) {
        visitor.visitElementB(this);
    }
}

class ConcreteVisitor implements Visitor {
    @Override
    public void visitElementA(ElementA a) {
        System.out.println("Processing ElementA");
    }

    @Override
    public void visitElementB(ElementB b) {
        System.out.println("Processing ElementB");
    }
}

public class Main {
    public static void main(String[] args) {
        Element[] elements = {new ElementA(), new ElementB()};
        Visitor visitor = new ConcreteVisitor();

        for (Element element : elements) {
            element.accept(visitor);
        }
    }
}
```

### Sơ đồ nhớ nhanh

```mermaid
classDiagram
    class Visitor {
        +visitElementA(a)
        +visitElementB(b)
    }

    class Element {
        +accept(visitor)
    }

    class ElementA
    class ElementB
    class ConcreteVisitor

    Element <|.. ElementA
    Element <|.. ElementB
    Visitor <|.. ConcreteVisitor
    ElementA ..> Visitor : visitElementA(this)
    ElementB ..> Visitor : visitElementB(this)
```

---

## 26. Công thức nhớ 1 câu

> **Visitor tách thao tác ra khỏi cấu trúc object, rồi dùng `accept()` để áp dụng đúng thao tác lên đúng loại phần tử.**

---

## 27. Chốt cực ngắn

- Iterator: đi qua phần tử
- Visitor: làm việc trên phần tử
- Composite: tổ chức phần tử thành cây

### Bản đồ liên hệ nhanh

```mermaid
flowchart LR
    A[Iterator] --> A1[Đi qua phần tử]
    B[Visitor] --> B1[Làm việc trên phần tử]
    C[Composite] --> C1[Tổ chức thành cây]
```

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
| Facade | Đơn giản hóa hệ thống phức tạp |
| Proxy | Đại diện và kiểm soát truy cập |
| Composite | Biểu diễn cấu trúc cây |
| Flyweight | Chia sẻ trạng thái chung để tiết kiệm bộ nhớ |
| Observer | Một thay đổi, nhiều nơi được thông báo |
| Strategy | Một việc, nhiều cách làm |
| State | Một object, nhiều trạng thái hành vi |
| Template Method | Khung quy trình cố định, thay vài bước |
| Command | Biến hành động thành object |
| Chain of Responsibility | Chuyền request qua chuỗi handler |
| Mediator | Điều phối giao tiếp giữa nhiều object |
| Iterator | Duyệt qua collection mà không lộ cấu trúc |
| Memento | Lưu snapshot trạng thái để phục hồi |
| Visitor | Tách thao tác khỏi cấu trúc object |

---

## 29. Kết luận

Visitor trong Java là mẫu thiết kế rất mạnh khi bạn có:

- một cấu trúc object tương đối ổn định
- nhưng cần thêm nhiều thao tác mới theo thời gian

Nó giúp:

- gom logic xử lý theo từng mục đích
- giảm việc nhét quá nhiều method vào element
- rất phù hợp cho AST, tài liệu, cây object

Điểm cốt lõi phải nhớ là:

> **Visitor dễ thêm thao tác mới, nhưng khó thêm loại element mới.**

---

## Tóm tắt 1 màn hình

```mermaid
flowchart TD
    A[Visitor Pattern] --> B[Tách thao tác khỏi object]
    A --> C[Element có accept(visitor)]
    A --> D[Visitor có visitXxx(element)]
    A --> E[Phù hợp khi element ổn định]
    A --> F[Thêm thao tác mới dễ]
    A --> G[Thêm element mới khó]
```

---

Nếu bạn muốn, bước tiếp theo hợp lý nhất là mình làm cho bạn một **bảng tổng kết toàn bộ các design pattern đã học**, theo kiểu:

- mục đích
- khi nào dùng
- ví dụ thực tế
- pattern nào hay bị nhầm với pattern nào.
