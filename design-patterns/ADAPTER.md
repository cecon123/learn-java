# Adapter Pattern trong Java

> **Adapter = bộ chuyển đổi**  
> Biến **interface không tương thích** thành **interface mà client đang cần**.

---

## Mục lục

1. [Giới thiệu ngắn](#giới-thiệu-ngắn)
2. [Ý tưởng cốt lõi](#1-ý-tưởng-cốt-lõi)
3. [Hình dung đời thường](#2-hình-dung-đời-thường)
4. [Khi nào cần Adapter](#3-khi-nào-cần-adapter)
5. [Các vai trò trong Adapter](#4-các-vai-trò-trong-adapter)
6. [Ví dụ cơ bản nhất](#5-ví-dụ-cơ-bản-nhất)
7. [Điều gì đang xảy ra](#6-điều-gì-đang-xảy-ra)
8. [Sơ đồ tư duy rất ngắn](#7-sơ-đồ-tư-duy-rất-ngắn)
9. [Ví dụ thực tế hơn: sạc điện thoại](#8-ví-dụ-thực-tế-hơn-sạc-điện-thoại)
10. [Lợi ích lớn nhất của Adapter](#9-lợi-ích-lớn-nhất-của-adapter)
11. [Nhược điểm](#10-nhược-điểm)
12. [Hai kiểu Adapter trong Java](#11-có-2-kiểu-adapter-trong-java)
13. [Object Adapter](#12-object-adapter)
14. [Class Adapter](#13-class-adapter)
15. [Ví dụ thực tế: đọc dữ liệu nhiều nguồn](#14-ví-dụ-rất-thực-tế-đọc-dữ-liệu-nhiều-nguồn)
16. [Tích hợp thư viện bên ngoài](#15-adapter-rất-hay-khi-tích-hợp-thư-viện-bên-ngoài)
17. [So sánh với Decorator](#16-so-sánh-với-decorator)
18. [So sánh với Facade](#17-so-sánh-với-facade)
19. [So sánh với Bridge](#18-so-sánh-với-bridge)
20. [Khi nào nên dùng](#19-khi-nào-nên-dùng-adapter)
21. [Khi nào không nên dùng](#20-khi-nào-không-nên-dùng)
22. [Ví dụ backend thực tế](#21-ví-dụ-rất-gần-thực-tế-backend)
23. [Điểm “ăn tiền” của Adapter](#22-đây-là-điểm-ăn-tiền-của-adapter)
24. [Sai lầm người mới hay gặp](#23-sai-lầm-người-mới-hay-gặp)
25. [Cấu trúc chuẩn dễ nhớ](#24-cấu-trúc-chuẩn-dễ-nhớ)
26. [Mẫu code ngắn gọn](#25-mẫu-code-ngắn-gọn-dễ-nhớ)
27. [Công thức nhớ 1 câu](#26-công-thức-nhớ-1-câu)
28. [Chốt cực ngắn](#27-chốt-cực-ngắn)
29. [Bảng nhớ nhanh](#28-bảng-nhớ-nhanh-đến-hiện-tại)
30. [Kết luận](#29-kết-luận)

---

## Giới thiệu ngắn

Adapter trong Java là mẫu thiết kế dùng để **làm cho hai interface không tương thích có thể làm việc với nhau**.

Nói rất dễ hiểu:

**Adapter = bộ chuyển đổi.**

Giống như:

- ổ cắm 3 chấu nhưng thiết bị của bạn là 2 chấu
- cần một cục chuyển đổi ở giữa

Trong code cũng vậy:

- class cũ có sẵn
- class mới đang cần một interface khác
- Adapter đứng giữa để “phiên dịch”

---

## 1. Ý tưởng cốt lõi

Giả sử hệ thống của bạn cần một đối tượng có method:

```java
playMusic()
```

Nhưng class cũ bạn đang có lại là:

```java
startMp3()
```

Hai bên không khớp nhau.

Adapter sẽ giúp biến:

- `startMp3()`  
  thành
- `playMusic()`

để bên client dùng được mà không cần sửa class cũ.

### Mermaid: luồng chuyển đổi cơ bản

```mermaid
flowchart LR
    C[Client cần playMusic()] --> A[Adapter]
    A --> O[Class cũ có startMp3()]
```

---

## 2. Hình dung đời thường

Ví dụ rất quen:

- laptop có cổng USB-C
- máy chiếu chỉ nhận HDMI

Bạn không đổi laptop, cũng không đập máy chiếu ra sửa.

Bạn dùng **adapter USB-C sang HDMI**.

Trong phần mềm:

- `Client` = laptop
- `Adaptee` = máy chiếu
- `Adapter` = cục chuyển đổi

### Mermaid: ví dụ đời thường

```mermaid
flowchart LR
    L[Laptop USB-C] --> A[Adapter USB-C to HDMI]
    A --> P[Projector HDMI]
```

---

## 3. Khi nào cần Adapter

Dùng khi:

- bạn có một class cũ rất hữu ích nhưng interface của nó không đúng với hệ thống hiện tại
- muốn tái sử dụng code cũ mà không sửa nhiều
- tích hợp thư viện bên ngoài
- kết nối hai hệ thống khác chuẩn nhau

---

## 4. Các vai trò trong Adapter

Adapter pattern thường có 3 thành phần chính:

### a) Target

Interface mà client mong muốn.

### b) Adaptee

Class sẵn có nhưng interface không đúng.

### c) Adapter

Lớp trung gian chuyển lời gọi từ `Target` sang `Adaptee`.

### Mermaid: cấu trúc vai trò

```mermaid
classDiagram
    class Client
    class Target {
        <<interface>>
        +request()
    }
    class Adapter {
        -adaptee: Adaptee
        +request()
    }
    class Adaptee {
        +specificRequest()
    }

    Client --> Target
    Adapter ..|> Target
    Adapter --> Adaptee
```

---

## 5. Ví dụ cơ bản nhất

Giả sử hệ thống của bạn cần `MediaPlayer`.

### Target

```java
public interface MediaPlayer {
    void play(String fileName);
}
```

### Adaptee

Đây là class cũ có sẵn:

```java
public class Mp3Player {
    public void playMp3(String fileName) {
        System.out.println("Playing mp3 file: " + fileName);
    }
}
```

`Mp3Player` không có method `play()` như hệ thống cần.

### Adapter

```java
public class Mp3Adapter implements MediaPlayer {
    private Mp3Player mp3Player;

    public Mp3Adapter(Mp3Player mp3Player) {
        this.mp3Player = mp3Player;
    }

    @Override
    public void play(String fileName) {
        mp3Player.playMp3(fileName);
    }
}
```

### Client dùng

```java
public class Main {
    public static void main(String[] args) {
        Mp3Player oldPlayer = new Mp3Player();
        MediaPlayer player = new Mp3Adapter(oldPlayer);

        player.play("song.mp3");
    }
}
```

---

## 6. Điều gì đang xảy ra

Client gọi:

```java
player.play("song.mp3");
```

Nhưng thực chất Adapter chuyển tiếp sang:

```java
mp3Player.playMp3("song.mp3");
```

Tức là Adapter đóng vai trò “dịch”.

### Mermaid: luồng gọi method

```mermaid
sequenceDiagram
    participant Client
    participant Adapter as Mp3Adapter
    participant Adaptee as Mp3Player

    Client->>Adapter: play("song.mp3")
    Adapter->>Adaptee: playMp3("song.mp3")
    Adaptee-->>Adapter: done
    Adapter-->>Client: done
```

---

## 7. Sơ đồ tư duy rất ngắn

Client muốn gọi:

```java
target.doSomething()
```

Nhưng class thật lại chỉ có:

```java
adaptee.specificRequest()
```

Adapter làm việc này:

```java
target.doSomething() -> adaptee.specificRequest()
```

---

## 8. Ví dụ thực tế hơn: sạc điện thoại

Giả sử hệ thống của bạn yêu cầu mọi thiết bị sạc phải có:

```java
charge()
```

### Target

```java
public interface Charger {
    void charge();
}
```

### Adaptee

Nhưng bạn có điện thoại iPhone cũ chỉ hỗ trợ:

```java
public class LightningCharger {
    public void chargeWithLightning() {
        System.out.println("Charging with Lightning");
    }
}
```

### Adapter

```java
public class LightningToChargerAdapter implements Charger {
    private LightningCharger lightningCharger;

    public LightningToChargerAdapter(LightningCharger lightningCharger) {
        this.lightningCharger = lightningCharger;
    }

    @Override
    public void charge() {
        lightningCharger.chargeWithLightning();
    }
}
```

### Dùng

```java
public class Main {
    public static void main(String[] args) {
        LightningCharger oldCharger = new LightningCharger();
        Charger charger = new LightningToChargerAdapter(oldCharger);

        charger.charge();
    }
}
```

---

## 9. Lợi ích lớn nhất của Adapter

### a) Tái sử dụng code cũ

Không cần sửa class cũ.

### b) Giảm ảnh hưởng đến code hiện tại

Không phải sửa client quá nhiều.

### c) Tích hợp hệ thống khác nhau dễ hơn

Rất hay dùng khi làm việc với thư viện bên ngoài.

### d) Tuân theo nguyên tắc mở rộng

Bạn thêm lớp adapter thay vì sửa code lõi.

---

## 10. Nhược điểm

### a) Tăng số lượng class

Có thêm lớp adapter.

### b) Có thêm một tầng trung gian

Làm hệ thống dài hơn một chút.

### c) Nếu lạm dụng sẽ rối

Quá nhiều adapter có thể làm kiến trúc khó theo dõi.

---

## 11. Có 2 kiểu Adapter trong Java

Có hai cách phổ biến:

- **Object Adapter**
- **Class Adapter**

---

## 12. Object Adapter

Đây là kiểu phổ biến nhất trong Java.

Nó dùng **composition**:

- Adapter giữ một đối tượng `Adaptee` bên trong

Ví dụ vừa rồi là Object Adapter:

```java
private Mp3Player mp3Player;
```

Rồi gọi:

```java
mp3Player.playMp3(fileName);
```

### Vì sao phổ biến?

Vì Java không hỗ trợ đa kế thừa class, nên composition dễ dùng hơn.

### Mermaid: Object Adapter

```mermaid
classDiagram
    class MediaPlayer {
        <<interface>>
        +play(fileName)
    }
    class Mp3Adapter {
        -mp3Player: Mp3Player
        +play(fileName)
    }
    class Mp3Player {
        +playMp3(fileName)
    }

    Mp3Adapter ..|> MediaPlayer
    Mp3Adapter --> Mp3Player
```

---

## 13. Class Adapter

Kiểu này dùng **inheritance**:

- Adapter kế thừa `Adaptee`
- đồng thời implement `Target`

Ví dụ:

```java
public interface MediaPlayer {
    void play(String fileName);
}
```

```java
public class Mp3Player {
    public void playMp3(String fileName) {
        System.out.println("Playing mp3: " + fileName);
    }
}
```

```java
public class Mp3Adapter extends Mp3Player implements MediaPlayer {
    @Override
    public void play(String fileName) {
        playMp3(fileName);
    }
}
```

Dùng:

```java
public class Main {
    public static void main(String[] args) {
        MediaPlayer player = new Mp3Adapter();
        player.play("song.mp3");
    }
}
```

### Nhược điểm

- bị ràng buộc vào kế thừa
- kém linh hoạt hơn object adapter

Trong Java, **object adapter thường được khuyên dùng hơn**.

### Mermaid: Class Adapter

```mermaid
classDiagram
    class MediaPlayer {
        <<interface>>
        +play(fileName)
    }
    class Mp3Player {
        +playMp3(fileName)
    }
    class Mp3Adapter {
        +play(fileName)
    }

    Mp3Adapter --|> Mp3Player
    Mp3Adapter ..|> MediaPlayer
```

---

## 14. Ví dụ rất thực tế: đọc dữ liệu nhiều nguồn

Giả sử hệ thống của bạn cần mọi nguồn dữ liệu phải có method:

```java
readData()
```

### Target

```java
public interface DataReader {
    String readData();
}
```

### Adaptee 1: File system cũ

```java
public class FileReaderLegacy {
    public String readFromFile() {
        return "Data from file";
    }
}
```

### Adapter

```java
public class FileReaderAdapter implements DataReader {
    private FileReaderLegacy fileReaderLegacy;

    public FileReaderAdapter(FileReaderLegacy fileReaderLegacy) {
        this.fileReaderLegacy = fileReaderLegacy;
    }

    @Override
    public String readData() {
        return fileReaderLegacy.readFromFile();
    }
}
```

### Dùng

```java
public class Main {
    public static void main(String[] args) {
        DataReader reader = new FileReaderAdapter(new FileReaderLegacy());
        System.out.println(reader.readData());
    }
}
```

Bây giờ hệ thống có thể dùng `DataReader` thống nhất, dù phía sau là class cũ.

---

## 15. Adapter rất hay khi tích hợp thư viện bên ngoài

Ví dụ hệ thống của bạn chuẩn hóa logging bằng:

```java
logInfo(String message)
```

Nhưng thư viện ngoài lại dùng:

```java
writeLog(String msg)
```

Thay vì sửa khắp code để dùng `writeLog`, bạn tạo adapter.

Điều này giúp:

- code của bạn chỉ làm việc với interface nội bộ
- nếu sau này đổi thư viện, chỉ cần đổi adapter

Đây là ứng dụng rất thực tế.

---

## 16. So sánh với Decorator

Adapter và Decorator dễ nhầm vì đều có một object bên trong.

### Adapter

Mục tiêu:

- **đổi interface**

Ví dụ:

- từ `playMp3()` sang `play()`

### Decorator

Mục tiêu:

- **giữ nguyên interface nhưng thêm hành vi**

Ví dụ:

- vẫn là `play()`
- nhưng thêm log, kiểm tra quyền, cache...

### Tóm gọn

- Adapter: đổi cách giao tiếp
- Decorator: tăng chức năng nhưng cùng giao diện

---

## 17. So sánh với Facade

### Adapter

Dùng khi:

- hai interface không tương thích

### Facade

Dùng khi:

- một hệ thống quá phức tạp
- muốn cung cấp một giao diện đơn giản hơn

### Ví dụ

- Adapter = bộ chuyển jack cắm
- Facade = bảng điều khiển đơn giản cho cả hệ thống

---

## 18. So sánh với Bridge

### Adapter

Thường dùng để **nối code đã có sẵn** với code mới  
vì interface không khớp.

### Bridge

Dùng để **thiết kế hệ thống từ đầu** sao cho abstraction và implementation tách rời.

Nói ngắn:

- Adapter: chữa sự không tương thích
- Bridge: thiết kế để tránh bị phụ thuộc ngay từ đầu

---

## 19. Khi nào nên dùng Adapter

Nên dùng khi:

- cần dùng lại class cũ nhưng interface không khớp
- tích hợp API hoặc thư viện bên thứ ba
- muốn chuẩn hóa nhiều nguồn khác nhau về cùng một interface
- không muốn sửa code gốc vì rủi ro cao

---

## 20. Khi nào không nên dùng

Không nên dùng khi:

- bạn có quyền sửa class gốc và sửa rất dễ
- sự khác biệt quá nhỏ, không cần thêm adapter
- tạo adapter làm code phức tạp hơn lợi ích nhận được

---

## 21. Ví dụ rất gần thực tế backend

Giả sử hệ thống thanh toán của bạn muốn mọi cổng thanh toán đều theo chuẩn:

```java
pay(double amount)
```

### Target

```java
public interface PaymentGateway {
    void pay(double amount);
}
```

### Adaptee 1: cổng A

```java
public class PaypalService {
    public void makePayment(double money) {
        System.out.println("Paid with PayPal: " + money);
    }
}
```

### Adapter

```java
public class PaypalAdapter implements PaymentGateway {
    private PaypalService paypalService;

    public PaypalAdapter(PaypalService paypalService) {
        this.paypalService = paypalService;
    }

    @Override
    public void pay(double amount) {
        paypalService.makePayment(amount);
    }
}
```

### Adaptee 2: cổng B

```java
public class StripeService {
    public void chargeAmount(double value) {
        System.out.println("Paid with Stripe: " + value);
    }
}
```

### Adapter

```java
public class StripeAdapter implements PaymentGateway {
    private StripeService stripeService;

    public StripeAdapter(StripeService stripeService) {
        this.stripeService = stripeService;
    }

    @Override
    public void pay(double amount) {
        stripeService.chargeAmount(amount);
    }
}
```

### Client

```java
public class CheckoutService {
    private PaymentGateway paymentGateway;

    public CheckoutService(PaymentGateway paymentGateway) {
        this.paymentGateway = paymentGateway;
    }

    public void checkout(double amount) {
        paymentGateway.pay(amount);
    }
}
```

### Dùng

```java
public class Main {
    public static void main(String[] args) {
        PaymentGateway gateway = new PaypalAdapter(new PaypalService());
        CheckoutService checkoutService = new CheckoutService(gateway);
        checkoutService.checkout(100.0);

        gateway = new StripeAdapter(new StripeService());
        checkoutService = new CheckoutService(gateway);
        checkoutService.checkout(200.0);
    }
}
```

Đây là ví dụ cực thực tế.

### Mermaid: chuẩn hóa nhiều cổng thanh toán

```mermaid
flowchart LR
    C[CheckoutService] --> G[PaymentGateway]
    G --> P[PaypalAdapter]
    G --> S[StripeAdapter]
    P --> P1[PaypalService.makePayment()]
    S --> S1[StripeService.chargeAmount()]
```

---

## 22. Đây là điểm “ăn tiền” của Adapter

`CheckoutService` không cần biết:

- PayPal dùng `makePayment()`
- Stripe dùng `chargeAmount()`

Nó chỉ biết:

```java
paymentGateway.pay(amount);
```

Adapter giúp toàn bộ hệ thống bên trên gọn, đồng nhất, ít phụ thuộc hơn.

---

## 23. Sai lầm người mới hay gặp

### a) Nhầm Adapter với sửa class cũ

Adapter là tạo lớp trung gian, không nhất thiết sửa lớp cũ.

### b) Nghĩ Adapter dùng để thêm chức năng

Không. Đó gần với Decorator hơn.

### c) Dùng Adapter cho mọi thứ

Có lúc chỉ cần đổi tên method hoặc refactor nhỏ là đủ.

### d) Không tách `Target` interface rõ ràng

Làm client vẫn phụ thuộc class cụ thể.

---

## 24. Cấu trúc chuẩn dễ nhớ

- `Client` cần dùng `Target`
- `Adaptee` có chức năng cần thiết nhưng interface khác
- `Adapter` implement `Target`
- bên trong `Adapter` gọi `Adaptee`

---

## 25. Mẫu code ngắn gọn dễ nhớ

```java
interface Target {
    void request();
}

class Adaptee {
    public void specificRequest() {
        System.out.println("Specific request");
    }
}

class Adapter implements Target {
    private Adaptee adaptee;

    public Adapter(Adaptee adaptee) {
        this.adaptee = adaptee;
    }

    @Override
    public void request() {
        adaptee.specificRequest();
    }
}

public class Main {
    public static void main(String[] args) {
        Target target = new Adapter(new Adaptee());
        target.request();
    }
}
```

---

## 26. Công thức nhớ 1 câu

**Adapter biến interface không tương thích thành interface mà client đang cần.**

---

## 27. Chốt cực ngắn

Adapter trong Java giống như **cục chuyển đổi giữa hai chuẩn khác nhau**. Nó rất hữu ích khi bạn muốn tận dụng code cũ hoặc tích hợp thư viện ngoài mà không muốn sửa hệ thống chính quá nhiều.

---

## 28. Bảng nhớ nhanh đến hiện tại

| Mẫu | Ý tưởng chính |
| --- | --- |
| Singleton | Chỉ có 1 object duy nhất |
| Factory Method | Tạo 1 loại object linh hoạt |
| Abstract Factory | Tạo cả họ object liên quan |
| Builder | Tạo object từng bước |
| Prototype | Sao chép object từ mẫu có sẵn |
| Adapter | Chuyển interface không tương thích thành tương thích |

---

## 29. Kết luận

Adapter là một mẫu rất thực tế và được dùng nhiều trong Java khi:

- tích hợp thư viện cũ
- chuẩn hóa nhiều API khác nhau
- giảm phụ thuộc vào code bên ngoài
- tái sử dụng class có sẵn mà không sửa nó

Nếu đi tiếp theo nhóm structural patterns, phần hợp lý nhất sau Adapter thường là **Bridge** hoặc **Decorator**.

---

## Tóm tắt siêu nhanh

### Adapter phù hợp khi nào?

- Có code cũ dùng được nhưng **khác interface**
- Muốn **chuẩn hóa** nhiều nguồn khác nhau
- Muốn client chỉ phụ thuộc vào **Target interface**

### Nhìn 1 lần nhớ luôn

```mermaid
flowchart LR
    Client --> Target
    Adapter --> Adaptee
    Client --> Adapter
```

### Công thức nhớ

> **Client cần A, nhưng hệ thống cũ chỉ có B -> tạo Adapter để biến B thành A.**
