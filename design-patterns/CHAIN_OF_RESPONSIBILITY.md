# Chain of Responsibility trong Java

> **Chain of Responsibility** là mẫu thiết kế dùng để **chuyển một yêu cầu qua một chuỗi các đối tượng xử lý**, và **mỗi đối tượng trong chuỗi sẽ quyết định**:
>
> - tự xử lý yêu cầu
> - hoặc chuyển tiếp cho đối tượng tiếp theo
>
> Nói thật dễ hiểu:
>
> **Chain of Responsibility = chuyền request qua nhiều “trạm”, ai xử lý được thì xử lý.**

---

## Mục lục

- [1. Ý tưởng cốt lõi](#1-ý-tưởng-cốt-lõi)
- [2. Hình dung đời thường](#2-hình-dung-đời-thường)
- [3. Khi nào cần Chain of Responsibility](#3-khi-nào-cần-chain-of-responsibility)
- [4. Vấn đề nếu không dùng Chain of Responsibility](#4-vấn-đề-nếu-không-dùng-chain-of-responsibility)
- [5. Cấu trúc của Chain of Responsibility](#5-cấu-trúc-của-chain-of-responsibility)
- [6. Ý tưởng hoạt động](#6-ý-tưởng-hoạt-động)
- [7. Ví dụ cơ bản nhất: Approval Request](#7-ví-dụ-cơ-bản-nhất-approval-request)
- [8. Điều gì đang xảy ra](#8-điều-gì-đang-xảy-ra)
- [9. Đây là điểm mạnh nhất của Chain of Responsibility](#9-đây-là-điểm-mạnh-nhất-của-chain-of-responsibility)
- [10. Một ví dụ rất thực tế: Logger theo cấp độ](#10-một-ví-dụ-rất-thực-tế-logger-theo-cấp-độ)
- [11. Một biến thể quan trọng](#11-một-biến-thể-quan-trọng)
- [12. Ví dụ kiểu pipeline: Request filter](#12-ví-dụ-kiểu-pipeline-request-filter)
- [13. Điểm cần nhớ ở ví dụ pipeline](#13-điểm-cần-nhớ-ở-ví-dụ-pipeline)
- [14. Chain of Responsibility khác Observer thế nào](#14-chain-of-responsibility-khác-observer-thế-nào)
- [15. Chain of Responsibility khác Command thế nào](#15-chain-of-responsibility-khác-command-thế-nào)
- [16. Chain of Responsibility khác Strategy thế nào](#16-chain-of-responsibility-khác-strategy-thế-nào)
- [17. Chain of Responsibility khác Decorator thế nào](#17-chain-of-responsibility-khác-decorator-thế-nào)
- [18. Lợi ích của Chain of Responsibility](#18-lợi-ích-của-chain-of-responsibility)
- [19. Nhược điểm](#19-nhược-điểm)
- [20. Khi nào nên dùng](#20-khi-nào-nên-dùng)
- [21. Khi nào không nên dùng](#21-khi-nào-không-nên-dùng)
- [22. Chain of Responsibility trong Java thực tế](#22-chain-of-responsibility-trong-java-thực-tế)
- [23. Sai lầm người mới hay gặp](#23-sai-lầm-người-mới-hay-gặp)
- [24. Mẫu code ngắn gọn dễ nhớ](#24-mẫu-code-ngắn-gọn-dễ-nhớ)
- [25. Công thức nhớ 1 câu](#25-công-thức-nhớ-1-câu)
- [26. Chốt cực ngắn](#26-chốt-cực-ngắn)
- [27. Bảng nhớ nhanh đến hiện tại](#27-bảng-nhớ-nhanh-đến-hiện-tại)
- [28. Kết luận](#28-kết-luận)

---

## Sơ đồ tổng quan

### 1) Luồng xử lý cơ bản

```mermaid
flowchart LR
    C[Client gửi request] --> H1[Handler 1]
    H1 -->|Xử lý được| D1[Stop]
    H1 -->|Không xử lý được| H2[Handler 2]
    H2 -->|Xử lý được| D2[Stop]
    H2 -->|Không xử lý được| H3[Handler 3]
    H3 -->|Xử lý được| D3[Stop]
    H3 -->|Không xử lý được| E[Hết chuỗi / từ chối]
```

### 2) Ví dụ approval workflow

```mermaid
flowchart TD
    A[Leave Request] --> TL[TeamLead]
    TL -->|days <= 1| TL_OK[Approve]
    TL -->|days > 1| M[Manager]
    M -->|days <= 5| M_OK[Approve]
    M -->|days > 5| D[Director]
    D -->|days <= 10| D_OK[Approve]
    D -->|days > 10| DENY[Denied]
```

### 3) Biến thể pipeline

```mermaid
flowchart LR
    R[HTTP / Request] --> AU[Authentication]
    AU --> LG[Logging]
    LG --> VA[Validation]
    VA --> CT[Controller / Business Logic]
```

---

## 1. Ý tưởng cốt lõi

Giả sử bạn gửi một yêu cầu hỗ trợ trong công ty.

Yêu cầu đó có thể đi qua:

- nhân viên support level 1
- support level 2
- quản lý
- kỹ thuật viên cao cấp

Mỗi người sẽ xem:

- việc này mình xử lý được không?
- nếu được thì xử lý
- nếu không thì chuyển cho người tiếp theo

Đó chính là Chain of Responsibility.

---

## 2. Hình dung đời thường

Ví dụ bạn xin nghỉ phép.

Đơn có thể đi qua:

- team lead
- manager
- director

Tùy số ngày nghỉ:

- nghỉ 1 ngày: team lead duyệt được
- nghỉ 3 ngày: manager duyệt
- nghỉ 10 ngày: director duyệt

Bạn không cần biết chính xác ai sẽ duyệt.  
Bạn chỉ nộp đơn vào hệ thống, rồi nó đi qua chuỗi xử lý.

Đây là tinh thần của pattern này.

---

## 3. Khi nào cần Chain of Responsibility

Dùng khi:

- có nhiều đối tượng có thể xử lý cùng một loại request
- không muốn code gọi gắn chặt vào một handler cụ thể
- muốn truyền request qua nhiều bước xử lý
- muốn dễ thêm, bớt, đổi thứ tự các bước xử lý

Ví dụ rất hợp:

- phê duyệt đơn từ
- middleware xử lý request
- logger theo cấp độ
- validation pipeline
- authentication/authorization chain
- support escalation
- filter request/response

---

## 4. Vấn đề nếu không dùng Chain of Responsibility

Không dùng pattern này, code thường kiểu:

```java
if (days <= 1) {
    teamLead.approve(request);
} else if (days <= 5) {
    manager.approve(request);
} else {
    director.approve(request);
}
```

Vấn đề:

- nơi gọi phải biết toàn bộ logic phân quyền
- thêm cấp duyệt mới phải sửa code cũ
- logic dễ dồn cục vào một chỗ
- coupling cao

Chain of Responsibility giúp tách từng bước xử lý thành từng handler riêng.

---

## 5. Cấu trúc của Chain of Responsibility

Pattern này thường có:

### a) Handler

Interface hoặc abstract class chung cho các handler

### b) ConcreteHandler

Các handler cụ thể

### c) Client

Gửi request vào đầu chuỗi

```mermaid
classDiagram
    class Client
    class Handler {
        +setNext(handler)
        +handle(request)
    }
    class ConcreteHandlerA
    class ConcreteHandlerB
    class ConcreteHandlerC

    Client --> Handler : gửi request vào đầu chuỗi
    Handler <|-- ConcreteHandlerA
    Handler <|-- ConcreteHandlerB
    Handler <|-- ConcreteHandlerC
    Handler --> Handler : next
```

---

## 6. Ý tưởng hoạt động

Một handler thường có:

- tham chiếu đến handler tiếp theo
- method xử lý request

Kiểu như:

```java
if (mình xử lý được) {
    xử lý;
} else if (next != null) {
    next.handle(request);
}
```

Đây là cốt lõi của cả pattern.

---

## 7. Ví dụ cơ bản nhất: Approval Request

### Bước 1: Request

```java
public class LeaveRequest {
    private String employeeName;
    private int days;

    public LeaveRequest(String employeeName, int days) {
        this.employeeName = employeeName;
        this.days = days;
    }

    public String getEmployeeName() {
        return employeeName;
    }

    public int getDays() {
        return days;
    }
}
```

### Bước 2: Handler

```java
public abstract class Approver {
    protected Approver nextApprover;

    public void setNextApprover(Approver nextApprover) {
        this.nextApprover = nextApprover;
    }

    public abstract void approve(LeaveRequest request);
}
```

### Bước 3: ConcreteHandlers

#### TeamLead

```java
public class TeamLead extends Approver {
    @Override
    public void approve(LeaveRequest request) {
        if (request.getDays() <= 1) {
            System.out.println("TeamLead approved " + request.getEmployeeName() + "'s leave for " + request.getDays() + " day(s)");
        } else if (nextApprover != null) {
            nextApprover.approve(request);
        }
    }
}
```

#### Manager

```java
public class Manager extends Approver {
    @Override
    public void approve(LeaveRequest request) {
        if (request.getDays() <= 5) {
            System.out.println("Manager approved " + request.getEmployeeName() + "'s leave for " + request.getDays() + " day(s)");
        } else if (nextApprover != null) {
            nextApprover.approve(request);
        }
    }
}
```

#### Director

```java
public class Director extends Approver {
    @Override
    public void approve(LeaveRequest request) {
        if (request.getDays() <= 10) {
            System.out.println("Director approved " + request.getEmployeeName() + "'s leave for " + request.getDays() + " day(s)");
        } else {
            System.out.println("Leave request denied: too many days");
        }
    }
}
```

### Bước 4: Dùng

```java
public class Main {
    public static void main(String[] args) {
        Approver teamLead = new TeamLead();
        Approver manager = new Manager();
        Approver director = new Director();

        teamLead.setNextApprover(manager);
        manager.setNextApprover(director);

        LeaveRequest request1 = new LeaveRequest("Cat", 1);
        LeaveRequest request2 = new LeaveRequest("Tom", 4);
        LeaveRequest request3 = new LeaveRequest("Anna", 8);

        teamLead.approve(request1);
        teamLead.approve(request2);
        teamLead.approve(request3);
    }
}
```

### Kết quả mong đợi

```text
TeamLead approved Cat's leave for 1 day(s)
Manager approved Tom's leave for 4 day(s)
Director approved Anna's leave for 8 day(s)
```

---

## 8. Điều gì đang xảy ra

Khi gọi:

```java
teamLead.approve(request2);
```

thì:

- `TeamLead` xem có xử lý được không
- nếu không được, chuyển cho `Manager`
- `Manager` xem có xử lý được không
- nếu được, xử lý luôn

Client chỉ cần gửi request vào đầu chuỗi.

Client không cần biết:

- ai sẽ xử lý cuối cùng
- phải gọi ai tiếp theo

```mermaid
sequenceDiagram
    participant Client
    participant TeamLead
    participant Manager
    participant Director

    Client->>TeamLead: approve(request2: 4 days)
    TeamLead->>Manager: forward
    Manager-->>Client: approved
```

---

## 9. Đây là điểm mạnh nhất của Chain of Responsibility

Client **không gắn chặt** với handler cụ thể.

Nó chỉ biết:

```java
firstHandler.handle(request);
```

Còn request đi tới đâu, ai xử lý, dừng ở đâu là việc của chuỗi.

---

## 10. Một ví dụ rất thực tế: Logger theo cấp độ

Đây là ví dụ kinh điển.

Giả sử có các mức log:

- INFO
- DEBUG
- ERROR

Ta muốn:

- logger INFO xử lý log INFO
- logger DEBUG xử lý DEBUG
- logger ERROR xử lý ERROR

### Logger level

```java
public class LogLevel {
    public static final int INFO = 1;
    public static final int DEBUG = 2;
    public static final int ERROR = 3;
}
```

### Handler

```java
public abstract class Logger {
    protected int level;
    protected Logger nextLogger;

    public void setNextLogger(Logger nextLogger) {
        this.nextLogger = nextLogger;
    }

    public void logMessage(int level, String message) {
        if (this.level == level) {
            write(message);
        } else if (nextLogger != null) {
            nextLogger.logMessage(level, message);
        }
    }

    protected abstract void write(String message);
}
```

### Concrete Handlers

```java
public class InfoLogger extends Logger {
    public InfoLogger() {
        this.level = LogLevel.INFO;
    }

    @Override
    protected void write(String message) {
        System.out.println("INFO: " + message);
    }
}
```

```java
public class DebugLogger extends Logger {
    public DebugLogger() {
        this.level = LogLevel.DEBUG;
    }

    @Override
    protected void write(String message) {
        System.out.println("DEBUG: " + message);
    }
}
```

```java
public class ErrorLogger extends Logger {
    public ErrorLogger() {
        this.level = LogLevel.ERROR;
    }

    @Override
    protected void write(String message) {
        System.out.println("ERROR: " + message);
    }
}
```

### Dùng

```java
public class Main {
    public static void main(String[] args) {
        Logger infoLogger = new InfoLogger();
        Logger debugLogger = new DebugLogger();
        Logger errorLogger = new ErrorLogger();

        infoLogger.setNextLogger(debugLogger);
        debugLogger.setNextLogger(errorLogger);

        infoLogger.logMessage(LogLevel.INFO, "Application started");
        infoLogger.logMessage(LogLevel.DEBUG, "Debugging mode on");
        infoLogger.logMessage(LogLevel.ERROR, "Something went wrong");
    }
}
```

### Kết quả mong đợi

```text
INFO: Application started
DEBUG: Debugging mode on
ERROR: Something went wrong
```

---

## 11. Một biến thể quan trọng

Có 2 kiểu chuỗi xử lý rất hay gặp.

### Kiểu 1: Một handler xử lý rồi dừng

Ví dụ:

- đơn nghỉ phép
- một cấp duyệt xử lý xong là xong

Đây là kiểu “ai phù hợp thì xử lý”.

### Kiểu 2: Mỗi handler đều xử lý một phần rồi chuyển tiếp

Ví dụ:

- middleware web
- filter request
- validation pipeline

Kiểu này không phải “một người cuối cùng xử lý”, mà là “nhiều người cùng xử lý tuần tự”.

Đây cũng là Chain of Responsibility.

```mermaid
flowchart TD
    A[Chain of Responsibility]
    A --> B[Kiểu 1: Một handler xử lý rồi dừng]
    A --> C[Kiểu 2: Mỗi handler xử lý một phần rồi chuyển tiếp]
```

---

## 12. Ví dụ kiểu pipeline: Request filter

Giả sử request cần qua:

- authentication
- logging
- validation

Mỗi handler làm một việc rồi chuyển tiếp.

### Request

```java
public class Request {
    private String user;
    private String data;

    public Request(String user, String data) {
        this.user = user;
        this.data = data;
    }

    public String getUser() {
        return user;
    }

    public String getData() {
        return data;
    }
}
```

### Handler

```java
public abstract class RequestHandler {
    protected RequestHandler next;

    public void setNext(RequestHandler next) {
        this.next = next;
    }

    public void handle(Request request) {
        process(request);
        if (next != null) {
            next.handle(request);
        }
    }

    protected abstract void process(Request request);
}
```

### Concrete Handlers

```java
public class AuthHandler extends RequestHandler {
    @Override
    protected void process(Request request) {
        System.out.println("Authenticating user: " + request.getUser());
    }
}
```

```java
public class LogHandler extends RequestHandler {
    @Override
    protected void process(Request request) {
        System.out.println("Logging request: " + request.getData());
    }
}
```

```java
public class ValidationHandler extends RequestHandler {
    @Override
    protected void process(Request request) {
        System.out.println("Validating request data");
    }
}
```

### Dùng

```java
public class Main {
    public static void main(String[] args) {
        RequestHandler auth = new AuthHandler();
        RequestHandler log = new LogHandler();
        RequestHandler validation = new ValidationHandler();

        auth.setNext(log);
        log.setNext(validation);

        Request request = new Request("cat", "create order");
        auth.handle(request);
    }
}
```

### Kết quả mong đợi

```text
Authenticating user: cat
Logging request: create order
Validating request data
```

---

## 13. Điểm cần nhớ ở ví dụ pipeline

Ở đây:

- không phải một handler “giành” request
- mà nhiều handler cùng tham gia xử lý

Đây là biến thể cực phổ biến trong:

- HTTP filter
- servlet filter
- Spring Security chain
- interceptor chain

---

## 14. Chain of Responsibility khác Observer thế nào

### Observer

Một thay đổi xảy ra, nhiều object được thông báo

### Chain of Responsibility

Một request đi qua chuỗi handler

#### Tóm gọn

- Observer = broadcast
- Chain = chuyền dọc chuỗi

---

## 15. Chain of Responsibility khác Command thế nào

### Command

Đóng gói một hành động thành object

### Chain of Responsibility

Đưa request đi qua nhiều handler để xem ai xử lý

#### Tóm gọn

- Command = object hóa hành động
- Chain = chuyển hành động/request qua chuỗi

---

## 16. Chain of Responsibility khác Strategy thế nào

### Strategy

Chọn một cách làm cụ thể

### Chain of Responsibility

Không chọn trước một cách duy nhất, mà để request đi qua chuỗi handler

#### Tóm gọn

- Strategy = chọn một chiến lược
- Chain = đi qua nhiều người xử lý liên tiếp

---

## 17. Chain of Responsibility khác Decorator thế nào

Cấu trúc nhìn hơi giống nhau:

- đều có tham chiếu tới object tiếp theo
- đều gọi tiếp xuống dưới

Nhưng mục đích khác nhau.

### Decorator

- bọc object để thêm chức năng
- vẫn đại diện cho cùng một interface/object

### Chain of Responsibility

- tạo chuỗi xử lý request
- mỗi handler quyết định xử lý hay chuyển tiếp

#### Tóm gọn

- Decorator = bọc để tăng hành vi
- Chain = chuyền để xử lý request

---

## 18. Lợi ích của Chain of Responsibility

### a) Giảm coupling giữa client và handler cụ thể

Client chỉ cần biết điểm vào đầu chuỗi.

### b) Dễ thêm/bớt handler

Có thể cắm thêm bước mới khá dễ.

### c) Linh hoạt thứ tự xử lý

Chỉ cần đổi cách nối chuỗi.

### d) Phù hợp cho pipeline/middleware

Rất thực tế trong backend/web frameworks.

---

## 19. Nhược điểm

### a) Khó biết chính xác request sẽ được xử lý ở đâu

Phải lần theo chuỗi.

### b) Nếu cấu hình chuỗi sai, request có thể bị rơi

Ví dụ không handler nào xử lý.

### c) Debug có thể khó hơn

Nhất là chuỗi dài.

### d) Có thể gây dư thừa nếu bài toán nhỏ

Nếu chỉ 2 trường hợp đơn giản thì `if/else` đôi khi đủ.

---

## 20. Khi nào nên dùng

Nên dùng khi:

- có nhiều handler có thể xử lý request
- muốn tách từng bước xử lý thành module riêng
- cần middleware/filter pipeline
- muốn dễ gắn thêm logic trước/sau

Ví dụ:

- phê duyệt đơn
- logger
- request filter
- validation pipeline
- exception handling chain
- support escalation

---

## 21. Khi nào không nên dùng

Không nên dùng khi:

- chỉ có một nơi xử lý duy nhất
- luồng xử lý cực kỳ đơn giản
- việc dựng chuỗi làm code phức tạp hơn giá trị nó mang lại

---

## 22. Chain of Responsibility trong Java thực tế

Pattern này xuất hiện rất nhiều trong Java/framework:

- Servlet Filters
- Spring Security Filter Chain
- Interceptors
- Logging chains
- Exception resolvers
- Validation chains

Ví dụ trong web request:

- request vào
- qua auth filter
- qua CORS filter
- qua logging filter
- qua validation filter
- rồi mới tới controller

Đây chính là Chain of Responsibility kiểu pipeline.

---

## 23. Sai lầm người mới hay gặp

### a) Nhầm với Observer

Observer là phát thông báo cho nhiều nơi cùng lúc, còn Chain là chuyền dọc theo chuỗi.

### b) Không xử lý trường hợp cuối chuỗi

Có thể request đi hết mà không ai xử lý.

### c) Handler biết quá nhiều về handler khác

Làm chain bị phụ thuộc chặt.

### d) Chuỗi quá dài và khó quản lý

Cần đặt tên rõ ràng và cấu hình gọn.

---

## 24. Mẫu code ngắn gọn dễ nhớ

```java
abstract class Handler {
    protected Handler next;

    public void setNext(Handler next) {
        this.next = next;
    }

    public abstract void handle(String request);
}

class HandlerA extends Handler {
    @Override
    public void handle(String request) {
        if (request.equals("A")) {
            System.out.println("HandlerA processed request");
        } else if (next != null) {
            next.handle(request);
        }
    }
}

class HandlerB extends Handler {
    @Override
    public void handle(String request) {
        if (request.equals("B")) {
            System.out.println("HandlerB processed request");
        } else if (next != null) {
            next.handle(request);
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Handler a = new HandlerA();
        Handler b = new HandlerB();

        a.setNext(b);

        a.handle("B");
    }
}
```

### Kết quả mong đợi

```text
HandlerB processed request
```

---

## 25. Công thức nhớ 1 câu

**Chain of Responsibility cho phép một request đi qua một chuỗi handler, mỗi handler sẽ quyết định xử lý hay chuyển tiếp.**

---

## 26. Chốt cực ngắn

- Command: biến hành động thành object
- Observer: một thay đổi, nhiều nơi được báo
- Strategy: chọn cách làm
- Chain of Responsibility: chuyền request qua chuỗi người xử lý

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
| Observer | Một thay đổi, nhiều nơi được thông báo |
| Strategy | Một việc, nhiều cách làm |
| State | Một object, nhiều trạng thái hành vi |
| Template Method | Khung quy trình cố định, thay vài bước |
| Command | Biến hành động thành object |
| Chain of Responsibility | Chuyền request qua chuỗi handler |

---

## 28. Kết luận

Chain of Responsibility trong Java rất hữu ích khi bạn muốn:

- tách logic xử lý thành nhiều bước/handler
- giảm phụ thuộc giữa nơi gửi request và nơi xử lý
- dễ mở rộng hệ thống bằng cách thêm/bớt handler
- xây middleware, filter, approval workflow

Điểm cốt lõi cần nhớ là:

**request không cần biết ai xử lý nó; nó chỉ đi qua chuỗi cho tới khi được xử lý hoặc hết chuỗi.**

Bước tiếp theo hợp lý nhất là **Mediator** hoặc **Iterator**. Nếu muốn học liền mạch và dễ hiểu, mình khuyên tiếp theo là **Mediator** vì nó rất hay bị nhầm với Observer và Chain.
