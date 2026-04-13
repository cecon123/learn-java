# Mediator Pattern trong Java

> Mediator trong Java là mẫu thiết kế dùng để **đặt một đối tượng trung gian ở giữa để điều phối giao tiếp giữa nhiều đối tượng khác**.
>
> Nói thật dễ hiểu:
>
> **Mediator = “người điều phối trung tâm”.**
>
> Thay vì các object nói chuyện trực tiếp lung tung với nhau, tất cả sẽ giao tiếp thông qua mediator.

---

## Mục lục

- [1. Ý tưởng cốt lõi](#1-ý-tưởng-cốt-lõi)
- [2. Hình dung đời thường](#2-hình-dung-đời-thường)
- [3. Khi nào cần Mediator](#3-khi-nào-cần-mediator)
- [4. Vấn đề nếu không dùng Mediator](#4-vấn-đề-nếu-không-dùng-mediator)
- [5. Cấu trúc của Mediator](#5-cấu-trúc-của-mediator)
- [6. Ý tưởng hoạt động](#6-ý-tưởng-hoạt-động)
- [7. Ví dụ cơ bản nhất: Chat Room](#7-ví-dụ-cơ-bản-nhất-chat-room)
- [8. Điều gì đang xảy ra](#8-điều-gì-đang-xảy-ra)
- [9. Điểm mạnh lớn nhất của Mediator](#9-điểm-mạnh-lớn-nhất-của-mediator)
- [10. Ví dụ thực tế hơn: Form Dialog](#10-ví-dụ-thực-tế-hơn-form-dialog)
- [11. Điều hay ở ví dụ form](#11-điều-hay-ở-ví-dụ-form)
- [12. Mediator khác Observer thế nào](#12-mediator-khác-observer-thế-nào)
- [13. Cách nhớ nhanh sự khác nhau](#13-cách-nhớ-nhanh-sự-khác-nhau)
- [14. Mediator khác Chain of Responsibility thế nào](#14-mediator-khác-chain-of-responsibility-thế-nào)
- [15. Mediator khác Facade thế nào](#15-mediator-khác-facade-thế-nào)
- [16. Mediator khác Command thế nào](#16-mediator-khác-command-thế-nào)
- [17. Lợi ích của Mediator](#17-lợi-ích-của-mediator)
- [18. Nhược điểm](#18-nhược-điểm)
- [19. Khi nào nên dùng Mediator](#19-khi-nào-nên-dùng-mediator)
- [20. Khi nào không nên dùng](#20-khi-nào-không-nên-dùng)
- [21. Ví dụ thực tế backend dễ hình dung](#21-ví-dụ-thực-tế-backend-dễ-hình-dung)
- [22. Mẫu code ngắn gọn dễ nhớ](#22-mẫu-code-ngắn-gọn-dễ-nhớ)
- [23. Dấu hiệu nhận biết Mediator rất nhanh](#23-dấu-hiệu-nhận-biết-mediator-rất-nhanh)
- [24. Sai lầm người mới hay gặp](#24-sai-lầm-người-mới-hay-gặp)
- [25. Công thức nhớ 1 câu](#25-công-thức-nhớ-1-câu)
- [26. Chốt cực ngắn](#26-chốt-cực-ngắn)
- [27. Bảng nhớ nhanh đến hiện tại](#27-bảng-nhớ-nhanh-đến-hiện-tại)
- [28. Kết luận](#28-kết-luận)

---

## Sơ đồ tổng quan

```mermaid
flowchart TD
    A[Object A] --> M[Mediator]
    B[Object B] --> M
    C[Object C] --> M
    D[Object D] --> M
    M --> A
    M --> B
    M --> C
    M --> D
```

**Ý chính:** các object không gọi trực tiếp lẫn nhau quá nhiều, mà đi qua một trung tâm điều phối.

---

# 1. Ý tưởng cốt lõi

Giả sử bạn có nhiều thành phần trong một form đăng ký:

- ô nhập tên
- ô nhập email
- checkbox đồng ý điều khoản
- nút Submit

Nếu các thành phần này tự liên lạc trực tiếp với nhau, rất dễ thành mớ rối:

- ô email thay đổi thì gọi nút submit
- checkbox thay đổi thì gọi nút submit
- nút submit lại kiểm tra ô tên
- ô tên lại báo cho ô email...

Dần dần mỗi object biết quá nhiều về object khác.

Mediator giải quyết bằng cách:

- mọi component chỉ báo cho **mediator**
- mediator quyết định phải cập nhật ai, làm gì tiếp

### Hình dung nhanh

```mermaid
flowchart LR
    subgraph KhongDungMediator[Không dùng Mediator]
        Name[NameField] --> Email[EmailField]
        Email --> Submit[SubmitButton]
        Check[TermsCheckBox] --> Submit
        Submit --> Name
        Name --> Check
    end
```

```mermaid
flowchart LR
    subgraph DungMediator[Dùng Mediator]
        Name2[NameField] --> Med[Mediator]
        Email2[EmailField] --> Med
        Check2[TermsCheckBox] --> Med
        Submit2[SubmitButton] --> Med
    end
```

---

# 2. Hình dung đời thường

Ví dụ rõ nhất là **tháp điều khiển sân bay**.

Có nhiều máy bay:

- cất cánh
- hạ cánh
- di chuyển trên đường băng

Nếu máy bay nào cũng tự gọi trực tiếp cho máy bay khác thì cực kỳ hỗn loạn.

Thay vào đó:

- tất cả đều liên lạc với **tháp điều khiển**
- tháp điều khiển điều phối ai đi trước, ai chờ

Trong ví dụ này:

- máy bay = các object đồng nghiệp
- tháp điều khiển = mediator

```mermaid
flowchart TD
    P1[Máy bay A] --> Tower[Tháp điều khiển]
    P2[Máy bay B] --> Tower
    P3[Máy bay C] --> Tower
    Tower --> P1
    Tower --> P2
    Tower --> P3
```

---

# 3. Khi nào cần Mediator

Dùng khi:

- có nhiều object giao tiếp phức tạp với nhau
- quan hệ giữa các object trở nên rối
- muốn giảm phụ thuộc chéo giữa các object
- muốn gom logic phối hợp về một chỗ

Ví dụ rất hợp:

- form UI
- chat room
- hệ thống điều phối workflow
- component trong dialog
- module phối hợp trong game
- hệ thống đặt lịch/phối hợp tài nguyên

---

# 4. Vấn đề nếu không dùng Mediator

Không dùng Mediator, code dễ rơi vào kiểu:

- `Button` biết `TextBox`, `CheckBox`
- `TextBox` biết `Button`, `Label`
- `CheckBox` biết `Button`
- `Label` biết `TextBox`

Kết quả:

- nhiều dependency chéo
- sửa một component kéo theo sửa nhiều chỗ
- khó tái sử dụng component riêng lẻ
- logic điều phối nằm rải rác khắp nơi

Mediator giúp gom phần “ai nói với ai, khi nào” về một chỗ.

### Sơ đồ dependency

```mermaid
flowchart LR
    Button --> TextBox
    Button --> CheckBox
    TextBox --> Button
    TextBox --> Label
    CheckBox --> Button
    Label --> TextBox
```

```mermaid
flowchart LR
    Button2[Button] --> Mediator
    TextBox2[TextBox] --> Mediator
    CheckBox2[CheckBox] --> Mediator
    Label2[Label] --> Mediator
```

---

# 5. Cấu trúc của Mediator

Mediator pattern thường có:

## a) Mediator

Interface hoặc abstract class trung gian.

## b) ConcreteMediator

Mediator cụ thể, chứa logic điều phối.

## c) Colleague

Các object tham gia giao tiếp thông qua mediator.

## d) ConcreteColleague

Các object cụ thể như button, textbox, user...

### UML đơn giản

```mermaid
classDiagram
    class Mediator {
        <<interface>>
        +notify(sender, event)
    }

    class ConcreteMediator {
        -colleagueA
        -colleagueB
        +notify(sender, event)
    }

    class Colleague {
        #mediator
    }

    class ConcreteColleagueA
    class ConcreteColleagueB

    Mediator <|.. ConcreteMediator
    Colleague <|-- ConcreteColleagueA
    Colleague <|-- ConcreteColleagueB
    ConcreteColleagueA --> Mediator
    ConcreteColleagueB --> Mediator
    ConcreteMediator --> ConcreteColleagueA
    ConcreteMediator --> ConcreteColleagueB
```

---

# 6. Ý tưởng hoạt động

Thay vì object A gọi thẳng object B:

```java
b.doSomething();
```

thì A sẽ gọi:

```java
mediator.notify(this, "event");
```

Rồi mediator quyết định:

- có cần gọi B không
- gọi C không
- cập nhật D không

Đây là điểm cốt lõi.

### Luồng xử lý

```mermaid
sequenceDiagram
    participant A as Object A
    participant M as Mediator
    participant B as Object B
    participant C as Object C
    A->>M: notify(this, "event")
    M->>B: doSomething()
    M->>C: update()
```

---

# 7. Ví dụ cơ bản nhất: Chat Room

Đây là ví dụ rất dễ hiểu.

## Bước 1: Mediator

```java
public interface ChatMediator {
    void sendMessage(String message, User sender);
    void addUser(User user);
}
```

## Bước 2: ConcreteMediator

```java
import java.util.ArrayList;
import java.util.List;

public class ChatRoom implements ChatMediator {
    private List<User> users = new ArrayList<>();

    @Override
    public void addUser(User user) {
        users.add(user);
    }

    @Override
    public void sendMessage(String message, User sender) {
        for (User user : users) {
            if (user != sender) {
                user.receive(message);
            }
        }
    }
}
```

## Bước 3: Colleague

```java
public abstract class User {
    protected ChatMediator mediator;
    protected String name;

    public User(ChatMediator mediator, String name) {
        this.mediator = mediator;
        this.name = name;
    }

    public abstract void send(String message);
    public abstract void receive(String message);
}
```

## Bước 4: ConcreteColleague

```java
public class ChatUser extends User {
    public ChatUser(ChatMediator mediator, String name) {
        super(mediator, name);
    }

    @Override
    public void send(String message) {
        System.out.println(name + " sends: " + message);
        mediator.sendMessage(message, this);
    }

    @Override
    public void receive(String message) {
        System.out.println(name + " receives: " + message);
    }
}
```

## Bước 5: Dùng

```java
public class Main {
    public static void main(String[] args) {
        ChatMediator chatRoom = new ChatRoom();

        User cat = new ChatUser(chatRoom, "Cat");
        User tom = new ChatUser(chatRoom, "Tom");
        User anna = new ChatUser(chatRoom, "Anna");

        chatRoom.addUser(cat);
        chatRoom.addUser(tom);
        chatRoom.addUser(anna);

        cat.send("Hello everyone!");
    }
}
```

### Minh họa Chat Room

```mermaid
sequenceDiagram
    participant Cat
    participant ChatRoom as ChatMediator
    participant Tom
    participant Anna
    Cat->>ChatRoom: sendMessage("Hello everyone!", this)
    ChatRoom->>Tom: receive("Hello everyone!")
    ChatRoom->>Anna: receive("Hello everyone!")
```

### Output dễ hình dung

```text
Cat sends: Hello everyone!
Tom receives: Hello everyone!
Anna receives: Hello everyone!
```

---

# 8. Điều gì đang xảy ra

Khi `Cat` gửi tin nhắn:

```java
cat.send("Hello everyone!");
```

`Cat` không gọi trực tiếp:

- `tom.receive(...)`
- `anna.receive(...)`

Mà gọi:

```java
mediator.sendMessage(message, this);
```

Rồi `ChatRoom` mới điều phối gửi cho các user còn lại.

Tức là:

- user không biết nhau quá sâu
- mediator đứng giữa lo toàn bộ

---

# 9. Điểm mạnh lớn nhất của Mediator

Mediator giúp các object **không phụ thuộc trực tiếp quá nhiều vào nhau**.

Thay vì mạng quan hệ kiểu:

- A biết B, C, D
- B biết A, C
- C biết A, B, D

Ta chuyển thành:

- A biết Mediator
- B biết Mediator
- C biết Mediator
- D biết Mediator

Code gọn hơn rất nhiều.

```mermaid
flowchart LR
    subgraph Before[Trước khi dùng Mediator]
        A1[A] --> B1[B]
        A1 --> C1[C]
        A1 --> D1[D]
        B1 --> A1
        B1 --> C1
        C1 --> A1
        C1 --> B1
        C1 --> D1
    end
```

```mermaid
flowchart LR
    subgraph After[Sau khi dùng Mediator]
        A2[A] --> M[Mediator]
        B2[B] --> M
        C2[C] --> M
        D2[D] --> M
    end
```

---

# 10. Ví dụ thực tế hơn: Form Dialog

Giả sử form có:

- `CheckBox` “Tôi đồng ý”
- `Button` Submit

Yêu cầu:

- nếu chưa tick checkbox thì disable Submit
- nếu tick rồi thì enable Submit

Ta không muốn checkbox biết quá nhiều về button, nên dùng mediator.

## Mediator

```java
public interface DialogMediator {
    void notify(Component sender, String event);
}
```

## Component base

```java
public abstract class Component {
    protected DialogMediator mediator;

    public Component(DialogMediator mediator) {
        this.mediator = mediator;
    }
}
```

## Button

```java
public class Button extends Component {
    private boolean enabled;

    public Button(DialogMediator mediator) {
        super(mediator);
    }

    public void setEnabled(boolean enabled) {
        this.enabled = enabled;
        System.out.println("Submit button " + (enabled ? "enabled" : "disabled"));
    }

    public boolean isEnabled() {
        return enabled;
    }
}
```

## CheckBox

```java
public class CheckBox extends Component {
    private boolean checked;

    public CheckBox(DialogMediator mediator) {
        super(mediator);
    }

    public void check() {
        checked = true;
        System.out.println("Checkbox checked");
        mediator.notify(this, "checked");
    }

    public void uncheck() {
        checked = false;
        System.out.println("Checkbox unchecked");
        mediator.notify(this, "unchecked");
    }

    public boolean isChecked() {
        return checked;
    }
}
```

## ConcreteMediator

```java
public class LoginDialogMediator implements DialogMediator {
    private Button submitButton;
    private CheckBox termsCheckBox;

    public void setSubmitButton(Button submitButton) {
        this.submitButton = submitButton;
    }

    public void setTermsCheckBox(CheckBox termsCheckBox) {
        this.termsCheckBox = termsCheckBox;
    }

    @Override
    public void notify(Component sender, String event) {
        if (sender == termsCheckBox) {
            if ("checked".equals(event)) {
                submitButton.setEnabled(true);
            } else if ("unchecked".equals(event)) {
                submitButton.setEnabled(false);
            }
        }
    }
}
```

## Dùng

```java
public class Main {
    public static void main(String[] args) {
        LoginDialogMediator mediator = new LoginDialogMediator();

        Button submitButton = new Button(mediator);
        CheckBox checkBox = new CheckBox(mediator);

        mediator.setSubmitButton(submitButton);
        mediator.setTermsCheckBox(checkBox);

        checkBox.uncheck();
        checkBox.check();
    }
}
```

### Luồng tương tác của form

```mermaid
sequenceDiagram
    participant CheckBox
    participant Mediator as LoginDialogMediator
    participant Button as SubmitButton
    CheckBox->>Mediator: notify(this, "unchecked")
    Mediator->>Button: setEnabled(false)
    CheckBox->>Mediator: notify(this, "checked")
    Mediator->>Button: setEnabled(true)
```

### Output dễ hình dung

```text
Checkbox unchecked
Submit button disabled
Checkbox checked
Submit button enabled
```

---

# 11. Điều hay ở ví dụ form

`CheckBox` không gọi trực tiếp:

```java
submitButton.setEnabled(...)
```

Mà chỉ báo:

```java
mediator.notify(this, "checked")
```

Sau đó mediator mới quyết định:

- bật nút
- tắt nút
- hoặc có thể cập nhật thêm label, message...

Đây là điều phối tập trung.

---

# 12. Mediator khác Observer thế nào

Đây là cặp rất hay bị nhầm.

## Observer

- một object thay đổi
- nhiều object khác được thông báo

Ví dụ:

- channel đăng video
- subscribers nhận thông báo

## Mediator

- nhiều object giao tiếp với nhau
- mediator đứng giữa điều phối

Ví dụ:

- các component trong dialog
- các user trong chat room

### Tóm gọn

- Observer = phát thông báo
- Mediator = điều phối tương tác

### Bảng so sánh nhanh

| Tiêu chí | Observer | Mediator |
| --- | --- | --- |
| Mục đích | Thông báo thay đổi | Điều phối tương tác |
| Trọng tâm | Một nguồn phát nhiều nơi nhận | Nhiều object phối hợp qua trung tâm |
| Ví dụ | Publisher - Subscriber | Dialog, Chat room |

---

# 13. Cách nhớ nhanh sự khác nhau

## Observer

“Có thay đổi, báo cho nhiều người biết.”

## Mediator

“Có nhiều người cần phối hợp, để một người đứng giữa điều phối.”

---

# 14. Mediator khác Chain of Responsibility thế nào

## Chain of Responsibility

Request đi qua một chuỗi handler.

Ví dụ:

- support level 1 → level 2 → manager

## Mediator

Không chuyền dọc theo chuỗi, mà đi vào trung tâm điều phối.

Ví dụ:

- user gửi message vào chat room
- chat room phân phối cho người khác

### Tóm gọn

- Chain = chuyền qua chuỗi
- Mediator = trung tâm điều phối

```mermaid
flowchart LR
    Req[Request] --> H1[Handler 1]
    H1 --> H2[Handler 2]
    H2 --> H3[Manager]
```

```mermaid
flowchart TD
    U1[User A] --> Med2[Mediator]
    U2[User B] --> Med2
    U3[User C] --> Med2
```

---

# 15. Mediator khác Facade thế nào

Cặp này cũng dễ nhầm vì đều có “đối tượng trung gian”.

## Facade

- cung cấp giao diện đơn giản cho một hệ thống phức tạp

## Mediator

- điều phối giao tiếp giữa nhiều object ngang hàng

### Tóm gọn

- Facade = làm cho hệ thống dễ dùng hơn
- Mediator = làm cho các object bớt phụ thuộc nhau

---

# 16. Mediator khác Command thế nào

## Command

- đóng gói hành động thành object

## Mediator

- điều phối object này nói chuyện với object kia

### Tóm gọn

- Command = object hóa hành động
- Mediator = object hóa sự điều phối

---

# 17. Lợi ích của Mediator

## a) Giảm phụ thuộc chéo

Các object không cần biết quá nhiều về nhau.

## b) Gom logic phối hợp về một chỗ

Dễ theo dõi luồng hơn.

## c) Dễ thay đổi cách tương tác

Sửa mediator thay vì sửa nhiều colleague.

## d) Tăng khả năng tái sử dụng colleague

Vì colleague ít phụ thuộc hơn vào nhau.

### Tóm tắt lợi ích

```mermaid
mindmap
  root((Mediator))
    Giảm coupling
    Tập trung điều phối
    Dễ thay đổi luồng
    Tái sử dụng colleague tốt hơn
```

---

# 18. Nhược điểm

## a) Mediator có thể phình to

Nếu ôm quá nhiều logic, mediator dễ thành “God Object”.

## b) Tăng thêm một tầng gián tiếp

Luồng xử lý không còn trực tiếp.

## c) Nếu thiết kế kém, mediator thành điểm nghẽn

Mọi thứ đều đổ vào một class.

---

# 19. Khi nào nên dùng Mediator

Nên dùng khi:

- nhiều object tương tác phức tạp
- dependency giữa chúng bắt đầu rối
- muốn gom điều phối về một chỗ
- đang làm UI dialog, chat, workflow coordination

Ví dụ:

- form GUI
- chat room
- air traffic control
- game event coordination
- module phối hợp nhiều service nội bộ

---

# 20. Khi nào không nên dùng

Không nên dùng khi:

- chỉ có vài object tương tác đơn giản
- việc gọi trực tiếp rõ ràng hơn
- thêm mediator chỉ làm code vòng vèo hơn cần thiết

---

# 21. Ví dụ thực tế backend dễ hình dung

Giả sử có các module:

- `InventoryService`
- `PaymentService`
- `ShippingService`
- `NotificationService`

Nếu chúng gọi trực tiếp lung tung:

- payment xong gọi shipping
- shipping gọi notification
- inventory gọi payment rollback...

sẽ rất rối.

Bạn có thể có một `OrderProcessMediator` điều phối:

- khi thanh toán thành công
- thì trừ kho
- tạo shipment
- gửi thông báo

Như vậy từng service đơn lẻ đỡ biết quá nhiều về nhau.

### Minh họa backend

```mermaid
flowchart TD
    Payment[PaymentService] --> OPM[OrderProcessMediator]
    Inventory[InventoryService] --> OPM
    Shipping[ShippingService] --> OPM
    Notify[NotificationService] --> OPM
    OPM --> Inventory
    OPM --> Shipping
    OPM --> Notify
```

### Luồng ví dụ

```mermaid
sequenceDiagram
    participant PaymentService
    participant OrderProcessMediator
    participant InventoryService
    participant ShippingService
    participant NotificationService

    PaymentService->>OrderProcessMediator: paymentSuccess(order)
    OrderProcessMediator->>InventoryService: deductStock(order)
    OrderProcessMediator->>ShippingService: createShipment(order)
    OrderProcessMediator->>NotificationService: sendConfirmation(order)
```

---

# 22. Mẫu code ngắn gọn dễ nhớ

```java
interface Mediator {
    void notify(Component sender, String event);
}

abstract class Component {
    protected Mediator mediator;

    public Component(Mediator mediator) {
        this.mediator = mediator;
    }
}

class Button extends Component {
    public Button(Mediator mediator) {
        super(mediator);
    }

    public void click() {
        System.out.println("Button clicked");
        mediator.notify(this, "click");
    }
}

class TextBox extends Component {
    public TextBox(Mediator mediator) {
        super(mediator);
    }

    public void clear() {
        System.out.println("TextBox cleared");
    }
}

class ConcreteMediator implements Mediator {
    private Button button;
    private TextBox textBox;

    public void setButton(Button button) {
        this.button = button;
    }

    public void setTextBox(TextBox textBox) {
        this.textBox = textBox;
    }

    @Override
    public void notify(Component sender, String event) {
        if (sender == button && "click".equals(event)) {
            textBox.clear();
        }
    }
}

public class Main {
    public static void main(String[] args) {
        ConcreteMediator mediator = new ConcreteMediator();

        Button button = new Button(mediator);
        TextBox textBox = new TextBox(mediator);

        mediator.setButton(button);
        mediator.setTextBox(textBox);

        button.click();
    }
}
```

### Output dễ hình dung

```text
Button clicked
TextBox cleared
```

---

# 23. Dấu hiệu nhận biết Mediator rất nhanh

Hãy tự hỏi:

**“Các object này có đang biết quá nhiều về nhau và gọi nhau lung tung không?”**

Nếu có, Mediator rất đáng cân nhắc.

---

# 24. Sai lầm người mới hay gặp

## a) Nhầm Mediator với Observer

Mediator là điều phối tương tác, không chỉ là thông báo thay đổi.

## b) Nhét mọi thứ vào mediator

Làm mediator quá lớn và khó bảo trì.

## c) Colleague vẫn gọi trực tiếp lẫn nhau quá nhiều

Lúc đó mất ý nghĩa của pattern.

## d) Dùng Mediator cho bài toán quá nhỏ

Gây over-engineering.

---

# 25. Công thức nhớ 1 câu

**Mediator đưa một đối tượng trung gian vào giữa để điều phối giao tiếp giữa nhiều object, giúp chúng bớt phụ thuộc trực tiếp vào nhau.**

---

# 26. Chốt cực ngắn

- Observer: một thay đổi, nhiều nơi được báo
- Chain of Responsibility: request đi qua chuỗi handler
- Mediator: nhiều object giao tiếp qua một trung tâm điều phối

---

# 27. Bảng nhớ nhanh đến hiện tại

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
| Mediator | Điều phối giao tiếp giữa nhiều object |

---

# 28. Kết luận

Mediator trong Java rất hữu ích khi hệ thống của bạn có nhiều object tương tác với nhau theo cách ngày càng rối. Nó giúp:

- giảm coupling giữa các object
- gom logic phối hợp về một chỗ
- dễ mở rộng và dễ chỉnh luồng tương tác hơn

Điểm cốt lõi cần nhớ là:

**thay vì để các object gọi trực tiếp lẫn nhau, hãy để chúng nói chuyện qua một người điều phối trung tâm.**

Nếu bạn muốn, bước tiếp theo hợp lý là **Iterator** hoặc **Memento**. Liền mạch và dễ học tiếp thì **Iterator** thường là lựa chọn rất ổn.
