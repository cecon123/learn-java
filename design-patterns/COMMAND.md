# Command Pattern trong Java

> **Định nghĩa ngắn gọn:** Command trong Java là mẫu thiết kế dùng để **đóng gói một yêu cầu/hành động thành một object**.  
> Nói rất dễ hiểu: **Command = biến “việc cần làm” thành một object.**

Nhờ vậy, bạn có thể:

- truyền hành động đi chỗ khác
- lưu lại hành động
- xếp hàng hành động
- undo/redo
- gán hành động cho nút bấm
- tách nơi phát lệnh khỏi nơi thực hiện lệnh

---

## Mục lục

1. [Ý tưởng cốt lõi](#1-ý-tưởng-cốt-lõi)
2. [Hình dung đời thường](#2-hình-dung-đời-thường)
3. [Khi nào cần Command](#3-khi-nào-cần-command)
4. [Các thành phần chính của Command](#4-các-thành-phần-chính-của-command)
5. [Ví dụ cơ bản nhất: Remote điều khiển đèn](#5-ví-dụ-cơ-bản-nhất-remote-điều-khiển-đèn)
6. [Điều gì đang xảy ra](#6-điều-gì-đang-xảy-ra)
7. [Bản chất của Command](#7-bản-chất-của-command)
8. [Vấn đề nếu không dùng Command](#8-vấn-đề-nếu-không-dùng-command)
9. [Ví dụ thực tế hơn: Text Editor](#9-ví-dụ-thực-tế-hơn-text-editor)
10. [Điều hay ở ví dụ này](#10-điều-hay-ở-ví-dụ-này)
11. [Command khác Strategy thế nào](#11-command-khác-strategy-thế-nào)
12. [Command khác Observer thế nào](#12-command-khác-observer-thế-nào)
13. [Command khác State thế nào](#13-command-khác-state-thế-nào)
14. [Command khác Template Method thế nào](#14-command-khác-template-method-thế-nào)
15. [Command rất mạnh ở đâu](#15-command-rất-mạnh-ở-đâu)
16. [Undo trong Command](#16-undo-trong-command)
17. [Macro Command là gì](#17-macro-command-là-gì)
18. [Queue Command](#18-queue-command)
19. [Logging / Audit](#19-logging--audit)
20. [Ví dụ thực tế backend: Order command](#20-ví-dụ-thực-tế-backend-order-command)
21. [Lợi ích lớn nhất của Command](#21-lợi-ích-lớn-nhất-của-command)
22. [Nhược điểm](#22-nhược-điểm)
23. [Command trong Java hiện đại](#23-command-trong-java-hiện-đại)
24. [Khi nào nên dùng Command](#24-khi-nào-nên-dùng-command)
25. [Khi nào không nên dùng](#25-khi-nào-không-nên-dùng)
26. [Sai lầm người mới hay gặp](#26-sai-lầm-người-mới-hay-gặp)
27. [Mẫu code ngắn gọn dễ nhớ](#27-mẫu-code-ngắn-gọn-dễ-nhớ)
28. [Công thức nhớ 1 câu](#28-công-thức-nhớ-1-câu)
29. [Chốt cực ngắn](#29-chốt-cực-ngắn)
30. [Bảng nhớ nhanh đến hiện tại](#30-bảng-nhớ-nhanh-đến-hiện-tại)
31. [Kết luận](#31-kết-luận)

---

## Sơ đồ tổng quan

### Command pattern hoạt động như thế nào

```mermaid
flowchart LR
    A[Client] --> B[ConcreteCommand]
    B --> C[Receiver]
    D[Invoker] -->|execute()| B
```

### Dòng chảy lệnh dễ hình dung

```mermaid
sequenceDiagram
    participant Client
    participant Invoker
    participant Command
    participant Receiver

    Client->>Invoker: gán command
    Client->>Invoker: pressButton()
    Invoker->>Command: execute()
    Command->>Receiver: gọi hành động thật
    Receiver-->>Command: hoàn tất
    Command-->>Invoker: xong
```

### Vai trò trong ví dụ nhà hàng

```mermaid
flowchart TD
    A[Khách hàng] -->|gọi món| B[Tờ order]
    B --> C[Nhân viên phục vụ]
    C -->|chuyển lệnh| D[Bếp]
```

---

# 1. Ý tưởng cốt lõi

Giả sử bạn có một cái remote.

Khi bấm nút:

- nút 1 bật đèn
- nút 2 tắt đèn
- nút 3 bật quạt

Nếu code thẳng trong nút bấm, nút sẽ phải biết rất rõ:

- gọi object nào
- gọi method nào
- truyền tham số gì

Command pattern nói rằng:

- mỗi hành động là một object riêng
- nút bấm chỉ cần gọi:

```java
command.execute();
```

Nó không cần biết bên dưới là:

- bật đèn
- tắt đèn
- mở nhạc
- lưu file

---

# 2. Hình dung đời thường

Ví dụ bạn đi ăn ở nhà hàng.

Có các vai trò:

- **khách hàng** gọi món
- **nhân viên phục vụ** nhận order
- **bếp** thực hiện nấu món

Trong đó:

- tờ order chính là **Command**
- khách không vào bếp nấu
- phục vụ không tự nấu
- phục vụ chỉ cầm “lệnh” đưa cho bếp

Đây là cách rất đúng chất Command:

- người ra lệnh
- lệnh
- người thực hiện

---

# 3. Khi nào cần Command

Dùng khi:

- muốn tách nơi gọi lệnh và nơi thực hiện lệnh
- muốn gán hành động linh hoạt cho button/menu/job
- muốn hỗ trợ undo/redo
- muốn queue các tác vụ
- muốn log lịch sử hành động
- muốn biến hành động thành dữ liệu có thể truyền đi/lưu lại

Ví dụ rất hợp:

- nút bấm UI
- menu action
- remote control
- editor command
- transaction
- job queue
- task scheduler

---

# 4. Các thành phần chính của Command

Command pattern thường có 4 phần:

## a) Command

Interface chung cho mọi lệnh

Ví dụ:

```java
void execute();
```

---

## b) ConcreteCommand

Các lệnh cụ thể

Ví dụ:

- `LightOnCommand`
- `LightOffCommand`
- `SaveFileCommand`

---

## c) Receiver

Object thật sự biết cách làm việc

Ví dụ:

- `Light`
- `TextEditor`
- `MusicPlayer`

---

## d) Invoker

Nơi kích hoạt command

Ví dụ:

- button
- remote control
- menu item

### Sơ đồ 4 thành phần

```mermaid
flowchart TD
    A[Invoker] -->|execute()| B[Command]
    B --> C[ConcreteCommand]
    C --> D[Receiver]
```

---

# 5. Ví dụ cơ bản nhất: Remote điều khiển đèn

## Bước 1: Command

```java
public interface Command {
    void execute();
}
```

---

## Bước 2: Receiver

```java
public class Light {
    public void turnOn() {
        System.out.println("Light is ON");
    }

    public void turnOff() {
        System.out.println("Light is OFF");
    }
}
```

`Light` là object thật sự làm việc.

---

## Bước 3: ConcreteCommand

### Bật đèn

```java
public class LightOnCommand implements Command {
    private Light light;

    public LightOnCommand(Light light) {
        this.light = light;
    }

    @Override
    public void execute() {
        light.turnOn();
    }
}
```

### Tắt đèn

```java
public class LightOffCommand implements Command {
    private Light light;

    public LightOffCommand(Light light) {
        this.light = light;
    }

    @Override
    public void execute() {
        light.turnOff();
    }
}
```

---

## Bước 4: Invoker

```java
public class RemoteControl {
    private Command command;

    public void setCommand(Command command) {
        this.command = command;
    }

    public void pressButton() {
        command.execute();
    }
}
```

---

## Bước 5: Dùng

```java
public class Main {
    public static void main(String[] args) {
        Light light = new Light();

        Command lightOn = new LightOnCommand(light);
        Command lightOff = new LightOffCommand(light);

        RemoteControl remote = new RemoteControl();

        remote.setCommand(lightOn);
        remote.pressButton();

        remote.setCommand(lightOff);
        remote.pressButton();
    }
}
```

### Sơ đồ ví dụ remote

```mermaid
flowchart LR
    A[RemoteControl] -->|execute()| B[LightOnCommand / LightOffCommand]
    B --> C[Light]
    C --> D[turnOn / turnOff]
```

---

# 6. Điều gì đang xảy ra

`RemoteControl` không biết gì về:

- `Light`
- `turnOn()`
- `turnOff()`

Nó chỉ biết:

```java
command.execute();
```

Đó là điểm mạnh rất lớn của Command:  
**invoker không phụ thuộc trực tiếp vào logic thực thi.**

---

# 7. Bản chất của Command

Command giúp bạn trả lời câu hỏi:

**“Làm sao để coi một hành động cũng như một object?”**

Khi hành động là object, bạn có thể:

- truyền nó vào constructor
- lưu vào list
- cho vào queue
- gắn với button
- undo lại
- log nó

Đây là điều rất mạnh.

---

# 8. Vấn đề nếu không dùng Command

Không dùng Command, nút bấm có thể viết kiểu này:

```java
public class RemoteControl {
    private Light light;

    public RemoteControl(Light light) {
        this.light = light;
    }

    public void pressOnButton() {
        light.turnOn();
    }

    public void pressOffButton() {
        light.turnOff();
    }
}
```

Vấn đề:

- `RemoteControl` bị gắn chặt vào `Light`
- nếu muốn điều khiển quạt, loa, TV thì phải sửa class
- khó tái sử dụng
- khó mở rộng

Command giúp remote chỉ làm việc với interface `Command`.

```mermaid
flowchart LR
    A[Không dùng Command] --> B[Invoker biết chi tiết Receiver]
    B --> C[Code chặt, khó mở rộng]

    D[Dùng Command] --> E[Invoker chỉ gọi execute()]
    E --> F[Code linh hoạt, dễ mở rộng]
```

---

# 9. Ví dụ thực tế hơn: Text Editor

Giả sử editor có các hành động:

- copy
- paste
- cut

Ta không muốn menu hoặc toolbar biết chi tiết editor làm gì.

## Command

```java
public interface EditorCommand {
    void execute();
}
```

---

## Receiver

```java
public class TextEditor {
    public void copy() {
        System.out.println("Copy text");
    }

    public void paste() {
        System.out.println("Paste text");
    }

    public void cut() {
        System.out.println("Cut text");
    }
}
```

---

## Concrete Commands

```java
public class CopyCommand implements EditorCommand {
    private TextEditor editor;

    public CopyCommand(TextEditor editor) {
        this.editor = editor;
    }

    @Override
    public void execute() {
        editor.copy();
    }
}
```

```java
public class PasteCommand implements EditorCommand {
    private TextEditor editor;

    public PasteCommand(TextEditor editor) {
        this.editor = editor;
    }

    @Override
    public void execute() {
        editor.paste();
    }
}
```

```java
public class CutCommand implements EditorCommand {
    private TextEditor editor;

    public CutCommand(TextEditor editor) {
        this.editor = editor;
    }

    @Override
    public void execute() {
        editor.cut();
    }
}
```

---

## Invoker

```java
public class Button {
    private EditorCommand command;

    public Button(EditorCommand command) {
        this.command = command;
    }

    public void click() {
        command.execute();
    }
}
```

---

## Dùng

```java
public class Main {
    public static void main(String[] args) {
        TextEditor editor = new TextEditor();

        Button copyButton = new Button(new CopyCommand(editor));
        Button pasteButton = new Button(new PasteCommand(editor));
        Button cutButton = new Button(new CutCommand(editor));

        copyButton.click();
        pasteButton.click();
        cutButton.click();
    }
}
```

### Sơ đồ editor command

```mermaid
flowchart TD
    A[Button] -->|click()| B[EditorCommand]
    B --> C[CopyCommand]
    B --> D[PasteCommand]
    B --> E[CutCommand]
    C --> F[TextEditor]
    D --> F
    E --> F
```

---

# 10. Điều hay ở ví dụ này

`Button` không cần biết:

- đang copy, paste hay cut
- editor là gì
- method nào được gọi

Nó chỉ biết:

```java
command.execute();
```

Điều này làm UI rất linh hoạt.

---

# 11. Command khác Strategy thế nào

Cặp này khá dễ nhầm vì đều có interface và class cụ thể.

## Strategy

Đóng gói **một cách làm / thuật toán**

Ví dụ:

- thanh toán bằng thẻ hay PayPal
- sắp xếp kiểu quicksort hay mergesort

## Command

Đóng gói **một yêu cầu / hành động**

Ví dụ:

- bật đèn
- lưu file
- undo thao tác

### Tóm gọn:

- Strategy = “chọn cách làm”
- Command = “đóng gói việc cần làm”

```mermaid
flowchart LR
    A[Strategy] --> B[Chọn cách làm]
    C[Command] --> D[Đóng gói việc cần làm]
```

---

# 12. Command khác Observer thế nào

## Observer

Một object thay đổi, nhiều object khác được báo

## Command

Một hành động được đóng gói và gọi khi cần

### Tóm gọn:

- Observer = thông báo sự kiện
- Command = biểu diễn hành động

---

# 13. Command khác State thế nào

## State

Object thay đổi hành vi theo trạng thái bên trong

## Command

Đóng gói hành động để thực thi

### Tóm gọn:

- State = object đang ở trạng thái gì
- Command = object cần làm hành động gì

---

# 14. Command khác Template Method thế nào

## Template Method

Định nghĩa khung của quy trình

## Command

Đóng gói một hành động riêng lẻ

Ví dụ:

- Template Method: khung xử lý import file
- Command: lệnh “import file này”

---

# 15. Command rất mạnh ở đâu

Command mạnh nhất khi bạn cần:

- lịch sử lệnh
- undo/redo
- macro command
- queue command
- delayed execution

Đây là những thứ if/else hay gọi method trực tiếp làm rất kém.

```mermaid
mindmap
  root((Command mạnh ở đâu))
    Lịch sử lệnh
    Undo/Redo
    Macro Command
    Queue Command
    Delayed Execution
```

---

# 16. Undo trong Command

Đây là một ứng dụng rất nổi tiếng.

Ta mở rộng interface:

```java
public interface Command {
    void execute();
    void undo();
}
```

Ví dụ bật/tắt đèn:

```java
public class LightOnCommand implements Command {
    private Light light;

    public LightOnCommand(Light light) {
        this.light = light;
    }

    @Override
    public void execute() {
        light.turnOn();
    }

    @Override
    public void undo() {
        light.turnOff();
    }
}
```

```java
public class LightOffCommand implements Command {
    private Light light;

    public LightOffCommand(Light light) {
        this.light = light;
    }

    @Override
    public void execute() {
        light.turnOff();
    }

    @Override
    public void undo() {
        light.turnOn();
    }
}
```

---

## Invoker có history

```java
public class RemoteControl {
    private Command command;
    private Command lastCommand;

    public void setCommand(Command command) {
        this.command = command;
    }

    public void pressButton() {
        command.execute();
        lastCommand = command;
    }

    public void pressUndo() {
        if (lastCommand != null) {
            lastCommand.undo();
        }
    }
}
```

---

## Dùng

```java
public class Main {
    public static void main(String[] args) {
        Light light = new Light();
        RemoteControl remote = new RemoteControl();

        remote.setCommand(new LightOnCommand(light));
        remote.pressButton();

        remote.pressUndo();
    }
}
```

### Sơ đồ undo

```mermaid
sequenceDiagram
    participant User
    participant Remote
    participant Command
    participant Light

    User->>Remote: pressButton()
    Remote->>Command: execute()
    Command->>Light: turnOn()

    User->>Remote: pressUndo()
    Remote->>Command: undo()
    Command->>Light: turnOff()
```

---

# 17. Macro Command là gì

Macro Command là một command chứa nhiều command con.

Ví dụ:

- “Good night mode” có thể gồm:
  - tắt đèn
  - tắt TV
  - khóa cửa
  - bật báo thức

Ta gom tất cả thành một command duy nhất.

## Interface

```java
public interface Command {
    void execute();
}
```

## MacroCommand

```java
import java.util.List;

public class MacroCommand implements Command {
    private List<Command> commands;

    public MacroCommand(List<Command> commands) {
        this.commands = commands;
    }

    @Override
    public void execute() {
        for (Command command : commands) {
            command.execute();
        }
    }
}
```

Dùng:

```java
Command goodNight = new MacroCommand(List.of(
    new LightOffCommand(light),
    new TvOffCommand(tv),
    new LockDoorCommand(door)
));
```

Chỉ cần:

```java
goodNight.execute();
```

### Sơ đồ macro command

```mermaid
flowchart TD
    A[MacroCommand] --> B[LightOffCommand]
    A --> C[TvOffCommand]
    A --> D[LockDoorCommand]
```

---

# 18. Queue Command

Vì command là object, bạn có thể cho vào queue:

```java
Queue<Command> queue = new LinkedList<>();
queue.add(new LightOnCommand(light));
queue.add(new LightOffCommand(light));
```

Rồi xử lý sau:

```java
while (!queue.isEmpty()) {
    queue.poll().execute();
}
```

Điều này rất hữu ích cho:

- job queue
- task scheduling
- batch processing

### Sơ đồ queue command

```mermaid
flowchart LR
    A[Queue] --> B[Command 1]
    A --> C[Command 2]
    A --> D[Command 3]
    B --> E[execute()]
    C --> E
    D --> E
```

---

# 19. Logging / Audit

Vì command là object, bạn có thể:

- log lệnh nào đã chạy
- ai chạy
- lúc nào chạy
- replay lại nếu cần

Ví dụ:

- editor action history
- nghiệp vụ tài chính
- transaction log

Đây là lợi ích thực tế rất lớn.

---

# 20. Ví dụ thực tế backend: Order command

Giả sử hệ thống cần các hành động:

- tạo đơn hàng
- hủy đơn hàng
- xác nhận đơn hàng

## Receiver

```java
public class OrderService {
    public void createOrder(String id) {
        System.out.println("Create order: " + id);
    }

    public void cancelOrder(String id) {
        System.out.println("Cancel order: " + id);
    }

    public void confirmOrder(String id) {
        System.out.println("Confirm order: " + id);
    }
}
```

---

## Command

```java
public interface OrderCommand {
    void execute();
}
```

---

## Concrete Commands

```java
public class CreateOrderCommand implements OrderCommand {
    private OrderService service;
    private String orderId;

    public CreateOrderCommand(OrderService service, String orderId) {
        this.service = service;
        this.orderId = orderId;
    }

    @Override
    public void execute() {
        service.createOrder(orderId);
    }
}
```

```java
public class CancelOrderCommand implements OrderCommand {
    private OrderService service;
    private String orderId;

    public CancelOrderCommand(OrderService service, String orderId) {
        this.service = service;
        this.orderId = orderId;
    }

    @Override
    public void execute() {
        service.cancelOrder(orderId);
    }
}
```

---

## Invoker

```java
public class OrderJobRunner {
    public void run(OrderCommand command) {
        command.execute();
    }
}
```

### Sơ đồ order command

```mermaid
flowchart LR
    A[OrderJobRunner] -->|run()| B[OrderCommand]
    B --> C[CreateOrderCommand]
    B --> D[CancelOrderCommand]
    C --> E[OrderService]
    D --> E
```

---

# 21. Lợi ích lớn nhất của Command

## a) Tách người gọi và người thực hiện

Invoker không cần biết chi tiết receiver.

## b) Hành động trở thành object

Có thể truyền, lưu, log, queue, undo.

## c) Dễ mở rộng

Thêm command mới mà không sửa invoker.

## d) Phù hợp với UI / event / job system

Đây là nơi pattern này rất mạnh.

---

# 22. Nhược điểm

## a) Tăng số lượng class

Mỗi lệnh thường là một class.

## b) Với bài toán nhỏ có thể hơi rườm rà

Chỉ để gọi một method đơn giản mà tạo nhiều class.

## c) Nếu command quá đơn giản, đôi khi lambda/callback là đủ

Trong Java hiện đại, nhiều chỗ command rất nhỏ có thể dùng lambda.

---

# 23. Command trong Java hiện đại

Nếu command chỉ có một method, bạn có thể dùng lambda.

Ví dụ:

```java
@FunctionalInterface
public interface Command {
    void execute();
}
```

Dùng:

```java
Command sayHello = () -> System.out.println("Hello");
sayHello.execute();
```

Hoặc:

```java
Button button = new Button(() -> System.out.println("Save file"));
```

Đây là Command theo phong cách Java 8+.

---

# 24. Khi nào nên dùng Command

Nên dùng khi:

- muốn biến action thành object
- cần undo/redo
- cần macro
- cần queue task
- cần log history
- muốn gán hành động cho nút/menu linh hoạt

Ví dụ:

- editor
- UI
- workflow engine
- batch job
- automation system
- remote control

---

# 25. Khi nào không nên dùng

Không nên dùng khi:

- hành động rất đơn giản
- không cần history, undo, queue, macro
- tạo quá nhiều class làm code nặng hơn giá trị mang lại

---

# 26. Sai lầm người mới hay gặp

## a) Nhầm Command với Strategy

Nhớ:

- Strategy = cách làm
- Command = việc cần làm

## b) Dồn quá nhiều logic vào invoker

Invoker chỉ nên kích hoạt command.

## c) Receiver bị lẫn vào invoker

Làm mất ý nghĩa tách biệt.

## d) Tạo command quá nhỏ cho bài toán cực đơn giản

Dễ bị over-engineering.

---

# 27. Mẫu code ngắn gọn dễ nhớ

```java
interface Command {
    void execute();
}

class Receiver {
    public void action() {
        System.out.println("Receiver performs action");
    }
}

class ConcreteCommand implements Command {
    private Receiver receiver;

    public ConcreteCommand(Receiver receiver) {
        this.receiver = receiver;
    }

    @Override
    public void execute() {
        receiver.action();
    }
}

class Invoker {
    private Command command;

    public Invoker(Command command) {
        this.command = command;
    }

    public void run() {
        command.execute();
    }
}

public class Main {
    public static void main(String[] args) {
        Receiver receiver = new Receiver();
        Command command = new ConcreteCommand(receiver);
        Invoker invoker = new Invoker(command);

        invoker.run();
    }
}
```

### Sơ đồ mẫu code tối giản

```mermaid
flowchart LR
    A[Main] --> B[ConcreteCommand]
    B --> C[Receiver]
    D[Invoker] -->|run()| B
```

---

# 28. Công thức nhớ 1 câu

**Command đóng gói một hành động/yêu cầu thành object để có thể truyền, lưu, gọi lại, undo hoặc queue nó.**

---

# 29. Chốt cực ngắn

- Strategy: chọn cách làm
- State: hành vi theo trạng thái
- Template Method: khung quy trình cố định
- Command: biến hành động thành object

---

# 30. Bảng nhớ nhanh đến hiện tại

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

---

# 31. Kết luận

Command trong Java là mẫu thiết kế rất hữu ích khi bạn muốn:

- tách nơi gọi lệnh khỏi nơi thực thi
- gán hành động linh hoạt cho UI hoặc hệ thống
- hỗ trợ undo/redo
- queue và log các tác vụ
- gom nhiều lệnh thành macro

Điểm cốt lõi cần nhớ là:

**thay vì gọi hành động trực tiếp, hãy đóng gói hành động đó thành một object.**

Bước tiếp theo hợp lý là **Chain of Responsibility**, vì nó cũng là behavioral pattern rất phổ biến và khác rõ với Command.
