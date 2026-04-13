# Prototype Pattern trong Java

> **Prototype** là mẫu thiết kế dùng để **tạo object mới bằng cách sao chép từ một object đã có sẵn**, thay vì tạo lại từ đầu.
>
> Nói thật ngắn: **Prototype = tạo bản sao từ mẫu gốc.**

---

## Mục lục

- [1. Ý tưởng cốt lõi](#1-ý-tưởng-cốt-lõi)
- [2. Prototype dùng để làm gì](#2-prototype-dùng-để-làm-gì)
- [3. Ví dụ đời thường](#3-ví-dụ-đời-thường)
- [4. Khi nào Prototype có ích](#4-khi-nào-prototype-có-ích)
- [5. Cách hiểu đơn giản nhất](#5-cách-hiểu-đơn-giản-nhất)
- [6. Ví dụ cơ bản nhất](#6-ví-dụ-cơ-bản-nhất)
- [7. Kết quả](#7-kết-quả)
- [8. Giải thích từng phần](#8-giải-thích-từng-phần)
- [9. Prototype pattern không chỉ là `clone()`](#9-prototype-pattern-không-chỉ-là-clone)
- [10. Vấn đề lớn nhất: Shallow Copy và Deep Copy](#10-vấn-đề-lớn-nhất-shallow-copy-và-deep-copy)
- [11. Vì sao lại như vậy](#11-vì-sao-lại-như-vậy)
- [12. Deep Copy là gì](#12-deep-copy-là-gì)
- [13. Ví dụ deep copy](#13-ví-dụ-deep-copy)
- [14. Bản chất quan trọng nhất của Prototype](#14-bản-chất-quan-trọng-nhất-của-prototype)
- [15. Ví dụ rất thực tế](#15-ví-dụ-rất-thực-tế)
- [16. Cấu trúc Prototype pattern](#16-cấu-trúc-prototype-pattern)
- [17. Vì sao nhiều người không thích `Cloneable`](#17-vì-sao-nhiều-người-không-thích-cloneable)
- [18. Ví dụ copy constructor](#18-ví-dụ-copy-constructor)
- [19. Ví dụ method `copy()`](#19-ví-dụ-method-copy)
- [20. Khi nào nên dùng Prototype](#20-khi-nào-nên-dùng-prototype)
- [21. Khi nào không nên dùng](#21-khi-nào-không-nên-dùng)
- [22. Ưu điểm của Prototype](#22-ưu-điểm-của-prototype)
- [23. Nhược điểm của Prototype](#23-nhược-điểm-của-prototype)
- [24. Prototype khác Builder thế nào](#24-prototype-khác-builder-thế-nào)
- [25. Prototype khác Factory Method thế nào](#25-prototype-khác-factory-method-thế-nào)
- [26. Prototype khác Abstract Factory thế nào](#26-prototype-khác-abstract-factory-thế-nào)
- [27. Ví dụ hay: Registry của prototype](#27-ví-dụ-hay-registry-của-prototype)
- [28. Sai lầm người mới hay gặp](#28-sai-lầm-người-mới-hay-gặp)
- [29. Phiên bản khuyên dùng cho người mới](#29-phiên-bản-khuyên-dùng-cho-người-mới)
- [30. Cách nhớ cực ngắn](#30-cách-nhớ-cực-ngắn)
- [31. Chốt 1 câu](#31-chốt-1-câu)
- [32. Bảng nhớ nhanh 5 mẫu tạo object](#32-bảng-nhớ-nhanh-5-mẫu-tạo-object)
- [33. Kết luận](#33-kết-luận)

---

## Sơ đồ tổng quan

```mermaid
flowchart TD
    A[Đã có object mẫu] --> B[Sao chép object]
    B --> C[Nhận object mới]
    C --> D[Chỉnh sửa vài phần]
    D --> E[Dùng như object độc lập]
```

```mermaid
mindmap
  root((Prototype))
    Mục tiêu
      Tạo object từ object có sẵn
      Tránh khởi tạo lại từ đầu
    Cách làm
      clone()
      copy constructor
      copy()
      deep copy thủ công
    Rủi ro
      shallow copy
      chia sẻ tham chiếu
      lỗi dữ liệu ngoài ý muốn
    Phù hợp khi
      object phức tạp
      cấu hình lặp lại
      khởi tạo tốn tài nguyên
```

---

## 1. Ý tưởng cốt lõi

Thay vì làm:

```java
User u1 = new User("Cat", 25, "cat@gmail.com");
User u2 = new User("Cat", 25, "cat@gmail.com");
```

Ta có thể làm:

```java
User u1 = new User("Cat", 25, "cat@gmail.com");
User u2 = u1.clone();
```

Tức là:

- `u1` là object mẫu
- `u2` là bản sao từ mẫu đó

---

## 2. Prototype dùng để làm gì

Prototype hữu ích khi:

- tạo object mới từ đầu quá tốn công hoặc tốn tài nguyên
- object có nhiều cấu hình giống nhau
- bạn muốn copy nhanh một object đang có
- muốn tránh lặp lại logic khởi tạo phức tạp

---

## 3. Ví dụ đời thường

Hãy tưởng tượng bạn có một **mẫu đơn** đã điền sẵn 90%.

Thay vì tạo đơn mới từ đầu mỗi lần, bạn chỉ cần:

- photo mẫu đó
- sửa vài chỗ cần đổi

Prototype cũng giống như vậy:

- có một object mẫu
- copy ra
- chỉnh sửa phần cần khác

```mermaid
flowchart LR
    A[Mẫu đơn gốc] --> B[Photo ra bản sao]
    B --> C[Sửa vài thông tin]
    C --> D[Thành đơn mới]
```

---

## 4. Khi nào Prototype có ích

Ví dụ có object:

- rất nhiều field
- cấu hình phức tạp
- mất thời gian load dữ liệu
- tạo mới rất nặng

Khi đó clone từ object có sẵn thường tiện hơn nhiều.

---

## 5. Cách hiểu đơn giản nhất

Prototype trả lời câu hỏi:

> **“Tôi đã có một object gần giống thứ mình cần. Có cách nào sao chép nó ra rồi chỉnh nhẹ không?”**

Nếu có, Prototype là ứng viên tốt.

---

## 6. Ví dụ cơ bản nhất

### Lớp `Person`

```java
public class Person implements Cloneable {
    private String name;
    private int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    @Override
    public Person clone() {
        try {
            return (Person) super.clone();
        } catch (CloneNotSupportedException e) {
            throw new RuntimeException(e);
        }
    }

    public void setName(String name) {
        this.name = name;
    }

    public void showInfo() {
        System.out.println("Name: " + name + ", age: " + age);
    }
}
```

### Dùng

```java
public class Main {
    public static void main(String[] args) {
        Person p1 = new Person("Cat", 25);
        Person p2 = p1.clone();

        p2.setName("Tom");

        p1.showInfo();
        p2.showInfo();
    }
}
```

---

## 7. Kết quả

```java
Name: Cat, age: 25
Name: Tom, age: 25
```

Điều này cho thấy:

- `p2` là bản sao từ `p1`
- sau khi copy xong, hai object là hai object khác nhau
- sửa `p2` không làm đổi `p1` trong ví dụ đơn giản này

---

## 8. Giải thích từng phần

### `implements Cloneable`

Đây là marker interface trong Java, báo rằng object này cho phép clone.

### `super.clone()`

Gọi cơ chế clone mặc định từ `Object`.

### Vì sao phải `try-catch`

Vì `clone()` của Java có thể ném `CloneNotSupportedException`.

---

## 9. Prototype pattern không chỉ là `clone()`

Điểm quan trọng là tư duy:

- có một object mẫu
- từ mẫu đó sinh ra object mới

Có thể dùng `clone()`, nhưng cũng có thể:

- tự viết method copy
- copy constructor
- deep copy thủ công

Tức là **Prototype là ý tưởng thiết kế**, không bị khóa cứng vào đúng mỗi `Object.clone()`.

---

## 10. Vấn đề lớn nhất: Shallow Copy và Deep Copy

> Đây là phần quan trọng nhất khi học Prototype.

### Shallow Copy là gì

Shallow copy = copy “nông”.

- field kiểu nguyên thủy như `int`, `double`, `boolean` được copy giá trị
- field kiểu object thì chỉ copy **tham chiếu**

Nghĩa là 2 object có thể vẫn trỏ chung vào cùng object con.

### Ví dụ shallow copy

#### Lớp `Address`

```java
public class Address {
    String city;

    public Address(String city) {
        this.city = city;
    }
}
```

#### Lớp `Person`

```java
public class Person implements Cloneable {
    String name;
    Address address;

    public Person(String name, Address address) {
        this.name = name;
        this.address = address;
    }

    @Override
    public Person clone() {
        try {
            return (Person) super.clone();
        } catch (CloneNotSupportedException e) {
            throw new RuntimeException(e);
        }
    }
}
```

#### Dùng

```java
public class Main {
    public static void main(String[] args) {
        Address address = new Address("Ha Noi");
        Person p1 = new Person("Cat", address);
        Person p2 = p1.clone();

        p2.address.city = "Da Nang";

        System.out.println(p1.address.city);
        System.out.println(p2.address.city);
    }
}
```

#### Kết quả

```java
Da Nang
Da Nang
```

```mermaid
flowchart TD
    P1[Person p1] --> A1[Address object]
    P2[Person p2] --> A1
    A1 --> C[city = Da Nang]
```

---

## 11. Vì sao lại như vậy

Vì `p1` và `p2` cùng trỏ đến **cùng một object `Address`**.

Đây là hậu quả của **shallow copy**.

---

## 12. Deep Copy là gì

Deep copy = copy sâu.

Không chỉ copy object cha, mà còn copy luôn các object con bên trong.

Khi đó:

- object mới hoàn toàn độc lập
- sửa bản sao không ảnh hưởng bản gốc

---

## 13. Ví dụ deep copy

```java
public class Address {
    String city;

    public Address(String city) {
        this.city = city;
    }

    public Address(Address other) {
        this.city = other.city;
    }
}
```

```java
public class Person implements Cloneable {
    String name;
    Address address;

    public Person(String name, Address address) {
        this.name = name;
        this.address = address;
    }

    @Override
    public Person clone() {
        try {
            Person cloned = (Person) super.clone();
            cloned.address = new Address(this.address);
            return cloned;
        } catch (CloneNotSupportedException e) {
            throw new RuntimeException(e);
        }
    }
}
```

### Dùng

```java
public class Main {
    public static void main(String[] args) {
        Person p1 = new Person("Cat", new Address("Ha Noi"));
        Person p2 = p1.clone();

        p2.address.city = "Da Nang";

        System.out.println(p1.address.city);
        System.out.println(p2.address.city);
    }
}
```

### Kết quả

```java
Ha Noi
Da Nang
```

```mermaid
flowchart TD
    P1[Person p1] --> A1[Address Ha Noi]
    P2[Person p2] --> A2[Address Da Nang]
```

Lúc này `p1` và `p2` độc lập hơn.

---

## 14. Bản chất quan trọng nhất của Prototype

Prototype không khó ở chỗ “copy object”.

Cái khó là:

> **copy sâu đến mức nào để object mới thực sự an toàn và đúng ý bạn.**

---

## 15. Ví dụ rất thực tế

Giả sử bạn có class `DocumentTemplate`:

```java
public class DocumentTemplate implements Cloneable {
    private String title;
    private String font;
    private int fontSize;

    public DocumentTemplate(String title, String font, int fontSize) {
        this.title = title;
        this.font = font;
        this.fontSize = fontSize;
    }

    @Override
    public DocumentTemplate clone() {
        try {
            return (DocumentTemplate) super.clone();
        } catch (CloneNotSupportedException e) {
            throw new RuntimeException(e);
        }
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public void show() {
        System.out.println(title + " - " + font + " - " + fontSize);
    }
}
```

### Dùng

```java
public class Main {
    public static void main(String[] args) {
        DocumentTemplate original = new DocumentTemplate("Mau hop dong", "Arial", 12);

        DocumentTemplate copy1 = original.clone();
        copy1.setTitle("Hop dong A");

        DocumentTemplate copy2 = original.clone();
        copy2.setTitle("Hop dong B");

        original.show();
        copy1.show();
        copy2.show();
    }
}
```

Ở đây rất hợp lý:

- có 1 mẫu văn bản gốc
- clone ra nhiều bản
- chỉnh mỗi bản một ít

```mermaid
flowchart LR
    O[DocumentTemplate gốc] --> A[Clone 1]
    O --> B[Clone 2]
    A --> A1[Đổi title: Hop dong A]
    B --> B1[Đổi title: Hop dong B]
```

---

## 16. Cấu trúc Prototype pattern

Prototype thường có:

- **Prototype interface**: khai báo method clone/copy
- **Concrete Prototype**: class cụ thể có thể sao chép
- **Client**: dùng object mẫu để tạo bản sao

### Ví dụ cấu trúc chuẩn

#### Prototype interface

```java
public interface Prototype {
    Prototype clone();
}
```

#### Concrete Prototype

```java
public class Circle implements Prototype {
    private int radius;

    public Circle(int radius) {
        this.radius = radius;
    }

    @Override
    public Prototype clone() {
        return new Circle(this.radius);
    }

    public void draw() {
        System.out.println("Circle radius: " + radius);
    }
}
```

#### Client

```java
public class Main {
    public static void main(String[] args) {
        Circle c1 = new Circle(10);
        Circle c2 = (Circle) c1.clone();

        c1.draw();
        c2.draw();
    }
}
```

```mermaid
classDiagram
    class Prototype {
        <<interface>>
        +clone()
    }
    class Circle {
        -radius: int
        +clone()
        +draw()
    }
    class Client {
        +main(args)
    }
    Prototype <|.. Circle
    Client --> Circle
```

---

## 17. Vì sao nhiều người không thích `Cloneable`

Trong Java, nhiều người không thích `Cloneable` + `super.clone()` vì:

- API hơi cũ
- khó kiểm soát
- dễ gây lỗi shallow copy
- xử lý checked exception hơi phiền

Nên trong thực tế, người ta hay dùng:

- copy constructor
- factory method copy
- method `copy()`
- method `clone()` tự viết theo cách riêng

---

## 18. Ví dụ copy constructor

```java
public class Person {
    private String name;
    private int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public Person(Person other) {
        this.name = other.name;
        this.age = other.age;
    }
}
```

### Dùng

```java
Person p1 = new Person("Cat", 25);
Person p2 = new Person(p1);
```

Cách này rất rõ ràng và dễ hiểu.

---

## 19. Ví dụ method `copy()`

```java
public class Person {
    private String name;
    private int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public Person copy() {
        return new Person(this.name, this.age);
    }
}
```

### Dùng

```java
Person p2 = p1.copy();
```

Nhiều khi cách này dễ đọc hơn `clone()`.

---

## 20. Khi nào nên dùng Prototype

Nên dùng khi:

- chi phí tạo object mới cao
- object có nhiều dữ liệu mặc định giống nhau
- muốn sinh nhiều object gần giống nhau từ một mẫu
- cần giảm việc lặp lại logic khởi tạo

Ví dụ:

- template tài liệu
- cấu hình mặc định
- game object, enemy, bullet, tree, effect
- object UI
- bản thiết kế, mẫu hóa đơn, form mẫu

---

## 21. Khi nào không nên dùng

Không nên dùng khi:

- object quá đơn giản, `new` trực tiếp là đủ
- object có cấu trúc tham chiếu quá phức tạp, deep copy rất rối
- clone dễ gây hiểu nhầm hoặc lỗi hơn là tạo mới

---

## 22. Ưu điểm của Prototype

### a) Tạo object nhanh từ mẫu có sẵn

Không phải cấu hình lại từ đầu.

### b) Giảm lặp code khởi tạo

Chỉ cần chuẩn bị mẫu tốt, rồi copy ra.

### c) Linh hoạt

Có thể clone rồi chỉnh chút ít theo nhu cầu.

### d) Hữu ích khi khởi tạo object tốn tài nguyên

Ví dụ load ảnh, config lớn, parsing dữ liệu phức tạp.

---

## 23. Nhược điểm của Prototype

### a) Deep copy có thể khó

Nhất là object lồng nhau nhiều tầng.

### b) Dễ lỗi nếu copy nông ngoài ý muốn

Đây là lỗi rất thường gặp.

### c) `Cloneable` trong Java không đẹp lắm

Nhiều dev Java hiện đại tránh dùng trực tiếp.

### d) Có thể khó hiểu cho người mới

Đặc biệt khi object có collection, map, list, nested object.

---

## 24. Prototype khác Builder thế nào

Bạn vừa học Builder, nên so sánh sẽ rất dễ.

### Builder

Dùng khi:

- tạo object từ đầu
- tạo từng bước
- object có nhiều tham số

Ví dụ:

- tạo `User` với name, age, email, phone

### Prototype

Dùng khi:

- đã có object mẫu
- muốn copy ra object mới

Ví dụ:

- đã có `User` mẫu rồi clone thành user khác gần giống

### Tóm gọn

- **Builder** = xây mới từ đầu
- **Prototype** = sao chép từ mẫu có sẵn

---

## 25. Prototype khác Factory Method thế nào

### Factory Method

Tập trung vào:

- tạo **loại object nào**

Ví dụ:

- tạo `Dog`
- tạo `Cat`

### Prototype

Tập trung vào:

- tạo object mới bằng cách **copy từ object cũ**

Ví dụ:

- copy `Dog` hiện có thành một `Dog` khác

---

## 26. Prototype khác Abstract Factory thế nào

### Abstract Factory

Tạo ra **cả họ sản phẩm liên quan**

Ví dụ:

- `WindowsButton`
- `WindowsCheckbox`

### Prototype

Tạo ra **bản sao** từ một object có sẵn.

Không phải để chọn họ sản phẩm, mà để nhân bản object.

---

## 27. Ví dụ hay: Registry của prototype

Đây là cách dùng Prototype khá chuẩn.

Ta có một nơi lưu sẵn các object mẫu. Khi cần thì lấy ra clone.

### Interface

```java
public interface Shape {
    Shape clone();
    void draw();
}
```

### Concrete Prototype

```java
public class Circle implements Shape {
    private String color;

    public Circle(String color) {
        this.color = color;
    }

    @Override
    public Shape clone() {
        return new Circle(this.color);
    }

    @Override
    public void draw() {
        System.out.println("Draw circle with color " + color);
    }
}
```

```java
public class Rectangle implements Shape {
    private String color;

    public Rectangle(String color) {
        this.color = color;
    }

    @Override
    public Shape clone() {
        return new Rectangle(this.color);
    }

    @Override
    public void draw() {
        System.out.println("Draw rectangle with color " + color);
    }
}
```

### Registry

```java
import java.util.HashMap;
import java.util.Map;

public class ShapeRegistry {
    private static final Map<String, Shape> shapes = new HashMap<>();

    static {
        shapes.put("redCircle", new Circle("Red"));
        shapes.put("blueRectangle", new Rectangle("Blue"));
    }

    public static Shape getShape(String key) {
        return shapes.get(key).clone();
    }
}
```

### Dùng

```java
public class Main {
    public static void main(String[] args) {
        Shape s1 = ShapeRegistry.getShape("redCircle");
        Shape s2 = ShapeRegistry.getShape("blueRectangle");

        s1.draw();
        s2.draw();
    }
}
```

Đây là tư duy:

- lưu sẵn các mẫu
- khi cần thì clone từ registry

Rất đúng chất Prototype.

```mermaid
flowchart TD
    R[ShapeRegistry] --> C1[redCircle prototype]
    R --> C2[blueRectangle prototype]
    U[Client] -->|getShape(key)| R
    R -->|clone()| N[New Shape instance]
```

---

## 28. Sai lầm người mới hay gặp

### a) Nghĩ clone luôn là deep copy

Không đúng. Mặc định thường chỉ là shallow copy.

### b) Clone object có list/map nhưng không clone phần tử bên trong

Dẫn tới chia sẻ dữ liệu ngoài ý muốn.

### c) Lạm dụng `Cloneable`

Trong Java, nhiều lúc copy constructor hoặc method `copy()` dễ hiểu hơn.

### d) Không phân biệt “copy object” với “dùng chung tham chiếu”

Đây là điểm cực quan trọng.

---

## 29. Phiên bản khuyên dùng cho người mới

Thay vì dùng `Cloneable`, bạn có thể viết kiểu này:

```java
public class Address {
    private String city;

    public Address(String city) {
        this.city = city;
    }

    public Address(Address other) {
        this.city = other.city;
    }

    public void setCity(String city) {
        this.city = city;
    }

    public String getCity() {
        return city;
    }
}
```

```java
public class Person {
    private String name;
    private Address address;

    public Person(String name, Address address) {
        this.name = name;
        this.address = address;
    }

    public Person(Person other) {
        this.name = other.name;
        this.address = new Address(other.address);
    }

    public Address getAddress() {
        return address;
    }
}
```

### Dùng

```java
public class Main {
    public static void main(String[] args) {
        Person p1 = new Person("Cat", new Address("Ha Noi"));
        Person p2 = new Person(p1);

        p2.getAddress().setCity("Da Nang");

        System.out.println(p1.getAddress().getCity()); // Ha Noi
        System.out.println(p2.getAddress().getCity()); // Da Nang
    }
}
```

Cách này:

- dễ hiểu
- chủ động
- tránh rắc rối của `Cloneable`

---

## 30. Cách nhớ cực ngắn

Prototype giống như:

- có một **mẫu gốc**
- photo ra nhiều bản
- chỉnh từng bản theo nhu cầu

---

## 31. Chốt 1 câu

> **Prototype dùng khi bạn muốn tạo object mới bằng cách sao chép từ một object có sẵn, thay vì khởi tạo lại từ đầu.**

---

## 32. Bảng nhớ nhanh 5 mẫu tạo object

| Mẫu | Ý tưởng chính |
| --- | --- |
| Singleton | Chỉ có 1 object duy nhất |
| Factory Method | Tạo 1 loại object linh hoạt |
| Abstract Factory | Tạo cả họ object liên quan |
| Builder | Tạo 1 object phức tạp từng bước |
| Prototype | Tạo object mới bằng cách sao chép mẫu có sẵn |

---

## So sánh nhanh để dễ hình dung

| Pattern | Tập trung vào | Khi dùng |
| --- | --- | --- |
| Builder | Xây object từ đầu theo từng bước | Object nhiều tham số, cần cấu hình dần |
| Factory Method | Chọn loại object sẽ tạo | Cần tạo các class con linh hoạt |
| Abstract Factory | Tạo cả nhóm object liên quan | Muốn nhất quán giữa nhiều sản phẩm cùng họ |
| Prototype | Sao chép object đang có | Muốn nhân bản object nhanh từ mẫu |

---

## 33. Kết luận

Prototype trong Java là mẫu thiết kế hữu ích khi bạn cần:

- nhân bản object nhanh
- tái sử dụng cấu hình có sẵn
- giảm chi phí khởi tạo object mới
- tạo nhiều object gần giống nhau

Điểm phải nhớ kỹ nhất là:

> **shallow copy và deep copy**.

Nếu nắm chắc hai khái niệm này, bạn sẽ hiểu Prototype rất vững.

Phần hợp lý tiếp theo sau Prototype là **Adapter** nếu bạn muốn chuyển sang nhóm structural patterns, hoặc có thể làm một bảng tổng hợp toàn bộ **Creational Patterns** trước.

---

## Tóm tắt siêu ngắn

```mermaid
flowchart TD
    A[Prototype] --> B[Tạo bản sao từ object có sẵn]
    B --> C{Copy kiểu gì?}
    C --> D[Shallow Copy]
    C --> E[Deep Copy]
    D --> F[Dễ chia sẻ tham chiếu]
    E --> G[Object độc lập hơn]
```
