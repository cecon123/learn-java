# Flyweight Pattern trong Java

> **Định nghĩa ngắn gọn:** Flyweight trong Java là mẫu thiết kế dùng để **tiết kiệm bộ nhớ** bằng cách **chia sẻ phần dữ liệu giống nhau giữa nhiều object**.
>
> Nói rất dễ hiểu:
>
> **Flyweight = dùng chung phần giống nhau, không tạo lại vô ích.**

---

## Mục lục

- [1. Ý tưởng cốt lõi](#1-ý-tưởng-cốt-lõi)
- [2. Hình dung đời thường](#2-hình-dung-đời-thường)
- [3. Khi nào cần Flyweight](#3-khi-nào-cần-flyweight)
- [4. Hai khái niệm quan trọng nhất](#4-hai-khái-niệm-quan-trọng-nhất)
  - [a) Intrinsic State](#a-intrinsic-state)
  - [b) Extrinsic State](#b-extrinsic-state)
- [5. Một câu cực dễ nhớ](#5-một-câu-cực-dễ-nhớ)
- [6. Ví dụ rất dễ hiểu: Tree trong game](#6-ví-dụ-rất-dễ-hiểu-tree-trong-game)
- [7. Dùng Flyweight cho Tree](#7-dùng-flyweight-cho-tree)
  - [Flyweight](#flyweight)
  - [Context](#context)
  - [Flyweight Factory](#flyweight-factory)
  - [Dùng](#dùng)
- [8. Điều hay ở ví dụ này](#8-điều-hay-ở-ví-dụ-này)
- [9. Vai trò của Flyweight Factory](#9-vai-trò-của-flyweight-factory)
- [10. Cấu trúc của Flyweight pattern](#10-cấu-trúc-của-flyweight-pattern)
- [11. Ví dụ kinh điển khác: Character trong text editor](#11-ví-dụ-kinh-điển-khác-character-trong-text-editor)
- [12. Vì sao Flyweight hiệu quả](#12-vì-sao-flyweight-hiệu-quả)
- [13. Flyweight khác Singleton thế nào](#13-flyweight-khác-singleton-thế-nào)
- [14. Flyweight khác Factory Method thế nào](#14-flyweight-khác-factory-method-thế-nào)
- [15. Flyweight khác Prototype thế nào](#15-flyweight-khác-prototype-thế-nào)
- [16. Flyweight khác Composite thế nào](#16-flyweight-khác-composite-thế-nào)
- [17. Khi nào nên dùng Flyweight](#17-khi-nào-nên-dùng-flyweight)
- [18. Khi nào không nên dùng](#18-khi-nào-không-nên-dùng)
- [19. Nhược điểm của Flyweight](#19-nhược-điểm-của-flyweight)
- [20. Ưu điểm của Flyweight](#20-ưu-điểm-của-flyweight)
- [21. Một ví dụ ngắn cực dễ nhớ](#21-một-ví-dụ-ngắn-cực-dễ-nhớ)
- [22. Ví dụ mẫu code ngắn gọn dễ nhớ](#22-ví-dụ-mẫu-code-ngắn-gọn-dễ-nhớ)
- [23. Dấu hiệu nhận biết Flyweight rất nhanh](#23-dấu-hiệu-nhận-biết-flyweight-rất-nhanh)
- [24. Sai lầm người mới hay gặp](#24-sai-lầm-người-mới-hay-gặp)
- [25. Công thức nhớ 1 câu](#25-công-thức-nhớ-1-câu)
- [26. Chốt cực ngắn](#26-chốt-cực-ngắn)
- [27. Bảng nhớ nhanh đến hiện tại](#27-bảng-nhớ-nhanh-đến-hiện-tại)
- [28. Kết luận](#28-kết-luận)

---

## Sơ đồ tổng quan

```mermaid
flowchart TD
    A[Nhận diện nhiều object giống nhau] --> B[Tách state]
    B --> C[Intrinsic State<br/>Dùng chung]
    B --> D[Extrinsic State<br/>Truyền từ bên ngoài]
    C --> E[Flyweight / ConcreteFlyweight]
    E --> F[FlyweightFactory quản lý cache]
    D --> G[Context giữ state riêng]
    G --> H[Context gọi flyweight để xử lý]
    F --> H
```

```mermaid
classDiagram
    class Flyweight {
        +operation(extrinsicState)
    }

    class ConcreteFlyweight {
        -intrinsicState
        +operation(extrinsicState)
    }

    class FlyweightFactory {
        -flyweights
        +getFlyweight(key)
    }

    class Context {
        -extrinsicState
        -flyweight
    }

    Flyweight <|.. ConcreteFlyweight
    FlyweightFactory --> ConcreteFlyweight : creates/reuses
    Context --> Flyweight : uses
```

---

## 1. Ý tưởng cốt lõi

Giả sử bạn có game bắn súng với:

- 10.000 viên đạn
- 20.000 cây
- 50.000 ký tự chữ trên màn hình

Nếu mỗi object đều giữ toàn bộ dữ liệu riêng của nó, bộ nhớ sẽ tăng rất nhanh.

Nhưng thực tế nhiều object có phần dữ liệu **giống nhau**.

Ví dụ 10.000 cây thông có thể cùng chung:

- hình ảnh
- màu lá
- texture
- model 3D

Chỉ khác:

- vị trí x, y
- kích thước
- góc xoay

Flyweight nói rằng:

- phần **giống nhau** thì dùng chung
- phần **khác nhau** thì truyền từ bên ngoài khi cần

---

## 2. Hình dung đời thường

Ví dụ một văn bản rất dài có hàng chục nghìn ký tự `a`.

Nếu mỗi chữ `a` là một object chứa đầy đủ:

- ký tự
- font
- size
- style
- hình dạng

thì rất tốn bộ nhớ.

Thay vào đó:

- chỉ cần **một object đại diện cho chữ `a`**
- rồi tái sử dụng nó ở nhiều vị trí khác nhau

Vị trí hiển thị nào thì truyền riêng lúc vẽ.

Đó chính là tư duy Flyweight.

---

## 3. Khi nào cần Flyweight

Dùng khi:

- có **rất nhiều object nhỏ**
- nhiều object có dữ liệu giống nhau
- bộ nhớ trở thành vấn đề
- có thể tách dữ liệu thành:
  - phần dùng chung
  - phần riêng theo từng instance

---

## 4. Hai khái niệm quan trọng nhất

Đây là phần cốt lõi nhất của Flyweight.

### a) Intrinsic State

Là **trạng thái bên trong**, có thể chia sẻ.

Ví dụ:

- loại cây
- màu chuẩn
- hình ảnh
- texture
- ký tự chữ
- font cơ bản

Phần này thường:

- không đổi
- giống nhau giữa nhiều object

### b) Extrinsic State

Là **trạng thái bên ngoài**, không chia sẻ.

Ví dụ:

- vị trí x, y
- kích thước
- vận tốc
- góc xoay
- màu tạm thời
- trạng thái ngữ cảnh khi dùng

Phần này thường được:

- truyền vào method khi cần dùng
- không lưu chung trong flyweight

### Sơ đồ phân tách state

```mermaid
flowchart LR
    A[Object ban đầu] --> B[Intrinsic State]
    A --> C[Extrinsic State]
    B --> D[Chia sẻ giữa nhiều object]
    C --> E[Truyền vào khi sử dụng]
```

---

## 5. Một câu cực dễ nhớ

**Flyweight = tách cái “giống nhau” ra để dùng chung, còn cái “khác nhau” thì đưa từ ngoài vào.**

---

## 6. Ví dụ rất dễ hiểu: Tree trong game

Giả sử game có rất nhiều cây.

### Nếu không dùng Flyweight

```java
public class Tree {
    private String name;
    private String color;
    private String texture;
    private int x;
    private int y;

    public Tree(String name, String color, String texture, int x, int y) {
        this.name = name;
        this.color = color;
        this.texture = texture;
        this.x = x;
        this.y = y;
    }
}
```

Nếu có 100.000 cây cùng loại, thì:

- `name`, `color`, `texture` bị lặp lại 100.000 lần

Rất lãng phí.

---

## 7. Dùng Flyweight cho Tree

Ta tách ra:

- **TreeType** = phần dùng chung
- **Tree** = phần riêng của từng cây

### Flyweight

```java
public class TreeType {
    private String name;
    private String color;
    private String texture;

    public TreeType(String name, String color, String texture) {
        this.name = name;
        this.color = color;
        this.texture = texture;
    }

    public void draw(int x, int y) {
        System.out.println("Draw tree type " + name + " at (" + x + ", " + y + ")");
    }
}
```

Ở đây:

- `name`
- `color`
- `texture`

là **intrinsic state**, được chia sẻ.

### Context

```java
public class Tree {
    private int x;
    private int y;
    private TreeType type;

    public Tree(int x, int y, TreeType type) {
        this.x = x;
        this.y = y;
        this.type = type;
    }

    public void draw() {
        type.draw(x, y);
    }
}
```

Ở đây:

- `x`, `y` là **extrinsic state**
- `type` là flyweight dùng chung

### Flyweight Factory

```java
import java.util.HashMap;
import java.util.Map;

public class TreeFactory {
    private static final Map<String, TreeType> treeTypes = new HashMap<>();

    public static TreeType getTreeType(String name, String color, String texture) {
        String key = name + "_" + color + "_" + texture;

        if (!treeTypes.containsKey(key)) {
            treeTypes.put(key, new TreeType(name, color, texture));
        }

        return treeTypes.get(key);
    }
}
```

Factory này đảm bảo:

- cùng một loại cây chỉ tạo **một lần**
- lần sau sẽ lấy lại object cũ

### Dùng

```java
public class Main {
    public static void main(String[] args) {
        Tree tree1 = new Tree(10, 20, TreeFactory.getTreeType("Pine", "Green", "Rough"));
        Tree tree2 = new Tree(30, 40, TreeFactory.getTreeType("Pine", "Green", "Rough"));
        Tree tree3 = new Tree(50, 60, TreeFactory.getTreeType("Oak", "Dark Green", "Smooth"));

        tree1.draw();
        tree2.draw();
        tree3.draw();
    }
}
```

### Luồng hoạt động ví dụ Tree

```mermaid
sequenceDiagram
    participant Main
    participant TreeFactory
    participant TreeType
    participant Tree

    Main->>TreeFactory: getTreeType("Pine", "Green", "Rough")
    alt Chưa tồn tại
        TreeFactory->>TreeType: create TreeType
        TreeFactory-->>Main: trả TreeType mới
    else Đã tồn tại
        TreeFactory-->>Main: trả TreeType cũ
    end

    Main->>Tree: tạo Tree(x, y, type)
    Main->>Tree: draw()
    Tree->>TreeType: draw(x, y)
```

---

## 8. Điều hay ở ví dụ này

`tree1` và `tree2` khác vị trí, nhưng cùng dùng chung một `TreeType`:

```java
TreeFactory.getTreeType("Pine", "Green", "Rough")
```

Tức là:

- không tạo lại dữ liệu giống nhau
- tiết kiệm bộ nhớ rất nhiều

---

## 9. Vai trò của Flyweight Factory

Factory là phần rất hay gặp trong Flyweight.

Nó có nhiệm vụ:

- kiểm tra xem flyweight đã tồn tại chưa
- nếu có rồi thì trả lại object cũ
- nếu chưa có thì tạo mới rồi lưu lại

Nói đơn giản:

**Factory là kho lưu trữ các flyweight dùng chung.**

---

## 10. Cấu trúc của Flyweight pattern

Flyweight thường có các phần:

### a) Flyweight

Interface hoặc class chứa trạng thái dùng chung

### b) ConcreteFlyweight

Flyweight cụ thể

### c) FlyweightFactory

Quản lý và tái sử dụng flyweight

### d) Context

Object chứa trạng thái riêng và tham chiếu đến flyweight

### Tương quan thành phần

```mermaid
flowchart TD
    A[Client] --> B[FlyweightFactory]
    B --> C[ConcreteFlyweight đã có]
    B --> D[Tạo ConcreteFlyweight mới nếu cần]
    A --> E[Context]
    E --> C
    E --> F[Extrinsic State]
```

---

## 11. Ví dụ kinh điển khác: Character trong text editor

Một trình soạn thảo văn bản có thể có hàng trăm nghìn ký tự.

Mỗi ký tự có phần dùng chung:

- ký tự `'a'`, `'b'`
- font
- style

và phần riêng:

- vị trí dòng/cột
- tọa độ trên màn hình

### Flyweight

```java
public class CharacterStyle {
    private char character;
    private String font;
    private int size;

    public CharacterStyle(char character, String font, int size) {
        this.character = character;
        this.font = font;
        this.size = size;
    }

    public void display(int row, int col) {
        System.out.println("Character '" + character + "' with font " + font + " size " + size
                + " at (" + row + ", " + col + ")");
    }
}
```

### Factory

```java
import java.util.HashMap;
import java.util.Map;

public class CharacterFactory {
    private static final Map<String, CharacterStyle> styles = new HashMap<>();

    public static CharacterStyle getCharacter(char ch, String font, int size) {
        String key = ch + "_" + font + "_" + size;
        if (!styles.containsKey(key)) {
            styles.put(key, new CharacterStyle(ch, font, size));
        }
        return styles.get(key);
    }
}
```

### Context

```java
public class TextCharacter {
    private int row;
    private int col;
    private CharacterStyle style;

    public TextCharacter(int row, int col, CharacterStyle style) {
        this.row = row;
        this.col = col;
        this.style = style;
    }

    public void display() {
        style.display(row, col);
    }
}
```

---

## 12. Vì sao Flyweight hiệu quả

Nếu có 100.000 ký tự nhưng chỉ vài kiểu style lặp đi lặp lại, thì:

- thay vì tạo 100.000 object style
- ta chỉ tạo vài object style rồi dùng chung

Đây là cách tiết kiệm RAM rất mạnh.

### So sánh trực quan

```mermaid
flowchart LR
    subgraph A[Không dùng Flyweight]
        A1[100000 ký tự] --> A2[100000 object style]
    end

    subgraph B[Dùng Flyweight]
        B1[100000 ký tự] --> B2[Vài object style dùng chung]
    end
```

---

## 13. Flyweight khác Singleton thế nào

Cặp này khá dễ nhầm ở chỗ “dùng chung object”.

### Singleton

- chỉ có **một object duy nhất** cho cả class

### Flyweight

- có **nhiều object dùng chung**, mỗi object đại diện cho một trạng thái chung nào đó

Ví dụ:

- Singleton: chỉ có 1 `ConfigManager`
- Flyweight: có thể có nhiều `TreeType`, nhưng mỗi loại cây chỉ có 1 object dùng chung

### Tóm gọn:

- Singleton = một instance duy nhất
- Flyweight = nhiều instance được chia sẻ có kiểm soát

---

## 14. Flyweight khác Factory Method thế nào

### Factory Method

Tập trung vào việc tạo object linh hoạt

### Flyweight

Tập trung vào việc **tái sử dụng object đã có** để tiết kiệm bộ nhớ

Flyweight thường dùng factory, nhưng mục tiêu khác.

### Tóm gọn:

- Factory Method = cách tạo
- Flyweight = cách chia sẻ

---

## 15. Flyweight khác Prototype thế nào

### Prototype

Tạo object mới bằng cách sao chép object mẫu

### Flyweight

Không muốn tạo mới quá nhiều, mà muốn **dùng chung object có sẵn**

### Tóm gọn:

- Prototype = nhân bản
- Flyweight = chia sẻ

---

## 16. Flyweight khác Composite thế nào

### Composite

Tổ chức object theo cấu trúc cây

### Flyweight

Tối ưu bộ nhớ bằng cách chia sẻ trạng thái chung

### Tóm gọn:

- Composite = cấu trúc cây
- Flyweight = tiết kiệm bộ nhớ

---

## 17. Khi nào nên dùng Flyweight

Nên dùng khi:

- có số lượng object cực lớn
- nhiều object giống nhau ở một số dữ liệu
- hiệu năng bộ nhớ là vấn đề thật sự
- có thể tách intrinsic và extrinsic state rõ ràng

Ví dụ:

- game objects
- ký tự trong text editor
- icon, sprite, tile
- particle effects
- bản đồ lớn có nhiều ô cùng loại
- cache metadata của object nhỏ

---

## 18. Khi nào không nên dùng

Không nên dùng khi:

- số lượng object không nhiều
- bộ nhớ không phải vấn đề
- rất khó tách state chung và state riêng
- logic chia sẻ làm code phức tạp hơn lợi ích mang lại

---

## 19. Nhược điểm của Flyweight

### a) Code phức tạp hơn

Phải tách state và quản lý factory.

### b) Cần truyền extrinsic state từ bên ngoài

Có thể làm method dài hơn hoặc khó theo dõi hơn.

### c) Nếu tách sai state sẽ gây lỗi logic

Ví dụ lỡ chia sẻ thứ lẽ ra phải riêng.

### d) Có thể không đáng với hệ thống nhỏ

Tối ưu quá sớm thường không cần thiết.

---

## 20. Ưu điểm của Flyweight

### a) Giảm rất mạnh lượng bộ nhớ dùng

Đây là lợi ích lớn nhất.

### b) Tăng hiệu quả khi có nhiều object giống nhau

Đặc biệt trong game, UI, text processing.

### c) Tận dụng cache và tái sử dụng object

Giảm chi phí tạo object lặp lại.

---

## 21. Một ví dụ ngắn cực dễ nhớ

### Không dùng Flyweight

100.000 chiếc quân cờ, mỗi quân cờ đều giữ:

- ảnh quân tốt
- màu trắng
- kiểu vẽ

=> lặp dữ liệu rất nhiều

### Dùng Flyweight

- chỉ có 1 object mô tả “quân tốt trắng”
- mỗi quân trên bàn chỉ giữ:
  - hàng
  - cột
  - tham chiếu tới object chung đó

=> nhẹ hơn rất nhiều

---

## 22. Ví dụ mẫu code ngắn gọn dễ nhớ

```java
interface Flyweight {
    void operation(int extrinsicState);
}

class ConcreteFlyweight implements Flyweight {
    private String intrinsicState;

    public ConcreteFlyweight(String intrinsicState) {
        this.intrinsicState = intrinsicState;
    }

    @Override
    public void operation(int extrinsicState) {
        System.out.println("Intrinsic: " + intrinsicState + ", Extrinsic: " + extrinsicState);
    }
}
```

```java
import java.util.HashMap;
import java.util.Map;

class FlyweightFactory {
    private Map<String, Flyweight> flyweights = new HashMap<>();

    public Flyweight getFlyweight(String key) {
        if (!flyweights.containsKey(key)) {
            flyweights.put(key, new ConcreteFlyweight(key));
        }
        return flyweights.get(key);
    }
}
```

```java
public class Main {
    public static void main(String[] args) {
        FlyweightFactory factory = new FlyweightFactory();

        Flyweight f1 = factory.getFlyweight("A");
        Flyweight f2 = factory.getFlyweight("A");
        Flyweight f3 = factory.getFlyweight("B");

        f1.operation(1);
        f2.operation(2);
        f3.operation(3);

        System.out.println(f1 == f2); // true
    }
}
```

Ở đây:

- `f1` và `f2` là cùng một object
- nhưng dùng với extrinsic state khác nhau

---

## 23. Dấu hiệu nhận biết Flyweight rất nhanh

Hãy tự hỏi:

**“Mình có đang tạo ra quá nhiều object giống nhau không?”**

và:

**“Có phần dữ liệu nào lặp lại giữa chúng để tách ra dùng chung được không?”**

Nếu có, Flyweight rất đáng cân nhắc.

---

## 24. Sai lầm người mới hay gặp

### a) Không phân biệt intrinsic và extrinsic state

Đây là lỗi quan trọng nhất.

### b) Cố dùng Flyweight khi object ít

Làm code phức tạp vô ích.

### c) Nghĩ Flyweight chỉ là cache thông thường

Không hẳn. Nó là mẫu thiết kế chia sẻ trạng thái chung giữa nhiều object logic.

### d) Chia sẻ nhầm dữ liệu mutable

Nếu phần dùng chung bị thay đổi ngoài ý muốn, có thể ảnh hưởng hàng loạt object.

---

## 25. Công thức nhớ 1 câu

**Flyweight chia sẻ phần dữ liệu giống nhau giữa nhiều object để tiết kiệm bộ nhớ.**

---

## 26. Chốt cực ngắn

- Singleton: một object duy nhất
- Prototype: sao chép object
- Flyweight: dùng chung object giống nhau

---

## 27. Bảng nhớ nhanh đến hiện tại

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

---

## 28. Kết luận

Flyweight trong Java là mẫu thiết kế rất hữu ích khi bạn có số lượng object cực lớn và nhiều object trong số đó lặp lại cùng một phần dữ liệu. Nó giúp:

- giảm RAM
- giảm chi phí tạo object
- tối ưu hệ thống lớn

Điểm quan trọng nhất cần nhớ là:

**tách state thành phần dùng chung và phần riêng.**

Nếu học tiếp, bước rất hợp lý là sang nhóm **Behavioral Patterns**, bắt đầu với **Chain of Responsibility** hoặc **Observer**.

---

## Tóm tắt 1 màn hình

```mermaid
mindmap
  root((Flyweight))
    Mục tiêu
      Tiết kiệm bộ nhớ
      Tránh tạo lại dữ liệu giống nhau
    State
      Intrinsic
        Dùng chung
        Ít thay đổi
      Extrinsic
        Không chia sẻ
        Truyền từ bên ngoài
    Thành phần
      Flyweight
      ConcreteFlyweight
      FlyweightFactory
      Context
    Khi nên dùng
      Rất nhiều object nhỏ
      Dữ liệu lặp lại nhiều
      Bộ nhớ là vấn đề
    Cần tránh
      Object ít
      Khó tách state
      Chia sẻ nhầm mutable data
```
