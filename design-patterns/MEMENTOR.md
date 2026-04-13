# Memento Pattern trong Java

> **Memento = chụp snapshot trạng thái để có thể quay lại sau.**

Memento trong Java là mẫu thiết kế dùng để **lưu lại trạng thái trước đó của một object**, để sau này có thể **khôi phục lại đúng trạng thái đó**.

Nói thật dễ hiểu:

**Memento = chụp snapshot trạng thái để có thể quay lại sau.**

---

## Mục lục

1. [Ý tưởng cốt lõi](#1-ý-tưởng-cốt-lõi)
2. [Hình dung đời thường](#2-hình-dung-đời-thường)
3. [Khi nào cần Memento](#3-khi-nào-cần-memento)
4. [Vấn đề nếu không dùng Memento](#4-vấn-đề-nếu-không-dùng-memento)
5. [Các thành phần chính của Memento](#5-các-thành-phần-chính-của-memento)
6. [Ý tưởng hoạt động](#6-ý-tưởng-hoạt-động)
7. [Ví dụ cơ bản nhất: Text Editor](#7-ví-dụ-cơ-bản-nhất-text-editor)
8. [Điều gì đang xảy ra](#8-điều-gì-đang-xảy-ra)
9. [Điểm mạnh lớn nhất của Memento](#9-điểm-mạnh-lớn-nhất-của-memento)
10. [Ví dụ thực tế hơn: Game Save](#10-ví-dụ-thực-tế-hơn-game-save)
11. [Đây là bản chất của Memento](#11-đây-là-bản-chất-của-memento)
12. [Memento khác Prototype thế nào](#12-memento-khác-prototype-thế-nào)
13. [Memento khác Command thế nào](#13-memento-khác-command-thế-nào)
14. [Memento khác State thế nào](#14-memento-khác-state-thế-nào)
15. [Memento khác Iterator thế nào](#15-memento-khác-iterator-thế-nào)
16. [Undo với Memento](#16-undo-với-memento)
17. [Redo với Memento](#17-redo-với-memento)
18. [Memento và đóng gói dữ liệu](#18-memento-và-đóng-gói-dữ-liệu)
19. [Phiên bản “hộp đen” của Memento](#19-phiên-bản-hộp-đen-của-memento)
20. [Khi nào nên dùng Memento](#20-khi-nào-nên-dùng-memento)
21. [Khi nào không nên dùng](#21-khi-nào-không-nên-dùng)
22. [Nhược điểm của Memento](#22-nhược-điểm-của-memento)
23. [Ưu điểm của Memento](#23-ưu-điểm-của-memento)
24. [Ví dụ thực tế hơn: Form Draft](#24-ví-dụ-thực-tế-hơn-form-draft)
25. [Sai lầm người mới hay gặp](#25-sai-lầm-người-mới-hay-gặp)
26. [Mẫu code ngắn gọn dễ nhớ](#26-mẫu-code-ngắn-gọn-dễ-nhớ)
27. [Công thức nhớ 1 câu](#27-công-thức-nhớ-1-câu)
28. [Chốt cực ngắn](#28-chốt-cực-ngắn)
29. [Bảng nhớ nhanh đến hiện tại](#29-bảng-nhớ-nhanh-đến-hiện-tại)
30. [Kết luận](#30-kết-luận)

---

## Sơ đồ tổng quan

```mermaid
flowchart LR
    O[Originator<br/>Object gốc có state] -->|save| M[Memento<br/>Snapshot state]
    C[Caretaker<br/>Lưu history] -->|giữ| M
    C -->|restore| O
```

```mermaid
sequenceDiagram
    participant User
    participant Caretaker
    participant Originator
    participant Memento

    User->>Originator: thay đổi state
    User->>Originator: save()
    Originator->>Memento: tạo snapshot
    Originator->>Caretaker: trả về Memento
    User->>Originator: tiếp tục thay đổi state
    User->>Caretaker: yêu cầu undo
    Caretaker-->>Originator: đưa lại Memento
    Originator->>Originator: restore state
```

---

# 1. Ý tưởng cốt lõi

Hãy tưởng tượng bạn đang gõ văn bản trong editor.

Bạn viết:

- dòng 1
- dòng 2
- dòng 3

Rồi lỡ tay xóa mất.

Bạn muốn bấm:

- **Undo**

Để quay lại trạng thái trước đó.

Đó chính là bài toán Memento giải quyết:

- lưu trạng thái cũ
- khi cần thì phục hồi lại

---

# 2. Hình dung đời thường

Ví dụ bạn chơi game.

Bạn có thể:

- save game
- đi tiếp
- thua
- load lại save cũ

File save game chính là “memento”.

Nó lưu lại:

- máu
- vị trí
- vũ khí
- level

để sau này khôi phục.

```mermaid
flowchart TD
    A[Đang chơi game] --> B[Save game]
    B --> C[Memento lưu snapshot]
    C --> D[Chơi tiếp]
    D --> E[Thua / cần quay lại]
    E --> F[Load save]
    F --> G[Khôi phục đúng trạng thái cũ]
```

---

# 3. Khi nào cần Memento

Dùng khi:

- muốn hỗ trợ undo/redo
- muốn lưu snapshot của object
- muốn rollback về trạng thái trước đó
- muốn khôi phục state mà không làm lộ chi tiết bên trong object

Ví dụ rất hợp:

- text editor
- game save/load
- form editing
- workflow rollback
- transaction-like state restore
- setting/config snapshot

---

# 4. Vấn đề nếu không dùng Memento

Không dùng Memento, bạn có thể lưu thủ công từng field bên ngoài:

```java
String oldContent = editor.getContent();
```

Hoặc:

```java
int oldX = player.getX();
int oldY = player.getY();
int oldHp = player.getHp();
```

Vấn đề:

- code bên ngoài phải biết quá nhiều field nội bộ
- nếu object có nhiều field thì rất rối
- vi phạm đóng gói
- khó bảo trì khi object thay đổi cấu trúc

Memento giúp:

- lưu trạng thái mà vẫn giữ tính đóng gói tốt hơn

---

# 5. Các thành phần chính của Memento

Pattern này thường có 3 phần:

## a) Originator

Object gốc, có trạng thái cần lưu/phục hồi.

## b) Memento

Object giữ snapshot trạng thái.

## c) Caretaker

Nơi giữ các memento, ví dụ history stack.

```mermaid
classDiagram
    class Originator {
        -state
        +save()
        +restore(memento)
    }

    class Memento {
        -snapshotState
    }

    class Caretaker {
        -history
        +push(memento)
        +pop()
    }

    Originator --> Memento : creates/restores
    Caretaker --> Memento : stores
```

---

# 6. Ý tưởng hoạt động

Quy trình thường là:

- `Originator` tạo ra một `Memento`
- `Caretaker` giữ `Memento`
- khi cần rollback, `Caretaker` đưa `Memento` lại cho `Originator`
- `Originator` khôi phục state từ memento

Nói rất ngắn:

**Originator tạo snapshot, Caretaker giữ snapshot, Originator restore snapshot.**

---

# 7. Ví dụ cơ bản nhất: Text Editor

## Bước 1: Memento

```java
public class EditorMemento {
    private final String content;

    public EditorMemento(String content) {
        this.content = content;
    }

    public String getContent() {
        return content;
    }
}
```

## Bước 2: Originator

```java
public class TextEditor {
    private String content;

    public void setContent(String content) {
        this.content = content;
    }

    public String getContent() {
        return content;
    }

    public EditorMemento save() {
        return new EditorMemento(content);
    }

    public void restore(EditorMemento memento) {
        this.content = memento.getContent();
    }
}
```

## Bước 3: Caretaker

```java
import java.util.Stack;

public class History {
    private Stack<EditorMemento> states = new Stack<>();

    public void push(EditorMemento memento) {
        states.push(memento);
    }

    public EditorMemento pop() {
        if (!states.isEmpty()) {
            return states.pop();
        }
        return null;
    }
}
```

## Bước 4: Dùng

```java
public class Main {
    public static void main(String[] args) {
        TextEditor editor = new TextEditor();
        History history = new History();

        editor.setContent("Hello");
        history.push(editor.save());

        editor.setContent("Hello World");
        history.push(editor.save());

        editor.setContent("Hello World!!!");
        System.out.println("Current: " + editor.getContent());

        editor.restore(history.pop());
        System.out.println("After undo 1: " + editor.getContent());

        editor.restore(history.pop());
        System.out.println("After undo 2: " + editor.getContent());
    }
}
```

### Luồng xử lý ví dụ Text Editor

```mermaid
flowchart TD
    A[editor.setContent Hello] --> B[history.push editor.save]
    B --> C[editor.setContent Hello World]
    C --> D[history.push editor.save]
    D --> E[editor.setContent Hello World!!!]
    E --> F[undo]
    F --> G[editor.restore history.pop]
    G --> H[State quay về Hello World]
    H --> I[undo lần nữa]
    I --> J[editor.restore history.pop]
    J --> K[State quay về Hello]
```

---

# 8. Điều gì đang xảy ra

Mỗi lần muốn lưu trạng thái, ta gọi:

```java
history.push(editor.save());
```

Khi muốn quay lại:

```java
editor.restore(history.pop());
```

Tức là:

- `TextEditor` tự biết cách biến trạng thái của mình thành memento
- `History` chỉ lưu snapshot
- `History` không cần hiểu chi tiết content bên trong editor

---

# 9. Điểm mạnh lớn nhất của Memento

Memento cho phép bạn:

- lưu trạng thái
- khôi phục trạng thái

mà không bắt code bên ngoài phải chọc sâu vào nội bộ object.

Đó là giá trị cốt lõi của pattern này.

---

# 10. Ví dụ thực tế hơn: Game Save

Giả sử nhân vật game có:

- tên
- level
- máu
- vị trí

Ta muốn save/load.

## Memento

```java
public class GameMemento {
    private final int level;
    private final int hp;
    private final int x;
    private final int y;

    public GameMemento(int level, int hp, int x, int y) {
        this.level = level;
        this.hp = hp;
        this.x = x;
        this.y = y;
    }

    public int getLevel() {
        return level;
    }

    public int getHp() {
        return hp;
    }

    public int getX() {
        return x;
    }

    public int getY() {
        return y;
    }
}
```

## Originator

```java
public class GameCharacter {
    private String name;
    private int level;
    private int hp;
    private int x;
    private int y;

    public GameCharacter(String name, int level, int hp, int x, int y) {
        this.name = name;
        this.level = level;
        this.hp = hp;
        this.x = x;
        this.y = y;
    }

    public void move(int x, int y) {
        this.x = x;
        this.y = y;
    }

    public void takeDamage(int damage) {
        this.hp -= damage;
    }

    public GameMemento save() {
        return new GameMemento(level, hp, x, y);
    }

    public void restore(GameMemento memento) {
        this.level = memento.getLevel();
        this.hp = memento.getHp();
        this.x = memento.getX();
        this.y = memento.getY();
    }

    public void showStatus() {
        System.out.println("Name: " + name + ", level: " + level + ", hp: " + hp + ", pos=(" + x + "," + y + ")");
    }
}
```

## Dùng

```java
public class Main {
    public static void main(String[] args) {
        GameCharacter player = new GameCharacter("Cat", 1, 100, 0, 0);

        player.showStatus();
        GameMemento save1 = player.save();

        player.move(10, 20);
        player.takeDamage(30);
        player.showStatus();

        player.restore(save1);
        player.showStatus();
    }
}
```

```mermaid
flowchart LR
    A[Player state ban đầu] --> B[save]
    B --> C[GameMemento]
    C --> D[move + takeDamage]
    D --> E[state thay đổi]
    E --> F[restore save1]
    F --> G[quay lại state ban đầu]
```

---

# 11. Đây là bản chất của Memento

Memento không phải để “copy object nói chung”.

Nó chủ yếu để:

- lưu trạng thái tại một thời điểm
- khôi phục lại đúng trạng thái đó

Nghĩa là trọng tâm là:

- **snapshot**
- **restore**

---

# 12. Memento khác Prototype thế nào

Cặp này rất dễ nhầm vì đều liên quan đến “copy”.

## Prototype

Dùng để **tạo object mới bằng cách sao chép object cũ**.

Ví dụ:

- clone một `Person`
- clone một `Document`

## Memento

Dùng để **lưu trạng thái của object để sau này phục hồi**.

Ví dụ:

- undo nội dung editor
- save/load trạng thái game

### Tóm gọn

- Prototype = tạo object mới
- Memento = lưu rồi phục hồi state

---

# 13. Memento khác Command thế nào

## Command

Đóng gói hành động thành object.

## Memento

Đóng gói trạng thái thành object.

### Tóm gọn

- Command = “việc cần làm”
- Memento = “trạng thái cần lưu”

Hai mẫu này hay đi cùng nhau trong hệ thống undo/redo.

---

# 14. Memento khác State thế nào

## State

Object thay đổi hành vi theo trạng thái hiện tại.

## Memento

Lưu lại trạng thái để quay về sau.

### Tóm gọn

- State = trạng thái điều khiển hành vi
- Memento = snapshot của trạng thái

---

# 15. Memento khác Iterator thế nào

## Iterator

Duyệt qua collection.

## Memento

Lưu và phục hồi state.

Khá khác nhau hoàn toàn.

---

# 16. Undo với Memento

Đây là ứng dụng nổi tiếng nhất của Memento.

Ý tưởng:

- trước mỗi lần thay đổi, lưu snapshot
- khi undo, lấy snapshot gần nhất ra restore

Ví dụ:

1. `content = "A"` → save
2. `content = "AB"` → save
3. `content = "ABC"`

Undo:

- quay về `"AB"`
- undo nữa → quay về `"A"`

```mermaid
flowchart LR
    A["A"] -->|save| B["AB"]
    B -->|save| C["ABC"]
    C -->|undo| B
    B -->|undo| A
```

---

# 17. Redo với Memento

Muốn hỗ trợ redo, thường dùng 2 stack:

- `undoStack`
- `redoStack`

Khi undo:

- pop từ undo
- đẩy trạng thái hiện tại sang redo

Khi redo:

- pop từ redo
- đẩy trạng thái hiện tại sang undo

Đây là cách nhiều editor làm.

## Ý tưởng code

```java
Stack<EditorMemento> undoStack = new Stack<>();
Stack<EditorMemento> redoStack = new Stack<>();
```

Đây không phải phần bắt buộc của pattern, nhưng là ứng dụng rất phổ biến.

```mermaid
flowchart LR
    U[undoStack] <-->|undo/redo| O[Originator]
    O <-->|undo/redo| R[redoStack]
```

---

# 18. Memento và đóng gói dữ liệu

Điểm rất hay của pattern này là:

- bên ngoài không cần biết object có field gì
- chỉ cần giữ `Memento`

Tuy nhiên trong code Java đơn giản, ta thường vẫn cho memento có getter để dễ hiểu.

Trong thiết kế chặt chẽ hơn:

- chỉ `Originator` mới được đọc/ghi chi tiết trong memento
- `Caretaker` chỉ giữ memento như một “hộp đen”

Đây mới là tinh thần đầy đủ của pattern.

---

# 19. Phiên bản “hộp đen” của Memento

Ý tưởng đúng chuẩn hơn là:

- `Caretaker` chỉ giữ `Memento`
- không biết bên trong memento chứa gì
- chỉ `Originator` mới hiểu nội dung memento

Trong Java, có thể dùng nested class hoặc access modifier để siết chặt điều này.

## Ví dụ ý tưởng nested class

```java
public class TextEditor {
    private String content;

    public static class Memento {
        private final String content;

        private Memento(String content) {
            this.content = content;
        }
    }

    public Memento save() {
        return new Memento(content);
    }

    public void restore(Memento memento) {
        this.content = memento.content;
    }
}
```

Ở đây:

- bên ngoài có thể giữ `Memento`
- nhưng không nhất thiết đọc được chi tiết bên trong dễ dàng

---

# 20. Khi nào nên dùng Memento

Nên dùng khi:

- cần undo/redo
- cần save/load snapshot
- cần rollback object về trạng thái cũ
- không muốn lộ chi tiết state cho bên ngoài

Ví dụ:

- text editor
- drawing app
- game
- workflow engine
- form wizard
- cấu hình hệ thống có rollback

---

# 21. Khi nào không nên dùng

Không nên dùng khi:

- object quá đơn giản
- không cần restore state
- snapshot quá lớn, lưu thường xuyên sẽ tốn bộ nhớ
- việc copy state tốn chi phí quá cao

---

# 22. Nhược điểm của Memento

## a) Tốn bộ nhớ

Nếu object lớn và snapshot nhiều, history có thể rất nặng.

## b) Có thể tốn chi phí sao chép state

Nhất là object phức tạp.

## c) Quản lý history có thể rối

Như undo/redo nhiều tầng.

## d) Nếu state có object lồng nhau, phải cẩn thận shallow/deep copy

Nếu copy không đúng, restore có thể sai.

```mermaid
mindmap
  root((Nhược điểm))
    Tốn bộ nhớ
    Tốn chi phí sao chép
    History phức tạp
    Rủi ro shallow/deep copy
```

---

# 23. Ưu điểm của Memento

## a) Hỗ trợ undo/rollback rất tốt

Đây là điểm mạnh nhất.

## b) Giữ đóng gói tốt hơn

Không cần bên ngoài biết hết nội bộ object.

## c) Tách rõ vai trò

- Originator quản lý state
- Caretaker quản lý lịch sử

```mermaid
mindmap
  root((Ưu điểm))
    Undo và rollback tốt
    Giữ đóng gói
    Tách vai trò rõ ràng
```

---

# 24. Ví dụ thực tế hơn: Form Draft

Giả sử người dùng đang điền form:

- name
- email
- phone

Bạn muốn có nút:

- save draft
- restore draft

Bạn có thể coi draft là một memento.

Mỗi lần người dùng lưu nháp:

- tạo memento
- lưu vào đâu đó

Khi cần:

- restore lại form từ memento

```mermaid
flowchart TD
    A[Người dùng nhập form] --> B[Save draft]
    B --> C[Tạo Memento]
    C --> D[Lưu snapshot]
    D --> E[Người dùng sửa tiếp]
    E --> F[Restore draft]
    F --> G[Khôi phục name email phone]
```

---

# 25. Sai lầm người mới hay gặp

## a) Nhầm Memento với clone/copy bình thường

Memento là để snapshot và restore.

## b) Lưu quá nhiều snapshot không kiểm soát

Dễ tốn bộ nhớ.

## c) Restore bằng shallow copy khi object phức tạp

Dễ gây bug.

## d) Caretaker can thiệp quá sâu vào nội dung memento

Làm mất ý nghĩa đóng gói.

---

# 26. Mẫu code ngắn gọn dễ nhớ

```java
class Originator {
    private String state;

    public void setState(String state) {
        this.state = state;
    }

    public void showState() {
        System.out.println("Current state: " + state);
    }

    public Memento save() {
        return new Memento(state);
    }

    public void restore(Memento memento) {
        this.state = memento.getState();
    }
}

class Memento {
    private final String state;

    public Memento(String state) {
        this.state = state;
    }

    public String getState() {
        return state;
    }
}

class Caretaker {
    private java.util.Stack<Memento> history = new java.util.Stack<>();

    public void save(Memento memento) {
        history.push(memento);
    }

    public Memento undo() {
        if (!history.isEmpty()) {
            return history.pop();
        }
        return null;
    }
}

public class Main {
    public static void main(String[] args) {
        Originator originator = new Originator();
        Caretaker caretaker = new Caretaker();

        originator.setState("State 1");
        caretaker.save(originator.save());

        originator.setState("State 2");
        caretaker.save(originator.save());

        originator.setState("State 3");
        originator.showState();

        originator.restore(caretaker.undo());
        originator.showState();
    }
}
```

---

# 27. Công thức nhớ 1 câu

**Memento lưu snapshot trạng thái của object để sau này có thể khôi phục lại mà không làm lộ chi tiết bên trong.**

---

# 28. Chốt cực ngắn

- Prototype: copy để tạo object mới
- Command: đóng gói hành động
- Memento: đóng gói trạng thái để undo/restore

---

# 29. Bảng nhớ nhanh đến hiện tại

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
| Iterator | Duyệt qua collection mà không lộ cấu trúc |
| Memento | Lưu snapshot trạng thái để phục hồi |

---

# 30. Kết luận

Memento trong Java rất hữu ích khi bạn cần:

- undo/redo
- save/load
- rollback state
- lịch sử thay đổi

Điểm cốt lõi cần nhớ là:

**Memento không tập trung vào hành động hay thuật toán, mà tập trung vào việc lưu và khôi phục trạng thái.**

Nếu đi tiếp, bước rất hợp lý là **Visitor**, vì đây là một mẫu khá khác với những mẫu bạn vừa học và cũng hay xuất hiện cùng Composite/Iterator.

---

## Tóm tắt siêu ngắn

```mermaid
flowchart LR
    A[Object có state] --> B[save]
    B --> C[Memento]
    C --> D[Caretaker giữ]
    D --> E[khi cần restore]
    E --> F[Originator khôi phục state cũ]
```
