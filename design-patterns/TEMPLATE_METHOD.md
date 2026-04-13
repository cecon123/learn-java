# Template Method trong Java

Template Method trong Java là mẫu thiết kế dùng để **định nghĩa sẵn bộ khung của một quy trình**, nhưng cho phép class con **tùy biến một vài bước bên trong quy trình đó**.

Nói thật dễ hiểu:

> **Template Method = giữ nguyên “khung làm việc”, chỉ thay đổi một số bước cụ thể.**

---

## Sơ đồ ý tưởng nhanh

```mermaid
flowchart TD
    A[Abstract Class] --> B[Template Method]
    B --> C[Step 1: bước chung]
    B --> D[Step 2: bước biến đổi]
    B --> E[Step 3: bước chung]
    D --> F[Concrete Class A]
    D --> G[Concrete Class B]
```

---

# 1. Ý tưởng cốt lõi

Giả sử bạn có quy trình pha đồ uống:

- đun nước
- cho nguyên liệu vào
- rót ra cốc
- thêm topping

Quy trình chung luôn gần giống nhau, nhưng chi tiết từng bước khác nhau:

- pha trà thì cho trà
- pha cà phê thì cho cà phê

Ta không muốn mỗi loại đồ uống tự viết lại toàn bộ quy trình từ đầu.

Template Method giải quyết bằng cách:

- class cha viết sẵn **khung quy trình**
- class con chỉ override những bước cần khác

---

# 2. Hình dung đời thường

Ví dụ quy trình đi thi:

- đến phòng thi
- nhận đề
- làm bài
- nộp bài
- ra về

Ai cũng theo cùng một khung này.

Nhưng phần **làm bài** thì khác:

- người làm Toán làm kiểu khác
- người làm Văn làm kiểu khác

Tức là:

- khung chung giữ nguyên
- chi tiết ở một số bước có thể thay đổi

Đó chính là Template Method.

---

# 3. Khi nào cần Template Method

Dùng khi:

- có nhiều class có **quy trình giống nhau**
- chỉ khác nhau ở một vài bước
- muốn tránh lặp code
- muốn kiểm soát thứ tự thực hiện các bước

Ví dụ rất hợp:

- xử lý file
- quy trình thanh toán
- quy trình build report
- quy trình nấu đồ uống
- import/export dữ liệu
- workflow xử lý request

---

# 4. Bản chất của Template Method

Template Method thường nằm trong **abstract class**.

Class cha sẽ có:

- một method tổng thể, ví dụ `process()`
- method này gọi các bước con theo đúng thứ tự
- một số bước đã có sẵn
- một số bước để abstract cho class con tự cài đặt

Tức là:

- **cha giữ khung**
- **con điền chi tiết**

---

# 5. Cấu trúc của Template Method

Template Method pattern thường có:

## a) AbstractClass

Chứa:

- template method
- các bước chung
- các bước abstract hoặc hook

## b) ConcreteClass

Kế thừa class cha và cài đặt các bước còn thiếu

---

## Sơ đồ cấu trúc UML đơn giản

```mermaid
classDiagram
    class AbstractClass {
        +templateMethod()
        +stepOne()
        +stepThree()
        +stepTwo()*
    }

    class ConcreteClassA {
        +stepTwo()
    }

    class ConcreteClassB {
        +stepTwo()
    }

    AbstractClass <|-- ConcreteClassA
    AbstractClass <|-- ConcreteClassB
```

> `*` ở đây biểu thị bước mang tính abstract trong cách minh họa.

---

# 6. Ví dụ kinh điển: Beverage

Đây là ví dụ dễ hiểu nhất.

---

## Bước 1: Abstract class

```java
public abstract class Beverage {
    // Template Method
    public final void prepareRecipe() {
        boilWater();
        brew();
        pourInCup();
        addCondiments();
    }

    protected void boilWater() {
        System.out.println("Boiling water");
    }

    protected void pourInCup() {
        System.out.println("Pouring into cup");
    }

    protected abstract void brew();

    protected abstract void addCondiments();
}
```

### Điểm rất quan trọng:

```java
public final void prepareRecipe()
```

Đây là **template method**.

Nó định nghĩa sẵn quy trình:

1. đun nước
2. pha nguyên liệu
3. rót ra cốc
4. thêm topping

`final` thường được dùng để ngăn class con sửa hỏng khung quy trình.

---

## Bước 2: Concrete class - Tea

```java
public class Tea extends Beverage {
    @Override
    protected void brew() {
        System.out.println("Steeping the tea");
    }

    @Override
    protected void addCondiments() {
        System.out.println("Adding lemon");
    }
}
```

---

## Bước 3: Concrete class - Coffee

```java
public class Coffee extends Beverage {
    @Override
    protected void brew() {
        System.out.println("Dripping coffee through filter");
    }

    @Override
    protected void addCondiments() {
        System.out.println("Adding sugar and milk");
    }
}
```

---

## Bước 4: Dùng

```java
public class Main {
    public static void main(String[] args) {
        Beverage tea = new Tea();
        tea.prepareRecipe();

        System.out.println("-----");

        Beverage coffee = new Coffee();
        coffee.prepareRecipe();
    }
}
```

---

## Luồng chạy của ví dụ Beverage

```mermaid
sequenceDiagram
    participant Client
    participant Beverage
    participant Tea

    Client->>Beverage: prepareRecipe()
    Beverage->>Beverage: boilWater()
    Beverage->>Tea: brew()
    Beverage->>Beverage: pourInCup()
    Beverage->>Tea: addCondiments()
```

---

# 7. Điều gì đang xảy ra

Khi gọi:

```java
tea.prepareRecipe();
```

thì method này nằm ở class cha `Beverage`, nhưng khi tới bước:

```java
brew();
addCondiments();
```

nó sẽ gọi version của class con `Tea`.

Đây là sự kết hợp của:

- kế thừa
- đa hình
- khung quy trình cố định

---

# 8. Điểm “ăn tiền” của Template Method

Class cha kiểm soát được:

- thứ tự các bước
- bước nào luôn phải có
- bước nào cho phép tùy biến

Class con chỉ tập trung vào:

- chi tiết từng bước riêng

Tức là:

- tránh lặp code
- vẫn giữ được tính mở rộng

---

# 9. Ví dụ thực tế hơn: Xử lý file

Giả sử mọi loại file đều có quy trình:

- mở file
- đọc dữ liệu
- xử lý dữ liệu
- đóng file

Khung này giống nhau, nhưng cách xử lý khác nhau.

## Abstract class

```java
public abstract class FileProcessor {
    public final void processFile() {
        openFile();
        readFile();
        processContent();
        closeFile();
    }

    protected void openFile() {
        System.out.println("Opening file");
    }

    protected void readFile() {
        System.out.println("Reading file");
    }

    protected void closeFile() {
        System.out.println("Closing file");
    }

    protected abstract void processContent();
}
```

## Concrete class - CSV

```java
public class CsvFileProcessor extends FileProcessor {
    @Override
    protected void processContent() {
        System.out.println("Processing CSV content");
    }
}
```

## Concrete class - JSON

```java
public class JsonFileProcessor extends FileProcessor {
    @Override
    protected void processContent() {
        System.out.println("Processing JSON content");
    }
}
```

## Dùng

```java
public class Main {
    public static void main(String[] args) {
        FileProcessor csv = new CsvFileProcessor();
        csv.processFile();

        System.out.println("-----");

        FileProcessor json = new JsonFileProcessor();
        json.processFile();
    }
}
```

---

# 10. Hook method là gì

Đây là phần rất hay trong Template Method.

**Hook** là method có cài đặt mặc định, nhưng class con **có thể override hoặc không**.

Ví dụ:

```java
protected boolean customerWantsCondiments() {
    return true;
}
```

Rồi template method dùng nó:

```java
public final void prepareRecipe() {
    boilWater();
    brew();
    pourInCup();
    if (customerWantsCondiments()) {
        addCondiments();
    }
}
```

Nhờ vậy class con có thể quyết định:

- có thêm topping hay không

## Ví dụ đầy đủ với hook

```java
public abstract class Beverage {
    public final void prepareRecipe() {
        boilWater();
        brew();
        pourInCup();
        if (customerWantsCondiments()) {
            addCondiments();
        }
    }

    protected void boilWater() {
        System.out.println("Boiling water");
    }

    protected void pourInCup() {
        System.out.println("Pouring into cup");
    }

    protected boolean customerWantsCondiments() {
        return true;
    }

    protected abstract void brew();
    protected abstract void addCondiments();
}
```

### Class con override hook:

```java
public class BlackCoffee extends Beverage {
    @Override
    protected void brew() {
        System.out.println("Brewing black coffee");
    }

    @Override
    protected void addCondiments() {
        System.out.println("No condiments");
    }

    @Override
    protected boolean customerWantsCondiments() {
        return false;
    }
}
```

---

## Sơ đồ hook trong template method

```mermaid
flowchart TD
    A[prepareRecipe] --> B[boilWater]
    B --> C[brew]
    C --> D[pourInCup]
    D --> E{customerWantsCondiments?}
    E -- Yes --> F[addCondiments]
    E -- No --> G[Finish]
    F --> G
```

---

# 11. Các loại method thường có trong Template Method

Trong abstract class thường sẽ có 3 kiểu method:

## a) Concrete method

Class cha viết sẵn đầy đủ.

Ví dụ:

```java
protected void boilWater() { ... }
```

## b) Abstract method

Bắt buộc class con phải cài đặt.

Ví dụ:

```java
protected abstract void brew();
```

## c) Hook method

Có cài đặt mặc định, class con có thể override.

Ví dụ:

```java
protected boolean customerWantsCondiments() {
    return true;
}
```

---

# 12. Template Method khác Strategy thế nào

Đây là cặp rất dễ nhầm.

## Template Method

- dùng **inheritance**
- class cha giữ khung xử lý
- class con override một số bước

## Strategy

- dùng **composition**
- hành vi được tách ra thành object riêng
- có thể thay đổi strategy lúc runtime

### Cách nhớ nhanh

- **Template Method** = “khung cố định, thay vài bước”
- **Strategy** = “đổi cả cách làm bằng object khác”

---

# 13. Ví dụ phân biệt cực nhanh

## Template Method

Ví dụ nấu mì:

- đun nước
- cho mì vào
- chờ chín
- cho gia vị

Khung luôn thế, chỉ vài bước khác nhau.

## Strategy

Ví dụ chọn cách thanh toán:

- thẻ
- PayPal
- chuyển khoản

Tức là chọn **một cách làm** khác hẳn.

---

## So sánh nhanh Template Method vs Strategy

```mermaid
flowchart LR
    A[Template Method] --> A1[Inheritance]
    A --> A2[Khung quy trình cố định]
    A --> A3[Subclass thay vài bước]

    B[Strategy] --> B1[Composition]
    B --> B2[Thay đổi hành vi linh hoạt]
    B --> B3[Đổi strategy lúc runtime]
```

---

# 14. Template Method khác State thế nào

## State

Một object thay đổi hành vi theo trạng thái nội bộ.

## Template Method

Quy trình cố định, class con chỉ thay đổi vài bước.

### Tóm gọn

- State = phụ thuộc trạng thái
- Template Method = phụ thuộc loại subclass

---

# 15. Template Method khác Factory Method thế nào

Hai mẫu này cũng hay đi chung.

## Factory Method

Tập trung vào **tạo object**.

## Template Method

Tập trung vào **quy trình xử lý**.

Tuy nhiên, Factory Method đôi khi được dùng bên trong Template Method.

Ví dụ:

- template method định nghĩa quy trình
- một bước trong đó gọi factory method để tạo object phù hợp

---

# 16. Lợi ích của Template Method

## a) Tránh lặp code

Phần chung viết một lần ở class cha.

## b) Giữ được cấu trúc quy trình nhất quán

Class con không làm sai thứ tự bước.

## c) Dễ mở rộng

Thêm class con mới để xử lý biến thể mới.

## d) Áp dụng tốt nguyên tắc Hollywood

> “Đừng gọi chúng tôi, chúng tôi sẽ gọi bạn.”

Nghĩa là:

- class con không tự quyết định toàn bộ luồng
- class cha gọi ngược xuống các bước của class con

---

# 17. Nhược điểm

## a) Dùng inheritance nên bị ràng buộc chặt hơn

Class con phụ thuộc vào class cha.

## b) Không linh hoạt bằng Strategy lúc runtime

Muốn đổi hành vi thường phải đổi subclass.

## c) Dễ sinh nhiều subclass

Nếu có quá nhiều biến thể.

## d) Nếu class cha thiết kế kém thì class con khó mở rộng

Khung quá cứng có thể gây khó chịu.

---

# 18. Khi nào nên dùng Template Method

Nên dùng khi:

- có quy trình chung rõ ràng
- nhiều class chia sẻ gần như cùng luồng xử lý
- chỉ khác một vài bước
- muốn ép mọi biến thể đi theo cùng khung

Ví dụ:

- workflow xử lý file
- xuất báo cáo
- kiểm thử tự động
- quy trình build
- nấu đồ uống
- import/export dữ liệu

---

# 19. Khi nào không nên dùng

Không nên dùng khi:

- các biến thể khác nhau quá nhiều, không có khung chung rõ
- muốn thay đổi hành vi linh hoạt lúc runtime
- dùng kế thừa làm code cứng và khó thay đổi

Lúc đó Strategy thường hợp hơn.

---

# 20. Ví dụ thực tế hơn: Data Parser

Giả sử bạn có quy trình parse dữ liệu:

- load dữ liệu
- validate
- parse nội dung
- save kết quả

Khung giống nhau, nhưng parse CSV và parse XML khác nhau.

## Abstract class

```java
public abstract class DataParser {
    public final void parseData() {
        loadData();
        validateData();
        parseContent();
        saveData();
    }

    protected void loadData() {
        System.out.println("Loading data");
    }

    protected void validateData() {
        System.out.println("Validating data");
    }

    protected void saveData() {
        System.out.println("Saving parsed result");
    }

    protected abstract void parseContent();
}
```

## CSV parser

```java
public class CsvParser extends DataParser {
    @Override
    protected void parseContent() {
        System.out.println("Parsing CSV content");
    }
}
```

## XML parser

```java
public class XmlParser extends DataParser {
    @Override
    protected void parseContent() {
        System.out.println("Parsing XML content");
    }
}
```

---

# 21. Vì sao `final` hay được dùng trong template method

Ví dụ:

```java
public final void process()
```

Lý do:

- không cho class con override toàn bộ method này
- giữ nguyên khung xử lý
- tránh class con phá vỡ logic tổng thể

Không bắt buộc lúc nào cũng phải `final`, nhưng thường rất hợp lý.

---

# 22. Sai lầm người mới hay gặp

## a) Nhầm Template Method với Strategy

Nhớ:

- Template Method dùng kế thừa
- Strategy dùng composition

## b) Để class cha ôm quá nhiều chi tiết

Làm class cha trở nên cồng kềnh.

## c) Tạo khung quá cứng

Class con khó mở rộng hợp lý.

## d) Override cả những method lẽ ra không nên override

Nếu cần, hãy dùng `final` cho template method.

---

# 23. Mẫu code ngắn gọn dễ nhớ

```java
abstract class AbstractClass {
    // Template Method
    public final void templateMethod() {
        stepOne();
        stepTwo();
        stepThree();
    }

    protected void stepOne() {
        System.out.println("Common step 1");
    }

    protected abstract void stepTwo();

    protected void stepThree() {
        System.out.println("Common step 3");
    }
}

class ConcreteClassA extends AbstractClass {
    @Override
    protected void stepTwo() {
        System.out.println("Specific step 2 for A");
    }
}

class ConcreteClassB extends AbstractClass {
    @Override
    protected void stepTwo() {
        System.out.println("Specific step 2 for B");
    }
}

public class Main {
    public static void main(String[] args) {
        AbstractClass a = new ConcreteClassA();
        a.templateMethod();

        System.out.println("-----");

        AbstractClass b = new ConcreteClassB();
        b.templateMethod();
    }
}
```

---

## Mẫu ghi nhớ bằng flow đơn giản

```mermaid
flowchart TD
    A[templateMethod] --> B[stepOne - common]
    B --> C[stepTwo - abstract]
    C --> D[stepThree - common]
    C --> E[ConcreteClassA implementation]
    C --> F[ConcreteClassB implementation]
```

---

# 24. Công thức nhớ 1 câu

> **Template Method định nghĩa sẵn khung của một thuật toán, còn class con chỉ thay đổi một vài bước bên trong khung đó.**

---

# 25. Chốt cực ngắn

- Strategy: một việc, nhiều cách làm
- State: một object, nhiều trạng thái hành vi
- Template Method: một quy trình chung, nhiều biến thể ở vài bước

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
| Decorator | Bọc thêm chức năng cho object |
| Facade | Đơn giản hóa hệ thống phức tạp |
| Proxy | Đại diện và kiểm soát truy cập |
| Composite | Biểu diễn cấu trúc cây |
| Flyweight | Chia sẻ trạng thái chung để tiết kiệm bộ nhớ |
| Observer | Một thay đổi, nhiều nơi được thông báo |
| Strategy | Một việc, nhiều cách làm |
| State | Một object, nhiều trạng thái hành vi |
| Template Method | Khung quy trình cố định, thay vài bước |

---

# 27. Kết luận

Template Method trong Java rất hữu ích khi bạn có nhiều lớp làm gần như cùng một quy trình, nhưng khác nhau ở một vài bước nhỏ. Nó giúp:

- tái sử dụng code chung
- giữ quy trình nhất quán
- dễ mở rộng bằng subclass
- giảm lặp logic

Điểm cốt lõi cần nhớ là:

> **class cha giữ khung, class con điền chi tiết.**

Bước tiếp theo hợp lý nhất sau Template Method là **Command**, vì đây là một mẫu behavioral rất phổ biến và khác khá rõ với những mẫu bạn vừa học.

---

# Phụ lục: Tóm tắt siêu nhanh

## 1) Công thức gốc

**Template Method = khung cố định + một vài bước cho subclass tùy biến**

## 2) Thành phần thường gặp

- `template method`: method tổng điều phối quy trình
- `concrete methods`: bước dùng chung
- `abstract methods`: bước bắt buộc subclass cài đặt
- `hook methods`: bước tùy chọn override

## 3) Từ khóa nhớ nhanh

- **khung chung**
- **thứ tự cố định**
- **kế thừa**
- **đa hình**
- **tùy biến từng bước**

## 4) Khi đọc code, dấu hiệu nhận biết

Nếu bạn thấy:

- một `abstract class`
- có một method gọi tuần tự nhiều bước
- một số bước là `abstract`
- class con chỉ override vài bước

thì rất có thể đó là **Template Method**.
