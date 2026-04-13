# COMPOSITE Pattern trong Java

> **Composite** trong Java là mẫu thiết kế dùng để **biểu diễn cấu trúc cây (tree)**, sao cho client có thể **đối xử với object đơn lẻ và object dạng nhóm theo cùng một cách**.

Nói thật dễ hiểu:

**Composite = gộp nhiều object thành dạng cây, rồi dùng thống nhất như nhau.**

---

## Mục lục

- [1. Ý tưởng cốt lõi](#1-ý-tưởng-cốt-lõi)
- [2. Hình dung đời thường](#2-hình-dung-đời-thường)
- [3. Khi nào cần Composite](#3-khi-nào-cần-composite)
- [4. Vấn đề nếu không dùng Composite](#4-vấn-đề-nếu-không-dùng-composite)
- [5. Cấu trúc của Composite](#5-cấu-trúc-của-composite)
- [6. Ví dụ kinh điển: File và Folder](#6-ví-dụ-kinh-điển-file-và-folder)
- [7. Kết quả tư duy](#7-kết-quả-tư-duy)
- [8. Điều hay nhất của Composite](#8-điều-hay-nhất-của-composite)
- [9. Ví dụ thực tế hơn: Employee và Department](#9-ví-dụ-thực-tế-hơn-employee-và-department)
- [10. Vì sao đây là Composite](#10-vì-sao-đây-là-composite)
- [11. Bản chất của Composite](#11-bản-chất-của-composite)
- [12. Composite thường đi cùng đệ quy](#12-composite-thường-đi-cùng-đệ-quy)
- [13. Lợi ích lớn nhất của Composite](#13-lợi-ích-lớn-nhất-của-composite)
- [14. Nhược điểm](#14-nhược-điểm)
- [15. Vấn đề `add/remove` đặt ở đâu](#15-vấn-đề-addremove-đặt-ở-đâu)
- [16. Ví dụ với cách “uniform interface”](#16-ví-dụ-với-cách-uniform-interface)
- [17. Ví dụ rất thực tế: Menu và MenuItem](#17-ví-dụ-rất-thực-tế-menu-và-menuitem)
- [18. Composite khác Decorator thế nào](#18-composite-khác-decorator-thế-nào)
- [19. Composite khác Facade thế nào](#19-composite-khác-facade-thế-nào)
- [20. Composite khác Proxy thế nào](#20-composite-khác-proxy-thế-nào)
- [21. Composite khác Bridge thế nào](#21-composite-khác-bridge-thế-nào)
- [22. Khi nào nên dùng Composite](#22-khi-nào-nên-dùng-composite)
- [23. Khi nào không nên dùng](#23-khi-nào-không-nên-dùng)
- [24. Sai lầm người mới hay gặp](#24-sai-lầm-người-mới-hay-gặp)
- [25. Mẫu code ngắn gọn dễ nhớ](#25-mẫu-code-ngắn-gọn-dễ-nhớ)
- [26. Công thức nhớ 1 câu](#26-công-thức-nhớ-1-câu)
- [27. Chốt cực ngắn](#27-chốt-cực-ngắn)
- [28. Bảng nhớ nhanh đến hiện tại](#28-bảng-nhớ-nhanh-đến-hiện-tại)
- [29. Kết luận](#29-kết-luận)

---

## Sơ đồ tổng quan

```mermaid
flowchart TD
    A[Client] --> B[Component]
    B --> C[Leaf]
    B --> D[Composite]
    D --> B1[Component con]
    D --> B2[Component con]
    D --> B3[Component con]

    C:::leaf
    D:::comp
    B:::compif

    classDef leaf fill:#f6f8fa,stroke:#57606a,stroke-width:1px;
    classDef comp fill:#f6f8fa,stroke:#1f6feb,stroke-width:1px;
    classDef compif fill:#f6f8fa,stroke:#8250df,stroke-width:1px;
```

```mermaid
flowchart TD
    Root[Root Folder / Department / Menu]
    Root --> A[Leaf]
    Root --> B[Composite]
    Root --> C[Leaf]
    B --> D[Leaf]
    B --> E[Composite]
    E --> F[Leaf]
```

---

## 1. Ý tưởng cốt lõi

Giả sử bạn có hệ thống file:

- File
- Folder

Một `Folder` có thể chứa:

- nhiều `File`
- nhiều `Folder` con

Bạn muốn viết code kiểu:

```java
item.show();
```

và:

- nếu `item` là `File` thì hiển thị file
- nếu `item` là `Folder` thì hiển thị cả thư mục và các phần tử bên trong

Tức là client không cần quan tâm đó là:

- phần tử đơn lẻ
- hay cả một nhóm phần tử

Đó chính là Composite.

---

## 2. Hình dung đời thường

Ví dụ tổ chức công ty:

- nhân viên lẻ
- phòng ban

Một phòng ban có thể chứa:

- nhân viên
- phòng ban con

Bạn muốn tính lương hoặc in cấu trúc tổ chức bằng một cách chung.

Ví dụ:

```java
department.showDetails();
```

hoặc:

```java
employee.showDetails();
```

Dù là một người hay cả phòng ban, cách dùng vẫn giống nhau.

---

## 3. Khi nào cần Composite

Dùng khi:

- dữ liệu có cấu trúc cây
- muốn thao tác thống nhất với phần tử đơn và nhóm phần tử
- trong hệ thống có kiểu “part-whole”  
  tức là “thành phần - tổng thể”

Ví dụ rất hợp:

- file và folder
- menu và menu con
- component giao diện
- tổ chức công ty
- danh mục sản phẩm
- comment và reply comment
- hình vẽ nhóm và hình vẽ đơn

---

## 4. Vấn đề nếu không dùng Composite

Không có Composite, client sẽ phải phân biệt liên tục:

```java
if (item instanceof File) {
    ...
} else if (item instanceof Folder) {
    ...
}
```

Hoặc:

- xử lý riêng file
- xử lý riêng folder
- rồi đệ quy thủ công khắp nơi

Code sẽ:

- rối hơn
- khó mở rộng
- dễ lặp logic

Composite giúp gom chúng về cùng một interface.

---

## 5. Cấu trúc của Composite

Composite thường có 3 thành phần chính:

### a) Component

Interface hoặc abstract class chung cho cả phần tử đơn và phần tử nhóm.

### b) Leaf

Phần tử lá, tức là object đơn lẻ, không chứa con.

Ví dụ:

- `File`
- `Employee`

### c) Composite

Phần tử nhóm, có thể chứa nhiều `Component` con.

Ví dụ:

- `Folder`
- `Department`

### Sơ đồ quan hệ

```mermaid
classDiagram
    class Component {
        <<interface>>
        +operation()
    }

    class Leaf {
        +operation()
    }

    class Composite {
        -children: List~Component~
        +add(c: Component)
        +remove(c: Component)
        +operation()
    }

    Component <|.. Leaf
    Component <|.. Composite
    Composite o-- "0..*" Component
```

---

## 6. Ví dụ kinh điển: File và Folder

Đây là ví dụ dễ hiểu nhất.

### Bước 1: Component

```java
public interface FileSystemItem {
    void showDetails();
}
```

### Bước 2: Leaf

```java
public class FileItem implements FileSystemItem {
    private String name;

    public FileItem(String name) {
        this.name = name;
    }

    @Override
    public void showDetails() {
        System.out.println("File: " + name);
    }
}
```

### Bước 3: Composite

```java
import java.util.ArrayList;
import java.util.List;

public class Folder implements FileSystemItem {
    private String name;
    private List<FileSystemItem> items = new ArrayList<>();

    public Folder(String name) {
        this.name = name;
    }

    public void add(FileSystemItem item) {
        items.add(item);
    }

    public void remove(FileSystemItem item) {
        items.remove(item);
    }

    @Override
    public void showDetails() {
        System.out.println("Folder: " + name);
        for (FileSystemItem item : items) {
            item.showDetails();
        }
    }
}
```

### Bước 4: Dùng

```java
public class Main {
    public static void main(String[] args) {
        FileSystemItem file1 = new FileItem("a.txt");
        FileSystemItem file2 = new FileItem("b.txt");

        Folder folder1 = new Folder("Documents");
        folder1.add(file1);
        folder1.add(file2);

        Folder root = new Folder("Root");
        root.add(folder1);
        root.add(new FileItem("readme.md"));

        root.showDetails();
    }
}
```

### Output dễ hình dung

```text
Folder: Root
Folder: Documents
File: a.txt
File: b.txt
File: readme.md
```

### Cây thực thi tương ứng

```mermaid
flowchart TD
    R[Root]
    R --> D[Documents]
    R --> RM[readme.md]
    D --> A[a.txt]
    D --> B[b.txt]
```

---

## 7. Kết quả tư duy

Khi gọi:

```java
root.showDetails();
```

nó sẽ:

- in ra folder `Root`
- duyệt các item bên trong
- nếu gặp file thì in file
- nếu gặp folder thì lại tiếp tục duyệt xuống

Đây chính là cấu trúc cây.

---

## 8. Điều hay nhất của Composite

Client không cần biết mình đang cầm:

- `FileItem`
- hay `Folder`

Nó chỉ cần biết đây là:

```java
FileSystemItem
```

và có thể gọi:

```java
showDetails()
```

Đó là giá trị lớn nhất của Composite:

**xử lý thống nhất phần tử đơn và phần tử nhóm**.

---

## 9. Ví dụ thực tế hơn: Employee và Department

### Component

```java
public interface OrganizationComponent {
    void showDetails();
}
```

### Leaf: Employee

```java
public class Employee implements OrganizationComponent {
    private String name;
    private String position;

    public Employee(String name, String position) {
        this.name = name;
        this.position = position;
    }

    @Override
    public void showDetails() {
        System.out.println("Employee: " + name + " - " + position);
    }
}
```

### Composite: Department

```java
import java.util.ArrayList;
import java.util.List;

public class Department implements OrganizationComponent {
    private String name;
    private List<OrganizationComponent> members = new ArrayList<>();

    public Department(String name) {
        this.name = name;
    }

    public void add(OrganizationComponent component) {
        members.add(component);
    }

    public void remove(OrganizationComponent component) {
        members.remove(component);
    }

    @Override
    public void showDetails() {
        System.out.println("Department: " + name);
        for (OrganizationComponent member : members) {
            member.showDetails();
        }
    }
}
```

### Dùng

```java
public class Main {
    public static void main(String[] args) {
        Employee e1 = new Employee("Cat", "Developer");
        Employee e2 = new Employee("Tom", "Tester");

        Department devTeam = new Department("Development Team");
        devTeam.add(e1);
        devTeam.add(e2);

        Department company = new Department("Tech Company");
        company.add(devTeam);
        company.add(new Employee("Anna", "HR"));

        company.showDetails();
    }
}
```

### Output dễ hình dung

```text
Department: Tech Company
Department: Development Team
Employee: Cat - Developer
Employee: Tom - Tester
Employee: Anna - HR
```

### Cây tổ chức

```mermaid
flowchart TD
    C[Tech Company]
    C --> D[Development Team]
    C --> H[Anna - HR]
    D --> E1[Cat - Developer]
    D --> E2[Tom - Tester]
```

---

## 10. Vì sao đây là Composite

Vì `Department` có thể chứa:

- `Employee`
- hoặc `Department` khác

Tức là `Composite` chứa các `Component`,  
mà bản thân `Composite` cũng là một `Component`.

Đây là điểm mấu chốt.

---

## 11. Bản chất của Composite

Composite dựa trên ý tưởng:

> Một nhóm object cũng được xem như một object.

Ví dụ:

- một file là một item
- một folder cũng là một item
- một nhân viên là một thành phần
- một phòng ban cũng là một thành phần

Nhờ vậy client có thể dùng cùng interface cho cả hai.

---

## 12. Composite thường đi cùng đệ quy

Vì dữ liệu dạng cây nên Composite thường dùng đệ quy tự nhiên.

Ví dụ trong `showDetails()`:

```java
for (FileSystemItem item : items) {
    item.showDetails();
}
```

Nếu `item` là:

- file, nó in ra
- folder, nó lại tiếp tục duyệt các con bên trong

Đây chính là đệ quy ẩn trong đa hình.

### Luồng xử lý

```mermaid
flowchart TD
    A[showDetails trên Composite] --> B[Duyệt từng child]
    B --> C{Child là Leaf?}
    C -- Có --> D[Gọi operation của Leaf]
    C -- Không --> E[Gọi operation của Composite con]
    E --> B
```

---

## 13. Lợi ích lớn nhất của Composite

### a) Xử lý thống nhất

Client dùng cùng interface cho leaf và composite.

### b) Dễ mở rộng

Có thể thêm loại leaf/composite mới mà ít ảnh hưởng client.

### c) Phù hợp tự nhiên với cấu trúc cây

Rất hợp cho dữ liệu lồng nhau.

### d) Giảm code `if/else`

Không cần kiểm tra liên tục object là loại gì.

---

## 14. Nhược điểm

### a) Thiết kế hơi khó với người mới

Vì phải nghĩ theo cấu trúc cây và đa hình.

### b) Có thể làm interface quá chung

Đôi lúc có method hợp với composite nhưng không hợp với leaf.

Ví dụ:

- `add()`
- `remove()`

`File` thì đâu có con để add/remove.

### c) Khó ràng buộc chặt kiểu dữ liệu

Vì cả leaf và composite dùng chung một interface.

---

## 15. Vấn đề `add/remove` đặt ở đâu

Đây là câu rất hay trong Composite.

Có 2 cách thiết kế phổ biến.

### Cách 1: Đặt `add/remove` trong `Composite` thôi

Ví dụ như `Folder` có `add/remove`, còn `FileItem` thì không.

#### Ưu điểm

- rõ ràng
- type-safe hơn

#### Nhược điểm

- client đôi khi phải biết object có phải composite không

### Cách 2: Đặt `add/remove` trong `Component`

Ví dụ:

```java
public interface FileSystemItem {
    void showDetails();
    void add(FileSystemItem item);
    void remove(FileSystemItem item);
}
```

Rồi `FileItem` có thể ném exception:

```java
@Override
public void add(FileSystemItem item) {
    throw new UnsupportedOperationException();
}
```

#### Ưu điểm

- giao diện thống nhất hoàn toàn

#### Nhược điểm

- leaf phải chứa method không phù hợp

Trong thực tế, cả hai cách đều có thể gặp.

### So sánh nhanh

```mermaid
flowchart LR
    A[Cách 1: add/remove chỉ ở Composite] --> A1[Rõ ràng]
    A --> A2[Type-safe hơn]
    A --> A3[Client đôi lúc phải biết kiểu]

    B[Cách 2: add/remove ở Component] --> B1[Interface thống nhất]
    B --> B2[Leaf có method dư]
    B --> B3[Có thể throw UnsupportedOperationException]
```

---

## 16. Ví dụ với cách “uniform interface”

### Component

```java
public interface Graphic {
    void draw();
    void add(Graphic graphic);
    void remove(Graphic graphic);
}
```

### Leaf

```java
public class Circle implements Graphic {
    @Override
    public void draw() {
        System.out.println("Draw Circle");
    }

    @Override
    public void add(Graphic graphic) {
        throw new UnsupportedOperationException();
    }

    @Override
    public void remove(Graphic graphic) {
        throw new UnsupportedOperationException();
    }
}
```

### Composite

```java
import java.util.ArrayList;
import java.util.List;

public class GraphicGroup implements Graphic {
    private List<Graphic> children = new ArrayList<>();

    @Override
    public void draw() {
        System.out.println("Draw Group");
        for (Graphic child : children) {
            child.draw();
        }
    }

    @Override
    public void add(Graphic graphic) {
        children.add(graphic);
    }

    @Override
    public void remove(Graphic graphic) {
        children.remove(graphic);
    }
}
```

---

## 17. Ví dụ rất thực tế: Menu và MenuItem

Trong ứng dụng, menu có thể gồm:

- item thường
- menu con

Ví dụ:

- File
  - New
  - Open
  - Export
- Edit
  - Copy
  - Paste

Đây là Composite cực điển hình.

### Component

```java
public interface MenuComponent {
    void display();
}
```

### Leaf

```java
public class MenuItem implements MenuComponent {
    private String name;

    public MenuItem(String name) {
        this.name = name;
    }

    @Override
    public void display() {
        System.out.println("Menu Item: " + name);
    }
}
```

### Composite

```java
import java.util.ArrayList;
import java.util.List;

public class Menu implements MenuComponent {
    private String name;
    private List<MenuComponent> children = new ArrayList<>();

    public Menu(String name) {
        this.name = name;
    }

    public void add(MenuComponent component) {
        children.add(component);
    }

    @Override
    public void display() {
        System.out.println("Menu: " + name);
        for (MenuComponent child : children) {
            child.display();
        }
    }
}
```

### Dùng

```java
public class Main {
    public static void main(String[] args) {
        Menu fileMenu = new Menu("File");
        fileMenu.add(new MenuItem("New"));
        fileMenu.add(new MenuItem("Open"));

        Menu editMenu = new Menu("Edit");
        editMenu.add(new MenuItem("Copy"));
        editMenu.add(new MenuItem("Paste"));

        Menu mainMenu = new Menu("Main");
        mainMenu.add(fileMenu);
        mainMenu.add(editMenu);

        mainMenu.display();
    }
}
```

### Output dễ hình dung

```text
Menu: Main
Menu: File
Menu Item: New
Menu Item: Open
Menu: Edit
Menu Item: Copy
Menu Item: Paste
```

### Cây menu

```mermaid
flowchart TD
    M[Main]
    M --> F[File]
    M --> E[Edit]
    F --> N[New]
    F --> O[Open]
    E --> C[Copy]
    E --> P[Paste]
```

---

## 18. Composite khác Decorator thế nào

Cả hai đều có vẻ “bọc” hoặc “chứa object”, nên dễ nhầm.

### Composite

Mục tiêu:

- biểu diễn quan hệ cây, part-whole
- nhóm nhiều object thành cấu trúc phân cấp

### Decorator

Mục tiêu:

- thêm chức năng cho một object bằng cách bọc nó

### Tóm gọn

- Composite = cấu trúc cây
- Decorator = mở rộng hành vi

---

## 19. Composite khác Facade thế nào

### Facade

Đơn giản hóa một hệ thống phức tạp bằng một interface gọn hơn.

### Composite

Biểu diễn cây đối tượng để xử lý thống nhất phần tử đơn và phần tử nhóm.

### Tóm gọn

- Facade = cửa vào đơn giản
- Composite = cấu trúc phân cấp

---

## 20. Composite khác Proxy thế nào

### Proxy

Đại diện cho object thật để kiểm soát truy cập.

### Composite

Nhóm nhiều object thành một object logic lớn hơn.

### Tóm gọn

- Proxy = đại diện
- Composite = cấu trúc nhóm

---

## 21. Composite khác Bridge thế nào

### Bridge

Tách abstraction và implementation.

### Composite

Tổ chức object theo dạng cây.

### Tóm gọn

- Bridge = tách 2 chiều thay đổi
- Composite = cây phân cấp

---

## 22. Khi nào nên dùng Composite

Nên dùng khi:

- dữ liệu tự nhiên là cây
- muốn xử lý leaf và group giống nhau
- có cấu trúc lồng nhau nhiều tầng
- cần đệ quy duyệt cấu trúc

Ví dụ:

- thư mục/file
- menu/menu item
- UI component/container
- biểu đồ tổ chức
- scene graph trong game/graphics
- comment/reply

---

## 23. Khi nào không nên dùng

Không nên dùng khi:

- dữ liệu không có cấu trúc cây
- quan hệ cha-con không rõ
- việc dùng chung interface làm model trở nên mơ hồ, khó hiểu hơn lợi ích mang lại

---

## 24. Sai lầm người mới hay gặp

### a) Nhầm Composite với collection bình thường

Composite không chỉ là list chứa object.  
Nó là mô hình part-whole có đa hình thống nhất.

### b) Không tạo interface chung

Khi đó client lại phải phân biệt leaf/composite thủ công.

### c) Quên tính chất đệ quy

Composite rất mạnh vì composite có thể chứa composite khác.

### d) Nhét quá nhiều method vào `Component`

Làm leaf phải implement nhiều method vô nghĩa.

---

## 25. Mẫu code ngắn gọn dễ nhớ

```java
interface Component {
    void operation();
}

class Leaf implements Component {
    @Override
    public void operation() {
        System.out.println("Leaf");
    }
}

class Composite implements Component {
    private java.util.List<Component> children = new java.util.ArrayList<>();

    public void add(Component component) {
        children.add(component);
    }

    @Override
    public void operation() {
        System.out.println("Composite");
        for (Component child : children) {
            child.operation();
        }
    }
}

public class Main {
    public static void main(String[] args) {
        Leaf leaf1 = new Leaf();
        Leaf leaf2 = new Leaf();

        Composite group1 = new Composite();
        group1.add(leaf1);
        group1.add(leaf2);

        Composite root = new Composite();
        root.add(group1);
        root.add(new Leaf());

        root.operation();
    }
}
```

### Output dễ hình dung

```text
Composite
Composite
Leaf
Leaf
Leaf
```

### Cây object

```mermaid
flowchart TD
    R[Root Composite]
    R --> G[Group1 Composite]
    R --> L3[Leaf 3]
    G --> L1[Leaf 1]
    G --> L2[Leaf 2]
```

---

## 26. Công thức nhớ 1 câu

**Composite cho phép coi một nhóm object giống như một object đơn lẻ.**

---

## 27. Chốt cực ngắn

- Decorator: bọc để thêm chức năng
- Proxy: đại diện để kiểm soát truy cập
- Facade: che bớt sự phức tạp
- Composite: nhóm nhiều object thành cấu trúc cây và dùng thống nhất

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
| Composite | Biểu diễn cấu trúc cây part-whole |

---

## 29. Kết luận

Composite trong Java là mẫu thiết kế rất hữu ích khi bạn làm việc với dữ liệu dạng cây và muốn:

- xử lý thống nhất object đơn lẻ và object nhóm
- biểu diễn cấu trúc cha-con rõ ràng
- tận dụng đa hình và đệ quy để code gọn hơn

Điểm cốt lõi cần nhớ là:

**một nhóm object cũng được xem như một object.**

Phần tiếp theo rất hợp lý trong nhóm structural patterns là **Flyweight** hoặc **Chain of Responsibility** nếu bạn muốn chuyển sang behavioral patterns.
