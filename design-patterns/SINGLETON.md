# Singleton trong Java

> **Singleton** là một **mẫu thiết kế** dùng khi bạn muốn:
>
> - một lớp chỉ có **duy nhất 1 đối tượng**
> - và mọi nơi trong chương trình đều dùng chung đối tượng đó
>
> Nói đơn giản: thay vì cho tạo ra nhiều object bằng `new`, ta ép lớp đó chỉ được tạo **một lần duy nhất**.

---

## Mục lục

- [1. Singleton là gì?](#1-singleton-là-gì)
- [2. Hình dung thật dễ](#2-hình-dung-thật-dễ)
- [3. Mục đích của Singleton](#3-mục-đích-của-singleton)
- [4. Singleton hoạt động như thế nào](#4-singleton-hoạt-động-như-thế-nào)
- [5. Ví dụ cơ bản nhất](#5-ví-dụ-cơ-bản-nhất)
- [6. Giải thích từng dòng](#6-giải-thích-từng-dòng)
- [7. Các cách viết Singleton trong Java](#7-các-cách-viết-singleton-trong-java)
- [8. Vấn đề của Singleton trong thực tế](#8-vấn-đề-của-singleton-trong-thực-tế)
- [9. Khi nào nên dùng Singleton](#9-khi-nào-nên-dùng-singleton)
- [10. Khi nào không nên dùng](#10-khi-nào-không-nên-dùng)
- [11. Singleton trong Spring](#11-singleton-trong-spring)
- [12. Singleton có thể bị phá vỡ như thế nào](#12-singleton-có-thể-bị-phá-vỡ-như-thế-nào)
- [13. Cách chống các vấn đề đó](#13-cách-chống-các-vấn-đề-đó)
- [14. So sánh nhanh các cách viết](#14-so-sánh-nhanh-các-cách-viết)
- [15. Nên chọn cách nào](#15-nên-chọn-cách-nào)
- [16. Ví dụ thực tế dễ hiểu](#16-ví-dụ-thực-tế-dễ-hiểu)
- [17. Ví dụ để thấy rõ bản chất](#17-ví-dụ-để-thấy-rõ-bản-chất)
- [18. Điểm cốt lõi cần nhớ](#18-điểm-cốt-lõi-cần-nhớ)
- [19. Phiên bản khuyên dùng cho người mới](#19-phiên-bản-khuyên-dùng-cho-người-mới)
- [20. Kết luận](#20-kết-luận)

---

## 1. Singleton là gì?

**Singleton** là một **mẫu thiết kế (design pattern)** dùng khi bạn muốn:

- một lớp chỉ có **duy nhất 1 đối tượng**
- và mọi nơi trong chương trình đều dùng chung đối tượng đó

Nói đơn giản:

> Thay vì cho tạo ra nhiều object bằng `new`, ta ép lớp đó chỉ được tạo **một lần duy nhất**.

---

## 2. Hình dung thật dễ

Ví dụ một ứng dụng có lớp quản lý cấu hình:

```java
ConfigManager config1 = new ConfigManager();
ConfigManager config2 = new ConfigManager();
```

Nếu cho tạo nhiều object như vậy, mỗi object có thể giữ trạng thái khác nhau, dễ gây rối.

Với Singleton, bạn sẽ làm kiểu này:

```java
ConfigManager config1 = ConfigManager.getInstance();
ConfigManager config2 = ConfigManager.getInstance();
```

Khi đó `config1` và `config2` thực ra là **cùng một object**.

### Sơ đồ trực quan

```mermaid
flowchart LR
    A[Nhieu noi trong code] --> B[Lay instance]
    C[Module khac] --> B
    D[Service khac] --> B
    B --> E[Mot object ConfigManager]
```

---

## 3. Mục đích của Singleton

Singleton thường dùng khi đối tượng đó nên là “trung tâm dùng chung”, ví dụ:

- cấu hình hệ thống
- logger
- cache dùng chung
- kết nối hoặc quản lý tài nguyên
- bộ quản lý session, setting, thống kê

Ý tưởng là:

- chỉ tạo 1 lần
- dùng lại nhiều lần
- tránh lãng phí bộ nhớ
- tránh trạng thái bị lệch giữa nhiều object

---

## 4. Singleton hoạt động như thế nào

Một Singleton chuẩn thường có **3 phần**:

### a) Constructor là `private`

Để code bên ngoài không thể gọi `new`.

### b) Có một biến `static` giữ instance duy nhất

Biến này thuộc về lớp, không thuộc về object.

### c) Có một method `static` để lấy instance

Thường tên là `getInstance()`.

### Sơ đồ cấu trúc

```mermaid
classDiagram
    class Singleton {
        -instance : Singleton
        -Singleton()
        +getInstance() Singleton
    }
```

---

## 5. Ví dụ cơ bản nhất

```java
public class Singleton {
    private static Singleton instance;

    private Singleton() {
        // constructor private
    }

    public static Singleton getInstance() {
        if (instance == null) {
            instance = new Singleton();
        }
        return instance;
    }
}
```

### Cách dùng

```java
public class Main {
    public static void main(String[] args) {
        Singleton s1 = Singleton.getInstance();
        Singleton s2 = Singleton.getInstance();

        System.out.println(s1 == s2); // true
    }
}
```

Kết quả là `true`, vì cả hai biến cùng trỏ tới một object.

### Luồng hoạt động

```mermaid
sequenceDiagram
    participant M as Main
    participant S as Singleton

    M->>S: getInstance
    alt Chua co instance
        S->>S: Tao Singleton moi
        S-->>M: Tra ve instance
    else Da co instance
        S-->>M: Tra ve instance cu
    end

    M->>S: getInstance
    S-->>M: Tra ve cung instance
```

---

## 6. Giải thích từng dòng

### `private static Singleton instance;`

- `static`: biến thuộc về class, dùng chung cho toàn bộ chương trình
- `instance`: nơi lưu object duy nhất

### `private Singleton()`

- constructor private
- bên ngoài không thể viết `new Singleton()`

### `public static Singleton getInstance()`

- cho phép truy cập object duy nhất từ bên ngoài
- nếu chưa có thì tạo mới
- nếu có rồi thì trả lại object cũ

---

## 7. Các cách viết Singleton trong Java

Có nhiều cách, từ đơn giản đến an toàn hơn.

---

### Cách 1: Eager Initialization

Tạo object ngay khi class được nạp.

```java
public class Singleton {
    private static final Singleton instance = new Singleton();

    private Singleton() {
    }

    public static Singleton getInstance() {
        return instance;
    }
}
```

#### Ưu điểm

- đơn giản
- thread-safe trong đa số trường hợp vì class loading của Java an toàn

#### Nhược điểm

- object được tạo ngay cả khi chưa dùng tới
- có thể tốn tài nguyên nếu object nặng

#### Minh họa

```mermaid
flowchart TD
    A[Class duoc load] --> B[Tao instance ngay]
    B --> C[getInstance tra ve object co san]
```

---

### Cách 2: Lazy Initialization

Chỉ tạo khi cần dùng lần đầu.

```java
public class Singleton {
    private static Singleton instance;

    private Singleton() {
    }

    public static Singleton getInstance() {
        if (instance == null) {
            instance = new Singleton();
        }
        return instance;
    }
}
```

#### Ưu điểm

- chỉ tạo khi cần
- tiết kiệm tài nguyên hơn eager

#### Nhược điểm

- **không an toàn trong môi trường đa luồng**

Ví dụ:

- Thread A vào `getInstance()`, thấy `instance == null`
- Thread B cũng vào cùng lúc, cũng thấy `instance == null`
- cả hai cùng tạo object
- thế là không còn “single” nữa

#### Minh họa lỗi đa luồng

```mermaid
sequenceDiagram
    participant TA as Thread A
    participant TB as Thread B
    participant S as Singleton

    TA->>S: getInstance
    TB->>S: getInstance
    TA->>S: Thay instance rong
    TB->>S: Thay instance rong
    TA->>S: Tao object 1
    TB->>S: Tao object 2
```

---

### Cách 3: Thread-safe bằng `synchronized`

```java
public class Singleton {
    private static Singleton instance;

    private Singleton() {
    }

    public static synchronized Singleton getInstance() {
        if (instance == null) {
            instance = new Singleton();
        }
        return instance;
    }
}
```

#### Ưu điểm

- an toàn với đa luồng

#### Nhược điểm

- chậm hơn một chút vì mỗi lần gọi đều phải khóa method

---

### Cách 4: Double-Checked Locking

Đây là cách phổ biến hơn khi muốn vừa lazy vừa giảm chi phí `synchronized`.

```java
public class Singleton {
    private static volatile Singleton instance;

    private Singleton() {
    }

    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}
```

#### Vì sao cần `volatile`?

`volatile` giúp tránh lỗi liên quan đến việc Java/JVM tối ưu thứ tự thao tác, đảm bảo object được tạo hoàn chỉnh trước khi thread khác nhìn thấy nó.

#### Ưu điểm

- thread-safe
- chỉ khóa khi cần khởi tạo lần đầu
- hiệu năng tốt hơn `synchronized` toàn bộ method

#### Nhược điểm

- code khó hiểu hơn người mới

#### Minh họa

```mermaid
flowchart TD
    A[getInstance] --> B{Da co instance?}
    B -- Co --> C[Tra ve instance]
    B -- Chua --> D[Dong bo hoa]
    D --> E{Kiem tra lai}
    E -- Chua --> F[Tao instance]
    E -- Co --> C
    F --> C
```

---

### Cách 5: Bill Pugh Singleton

Đây là cách rất hay trong Java.

```java
public class Singleton {
    private Singleton() {
    }

    private static class Holder {
        private static final Singleton INSTANCE = new Singleton();
    }

    public static Singleton getInstance() {
        return Holder.INSTANCE;
    }
}
```

#### Vì sao cách này tốt?

- lazy initialization
- thread-safe
- không cần `synchronized`
- tận dụng cơ chế class loading của Java

Nhiều người đánh giá đây là một trong các cách đẹp và hiệu quả nhất.

#### Minh họa

```mermaid
flowchart LR
    A[getInstance] --> B[Load Holder khi can]
    B --> C[Tao Holder INSTANCE mot lan]
    C --> D[Tra ve INSTANCE]
```

---

### Cách 6: Dùng `enum`

Đây là cách cực kỳ an toàn trong Java.

```java
public enum Singleton {
    INSTANCE;

    public void doSomething() {
        System.out.println("Hello Singleton");
    }
}
```

#### Cách dùng

```java
public class Main {
    public static void main(String[] args) {
        Singleton.INSTANCE.doSomething();
    }
}
```

#### Ưu điểm rất mạnh

- thread-safe
- chống phá vỡ Singleton do serialization
- chống tạo thêm object bằng reflection tốt hơn cách thường
- code ngắn

#### Nhược điểm

- hơi khác kiểu class truyền thống
- không phù hợp nếu bạn muốn class kế thừa từ lớp khác

---

## 8. Vấn đề của Singleton trong thực tế

Singleton nghe rất tiện, nhưng không phải lúc nào cũng tốt.

### a) Global state

Singleton thường giống một biến toàn cục đội lốt object.

Hậu quả:

- nhiều nơi phụ thuộc vào nó
- khó kiểm soát trạng thái
- dễ gây lỗi “chỗ này sửa, chỗ kia hỏng”

### b) Khó test

Ví dụ class A dùng thẳng `Singleton.getInstance()` thì khi unit test, bạn khó thay thế bằng mock object.

### c) Phụ thuộc chặt

Code bị gắn cứng vào Singleton, khó mở rộng.

### d) Dễ bị lạm dụng

Nhiều người thấy tiện nên cái gì cũng biến thành Singleton, khiến thiết kế kém linh hoạt.

---

## 9. Khi nào nên dùng Singleton

Nên dùng khi:

- thực sự chỉ cần một đối tượng duy nhất
- đối tượng đó đại diện cho tài nguyên dùng chung
- trạng thái dùng chung là hợp lý
- bạn muốn kiểm soát việc khởi tạo tập trung

Ví dụ phù hợp:

- logger
- config manager
- cache manager
- registry
- service rất đơn giản, không có nhiều dependency

---

## 10. Khi nào không nên dùng

Không nên dùng khi:

- object có thể cần nhiều phiên bản khác nhau
- bạn cần unit test linh hoạt
- bạn đang dùng Spring hoặc framework có Dependency Injection
- class chứa nhiều trạng thái thay đổi liên tục
- bạn chỉ dùng nó vì “muốn gọi ở đâu cũng được”

---

## 11. Singleton trong Spring

Trong các ứng dụng Java hiện đại, đặc biệt với **Spring**, nhiều trường hợp bạn không cần tự viết Singleton, vì Spring mặc định đã quản lý bean theo kiểu singleton rồi.

Ví dụ:

```java
@Service
public class UserService {
}
```

Trong Spring, mặc định `UserService` thường là một singleton bean.

### Hình dung

```mermaid
flowchart LR
    A[Spring Container] --> B[Mot bean UserService]
    C[Controller A] --> B
    D[Controller B] --> B
    E[Service khac] --> B
```

---

## 12. Singleton có thể bị phá vỡ như thế nào

Dù bạn viết Singleton, vẫn có vài cách làm hỏng nó nếu không cẩn thận.

### a) Reflection

Reflection có thể gọi constructor private nếu cố tình mở quyền truy cập.

### b) Serialization

Nếu object được ghi ra file rồi đọc lại, có thể sinh ra object mới.

### c) Clone

Nếu class cho phép clone, có thể tạo ra bản sao.

---

## 13. Cách chống các vấn đề đó

### Chống serialization

Thêm `readResolve()`:

```java
public class Singleton implements java.io.Serializable {
    private static final Singleton instance = new Singleton();

    private Singleton() {
    }

    public static Singleton getInstance() {
        return instance;
    }

    protected Object readResolve() {
        return instance;
    }
}
```

### Chống clone

Override `clone()` để ném lỗi hoặc trả về cùng instance.

```java
@Override
protected Object clone() throws CloneNotSupportedException {
    throw new CloneNotSupportedException();
}
```

### Chống reflection

Có thể kiểm tra trong constructor:

```java
public class Singleton {
    private static boolean created = false;

    private Singleton() {
        if (created) {
            throw new RuntimeException("Singleton already created");
        }
        created = true;
    }
}
```

Nhưng cách này vẫn không “vững” bằng `enum`.

---

## 14. So sánh nhanh các cách viết

| Cách | Lazy | Thread-safe | Dễ hiểu | Ghi chú |
|---|---|---|---|---|
| Eager Initialization | Không | Có | Dễ | Tạo ngay khi load class |
| Lazy Initialization | Có | Không | Dễ | Không dùng nếu có đa luồng |
| `synchronized` method | Có | Có | Khá dễ | Chậm hơn vì khóa mỗi lần gọi |
| Double-Checked Locking | Có | Có | Khó hơn | Cần `volatile` |
| Bill Pugh Holder | Có | Có | Khá dễ | Rất đáng dùng |
| `enum` | Có kiểu khởi tạo đặc biệt | Có | Rất dễ dùng | Mạnh về serialization/reflection |

### Tóm tắt trực quan

```mermaid
flowchart TD
    A[Chon Singleton] --> B{Uu tien dieu gi}
    B -->|Don gian| C[Eager]
    B -->|Lazy va an toan| D[Holder Pattern]
    B -->|Chong loi tot nhat| E[Enum]
    B -->|Hieu sau da luong| F[Double Checked Locking]
```

---

## 15. Nên chọn cách nào

Trong thực tế:

- muốn đơn giản: **Eager Initialization**
- muốn lazy + đẹp + thread-safe: **Holder pattern**
- muốn chống serialization/reflection tốt nhất: **enum**
- không nên dùng lazy đơn giản trong code đa luồng

### Lời khuyên phổ biến

- Java thuần: ưu tiên **Holder pattern** hoặc **enum**
- Java Spring: thường để **Spring quản lý bean**, không tự viết Singleton thủ công

---

## 16. Ví dụ thực tế dễ hiểu

### Ví dụ Logger Singleton

```java
public class Logger {
    private Logger() {
    }

    private static class Holder {
        private static final Logger INSTANCE = new Logger();
    }

    public static Logger getInstance() {
        return Holder.INSTANCE;
    }

    public void log(String message) {
        System.out.println("[LOG] " + message);
    }
}
```

### Dùng

```java
public class Main {
    public static void main(String[] args) {
        Logger logger1 = Logger.getInstance();
        Logger logger2 = Logger.getInstance();

        logger1.log("Xin chao");
        System.out.println(logger1 == logger2); // true
    }
}
```

---

## 17. Ví dụ để thấy rõ bản chất

```java
class President {
    private static final President instance = new President();

    private President() {
    }

    public static President getInstance() {
        return instance;
    }
}
```

Ý tưởng:

- một quốc gia chỉ có một tổng thống tại một thời điểm
- mọi nơi cần thông tin tổng thống thì đều tham chiếu cùng một đối tượng

Đây chỉ là ví dụ minh họa cho tư duy “một thực thể duy nhất”.

---

## 18. Điểm cốt lõi cần nhớ

Singleton =

- **constructor private**
- **biến static giữ instance**
- **method static trả về instance duy nhất**

### Mục tiêu

- chỉ có 1 object
- dùng chung toàn hệ thống

### Công thức ghi nhớ nhanh

```mermaid
flowchart LR
    A[Private constructor] --> D[Singleton]
    B[Static instance] --> D
    C[Static getInstance] --> D
```

---

## 19. Phiên bản khuyên dùng cho người mới

### Dùng Holder pattern

```java
public class AppConfig {
    private AppConfig() {
    }

    private static class Holder {
        private static final AppConfig INSTANCE = new AppConfig();
    }

    public static AppConfig getInstance() {
        return Holder.INSTANCE;
    }

    public String getAppName() {
        return "My App";
    }
}
```

### Dùng

```java
public class Main {
    public static void main(String[] args) {
        AppConfig config = AppConfig.getInstance();
        System.out.println(config.getAppName());
    }
}
```

### Vì sao nên học cách này trước?

- dễ hiểu hơn Double-Checked Locking
- lazy
- thread-safe
- code sạch
- rất gần với cách dùng thực tế

---

## 20. Kết luận

Singleton trong Java là cách đảm bảo một lớp chỉ có **một đối tượng duy nhất** và cung cấp một điểm truy cập chung tới đối tượng đó.

Nó hữu ích khi:

- cần chia sẻ cùng một tài nguyên
- muốn quản lý tập trung

Nhưng cũng cần cẩn thận vì:

- dễ làm code khó test
- dễ tạo phụ thuộc toàn cục
- không nên lạm dụng

Trong Java hiện đại, lựa chọn tốt thường là:

- **Holder pattern**
- hoặc **enum**
- còn nếu dùng Spring thì thường để framework quản lý

---

## Ghi nhớ siêu ngắn

> Singleton = **1 class → 1 object dùng chung toàn hệ thống**.

---

## File này có gì được bổ sung thêm so với bản giải thích ban đầu?

- Giữ lại **đầy đủ toàn bộ nội dung** đã giải thích
- Sắp xếp lại bằng **mục lục** để dễ đọc
- Thêm **Mermaid diagrams** đã tối ưu cú pháp để render ổn định hơn trên GitHub
- Thêm **bảng so sánh** giữa các cách cài đặt
- Trình bày lại theo kiểu README để tiện học, chia sẻ hoặc đưa lên GitHub
