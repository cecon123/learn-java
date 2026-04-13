# OBSERVER PATTERN TRONG JAVA

> Tài liệu này được biên soạn lại đầy đủ từ nội dung gốc bạn cung cấp, có bổ sung sơ đồ Mermaid và trình bày lại để dễ hình dung hơn, đồng thời vẫn giữ nguyên toàn bộ ý chính, ví dụ, và các phần so sánh quan trọng. Nguồn nội dung gốc: fileciteturn0file0

---

## Mục lục

- [1. Observer là gì?](#1-observer-là-gì)
- [2. Hình dung đời thường](#2-hình-dung-đời-thường)
- [3. Ý tưởng cốt lõi](#3-ý-tưởng-cốt-lõi)
- [4. Khi nào cần Observer](#4-khi-nào-cần-observer)
- [5. Vấn đề nếu không dùng Observer](#5-vấn-đề-nếu-không-dùng-observer)
- [6. Cấu trúc của Observer](#6-cấu-trúc-của-observer)
- [7. Ví dụ cơ bản nhất: Channel và Subscriber](#7-ví-dụ-cơ-bản-nhất-channel-và-subscriber)
- [8. Kết quả chạy ví dụ](#8-kết-quả-chạy-ví-dụ)
- [9. Điều hay ở ví dụ này](#9-điều-hay-ở-ví-dụ-này)
- [10. Một cách hiểu rất quan trọng](#10-một-cách-hiểu-rất-quan-trọng)
- [11. Ví dụ thực tế hơn: Giá cổ phiếu](#11-ví-dụ-thực-tế-hơn-giá-cổ-phiếu)
- [12. Push model và Pull model](#12-push-model-và-pull-model)
- [13. Ví dụ Pull model](#13-ví-dụ-pull-model)
- [14. Observer khác gì với gọi method trực tiếp](#14-observer-khác-gì-với-gọi-method-trực-tiếp)
- [15. Ưu điểm của Observer](#15-ưu-điểm-của-observer)
- [16. Nhược điểm của Observer](#16-nhược-điểm-của-observer)
- [17. Khi nào nên dùng Observer](#17-khi-nào-nên-dùng-observer)
- [18. Khi nào không nên dùng](#18-khi-nào-không-nên-dùng)
- [19. Observer khác Publisher-Subscriber thế nào](#19-observer-khác-publisher-subscriber-thế-nào)
- [20. Observer khác Mediator thế nào](#20-observer-khác-mediator-thế-nào)
- [21. Observer khác Chain of Responsibility thế nào](#21-observer-khác-chain-of-responsibility-thế-nào)
- [22. Observer trong Java thực tế](#22-observer-trong-java-thực-tế)
- [23. Ví dụ rất thực tế: Order status](#23-ví-dụ-rất-thực-tế-order-status)
- [24. Sai lầm người mới hay gặp](#24-sai-lầm-người-mới-hay-gặp)
- [25. Mẫu code ngắn gọn dễ nhớ](#25-mẫu-code-ngắn-gọn-dễ-nhớ)
- [26. Công thức nhớ 1 câu](#26-công-thức-nhớ-1-câu)
- [27. Chốt cực ngắn](#27-chốt-cực-ngắn)
- [28. Bảng nhớ nhanh đến hiện tại](#28-bảng-nhớ-nhanh-đến-hiện-tại)
- [29. Kết luận](#29-kết-luận)

---

## 1. Observer là gì?

Observer trong Java là mẫu thiết kế dùng để tạo quan hệ **một-nhiều** giữa các object.

Nói rất dễ hiểu:

- có **1 object chính** thay đổi trạng thái
- có **nhiều object khác** đang “theo dõi” nó
- khi object chính thay đổi, tất cả object theo dõi sẽ được **thông báo tự động**

Nói ngắn gọn:

> **Observer = cơ chế đăng ký theo dõi và nhận thông báo khi có thay đổi.**

### Sơ đồ tư duy nhanh

```mermaid
flowchart TD
    A[Subject thay đổi trạng thái] --> B[notifyObservers]
    B --> C[Observer 1 nhận update]
    B --> D[Observer 2 nhận update]
    B --> E[Observer 3 nhận update]
```

---

## 2. Hình dung đời thường

Ví dụ bạn theo dõi một kênh YouTube.

- Kênh YouTube là **Subject**
- Người đăng ký kênh là **Observers**

Khi kênh đăng video mới:

- tất cả người đăng ký sẽ nhận thông báo

Họ không cần đi kiểm tra thủ công từng phút.

Đó chính là tư duy của Observer.

### Hình dung bằng sơ đồ

```mermaid
flowchart LR
    Channel[YouTube Channel<br/>Subject] -->|video mới| Notify[Thông báo]
    Notify --> Sub1[Subscriber Cat]
    Notify --> Sub2[Subscriber Tom]
    Notify --> Sub3[Subscriber Alice]
```

---

## 3. Ý tưởng cốt lõi

Observer pattern có 2 phía:

### a) Subject

Object trung tâm, giữ danh sách người theo dõi.

### b) Observer

Những object đăng ký nhận thông báo.

### Quy trình

- Observer đăng ký với Subject
- Subject thay đổi trạng thái
- Subject gọi `notify`
- mọi Observer được cập nhật

### Luồng hoạt động

```mermaid
sequenceDiagram
    participant O1 as Observer 1
    participant O2 as Observer 2
    participant S as Subject

    O1->>S: subscribe(this)
    O2->>S: subscribe(this)
    S->>S: state changed
    S->>O1: update(...)
    S->>O2: update(...)
```

---

## 4. Khi nào cần Observer

Dùng khi:

- một object thay đổi và nhiều object khác cần biết
- muốn cơ chế event / notification
- muốn giảm phụ thuộc chặt giữa bên phát sự kiện và bên nhận
- nhiều nơi cần phản ứng với cùng một thay đổi

### Ví dụ rất hợp

- hệ thống thông báo
- UI event
- giá cổ phiếu thay đổi
- chat app
- trạng thái đơn hàng
- nút bấm trong giao diện
- model thay đổi và view tự cập nhật

---

## 5. Vấn đề nếu không dùng Observer

Không dùng Observer, object chính có thể phải gọi trực tiếp từng đối tượng:

```java
emailService.send();
smsService.send();
appNotificationService.send();
```

### Vấn đề

- object chính biết quá nhiều về các bên nhận
- thêm bên nhận mới phải sửa code cũ
- coupling cao

Observer giúp tách ra:

- Subject chỉ biết nó có danh sách observer
- không cần biết chi tiết từng observer làm gì

### So sánh nhanh

```mermaid
flowchart TB
    subgraph KhongDungObserver["Không dùng Observer"]
        A1[Subject] --> B1[EmailService]
        A1 --> C1[SmsService]
        A1 --> D1[PushService]
    end

    subgraph DungObserver["Dùng Observer"]
        A2[Subject] --> B2[Observer Interface]
        B2 --> C2[EmailObserver]
        B2 --> D2[SmsObserver]
        B2 --> E2[PushObserver]
    end
```

---

## 6. Cấu trúc của Observer

Observer pattern thường có:

### a) Subject interface

Khai báo:

- đăng ký observer
- hủy đăng ký
- gửi thông báo

### b) ConcreteSubject

Subject thật sự, giữ trạng thái và danh sách observer.

### c) Observer interface

Khai báo method `update()`.

### d) ConcreteObserver

Các observer cụ thể, phản ứng khi có thay đổi.

### Sơ đồ cấu trúc

```mermaid
classDiagram
    class Subject {
        <<interface>>
        +subscribe(observer)
        +unsubscribe(observer)
        +notifyObservers()
    }

    class Observer {
        <<interface>>
        +update(data)
    }

    class ConcreteSubject {
        -observers: List~Observer~
        -state
        +subscribe(observer)
        +unsubscribe(observer)
        +notifyObservers()
        +setState(data)
    }

    class ConcreteObserverA {
        +update(data)
    }

    class ConcreteObserverB {
        +update(data)
    }

    Subject <|.. ConcreteSubject
    Observer <|.. ConcreteObserverA
    Observer <|.. ConcreteObserverB
    ConcreteSubject --> Observer : notifies
```

---

## 7. Ví dụ cơ bản nhất: Channel và Subscriber

### Bước 1: Observer

```java
public interface Observer {
    void update(String videoTitle);
}
```

### Bước 2: Subject

```java
public interface Subject {
    void subscribe(Observer observer);
    void unsubscribe(Observer observer);
    void notifyObservers();
}
```

### Bước 3: ConcreteSubject

```java
import java.util.ArrayList;
import java.util.List;

public class YouTubeChannel implements Subject {
    private List<Observer> subscribers = new ArrayList<>();
    private String latestVideo;

    @Override
    public void subscribe(Observer observer) {
        subscribers.add(observer);
    }

    @Override
    public void unsubscribe(Observer observer) {
        subscribers.remove(observer);
    }

    @Override
    public void notifyObservers() {
        for (Observer observer : subscribers) {
            observer.update(latestVideo);
        }
    }

    public void uploadVideo(String title) {
        this.latestVideo = title;
        System.out.println("Channel uploaded: " + title);
        notifyObservers();
    }
}
```

### Bước 4: ConcreteObserver

```java
public class Subscriber implements Observer {
    private String name;

    public Subscriber(String name) {
        this.name = name;
    }

    @Override
    public void update(String videoTitle) {
        System.out.println(name + " received notification: New video - " + videoTitle);
    }
}
```

### Bước 5: Dùng

```java
public class Main {
    public static void main(String[] args) {
        YouTubeChannel channel = new YouTubeChannel();

        Observer sub1 = new Subscriber("Cat");
        Observer sub2 = new Subscriber("Tom");

        channel.subscribe(sub1);
        channel.subscribe(sub2);

        channel.uploadVideo("Observer Pattern in Java");
    }
}
```

### Luồng ví dụ này

```mermaid
sequenceDiagram
    participant Main
    participant Channel as YouTubeChannel
    participant Cat as Subscriber(Cat)
    participant Tom as Subscriber(Tom)

    Main->>Channel: subscribe(Cat)
    Main->>Channel: subscribe(Tom)
    Main->>Channel: uploadVideo("Observer Pattern in Java")
    Channel->>Channel: latestVideo = title
    Channel->>Cat: update("Observer Pattern in Java")
    Channel->>Tom: update("Observer Pattern in Java")
```

---

## 8. Kết quả chạy ví dụ

```java
Channel uploaded: Observer Pattern in Java
Cat received notification: New video - Observer Pattern in Java
Tom received notification: New video - Observer Pattern in Java
```

---

## 9. Điều hay ở ví dụ này

`YouTubeChannel` không cần biết:

- subscriber là ai cụ thể
- họ xử lý thông báo kiểu gì

Nó chỉ biết:

- có danh sách `Observer`
- gọi `update()` cho từng người

Đó là điểm mạnh của Observer:

> **giảm phụ thuộc giữa bên phát và bên nhận.**

---

## 10. Một cách hiểu rất quan trọng

Observer là kiểu:

> **publish-subscribe đơn giản trong cùng tiến trình**

Tức là:

- có bên phát thông tin
- có bên đăng ký nhận thông tin
- khi có thay đổi thì phát thông báo

Đây là nền tảng của rất nhiều cơ chế event.

---

## 11. Ví dụ thực tế hơn: Giá cổ phiếu

Giả sử có một mã cổ phiếu.

Khi giá thay đổi:

- app điện thoại cần cập nhật
- bảng điện tử cần cập nhật
- bot cảnh báo cần cập nhật

### Observer

```java
public interface StockObserver {
    void update(double price);
}
```

### Subject

```java
public interface StockSubject {
    void registerObserver(StockObserver observer);
    void removeObserver(StockObserver observer);
    void notifyObservers();
}
```

### ConcreteSubject

```java
import java.util.ArrayList;
import java.util.List;

public class Stock implements StockSubject {
    private List<StockObserver> observers = new ArrayList<>();
    private double price;
    private String symbol;

    public Stock(String symbol) {
        this.symbol = symbol;
    }

    @Override
    public void registerObserver(StockObserver observer) {
        observers.add(observer);
    }

    @Override
    public void removeObserver(StockObserver observer) {
        observers.remove(observer);
    }

    @Override
    public void notifyObservers() {
        for (StockObserver observer : observers) {
            observer.update(price);
        }
    }

    public void setPrice(double price) {
        this.price = price;
        System.out.println(symbol + " new price: " + price);
        notifyObservers();
    }
}
```

### ConcreteObservers

```java
public class MobileAppDisplay implements StockObserver {
    @Override
    public void update(double price) {
        System.out.println("Mobile app updated: " + price);
    }
}
```

```java
public class AlertSystem implements StockObserver {
    @Override
    public void update(double price) {
        if (price > 100) {
            System.out.println("Alert: price is above 100!");
        }
    }
}
```

### Dùng

```java
public class Main {
    public static void main(String[] args) {
        Stock stock = new Stock("ABC");

        stock.registerObserver(new MobileAppDisplay());
        stock.registerObserver(new AlertSystem());

        stock.setPrice(95);
        stock.setPrice(120);
    }
}
```

### Luồng cập nhật giá cổ phiếu

```mermaid
sequenceDiagram
    participant Main
    participant Stock
    participant Mobile as MobileAppDisplay
    participant Alert as AlertSystem

    Main->>Stock: registerObserver(Mobile)
    Main->>Stock: registerObserver(Alert)
    Main->>Stock: setPrice(95)
    Stock->>Mobile: update(95)
    Stock->>Alert: update(95)
    Main->>Stock: setPrice(120)
    Stock->>Mobile: update(120)
    Stock->>Alert: update(120)
```

---

## 12. Push model và Pull model

Đây là phần khá quan trọng.

Có 2 cách phổ biến để subject cập nhật observer.

### a) Push model

Subject gửi dữ liệu cần thiết trực tiếp cho observer.

Ví dụ:

```java
void update(String videoTitle)
```

Hoặc:

```java
void update(double price)
```

#### Ưu điểm

- đơn giản
- observer nhận ngay dữ liệu cần dùng

#### Nhược điểm

- subject phải quyết định gửi gì
- đôi khi gửi thừa dữ liệu

### b) Pull model

Subject chỉ báo “tôi thay đổi rồi”, còn observer tự lấy dữ liệu.

Ví dụ:

```java
void update()
```

Rồi trong observer:

```java
subject.getPrice();
```

#### Ưu điểm

- linh hoạt hơn
- observer tự quyết định cần lấy gì

#### Nhược điểm

- observer cần giữ tham chiếu đến subject
- có thể phải gọi thêm method để lấy dữ liệu

### So sánh trực quan

```mermaid
flowchart LR
    A[Subject thay đổi]
    A --> B[Push model<br/>gửi luôn dữ liệu]
    A --> C[Pull model<br/>chỉ báo thay đổi]

    B --> D[Observer nhận data trực tiếp]
    C --> E[Observer tự gọi getData()]
```

| Kiểu | Subject gửi gì | Observer làm gì |
| --- | --- | --- |
| Push | Dữ liệu cụ thể | Nhận và xử lý ngay |
| Pull | Tín hiệu thay đổi | Tự lấy dữ liệu từ Subject |

---

## 13. Ví dụ Pull model

### Observer

```java
public interface Observer {
    void update();
}
```

### Subject

```java
import java.util.ArrayList;
import java.util.List;

public class NewsAgency {
    private List<Observer> observers = new ArrayList<>();
    private String news;

    public void addObserver(Observer observer) {
        observers.add(observer);
    }

    public void setNews(String news) {
        this.news = news;
        notifyObservers();
    }

    public String getNews() {
        return news;
    }

    private void notifyObservers() {
        for (Observer observer : observers) {
            observer.update();
        }
    }
}
```

### Observer cụ thể

```java
public class NewsChannel implements Observer {
    private String name;
    private NewsAgency agency;

    public NewsChannel(String name, NewsAgency agency) {
        this.name = name;
        this.agency = agency;
    }

    @Override
    public void update() {
        System.out.println(name + " received news: " + agency.getNews());
    }
}
```

### Luồng Pull model

```mermaid
sequenceDiagram
    participant Agency as NewsAgency
    participant Channel as NewsChannel

    Agency->>Channel: update()
    Channel->>Agency: getNews()
    Agency-->>Channel: news
```

---

## 14. Observer khác gì với gọi method trực tiếp

Không dùng Observer:

- subject biết rõ email service, sms service, push service...

Dùng Observer:

- subject chỉ biết interface `Observer`

Điều này giúp:

- dễ thêm observer mới
- ít sửa code subject
- dễ mở rộng hơn

---

## 15. Ưu điểm của Observer

### a) Loose coupling

Subject không phụ thuộc chặt vào observer cụ thể.

### b) Dễ mở rộng

Muốn thêm observer mới chỉ cần implement interface `Observer`.

### c) Hỗ trợ event-driven programming

Rất phù hợp với UI, notification, message flow.

### d) Một thay đổi, nhiều phản ứng

Rất tự nhiên cho hệ thống phát sự kiện.

---

## 16. Nhược điểm của Observer

### a) Khó theo dõi luồng chương trình hơn

Một thay đổi có thể kéo theo rất nhiều observer chạy.

### b) Nếu có quá nhiều observer thì có thể ảnh hưởng hiệu năng

Nhất là notify liên tục.

### c) Dễ gây memory leak nếu không unsubscribe đúng cách

Subject giữ tham chiếu đến observer.

### d) Có thể tạo vòng lặp cập nhật

Ví dụ observer cập nhật ngược lại subject.

---

## 17. Khi nào nên dùng Observer

Nên dùng khi:

- có quan hệ một-nhiều
- cần thông báo thay đổi tự động
- muốn event-driven
- có nhiều màn hình, module, service cùng phản ứng với một sự kiện

### Ví dụ

- MVC: model thay đổi thì view cập nhật
- đơn hàng đổi trạng thái thì email, SMS, log cùng chạy
- chat room có nhiều user theo dõi
- hệ thống sensor / monitoring

---

## 18. Khi nào không nên dùng

Không nên dùng khi:

- chỉ có một nơi cần phản ứng
- luồng xử lý rất đơn giản
- việc thêm subscribe/unsubscribe làm code rối hơn lợi ích đạt được

---

## 19. Observer khác Publisher-Subscriber thế nào

Hai khái niệm này gần nhau nhưng không hoàn toàn giống.

### Observer

Thường là:

- trong cùng process
- subject giữ trực tiếp danh sách observer
- gọi method trực tiếp

### Pub-Sub

Thường là:

- qua message broker / event bus
- publisher không biết subscriber
- subscriber cũng không cần biết publisher cụ thể

Ví dụ:

- Kafka
- RabbitMQ
- Redis Pub/Sub

### Tóm gọn

- Observer = publish-subscribe kiểu trực tiếp, đơn giản
- Pub-Sub = tách rời hơn, quy mô lớn hơn

### So sánh nhanh

| Tiêu chí | Observer | Pub-Sub |
| --- | --- | --- |
| Phạm vi | Thường trong cùng process | Thường qua broker / bus |
| Quan hệ | Subject giữ danh sách observer | Publisher không giữ subscriber trực tiếp |
| Cách giao tiếp | Gọi method trực tiếp | Qua hạ tầng trung gian |
| Mức độ tách rời | Vừa phải | Cao hơn |
| Quy mô | Nhỏ đến vừa | Vừa đến lớn |

---

## 20. Observer khác Mediator thế nào

### Observer

Một subject phát thay đổi cho nhiều observer.

### Mediator

Một mediator đứng giữa điều phối giao tiếp giữa nhiều object.

### Tóm gọn

- Observer = thông báo thay đổi
- Mediator = trung tâm điều phối tương tác

---

## 21. Observer khác Chain of Responsibility thế nào

### Observer

Một sự kiện có thể đến **nhiều người nhận**.

### Chain of Responsibility

Một request đi qua **chuỗi handler**, thường đến một handler phù hợp.

### Tóm gọn

- Observer = broadcast
- Chain = chuyền dọc theo chuỗi

---

## 22. Observer trong Java thực tế

Java cũ từng có:

- `java.util.Observer`
- `java.util.Observable`

Nhưng cặp này đã bị xem là không còn phù hợp và bị deprecate từ lâu.

Trong Java hiện đại, người ta thường:

- tự viết interface observer/subject
- hoặc dùng framework/event bus
- hoặc dùng reactive programming

Ví dụ trong GUI:

- Swing listener
- JavaFX property listener

Đều mang tinh thần Observer.

---

## 23. Ví dụ rất thực tế: Order status

Giả sử đơn hàng đổi trạng thái sang `SHIPPED`.

Nhiều thứ cần phản ứng:

- gửi email
- gửi SMS
- ghi log
- cập nhật dashboard

Dùng Observer sẽ rất hợp.

### Observer

```java
public interface OrderObserver {
    void update(String status);
}
```

### Subject

```java
import java.util.ArrayList;
import java.util.List;

public class Order {
    private List<OrderObserver> observers = new ArrayList<>();
    private String status;

    public void addObserver(OrderObserver observer) {
        observers.add(observer);
    }

    public void setStatus(String status) {
        this.status = status;
        notifyObservers();
    }

    private void notifyObservers() {
        for (OrderObserver observer : observers) {
            observer.update(status);
        }
    }
}
```

### Observers

```java
public class EmailNotifier implements OrderObserver {
    @Override
    public void update(String status) {
        System.out.println("Send email: order status = " + status);
    }
}
```

```java
public class SmsNotifier implements OrderObserver {
    @Override
    public void update(String status) {
        System.out.println("Send SMS: order status = " + status);
    }
}
```

```java
public class AuditLogger implements OrderObserver {
    @Override
    public void update(String status) {
        System.out.println("Log status change: " + status);
    }
}
```

### Dùng

```java
public class Main {
    public static void main(String[] args) {
        Order order = new Order();
        order.addObserver(new EmailNotifier());
        order.addObserver(new SmsNotifier());
        order.addObserver(new AuditLogger());

        order.setStatus("SHIPPED");
    }
}
```

### Luồng cập nhật trạng thái đơn hàng

```mermaid
flowchart TD
    A[Order.setStatus SHIPPED] --> B[notifyObservers]
    B --> C[EmailNotifier.update]
    B --> D[SmsNotifier.update]
    B --> E[AuditLogger.update]
    B --> F[DashboardObserver.update<br/>nếu có]
```

---

## 24. Sai lầm người mới hay gặp

### a) Quên unsubscribe

Có thể giữ observer không còn dùng nữa.

### b) Subject biết quá nhiều về observer cụ thể

Làm mất ý nghĩa loose coupling.

### c) Notify quá nhiều lần không cần thiết

Gây lãng phí tài nguyên.

### d) Để observer cập nhật ngược lại subject bừa bãi

Có thể gây vòng lặp.

### Checklist tránh lỗi

- luôn nghĩ đến vòng đời của observer
- chỉ notify khi thật sự có thay đổi quan trọng
- để subject phụ thuộc vào interface, không phụ thuộc vào class cụ thể
- cẩn thận nếu observer có thể làm thay đổi lại subject

---

## 25. Mẫu code ngắn gọn dễ nhớ

```java
interface Observer {
    void update(String message);
}

interface Subject {
    void addObserver(Observer observer);
    void removeObserver(Observer observer);
    void notifyObservers();
}

class ConcreteSubject implements Subject {
    private java.util.List<Observer> observers = new java.util.ArrayList<>();
    private String message;

    public void setMessage(String message) {
        this.message = message;
        notifyObservers();
    }

    @Override
    public void addObserver(Observer observer) {
        observers.add(observer);
    }

    @Override
    public void removeObserver(Observer observer) {
        observers.remove(observer);
    }

    @Override
    public void notifyObservers() {
        for (Observer observer : observers) {
            observer.update(message);
        }
    }
}

class ConcreteObserver implements Observer {
    private String name;

    public ConcreteObserver(String name) {
        this.name = name;
    }

    @Override
    public void update(String message) {
        System.out.println(name + " received: " + message);
    }
}

public class Main {
    public static void main(String[] args) {
        ConcreteSubject subject = new ConcreteSubject();

        subject.addObserver(new ConcreteObserver("Cat"));
        subject.addObserver(new ConcreteObserver("Tom"));

        subject.setMessage("Hello Observer");
    }
}
```

---

## 26. Công thức nhớ 1 câu

> **Observer cho phép nhiều object tự động nhận thông báo khi một object khác thay đổi.**

---

## 27. Chốt cực ngắn

- Facade: đơn giản hóa hệ thống
- Proxy: kiểm soát truy cập
- Composite: cấu trúc cây
- Observer: đăng ký theo dõi và nhận thông báo khi có thay đổi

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

---

## 29. Kết luận

Observer trong Java là mẫu thiết kế rất quan trọng vì nó xuất hiện ở rất nhiều nơi:

- event handling
- notification system
- UI
- MVC/MVVM
- monitoring
- domain events

Điểm cốt lõi cần nhớ là:

> **một object thay đổi, nhiều object khác được thông báo tự động mà không bị phụ thuộc chặt vào nhau.**

Bước tiếp theo rất hợp lý là **Strategy**, vì nó cũng cực phổ biến và rất hay bị đem ra so với Observer trong một số hệ thống.

---

## Tóm tắt 30 giây

- **Bản chất:** một object đổi trạng thái, nhiều object khác được báo tự động
- **Thành phần chính:** `Subject` + `Observer`
- **Điểm mạnh:** loose coupling, dễ mở rộng, hợp event-driven
- **Rủi ro:** khó theo dõi luồng, dễ leak nếu quên unsubscribe, có thể notify quá nhiều
- **Ứng dụng:** UI, notification, stock price, order status, MVC

### Sơ đồ chốt cuối

```mermaid
mindmap
  root((Observer))
    Ban chat
      Mot thay doi
      Nhieu noi nhan thong bao
    Thanh phan
      Subject
      Observer
      ConcreteSubject
      ConcreteObserver
    Loi ich
      Loose coupling
      Mo rong de
      Event driven
    Rui ro
      Kho debug
      Memory leak
      Notify qua nhieu
    Ung dung
      UI
      Notification
      Stock
      Order Status
      MVC
```
