# Builder Pattern trong Java

Builder trong Java là mẫu thiết kế dùng để **tạo object từng bước một**, đặc biệt hữu ích khi object:

- có nhiều thuộc tính
- có nhiều tham số tùy chọn
- constructor quá dài, khó đọc
- dễ truyền nhầm thứ tự tham số

Nói ngắn gọn:

**Builder giúp tạo object rõ ràng, dễ đọc, ít lỗi hơn.**

---

# 1. Vấn đề trước khi có Builder

Giả sử có lớp `User`:

```java
public class User {
    private String name;
    private int age;
    private String email;
    private String phone;
    private String address;

    public User(String name, int age, String email, String phone, String address) {
        this.name = name;
        this.age = age;
        this.email = email;
        this.phone = phone;
        this.address = address;
    }
}
```

Tạo object kiểu này:

```java
User user = new User("Cat", 25, "cat@gmail.com", "0123456789", "Ha Noi");
```

Thoạt nhìn thì vẫn ổn. Nhưng nếu class có 8, 10, 12 field thì sao?

```java
User user = new User("Cat", 25, "cat@gmail.com", "0123456789", "Ha Noi", true, "admin", "avatar.png");
```

Lúc này bắt đầu có vấn đề:

- khó nhớ thứ tự tham số
- khó đọc
- dễ truyền nhầm
- khó biết tham số nào là bắt buộc, tham số nào là tùy chọn

Đây gọi là tình trạng kiểu **telescoping constructor** hoặc constructor quá tải.

---

# 2. Builder giải quyết gì

Builder cho phép viết kiểu này:

```java
User user = new User.Builder()
        .name("Cat")
        .age(25)
        .email("cat@gmail.com")
        .phone("0123456789")
        .address("Ha Noi")
        .build();
```

Nhìn vào là hiểu ngay:

- đang set `name`
- đang set `age`
- đang set `email`

Không cần nhớ thứ tự.

---

# 3. Ý tưởng cốt lõi của Builder

Thay vì nhồi hết dữ liệu vào constructor một lần, ta:

- tạo một đối tượng builder
- set từng thuộc tính từng bước
- cuối cùng gọi `build()` để tạo object hoàn chỉnh

Builder giống như việc lắp ráp một món đồ:

- gắn từng bộ phận
- kiểm tra đủ chưa
- xong mới hoàn thiện sản phẩm

---

# 4. Sơ đồ tổng quan Builder

```mermaid
classDiagram
    class User {
        -String name
        -int age
        -String email
        -String phone
        -String address
        -User(Builder builder)
    }

    class Builder {
        -String name
        -int age
        -String email
        -String phone
        -String address
        +name(String) Builder
        +age(int) Builder
        +email(String) Builder
        +phone(String) Builder
        +address(String) Builder
        +build() User
    }

    User <-- Builder : creates
```

---

# 5. Ví dụ cơ bản, dễ hiểu

## Cách viết lớp `User` với Builder

```java
public class User {
    private String name;
    private int age;
    private String email;
    private String phone;
    private String address;

    private User(Builder builder) {
        this.name = builder.name;
        this.age = builder.age;
        this.email = builder.email;
        this.phone = builder.phone;
        this.address = builder.address;
    }

    public static class Builder {
        private String name;
        private int age;
        private String email;
        private String phone;
        private String address;

        public Builder name(String name) {
            this.name = name;
            return this;
        }

        public Builder age(int age) {
            this.age = age;
            return this;
        }

        public Builder email(String email) {
            this.email = email;
            return this;
        }

        public Builder phone(String phone) {
            this.phone = phone;
            return this;
        }

        public Builder address(String address) {
            this.address = address;
            return this;
        }

        public User build() {
            return new User(this);
        }
    }
}
```

---

## Cách dùng

```java
public class Main {
    public static void main(String[] args) {
        User user = new User.Builder()
                .name("Cat")
                .age(25)
                .email("cat@gmail.com")
                .phone("0123456789")
                .address("Ha Noi")
                .build();
    }
}
```

---

# 6. Luồng hoạt động của Builder

```mermaid
flowchart LR
    A[Khởi tạo Builder] --> B[Set name]
    B --> C[Set age]
    C --> D[Set email]
    D --> E[Set phone/address nếu cần]
    E --> F[build()]
    F --> G[Tạo User hoàn chỉnh]
```

---

# 7. Giải thích cách hoạt động

## `private User(Builder builder)`

Constructor của `User` nhận builder để lấy dữ liệu từ builder sang object thật.

## `public static class Builder`

Đây là class dùng để xây object.

## Các method như:

```java
public Builder name(String name) {
    this.name = name;
    return this;
}
```

`return this` giúp gọi nối tiếp:

```java
new User.Builder().name("Cat").age(25).email("a@gmail.com")
```

Cách này gọi là **method chaining**.

## `build()`

Đây là bước cuối cùng để tạo object hoàn chỉnh.

---

# 8. Output minh họa dễ hình dung

Ví dụ thêm `toString()` vào `User`:

```java
@Override
public String toString() {
    return "User{name='" + name + "', age=" + age + ", email='" + email +
           "', phone='" + phone + "', address='" + address + "'}";
}
```

Code chạy:

```java
public class Main {
    public static void main(String[] args) {
        User user = new User.Builder()
                .name("Cat")
                .age(25)
                .email("cat@gmail.com")
                .phone("0123456789")
                .address("Ha Noi")
                .build();

        System.out.println(user);
    }
}
```

Output:

```text
User{name='Cat', age=25, email='cat@gmail.com', phone='0123456789', address='Ha Noi'}
```

Nhờ vậy bạn thấy rõ: Builder gom dữ liệu từng bước, rồi `build()` sinh ra object hoàn chỉnh.

---

# 9. Lợi ích lớn nhất của Builder

## a) Code dễ đọc hơn

So sánh:

### Constructor dài:

```java
User user = new User("Cat", 25, "cat@gmail.com", "0123", "Ha Noi");
```

### Builder:

```java
User user = new User.Builder()
        .name("Cat")
        .age(25)
        .email("cat@gmail.com")
        .phone("0123")
        .address("Ha Noi")
        .build();
```

Builder rõ ràng hơn rất nhiều.

---

## b) Không cần nhớ thứ tự tham số

Với constructor, chỉ cần đảo nhầm là lỗi logic.

Ví dụ:

```java
new User("Cat", 25, "0123", "cat@gmail.com", "Ha Noi");
```

Có thể vẫn compile được nếu kiểu dữ liệu giống nhau, nhưng sai ý nghĩa.

Builder thì khó nhầm hơn vì có tên method rõ ràng.

---

## c) Hỗ trợ tham số tùy chọn rất tốt

Ví dụ không cần `phone`:

```java
User user = new User.Builder()
        .name("Cat")
        .email("cat@gmail.com")
        .build();
```

Rất tự nhiên.

---

## d) Dễ thêm validate trước khi build

Ví dụ kiểm tra `name` không được rỗng.

```java
public User build() {
    if (name == null || name.isEmpty()) {
        throw new IllegalStateException("Name is required");
    }
    return new User(this);
}
```

---

## e) Rất phù hợp với immutable object

Builder thường đi cùng object bất biến.

---

# 10. Builder rất hợp với immutable object

Immutable object là object mà sau khi tạo xong thì **không thể sửa nữa**.

Ví dụ:

```java
public class User {
    private final String name;
    private final int age;
    private final String email;

    private User(Builder builder) {
        this.name = builder.name;
        this.age = builder.age;
        this.email = builder.email;
    }

    public static class Builder {
        private String name;
        private int age;
        private String email;

        public Builder name(String name) {
            this.name = name;
            return this;
        }

        public Builder age(int age) {
            this.age = age;
            return this;
        }

        public Builder email(String email) {
            this.email = email;
            return this;
        }

        public User build() {
            return new User(this);
        }
    }
}
```

Ở đây:

- field là `final`
- không có setter
- sau khi tạo xong thì không đổi được

Đây là cách viết rất đẹp và an toàn.

---

# 11. Ví dụ thực tế hơn: Pizza

Giả sử pizza có:

- size
- cheese
- pepperoni
- mushroom
- olive

Ta không muốn constructor kiểu:

```java
Pizza p = new Pizza("Large", true, false, true, false);
```

Khó đọc.

Dùng Builder:

```java
Pizza pizza = new Pizza.Builder()
        .size("Large")
        .cheese(true)
        .mushroom(true)
        .build();
```

Rõ hơn rất nhiều.

---

## Code ví dụ

```java
public class Pizza {
    private String size;
    private boolean cheese;
    private boolean pepperoni;
    private boolean mushroom;
    private boolean olive;

    private Pizza(Builder builder) {
        this.size = builder.size;
        this.cheese = builder.cheese;
        this.pepperoni = builder.pepperoni;
        this.mushroom = builder.mushroom;
        this.olive = builder.olive;
    }

    public static class Builder {
        private String size;
        private boolean cheese;
        private boolean pepperoni;
        private boolean mushroom;
        private boolean olive;

        public Builder size(String size) {
            this.size = size;
            return this;
        }

        public Builder cheese(boolean cheese) {
            this.cheese = cheese;
            return this;
        }

        public Builder pepperoni(boolean pepperoni) {
            this.pepperoni = pepperoni;
            return this;
        }

        public Builder mushroom(boolean mushroom) {
            this.mushroom = mushroom;
            return this;
        }

        public Builder olive(boolean olive) {
            this.olive = olive;
            return this;
        }

        public Pizza build() {
            return new Pizza(this);
        }
    }
}
```

---

# 12. Output minh họa với Pizza

Ví dụ thêm `toString()`:

```java
@Override
public String toString() {
    return "Pizza{size='" + size + "', cheese=" + cheese +
           ", pepperoni=" + pepperoni + ", mushroom=" + mushroom +
           ", olive=" + olive + "}";
}
```

Code chạy:

```java
public class Main {
    public static void main(String[] args) {
        Pizza pizza = new Pizza.Builder()
                .size("Large")
                .cheese(true)
                .mushroom(true)
                .build();

        System.out.println(pizza);
    }
}
```

Output:

```text
Pizza{size='Large', cheese=true, pepperoni=false, mushroom=true, olive=false}
```

Bạn thấy rõ các option nào được bật, option nào không.

---

# 13. Builder chuẩn GoF và Builder kiểu phổ biến trong Java hiện đại

Có 2 cách hiểu về Builder.

## Cách 1: Builder theo GoF

Mẫu thiết kế gốc tập trung vào việc:

- xây một object phức tạp theo từng bước
- cùng một quy trình build nhưng có thể tạo ra biểu diễn khác nhau

Ví dụ:

- xây nhà
- lắp xe
- tạo tài liệu HTML / PDF / Text từ cùng dữ liệu

## Cách 2: Builder kiểu Java hiện đại

Thường dùng để giải quyết vấn đề:

- constructor quá nhiều tham số
- tạo immutable object đẹp hơn

Trong Java thực tế, khi nói “Builder”, nhiều người đang nói tới kiểu thứ 2.

---

# 14. Builder kiểu GoF dễ hiểu

Ví dụ xây nhà.

Có các bước:

- xây tường
- xây mái
- lắp cửa
- sơn nhà

Nhưng có thể tạo ra:

- nhà gỗ
- nhà bê tông

## Builder interface

```java
public interface HouseBuilder {
    void buildWalls();
    void buildRoof();
    void buildDoors();
    House getResult();
}
```

## Concrete Builder

```java
public class WoodenHouseBuilder implements HouseBuilder {
    private House house = new House();

    @Override
    public void buildWalls() {
        house.setWalls("Wooden Walls");
    }

    @Override
    public void buildRoof() {
        house.setRoof("Wooden Roof");
    }

    @Override
    public void buildDoors() {
        house.setDoors("Wooden Doors");
    }

    @Override
    public House getResult() {
        return house;
    }
}
```

## Director

```java
public class HouseDirector {
    public void construct(HouseBuilder builder) {
        builder.buildWalls();
        builder.buildRoof();
        builder.buildDoors();
    }
}
```

## Dùng

```java
public class Main {
    public static void main(String[] args) {
        HouseBuilder builder = new WoodenHouseBuilder();
        HouseDirector director = new HouseDirector();

        director.construct(builder);

        House house = builder.getResult();
    }
}
```

---

# 15. Sơ đồ Builder chuẩn GoF

```mermaid
classDiagram
    class Director {
        +construct(builder)
    }

    class HouseBuilder {
        <<interface>>
        +buildWalls()
        +buildRoof()
        +buildDoors()
        +getResult()
    }

    class WoodenHouseBuilder {
        +buildWalls()
        +buildRoof()
        +buildDoors()
        +getResult()
    }

    class House

    Director --> HouseBuilder
    HouseBuilder <|.. WoodenHouseBuilder
    WoodenHouseBuilder --> House
```

---

# 16. `Director` là gì

Trong Builder chuẩn, `Director` là class điều khiển thứ tự build.

Nó nói:

- làm bước 1
- bước 2
- bước 3

Còn `Builder` thực hiện chi tiết từng bước.

Nói đơn giản:

- `Director` = người chỉ huy
- `Builder` = người thi công

Trong Java đời thường, nhiều code Builder không cần `Director`.

---

# 17. Khi nào nên dùng Builder

Builder rất hợp khi:

- object có nhiều thuộc tính
- có nhiều tham số tùy chọn
- constructor quá dài
- muốn code dễ đọc
- muốn tạo immutable object
- cần quá trình build từng bước

---

# 18. Khi nào không cần Builder

Không nên dùng nếu:

- object rất đơn giản, chỉ có 2–3 field
- constructor đã rõ ràng
- thêm Builder làm code dài không cần thiết

Ví dụ:

```java
Point p = new Point(10, 20);
```

Trường hợp này không cần Builder.

---

# 19. So sánh Builder với Factory Method

Hai mẫu này dễ bị nhầm vì đều tạo object.

## Factory Method

Tập trung vào:

- **tạo loại object nào**

Ví dụ:

- tạo `Dog`
- tạo `Cat`

## Builder

Tập trung vào:

- **tạo object từng bước như thế nào**

Ví dụ:

- tạo `User` với name, age, email, address...
- tạo `Pizza` với topping khác nhau

### Tóm gọn:

- Factory Method: chọn **loại sản phẩm**
- Builder: lắp ráp **chi tiết sản phẩm**

---

# 20. So sánh Builder với Abstract Factory

## Abstract Factory

Tạo ra **cả họ object liên quan**

Ví dụ:

- `WindowsButton`
- `WindowsCheckbox`

## Builder

Tạo ra **một object phức tạp** từng bước

Ví dụ:

- một `User`
- một `Pizza`
- một `House`

---

# 21. So sánh Builder với constructor thường

## Constructor thường

```java
User user = new User("Cat", 25, "cat@gmail.com", "0123", "Ha Noi");
```

## Builder

```java
User user = new User.Builder()
        .name("Cat")
        .age(25)
        .email("cat@gmail.com")
        .phone("0123")
        .address("Ha Noi")
        .build();
```

Builder thắng ở:

- dễ đọc
- ít nhầm
- dễ thêm field mới
- hỗ trợ optional field tốt hơn

---

# 22. Một ví dụ rất thực tế: `StringBuilder`

Trong Java, `StringBuilder` không phải là Builder pattern theo nghĩa textbook đầy đủ, nhưng cái tên giúp bạn dễ hình dung ý tưởng “xây dần”.

```java
StringBuilder sb = new StringBuilder();
sb.append("Hello");
sb.append(" ");
sb.append("World");

System.out.println(sb.toString());
```

Bạn xây chuỗi từng bước, rồi lấy kết quả cuối cùng.

Tinh thần khá giống Builder.

Output:

```text
Hello World
```

---

# 23. Builder với Lombok

Trong Java hiện đại, nếu dùng Lombok, có thể viết Builder rất gọn:

```java
import lombok.Builder;
import lombok.ToString;

@Builder
@ToString
public class User {
    private String name;
    private int age;
    private String email;
}
```

Dùng:

```java
User user = User.builder()
        .name("Cat")
        .age(25)
        .email("cat@gmail.com")
        .build();
```

Đây là cách rất phổ biến trong project thực tế.

Output minh họa nếu có `@ToString`:

```text
User(name=Cat, age=25, email=cat@gmail.com)
```

---

# 24. Sai lầm người mới hay gặp

## a) Dùng Builder cho class quá đơn giản

Làm code dài hơn lợi ích nhận được.

## b) Quên validate trong `build()`

Dẫn tới object tạo ra không hợp lệ.

## c) Builder nhưng object vẫn đầy setter

Lúc này mất bớt ý nghĩa rõ ràng và an toàn.

## d) Không phân biệt Builder với Factory

Builder là lắp ráp chi tiết, Factory là tạo object theo loại/cách chọn.

---

# 25. Một phiên bản Builder “đẹp” nên có

Ví dụ:

- field bắt buộc được truyền vào Builder constructor
- field tùy chọn set bằng method
- validate trong `build()`
- object bất biến

## Ví dụ

```java
public class User {
    private final String name;
    private final String email;
    private final int age;
    private final String phone;

    private User(Builder builder) {
        this.name = builder.name;
        this.email = builder.email;
        this.age = builder.age;
        this.phone = builder.phone;
    }

    public static class Builder {
        private final String name;
        private final String email;
        private int age;
        private String phone;

        public Builder(String name, String email) {
            this.name = name;
            this.email = email;
        }

        public Builder age(int age) {
            this.age = age;
            return this;
        }

        public Builder phone(String phone) {
            this.phone = phone;
            return this;
        }

        public User build() {
            if (name == null || name.isEmpty()) {
                throw new IllegalStateException("Name is required");
            }
            if (email == null || email.isEmpty()) {
                throw new IllegalStateException("Email is required");
            }
            return new User(this);
        }
    }
}
```

## Dùng

```java
User user = new User.Builder("Cat", "cat@gmail.com")
        .age(25)
        .phone("0123456789")
        .build();
```

Cách này rất thực tế vì:

- dữ liệu bắt buộc thì bắt buộc thật
- dữ liệu tùy chọn thì thêm sau

---

# 26. Ưu điểm và nhược điểm tổng hợp

## Ưu điểm

- dễ đọc
- dễ bảo trì
- ít nhầm thứ tự tham số
- hỗ trợ optional field tốt
- hợp với immutable object
- dễ validate

## Nhược điểm

- phải viết thêm code
- nhiều class hoặc nested class hơn
- hơi dư thừa với object đơn giản

---

# 27. Cách nhớ cực ngắn

Builder giống như **đặt món theo option**:

- size lớn hay nhỏ
- thêm phô mai hay không
- thêm nấm hay không

Bạn chọn từng phần, cuối cùng bấm `build()` để ra sản phẩm hoàn chỉnh.

---

# 28. Chốt 1 câu

**Builder dùng khi object phức tạp, nhiều tham số, và bạn muốn tạo nó từng bước một cho rõ ràng, an toàn, dễ đọc.**

---

# 29. Bảng nhớ nhanh 4 mẫu bạn vừa học

| Mẫu | Ý tưởng chính |
| --- | --- |
| Singleton | Chỉ có 1 object duy nhất |
| Factory Method | Tạo 1 loại object linh hoạt |
| Abstract Factory | Tạo cả họ object liên quan |
| Builder | Tạo 1 object phức tạp từng bước |

---

# 30. Kết luận

Builder trong Java là mẫu thiết kế rất hữu ích khi bạn cần tạo object có nhiều thuộc tính hoặc nhiều cấu hình khác nhau. Nó giúp code:

- sạch hơn
- dễ đọc hơn
- ít lỗi hơn
- phù hợp với immutable object

Trong thực tế Java, Builder là một trong những mẫu được dùng rất nhiều, đặc biệt với:

- DTO
- request object
- config object
- entity phức tạp
- object có nhiều optional field

Phần hợp lý tiếp theo sau Builder là **Prototype**, vì nó cũng thuộc nhóm tạo object.
