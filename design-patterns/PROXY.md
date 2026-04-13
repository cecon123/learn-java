# Proxy Pattern trong Java

Proxy trong Java là mẫu thiết kế dùng để **đứng ra đại diện cho một object khác**, và **kiểm soát việc truy cập** đến object thật đó.

Nói thật dễ hiểu:

> **Proxy = “người đại diện / người gác cổng”.**

Client không làm việc trực tiếp với object thật, mà đi qua proxy trước.

---

## Mục lục

- [1. Ý tưởng cốt lõi](#1-ý-tưởng-cốt-lõi)
  - [Sơ đồ ý tưởng](#sơ-đồ-ý-tưởng)
- [2. Hình dung đời thường](#2-hình-dung-đời-thường)
  - [Minh họa đời thường](#minh-họa-đời-thường)
- [3. Khi nào cần Proxy](#3-khi-nào-cần-proxy)
- [4. Các thành phần chính của Proxy](#4-các-thành-phần-chính-của-proxy)
  - [a) Subject](#a-subject)
  - [b) RealSubject](#b-realsubject)
  - [c) Proxy](#c-proxy)
  - [Sơ đồ cấu trúc](#sơ-đồ-cấu-trúc)
- [5. Ví dụ cơ bản nhất](#5-ví-dụ-cơ-bản-nhất)
  - [Subject](#subject)
  - [RealSubject](#realsubject)
  - [Proxy](#proxy)
  - [Client dùng](#client-dùng)
- [6. Điều gì xảy ra ở đây](#6-điều-gì-xảy-ra-ở-đây)
  - [Luồng hoạt động của Virtual Proxy](#luồng-hoạt-động-của-virtual-proxy)
- [7. Proxy khác gì với gọi object thật trực tiếp](#7-proxy-khác-gì-với-gọi-object-thật-trực-tiếp)
  - [Không dùng Proxy](#không-dùng-proxy)
  - [Dùng Proxy](#dùng-proxy)
- [8. Lợi ích của Proxy trong ví dụ này](#8-lợi-ích-của-proxy-trong-ví-dụ-này)
- [9. Các loại Proxy phổ biến](#9-các-loại-proxy-phổ-biến)
  - [Bản đồ nhanh các loại Proxy](#bản-đồ-nhanh-các-loại-proxy)
- [10. Virtual Proxy](#10-virtual-proxy)
  - [Mục đích](#mục-đích)
  - [Dùng khi](#dùng-khi)
- [11. Protection Proxy](#11-protection-proxy)
  - [Ví dụ Protection Proxy](#ví-dụ-protection-proxy)
    - [Subject](#subject)
    - [RealSubject](#realsubject)
    - [Proxy](#proxy)
    - [Dùng](#dùng)
  - [Luồng kiểm tra quyền](#luồng-kiểm-tra-quyền)
- [12. Điều hay ở Protection Proxy](#12-điều-hay-ở-protection-proxy)
- [13. Remote Proxy](#13-remote-proxy)
  - [Hình dung dễ hiểu](#hình-dung-dễ-hiểu)
  - [Luồng Remote Proxy](#luồng-remote-proxy)
- [14. Smart Proxy / Caching Proxy](#14-smart-proxy-caching-proxy)
- [15. Ví dụ caching proxy đơn giản](#15-ví-dụ-caching-proxy-đơn-giản)
  - [Subject](#subject)
  - [RealSubject](#realsubject)
  - [Proxy](#proxy)
  - [Dùng](#dùng)
  - [Luồng cache](#luồng-cache)
- [16. Điều quan trọng của Proxy](#16-điều-quan-trọng-của-proxy)
- [17. Proxy khác Decorator thế nào](#17-proxy-khác-decorator-thế-nào)
  - [Proxy](#proxy)
  - [Decorator](#decorator)
    - [Ví dụ Proxy](#ví-dụ-proxy)
    - [Ví dụ Decorator](#ví-dụ-decorator)
  - [Tóm gọn](#tóm-gọn)
- [18. Proxy khác Adapter thế nào](#18-proxy-khác-adapter-thế-nào)
  - [Adapter](#adapter)
  - [Proxy](#proxy)
  - [Tóm gọn](#tóm-gọn)
- [19. Proxy khác Facade thế nào](#19-proxy-khác-facade-thế-nào)
  - [Facade](#facade)
  - [Proxy](#proxy)
  - [Tóm gọn](#tóm-gọn)
- [20. Proxy khác Bridge thế nào](#20-proxy-khác-bridge-thế-nào)
  - [Bridge](#bridge)
  - [Proxy](#proxy)
  - [Tóm gọn](#tóm-gọn)
- [21. Khi nào nên dùng Proxy](#21-khi-nào-nên-dùng-proxy)
- [22. Khi nào không nên dùng](#22-khi-nào-không-nên-dùng)
- [23. Ví dụ rất thực tế trong Java / Spring](#23-ví-dụ-rất-thực-tế-trong-java-spring)
  - [Minh họa trong Spring](#minh-họa-trong-spring)
- [24. Ví dụ mẫu code ngắn gọn dễ nhớ](#24-ví-dụ-mẫu-code-ngắn-gọn-dễ-nhớ)
- [25. Công thức nhớ 1 câu](#25-công-thức-nhớ-1-câu)
- [26. Chốt cực ngắn](#26-chốt-cực-ngắn)
- [27. Bảng nhớ nhanh đến hiện tại](#27-bảng-nhớ-nhanh-đến-hiện-tại)
- [28. Kết luận](#28-kết-luận)
- [Tóm tắt siêu nhanh](#tóm-tắt-siêu-nhanh)

## 1. Ý tưởng cốt lõi

Giả sử bạn có một object thật rất mạnh nhưng:

- tạo nó tốn tài nguyên
- cần kiểm tra quyền trước khi dùng
- nằm ở máy khác
- cần ghi log mỗi lần truy cập
- cần cache

Thay vì để client gọi thẳng object thật, ta cho client gọi **Proxy**.

Proxy sẽ quyết định:

- có cho gọi tiếp không
- khi nào mới tạo object thật
- có cần log không
- có cần cache không

### Sơ đồ ý tưởng

```mermaid
flowchart LR
    C[Client] --> P[Proxy]
    P --> D{Kiểm soát truy cập?}
    D -->|Cho phép| R[RealSubject]
    D -->|Từ chối| X[Chặn truy cập]
    P -.-> L[Log / Cache / Lazy Init / Security]
```

---

## 2. Hình dung đời thường

Ví dụ dễ hiểu nhất:

- bạn muốn gặp giám đốc
- nhưng không vào gặp trực tiếp
- bạn phải qua lễ tân hoặc trợ lý

Người trợ lý có thể:

- kiểm tra bạn là ai
- xem có lịch hẹn không
- rồi mới cho gặp giám đốc

Trong ví dụ này:

- **RealSubject** = giám đốc
- **Proxy** = trợ lý / lễ tân
- **Client** = bạn

### Minh họa đời thường

```mermaid
flowchart LR
    You[Client / Bạn] --> Assistant[Proxy / Trợ lý lễ tân]
    Assistant --> Check{Có lịch hẹn / đủ quyền?}
    Check -->|Có| Director[RealSubject / Giám đốc]
    Check -->|Không| Reject[Từ chối hoặc chờ]
```

---

## 3. Khi nào cần Proxy

Dùng khi bạn muốn:

- kiểm soát truy cập
- trì hoãn việc tạo object thật
- đại diện cho object ở xa
- thêm log, cache, bảo vệ
- che giấu việc object thật rất nặng hoặc rất đặc biệt

---

## 4. Các thành phần chính của Proxy

Proxy pattern thường có:

### a) Subject

Interface chung mà cả proxy và object thật cùng implement.

### b) RealSubject

Object thật thực hiện công việc chính.

### c) Proxy

Lớp đại diện, cùng interface với `RealSubject`, nhưng có thêm logic kiểm soát.

### Sơ đồ cấu trúc

```mermaid
classDiagram
    class Subject {
        <<interface>>
        +request()
    }

    class RealSubject {
        +request()
    }

    class Proxy {
        -realSubject: RealSubject
        +request()
    }

    Subject <|.. RealSubject
    Subject <|.. Proxy
    Proxy --> RealSubject : delegates
```

---

## 5. Ví dụ cơ bản nhất

Giả sử ta có hệ thống xem ảnh.

Ảnh độ phân giải cao rất nặng, load lên khá tốn tài nguyên.

Ta không muốn load ngay từ đầu, mà chỉ load khi thực sự cần hiển thị.

### Subject

```java
public interface Image {
    void display();
}
```

### RealSubject

```java
public class RealImage implements Image {
    private String fileName;

    public RealImage(String fileName) {
        this.fileName = fileName;
        loadFromDisk();
    }

    private void loadFromDisk() {
        System.out.println("Loading image from disk: " + fileName);
    }

    @Override
    public void display() {
        System.out.println("Displaying image: " + fileName);
    }
}
```

`RealImage` sẽ load ảnh ngay khi được tạo.

### Proxy

```java
public class ProxyImage implements Image {
    private RealImage realImage;
    private String fileName;

    public ProxyImage(String fileName) {
        this.fileName = fileName;
    }

    @Override
    public void display() {
        if (realImage == null) {
            realImage = new RealImage(fileName);
        }
        realImage.display();
    }
}
```

### Client dùng

```java
public class Main {
    public static void main(String[] args) {
        Image image = new ProxyImage("photo.jpg");

        System.out.println("Image chua duoc load");
        image.display();

        System.out.println("Hien thi lan 2");
        image.display();
    }
}
```

---

## 6. Điều gì xảy ra ở đây

Lần đầu gọi:

```java
image.display();
```

Proxy thấy `realImage == null`, nên mới tạo object thật:

```java
realImage = new RealImage(fileName);
```

Lần sau gọi lại:

- không cần load lại nữa
- chỉ hiển thị thôi

Đây là kiểu proxy rất phổ biến: **Virtual Proxy**.

### Luồng hoạt động của Virtual Proxy

```mermaid
sequenceDiagram
    participant C as Client
    participant P as ProxyImage
    participant R as RealImage

    C->>P: display()
    alt realImage == null
        P->>R: new RealImage(fileName)
        R-->>R: loadFromDisk()
    end
    P->>R: display()
    R-->>C: hiển thị ảnh

    C->>P: display() lần 2
    P->>R: display()
    R-->>C: hiển thị ảnh
```

---

## 7. Proxy khác gì với gọi object thật trực tiếp

### Không dùng Proxy

```java
Image image = new RealImage("photo.jpg");
image.display();
```

Ảnh sẽ bị load ngay lúc tạo object.

### Dùng Proxy

```java
Image image = new ProxyImage("photo.jpg");
```

Chưa load gì cả.

Chỉ khi thật sự gọi `display()` thì mới load.

---

## 8. Lợi ích của Proxy trong ví dụ này

- tiết kiệm tài nguyên
- trì hoãn khởi tạo object nặng
- tăng hiệu quả chương trình
- client vẫn dùng cùng interface `Image`

---

## 9. Các loại Proxy phổ biến

Trong thực tế có mấy loại rất hay gặp:

- **Virtual Proxy**
- **Protection Proxy**
- **Remote Proxy**
- **Caching Proxy / Smart Proxy**

### Bản đồ nhanh các loại Proxy

```mermaid
mindmap
  root((Proxy))
    Virtual Proxy
      Lazy loading
      Trì hoãn khởi tạo
    Protection Proxy
      Kiểm tra quyền
      Access control
    Remote Proxy
      Gọi qua mạng
      Object ở server khác
    Smart/Caching Proxy
      Cache
      Log
      Monitoring
      Resource management
```

---

## 10. Virtual Proxy

Đây là loại vừa ví dụ xong.

### Mục đích

- trì hoãn tạo object thật đến lúc cần

### Dùng khi

- object nặng
- load chậm
- tốn RAM / tài nguyên

Ví dụ:

- ảnh lớn
- tài liệu lớn
- video
- kết nối database / phần cứng nặng

---

## 11. Protection Proxy

Loại này dùng để **kiểm tra quyền truy cập**.

Ví dụ:

- chỉ admin mới được xóa dữ liệu
- chỉ user có quyền mới xem file bí mật

### Ví dụ Protection Proxy

#### Subject

```java
public interface Document {
    void open();
}
```

#### RealSubject

```java
public class RealDocument implements Document {
    private String fileName;

    public RealDocument(String fileName) {
        this.fileName = fileName;
    }

    @Override
    public void open() {
        System.out.println("Opening document: " + fileName);
    }
}
```

#### Proxy

```java
public class SecureDocumentProxy implements Document {
    private RealDocument realDocument;
    private String fileName;
    private String role;

    public SecureDocumentProxy(String fileName, String role) {
        this.fileName = fileName;
        this.role = role;
    }

    @Override
    public void open() {
        if (!"ADMIN".equals(role)) {
            System.out.println("Access denied");
            return;
        }

        if (realDocument == null) {
            realDocument = new RealDocument(fileName);
        }

        realDocument.open();
    }
}
```

#### Dùng

```java
public class Main {
    public static void main(String[] args) {
        Document doc1 = new SecureDocumentProxy("secret.pdf", "USER");
        doc1.open();

        Document doc2 = new SecureDocumentProxy("secret.pdf", "ADMIN");
        doc2.open();
    }
}
```

### Luồng kiểm tra quyền

```mermaid
flowchart TD
    C[Client] --> P[SecureDocumentProxy]
    P --> Q{role == ADMIN?}
    Q -->|No| D[Access denied]
    Q -->|Yes| R[Khởi tạo RealDocument nếu cần]
    R --> O[open()]
```

---

## 12. Điều hay ở Protection Proxy

Client vẫn chỉ gọi:

```java
doc.open();
```

Nhưng phía sau proxy sẽ:

- kiểm tra role
- rồi mới quyết định có cho mở thật hay không

---

## 13. Remote Proxy

Loại này đại diện cho một object nằm ở **máy khác / server khác**.

Client tưởng như đang gọi object local, nhưng thực ra proxy sẽ:

- gửi request qua mạng
- nhận kết quả về

Đây là ý tưởng từng rất phổ biến trong:

- RMI
- RPC
- service client
- stub trong distributed systems

### Hình dung dễ hiểu

Bạn gọi một object:

```java
service.getUser(123)
```

Nhưng object thật không ở trong app của bạn.  
Proxy sẽ đóng vai “người gửi thư” đến server thật.

### Luồng Remote Proxy

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Remote Proxy
    participant N as Network
    participant S as Remote Service

    C->>P: getUser(123)
    P->>N: serialize request
    N->>S: gửi request
    S-->>N: response
    N-->>P: nhận dữ liệu
    P-->>C: trả kết quả như object local
```

---

## 14. Smart Proxy / Caching Proxy

Loại này thêm logic phụ như:

- đếm số lần gọi
- ghi log
- cache kết quả
- quản lý tài nguyên
- lock / unlock

Ví dụ:

- gọi API lấy tỷ giá
- nếu đã có cache thì trả luôn
- chưa có thì gọi service thật

---

## 15. Ví dụ caching proxy đơn giản

### Subject

```java
public interface DataService {
    String getData(String key);
}
```

### RealSubject

```java
public class RealDataService implements DataService {
    @Override
    public String getData(String key) {
        System.out.println("Fetching data from database for: " + key);
        return "Data for " + key;
    }
}
```

### Proxy

```java
import java.util.HashMap;
import java.util.Map;

public class CachedDataProxy implements DataService {
    private RealDataService realDataService = new RealDataService();
    private Map<String, String> cache = new HashMap<>();

    @Override
    public String getData(String key) {
        if (cache.containsKey(key)) {
            System.out.println("Returning cached data for: " + key);
            return cache.get(key);
        }

        String data = realDataService.getData(key);
        cache.put(key, data);
        return data;
    }
}
```

### Dùng

```java
public class Main {
    public static void main(String[] args) {
        DataService service = new CachedDataProxy();

        System.out.println(service.getData("user_1"));
        System.out.println(service.getData("user_1"));
    }
}
```

### Luồng cache

```mermaid
flowchart TD
    C[Client] --> P[CachedDataProxy]
    P --> H{Cache contains key?}
    H -->|Yes| RC[Trả dữ liệu từ cache]
    H -->|No| R[RealDataService.getData(key)]
    R --> S[Lưu vào cache]
    S --> OUT[Trả kết quả]
    RC --> OUT
```

---

## 16. Điều quan trọng của Proxy

Proxy và object thật **cùng chung interface**.

Ví dụ:

- `RealImage implements Image`
- `ProxyImage implements Image`

Nhờ đó client có thể dùng proxy như dùng object thật.

Đây là điểm cốt lõi.

> **Công thức nhớ:** Proxy giữ nguyên interface, nhưng đứng giữa client và object thật để kiểm soát việc truy cập.

---

## 17. Proxy khác Decorator thế nào

Đây là cặp dễ nhầm nhất.

Cả hai đều:

- cùng interface với object thật
- chứa tham chiếu đến object thật

Nhưng mục tiêu khác nhau.

### Proxy

Mục tiêu:

- **kiểm soát truy cập**
- đại diện cho object thật
- ẩn việc object thật nặng, ở xa, có quyền hạn...

### Decorator

Mục tiêu:

- **thêm chức năng mới**

#### Ví dụ Proxy

- kiểm tra quyền
- lazy loading
- remote call
- cache

#### Ví dụ Decorator

- thêm log hiển thị
- thêm định dạng
- thêm topping cho coffee

### Tóm gọn

- Proxy = kiểm soát / đại diện
- Decorator = mở rộng hành vi

---

## 18. Proxy khác Adapter thế nào

### Adapter

Đổi interface để tương thích.

### Proxy

Giữ nguyên interface, nhưng chèn một lớp đại diện ở giữa.

### Tóm gọn

- Adapter = đổi cách gọi
- Proxy = giữ nguyên cách gọi, kiểm soát truy cập

---

## 19. Proxy khác Facade thế nào

### Facade

Đơn giản hóa cả một hệ thống nhiều class.

### Proxy

Đại diện cho một object cụ thể.

### Tóm gọn

- Facade = cửa vào đơn giản cho subsystem
- Proxy = người đại diện cho object thật

---

## 20. Proxy khác Bridge thế nào

### Bridge

Tách abstraction và implementation để mở rộng độc lập.

### Proxy

Đứng giữa client và object thật để kiểm soát truy cập.

### Tóm gọn

- Bridge = tổ chức cấu trúc
- Proxy = kiểm soát sử dụng

---

## 21. Khi nào nên dùng Proxy

Nên dùng khi:

- object thật rất nặng, cần lazy load
- cần kiểm soát quyền truy cập
- cần làm việc với object từ xa
- cần thêm cache, log, monitoring
- muốn client không biết chi tiết đặc biệt của object thật

---

## 22. Khi nào không nên dùng

Không nên dùng khi:

- object rất đơn giản
- không cần kiểm soát gì thêm
- thêm proxy chỉ làm code vòng vo hơn mà không có giá trị rõ ràng

---

## 23. Ví dụ rất thực tế trong Java / Spring

Trong Spring, ý tưởng proxy xuất hiện rất nhiều.

Ví dụ với:

- `@Transactional`
- AOP
- security
- lazy loading

Nhiều khi bạn tưởng mình đang gọi trực tiếp method của service, nhưng thực ra Spring tạo một **proxy object** bọc xung quanh để:

- mở transaction trước
- gọi method thật
- commit / rollback sau

Ví dụ tư duy:

```java
userService.createUser();
```

Nhìn thì như gọi trực tiếp `userService`,  
nhưng bên dưới có thể là proxy xử lý:

- transaction
- log
- security
- retry

### Minh họa trong Spring

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Spring Proxy
    participant T as Transaction/Security Logic
    participant S as Real Service

    C->>P: userService.createUser()
    P->>T: before advice
    T-->>P: ok
    P->>S: createUser()
    S-->>P: result
    P->>T: commit / rollback / log
    P-->>C: return
```

Đây là ứng dụng cực thực tế của Proxy.

---

## 24. Ví dụ mẫu code ngắn gọn dễ nhớ

```java
interface Subject {
    void request();
}

class RealSubject implements Subject {
    @Override
    public void request() {
        System.out.println("RealSubject handling request");
    }
}

class Proxy implements Subject {
    private RealSubject realSubject;

    @Override
    public void request() {
        System.out.println("Proxy check before request");

        if (realSubject == null) {
            realSubject = new RealSubject();
        }

        realSubject.request();

        System.out.println("Proxy check after request");
    }
}

public class Main {
    public static void main(String[] args) {
        Subject subject = new Proxy();
        subject.request();
    }
}
```

---

## 25. Công thức nhớ 1 câu

> **Proxy giữ nguyên interface, nhưng đứng giữa client và object thật để kiểm soát việc truy cập.**

---

## 26. Chốt cực ngắn

- Adapter: đổi interface
- Decorator: thêm chức năng
- Facade: đơn giản hóa hệ thống
- Proxy: đại diện và kiểm soát truy cập đến object thật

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

---

## 28. Kết luận

Proxy trong Java là mẫu thiết kế rất hữu ích khi bạn cần một lớp trung gian để:

- trì hoãn khởi tạo object nặng
- kiểm tra quyền truy cập
- đại diện cho object ở xa
- thêm cache, log, transaction, monitoring

Điểm phải nhớ rõ nhất là:

> **Proxy không nhằm đổi interface hay thêm tính năng kiểu trang trí, mà nhằm đại diện và kiểm soát việc truy cập đến object thật.**

Bước tiếp theo hợp lý trong nhóm structural patterns là **Composite**, vì nó rất khác Proxy và khá quan trọng.

---

## Tóm tắt siêu nhanh

```mermaid
flowchart LR
    Proxy[Proxy Pattern]
    Proxy --> Keep[Giữ nguyên interface]
    Proxy --> Control[Kiểm soát truy cập]
    Proxy --> Delay[Lazy load object nặng]
    Proxy --> Remote[Đại diện object ở xa]
    Proxy --> Extra[Cache / Log / Security / Monitoring]
```

