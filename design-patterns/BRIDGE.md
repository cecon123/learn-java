# Bridge Pattern trong Java

Bridge trong Java là mẫu thiết kế dùng để **tách phần trừu tượng ra khỏi phần cài đặt**, để hai phần này có thể **thay đổi độc lập**.

Nói thật dễ hiểu:

> **Bridge = bắc một cây cầu giữa “cái cần làm” và “cách làm”.**

---

## Nhìn nhanh trong 10 giây

- **Abstraction** = phần điều khiển / phần nhìn từ phía client
- **Implementation** = phần thực thi thật phía dưới
- **Bridge** = nối hai bên lại bằng **composition**
- Mục tiêu chính = tránh **bùng nổ số lượng class** khi có **2 chiều thay đổi độc lập**

---

## Sơ đồ ý tưởng tổng quát

```mermaid
flowchart LR
    A[Client] --> B[Abstraction]
    B --> C[Implementor]
    C --> D[ConcreteImplementor A]
    C --> E[ConcreteImplementor B]
    B --> F[RefinedAbstraction]
```

---

## Mục lục

- [Nhìn nhanh trong 10 giây](#nhìn-nhanh-trong-10-giây)
- [Sơ đồ ý tưởng tổng quát](#sơ-đồ-ý-tưởng-tổng-quát)
- [1. Ý tưởng cốt lõi](#1-ý-tưởng-cốt-lõi)
- [2. Hình dung đời thường](#2-hình-dung-đời-thường)
- [Mermaid: Remote và Device](#mermaid-remote-và-device)
- [3. Khi nào cần Bridge](#3-khi-nào-cần-bridge)
- [4. Vấn đề nếu không dùng Bridge](#4-vấn-đề-nếu-không-dùng-bridge)
- [Mermaid: Bùng nổ class nếu ghép cứng](#mermaid-bùng-nổ-class-nếu-ghép-cứng)
- [5. Cấu trúc của Bridge](#5-cấu-trúc-của-bridge)
- [a) Abstraction](#a-abstraction)
- [b) RefinedAbstraction](#b-refinedabstraction)
- [c) Implementor](#c-implementor)
- [d) ConcreteImplementor](#d-concreteimplementor)
- [6. Ví dụ kinh điển: Shape và Color](#6-ví-dụ-kinh-điển-shape-và-color)
- [Bước 1: Implementor](#bước-1-implementor)
- [Bước 2: Concrete Implementor](#bước-2-concrete-implementor)
- [Bước 3: Abstraction](#bước-3-abstraction)
- [Bước 4: Refined Abstraction](#bước-4-refined-abstraction)
- [Bước 5: Dùng](#bước-5-dùng)
- [Mermaid: Shape và Color](#mermaid-shape-và-color)
- [7. Điều hay ở ví dụ này](#7-điều-hay-ở-ví-dụ-này)
- [8. Bản chất thật sự của Bridge](#8-bản-chất-thật-sự-của-bridge)
- [9. Ví dụ rất thực tế: Remote và Device](#9-ví-dụ-rất-thực-tế-remote-và-device)
- [Implementor](#implementor)
- [Concrete Implementor: TV](#concrete-implementor-tv)
- [Concrete Implementor: Radio](#concrete-implementor-radio)
- [Abstraction: Remote](#abstraction-remote)
- [Refined Abstraction: AdvancedRemote](#refined-abstraction-advancedremote)
- [Dùng](#dùng)
- [Mermaid: Remote và Device chi tiết](#mermaid-remote-và-device-chi-tiết)
- [10. Điểm “ăn tiền” của ví dụ này](#10-điểm-ăn-tiền-của-ví-dụ-này)
- [11. Nếu không dùng Bridge thì sao](#11-nếu-không-dùng-bridge-thì-sao)
- [12. Lợi ích của Bridge](#12-lợi-ích-của-bridge)
- [a) Giảm bùng nổ số lượng class](#a-giảm-bùng-nổ-số-lượng-class)
- [b) Tách abstraction và implementation](#b-tách-abstraction-và-implementation)
- [c) Dễ mở rộng](#c-dễ-mở-rộng)
- [d) Composition tốt hơn inheritance cứng](#d-composition-tốt-hơn-inheritance-cứng)
- [13. Nhược điểm](#13-nhược-điểm)
- [a) Thiết kế ban đầu khó hơn](#a-thiết-kế-ban-đầu-khó-hơn)
- [b) Tăng số lượng interface/lớp](#b-tăng-số-lượng-interfacelớp)
- [c) Không cần thiết với bài toán nhỏ](#c-không-cần-thiết-với-bài-toán-nhỏ)
- [14. Khi nào nên dùng Bridge](#14-khi-nào-nên-dùng-bridge)
- [15. Khi nào không nên dùng](#15-khi-nào-không-nên-dùng)
- [16. So sánh với Adapter](#16-so-sánh-với-adapter)
- [Adapter](#adapter)
- [Bridge](#bridge)
  - [Tóm gọn:](#tóm-gọn)
- [17. So sánh với Strategy](#17-so-sánh-với-strategy)
- [Strategy](#strategy)
- [Bridge](#bridge)
  - [Tóm gọn:](#tóm-gọn)
- [18. So sánh với Abstract Factory](#18-so-sánh-với-abstract-factory)
- [Abstract Factory](#abstract-factory)
- [Bridge](#bridge)
- [19. Ví dụ thực tế backend: Notification và Channel](#19-ví-dụ-thực-tế-backend-notification-và-channel)
- [Loại thông báo](#loại-thông-báo)
- [Kênh gửi](#kênh-gửi)
- [Implementor](#implementor)
- [Concrete Implementor](#concrete-implementor)
- [Abstraction](#abstraction)
- [Refined Abstraction](#refined-abstraction)
- [Dùng](#dùng)
- [Mermaid: Notification và Channel](#mermaid-notification-và-channel)
- [20. Tại sao đây là Bridge](#20-tại-sao-đây-là-bridge)
- [21. Sai lầm người mới hay gặp](#21-sai-lầm-người-mới-hay-gặp)
- [a) Nhầm Bridge với Adapter](#a-nhầm-bridge-với-adapter)
- [b) Dùng Bridge khi chưa có 2 chiều thay đổi độc lập](#b-dùng-bridge-khi-chưa-có-2-chiều-thay-đổi-độc-lập)
- [c) Chỉ thấy composition nên nghĩ giống Decorator hoặc Strategy](#c-chỉ-thấy-composition-nên-nghĩ-giống-decorator-hoặc-strategy)
- [d) Không xác định rõ bên nào là abstraction, bên nào là implementation](#d-không-xác-định-rõ-bên-nào-là-abstraction-bên-nào-là-implementation)
- [22. Dấu hiệu nhận biết Bridge rất nhanh](#22-dấu-hiệu-nhận-biết-bridge-rất-nhanh)
- [23. Mẫu code ngắn gọn dễ nhớ](#23-mẫu-code-ngắn-gọn-dễ-nhớ)
- [24. Công thức nhớ 1 câu](#24-công-thức-nhớ-1-câu)
- [25. Chốt cực ngắn](#25-chốt-cực-ngắn)
- [26. Bảng nhớ nhanh đến hiện tại](#26-bảng-nhớ-nhanh-đến-hiện-tại)
- [Bảng so sánh nhanh: Adapter vs Bridge vs Strategy](#bảng-so-sánh-nhanh-adapter-vs-bridge-vs-strategy)
- [27. Kết luận](#27-kết-luận)

---
# 1. Ý tưởng cốt lõi

Giả sử bạn có:

- nhiều loại `Remote`
- nhiều loại `Device`

Ví dụ:

- Remote thường
- Remote nâng cao

và:

- TV
- Radio

Nếu thiết kế không khéo, bạn sẽ dễ bị nổ số lượng class:

- `TvRemote`
- `RadioRemote`
- `AdvancedTvRemote`
- `AdvancedRadioRemote`

Sau này thêm `Projector` nữa thì lại phải tạo thêm nhiều class nữa.

Bridge giải quyết việc này bằng cách tách ra:

- **Abstraction**: `Remote`
- **Implementor**: `Device`

Rồi cho `Remote` giữ tham chiếu đến `Device`.

---

# 2. Hình dung đời thường

Hãy tưởng tượng:

- **thiết bị** là TV, quạt, máy chiếu
- **bộ điều khiển** là remote

Remote là phần điều khiển.  
Thiết bị là phần thực thi thật.

Bạn muốn:

- cùng một kiểu remote có thể dùng cho nhiều thiết bị
- cùng một thiết bị có thể đi với nhiều loại remote

Đó chính là tư duy của Bridge.

---

## Mermaid: Remote và Device

```mermaid
classDiagram
    class Remote {
        -Device device
        +togglePower()
        +volumeUp()
        +volumeDown()
    }

    class AdvancedRemote {
        +mute()
    }

    class Device {
        <<interface>>
        +isEnabled()
        +enable()
        +disable()
        +getVolume()
        +setVolume(percent)
    }

    class Tv
    class Radio

    Remote --> Device : bridge via composition
    AdvancedRemote --|> Remote
    Tv ..|> Device
    Radio ..|> Device
```

---

# 3. Khi nào cần Bridge

Dùng khi:

- bạn có **2 chiều thay đổi độc lập**
- nếu dùng kế thừa thuần túy sẽ sinh ra quá nhiều class
- muốn tách abstraction và implementation để mở rộng riêng từng bên

Dấu hiệu nhận biết rất hay là:

> “Nếu thêm mỗi loại A phải kết hợp với nhiều loại B, số class tăng theo kiểu nhân lên.”

---

# 4. Vấn đề nếu không dùng Bridge

Giả sử có 2 loại hình dạng:

- `Circle`
- `Square`

và 2 màu vẽ:

- `Red`
- `Blue`

Nếu dùng kế thừa theo kiểu ghép cứng, bạn có thể phải tạo:

- `RedCircle`
- `BlueCircle`
- `RedSquare`
- `BlueSquare`

Nếu thêm màu `Green`:

- `GreenCircle`
- `GreenSquare`

Nếu thêm `Triangle`:

- `RedTriangle`
- `BlueTriangle`
- `GreenTriangle`

Class tăng rất nhanh.

Bridge giúp tách:

- `Shape`
- `Color`

để không phải tạo mọi tổ hợp bằng class riêng.

---

## Mermaid: Bùng nổ class nếu ghép cứng

```mermaid
flowchart TD
    A[Shape] --> B[Circle]
    A --> C[Square]
    A --> D[Triangle]

    E[Color] --> F[Red]
    E --> G[Blue]
    E --> H[Green]

    B -.ghép cứng.-> I[RedCircle]
    B -.ghép cứng.-> J[BlueCircle]
    B -.ghép cứng.-> K[GreenCircle]
    C -.ghép cứng.-> L[RedSquare]
    C -.ghép cứng.-> M[BlueSquare]
    C -.ghép cứng.-> N[GreenSquare]
    D -.ghép cứng.-> O[RedTriangle]
    D -.ghép cứng.-> P[BlueTriangle]
    D -.ghép cứng.-> Q[GreenTriangle]
```

---

# 5. Cấu trúc của Bridge

Bridge thường có 4 vai trò chính:

## a) Abstraction

Phần trừu tượng cấp cao, ví dụ `Remote`, `Shape`

## b) RefinedAbstraction

Biến thể cụ thể của abstraction, ví dụ `AdvancedRemote`

## c) Implementor

Interface cho phần cài đặt, ví dụ `Device`, `Color`

## d) ConcreteImplementor

Các cài đặt cụ thể, ví dụ `Tv`, `Radio`, `RedColor`, `BlueColor`

---

# 6. Ví dụ kinh điển: Shape và Color

Đây là ví dụ cực dễ hiểu.

## Bước 1: Implementor

```java
public interface Color {
    String fill();
}
```

## Bước 2: Concrete Implementor

```java
public class Red implements Color {
    @Override
    public String fill() {
        return "mau do";
    }
}
```

```java
public class Blue implements Color {
    @Override
    public String fill() {
        return "mau xanh";
    }
}
```

## Bước 3: Abstraction

```java
public abstract class Shape {
    protected Color color;

    protected Shape(Color color) {
        this.color = color;
    }

    public abstract void draw();
}
```

Ở đây rất quan trọng:

```java
protected Color color;
```

`Shape` không tự quyết định màu cụ thể.  
Nó chỉ giữ một “cầu nối” sang `Color`.

## Bước 4: Refined Abstraction

```java
public class Circle extends Shape {
    public Circle(Color color) {
        super(color);
    }

    @Override
    public void draw() {
        System.out.println("Ve hinh tron voi " + color.fill());
    }
}
```

```java
public class Square extends Shape {
    public Square(Color color) {
        super(color);
    }

    @Override
    public void draw() {
        System.out.println("Ve hinh vuong voi " + color.fill());
    }
}
```

## Bước 5: Dùng

```java
public class Main {
    public static void main(String[] args) {
        Shape redCircle = new Circle(new Red());
        Shape blueCircle = new Circle(new Blue());
        Shape redSquare = new Square(new Red());

        redCircle.draw();
        blueCircle.draw();
        redSquare.draw();
    }
}
```

---

## Mermaid: Shape và Color

```mermaid
classDiagram
    class Shape {
        <<abstract>>
        #Color color
        +draw()
    }

    class Circle {
        +draw()
    }

    class Square {
        +draw()
    }

    class Color {
        <<interface>>
        +fill() String
    }

    class Red {
        +fill() String
    }

    class Blue {
        +fill() String
    }

    Circle --|> Shape
    Square --|> Shape
    Red ..|> Color
    Blue ..|> Color
    Shape --> Color : bridge
```

---

# 7. Điều hay ở ví dụ này

Ta không cần các class như:

- `RedCircle`
- `BlueCircle`
- `RedSquare`

Ta chỉ cần:

- `Circle`, `Square`
- `Red`, `Blue`

Rồi ghép chúng lại khi chạy chương trình.

Đây chính là lợi ích lớn nhất của Bridge:

> **tách hai chiều thay đổi ra khỏi nhau**.

---

# 8. Bản chất thật sự của Bridge

Bridge không chỉ là “một class chứa object khác”.

Điểm cốt lõi là:

- có **hai hệ phân cấp độc lập**
- nối chúng bằng composition
- để mỗi hệ có thể thay đổi riêng

Tức là:

- `Shape` thay đổi độc lập với `Color`
- `Remote` thay đổi độc lập với `Device`

---

# 9. Ví dụ rất thực tế: Remote và Device

Đây là ví dụ nổi tiếng nhất của Bridge.

## Implementor

```java
public interface Device {
    boolean isEnabled();
    void enable();
    void disable();
    int getVolume();
    void setVolume(int percent);
}
```

## Concrete Implementor: TV

```java
public class Tv implements Device {
    private boolean on = false;
    private int volume = 30;

    @Override
    public boolean isEnabled() {
        return on;
    }

    @Override
    public void enable() {
        on = true;
        System.out.println("TV bat");
    }

    @Override
    public void disable() {
        on = false;
        System.out.println("TV tat");
    }

    @Override
    public int getVolume() {
        return volume;
    }

    @Override
    public void setVolume(int percent) {
        volume = percent;
        System.out.println("TV volume = " + volume);
    }
}
```

## Concrete Implementor: Radio

```java
public class Radio implements Device {
    private boolean on = false;
    private int volume = 20;

    @Override
    public boolean isEnabled() {
        return on;
    }

    @Override
    public void enable() {
        on = true;
        System.out.println("Radio bat");
    }

    @Override
    public void disable() {
        on = false;
        System.out.println("Radio tat");
    }

    @Override
    public int getVolume() {
        return volume;
    }

    @Override
    public void setVolume(int percent) {
        volume = percent;
        System.out.println("Radio volume = " + volume);
    }
}
```

## Abstraction: Remote

```java
public class Remote {
    protected Device device;

    public Remote(Device device) {
        this.device = device;
    }

    public void togglePower() {
        if (device.isEnabled()) {
            device.disable();
        } else {
            device.enable();
        }
    }

    public void volumeUp() {
        device.setVolume(device.getVolume() + 10);
    }

    public void volumeDown() {
        device.setVolume(device.getVolume() - 10);
    }
}
```

## Refined Abstraction: AdvancedRemote

```java
public class AdvancedRemote extends Remote {
    public AdvancedRemote(Device device) {
        super(device);
    }

    public void mute() {
        device.setVolume(0);
        System.out.println("Mute");
    }
}
```

## Dùng

```java
public class Main {
    public static void main(String[] args) {
        Device tv = new Tv();
        Remote remote = new Remote(tv);

        remote.togglePower();
        remote.volumeUp();

        Device radio = new Radio();
        AdvancedRemote advancedRemote = new AdvancedRemote(radio);

        advancedRemote.togglePower();
        advancedRemote.mute();
    }
}
```

---

## Mermaid: Remote và Device chi tiết

```mermaid
sequenceDiagram
    participant Client
    participant Remote
    participant Device
    participant Tv

    Client->>Remote: volumeUp()
    Remote->>Device: getVolume()
    Device-->>Remote: currentVolume
    Remote->>Device: setVolume(currentVolume + 10)
    Device-->>Remote: done
    Remote-->>Client: completed
```

---

# 10. Điểm “ăn tiền” của ví dụ này

`Remote` không phụ thuộc vào `Tv` hay `Radio` cụ thể.

Nó chỉ phụ thuộc vào `Device`.

Còn `Tv`, `Radio` chỉ lo phần thực thi thật.

Kết quả là:

- thêm thiết bị mới: chỉ cần thêm `Device` implementation
- thêm loại remote mới: chỉ cần thêm lớp kế thừa `Remote`

Hai bên không khóa cứng nhau.

---

# 11. Nếu không dùng Bridge thì sao

Bạn có thể phải viết:

- `TvRemote`
- `RadioRemote`
- `AdvancedTvRemote`
- `AdvancedRadioRemote`

Nếu thêm `SmartRemote`:

- `SmartTvRemote`
- `SmartRadioRemote`

Nếu thêm `Projector`:

- `ProjectorRemote`
- `AdvancedProjectorRemote`
- `SmartProjectorRemote`

Số class tăng theo kiểu ma trận.

Bridge giúp tránh điều này.

---

# 12. Lợi ích của Bridge

## a) Giảm bùng nổ số lượng class

Không cần một class cho mỗi tổ hợp.

## b) Tách abstraction và implementation

Hai phần phát triển độc lập.

## c) Dễ mở rộng

Thêm một bên không làm ảnh hưởng nhiều tới bên còn lại.

## d) Composition tốt hơn inheritance cứng

Linh hoạt hơn rất nhiều.

---

# 13. Nhược điểm

## a) Thiết kế ban đầu khó hơn

Người mới thường thấy hơi trừu tượng.

## b) Tăng số lượng interface/lớp

Ít nhất ban đầu nhìn sẽ nhiều thành phần hơn.

## c) Không cần thiết với bài toán nhỏ

Nếu chỉ có 1-2 class đơn giản thì Bridge có thể là quá tay.

---

# 14. Khi nào nên dùng Bridge

Nên dùng khi:

- có hai chiều thay đổi độc lập
- kế thừa tạo ra quá nhiều class kết hợp
- muốn thay đổi implementation lúc runtime
- muốn ẩn chi tiết cài đặt khỏi abstraction

Ví dụ:

- remote và device
- shape và color
- message và sender
- notification và channel
- UI control và renderer
- document và export format

---

# 15. Khi nào không nên dùng

Không nên dùng khi:

- hệ thống rất nhỏ
- chỉ có một phía thay đổi
- không có nguy cơ bùng nổ số lượng class
- dùng kế thừa bình thường là đủ đơn giản

---

# 16. So sánh với Adapter

Đây là cặp rất dễ nhầm.

## Adapter

Mục tiêu:

- làm cho **hai interface không tương thích** làm việc được với nhau

Ví dụ:

- hệ thống cần `play()`
- class cũ chỉ có `playMp3()`

Adapter sẽ chuyển đổi interface.

## Bridge

Mục tiêu:

- **tách abstraction và implementation** để chúng thay đổi độc lập

Ví dụ:

- `Remote` tách khỏi `Device`

### Tóm gọn:

- Adapter: sửa sự không tương thích
- Bridge: thiết kế để tránh gắn chặt từ đầu

---

# 17. So sánh với Strategy

Bridge và Strategy cũng hơi giống nhau vì đều dùng composition.

## Strategy

Tập trung vào:

- thay đổi **thuật toán/hành vi**

Ví dụ:

- sắp xếp, thanh toán, nén dữ liệu

## Bridge

Tập trung vào:

- tách **hai hệ phân cấp độc lập**

Ví dụ:

- shape và color
- remote và device

### Tóm gọn:

- Strategy: thay đổi cách làm một việc
- Bridge: tách 2 chiều cấu trúc ra khỏi nhau

---

# 18. So sánh với Abstract Factory

## Abstract Factory

Dùng để tạo ra **họ object liên quan**

## Bridge

Dùng để tổ chức cấu trúc sao cho abstraction và implementation tách riêng

Tức là:

- Abstract Factory thuộc nhóm **creational**
- Bridge thuộc nhóm **structural**

---

# 19. Ví dụ thực tế backend: Notification và Channel

Giả sử bạn có:

## Loại thông báo

- `AlertNotification`
- `PromotionNotification`

## Kênh gửi

- `EmailSender`
- `SmsSender`

Nếu ghép cứng, bạn sẽ có:

- `AlertEmailNotification`
- `AlertSmsNotification`
- `PromotionEmailNotification`
- `PromotionSmsNotification`

Bridge giúp tách ra.

## Implementor

```java
public interface MessageSender {
    void sendMessage(String message);
}
```

## Concrete Implementor

```java
public class EmailSender implements MessageSender {
    @Override
    public void sendMessage(String message) {
        System.out.println("Gui email: " + message);
    }
}
```

```java
public class SmsSender implements MessageSender {
    @Override
    public void sendMessage(String message) {
        System.out.println("Gui SMS: " + message);
    }
}
```

## Abstraction

```java
public abstract class Notification {
    protected MessageSender sender;

    public Notification(MessageSender sender) {
        this.sender = sender;
    }

    public abstract void send(String message);
}
```

## Refined Abstraction

```java
public class AlertNotification extends Notification {
    public AlertNotification(MessageSender sender) {
        super(sender);
    }

    @Override
    public void send(String message) {
        sender.sendMessage("[ALERT] " + message);
    }
}
```

```java
public class PromotionNotification extends Notification {
    public PromotionNotification(MessageSender sender) {
        super(sender);
    }

    @Override
    public void send(String message) {
        sender.sendMessage("[PROMOTION] " + message);
    }
}
```

## Dùng

```java
public class Main {
    public static void main(String[] args) {
        Notification n1 = new AlertNotification(new EmailSender());
        n1.send("He thong sap bao tri");

        Notification n2 = new PromotionNotification(new SmsSender());
        n2.send("Giam gia 50%");
    }
}
```

---

## Mermaid: Notification và Channel

```mermaid
classDiagram
    class Notification {
        <<abstract>>
        #MessageSender sender
        +send(message)
    }

    class AlertNotification
    class PromotionNotification

    class MessageSender {
        <<interface>>
        +sendMessage(message)
    }

    class EmailSender
    class SmsSender

    AlertNotification --|> Notification
    PromotionNotification --|> Notification
    EmailSender ..|> MessageSender
    SmsSender ..|> MessageSender
    Notification --> MessageSender : bridge
```

---

# 20. Tại sao đây là Bridge

Vì có 2 chiều độc lập:

- loại notification
- kênh gửi

Bạn có thể thêm:

- `ReminderNotification`
- `ZaloSender`
- `PushSender`

mà không phải tạo mọi tổ hợp class mới.

---

# 21. Sai lầm người mới hay gặp

## a) Nhầm Bridge với Adapter

Bridge không phải để sửa interface không khớp.

## b) Dùng Bridge khi chưa có 2 chiều thay đổi độc lập

Lúc đó code bị phức tạp không cần thiết.

## c) Chỉ thấy composition nên nghĩ giống Decorator hoặc Strategy

Điểm khác biệt là Bridge tách **hai hệ phân cấp**.

## d) Không xác định rõ bên nào là abstraction, bên nào là implementation

Khiến mô hình bị mờ và khó hiểu.

---

# 22. Dấu hiệu nhận biết Bridge rất nhanh

Hãy tự hỏi:

> **“Mình có đang có 2 trục thay đổi độc lập không?”**

Ví dụ:

- loại đối tượng + cách hiển thị
- loại thông báo + kênh gửi
- điều khiển + thiết bị
- hình dạng + màu sắc

Nếu có, Bridge rất đáng cân nhắc.

---

# 23. Mẫu code ngắn gọn dễ nhớ

```java
interface Implementor {
    void operationImpl();
}

class ConcreteImplementorA implements Implementor {
    public void operationImpl() {
        System.out.println("Implementation A");
    }
}

class ConcreteImplementorB implements Implementor {
    public void operationImpl() {
        System.out.println("Implementation B");
    }
}

abstract class Abstraction {
    protected Implementor implementor;

    protected Abstraction(Implementor implementor) {
        this.implementor = implementor;
    }

    abstract void operation();
}

class RefinedAbstraction extends Abstraction {
    public RefinedAbstraction(Implementor implementor) {
        super(implementor);
    }

    @Override
    void operation() {
        System.out.print("Refined Abstraction -> ");
        implementor.operationImpl();
    }
}

public class Main {
    public static void main(String[] args) {
        Abstraction a1 = new RefinedAbstraction(new ConcreteImplementorA());
        Abstraction a2 = new RefinedAbstraction(new ConcreteImplementorB());

        a1.operation();
        a2.operation();
    }
}
```

---

# 24. Công thức nhớ 1 câu

> **Bridge tách phần “cái gì” khỏi phần “làm như thế nào”, rồi nối chúng lại bằng composition.**

---

# 25. Chốt cực ngắn

- Adapter: đổi interface để tương thích
- Bridge: tách hai chiều thay đổi để không bị ghép cứng

---

# 26. Bảng nhớ nhanh đến hiện tại

| Mẫu | Ý tưởng chính |
| --- | --- |
| Singleton | Chỉ có 1 object duy nhất |
| Factory Method | Tạo 1 loại object linh hoạt |
| Abstract Factory | Tạo cả họ object liên quan |
| Builder | Tạo object từng bước |
| Prototype | Sao chép object từ mẫu có sẵn |
| Adapter | Chuyển interface không tương thích |
| Bridge | Tách abstraction và implementation |

---

## Bảng so sánh nhanh: Adapter vs Bridge vs Strategy

| Pattern | Mục tiêu chính | Dấu hiệu nhận biết |
| --- | --- | --- |
| Adapter | Làm hai interface không tương thích làm việc với nhau | Có class cũ không khớp interface hệ thống cần |
| Bridge | Tách 2 chiều thay đổi độc lập | Số class có nguy cơ tăng theo ma trận |
| Strategy | Thay đổi thuật toán/hành vi | Muốn đổi cách thực hiện cùng một tác vụ |

---

# 27. Kết luận

Bridge trong Java là mẫu thiết kế rất mạnh khi hệ thống có **hai chiều thay đổi độc lập**. Nó giúp:

- tránh bùng nổ class
- giảm phụ thuộc chặt
- tăng khả năng mở rộng
- làm thiết kế linh hoạt hơn

Nhưng nó chỉ thật sự đáng dùng khi bài toán đủ lớn và có đúng “2 trục thay đổi”.

Bước tiếp theo hợp lý nhất trong nhóm structural patterns là **Decorator**, vì nó cũng rất hay bị nhầm với Adapter và Bridge.
