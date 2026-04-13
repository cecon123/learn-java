**You:**

giải thích đầy đủ, đơn giản, dễ hiểu về Singleton trong java

* * *

**ChatGPT:**

Singleton trong Java là một **mẫu thiết kế** dùng khi bạn muốn:

* một lớp chỉ có **duy nhất 1 đối tượng**
* và mọi nơi trong chương trình đều dùng chung đối tượng đó

Nói đơn giản: thay vì cho tạo ra nhiều object bằng `new`, ta ép lớp đó chỉ được tạo **một lần duy nhất**.

---

## 1. Hình dung thật dễ

Ví dụ một ứng dụng có lớp quản lý cấu hình:

```Java
ConfigManager config1 = new ConfigManager();
ConfigManager config2 = new ConfigManager();
```

Nếu cho tạo nhiều object như vậy, mỗi object có thể giữ trạng thái khác nhau, dễ gây rối.

Với Singleton, bạn sẽ làm kiểu này:

```Java
ConfigManager config1 = ConfigManager.getInstance();
ConfigManager config2 = ConfigManager.getInstance();
```

Khi đó `config1` và `config2` thực ra là **cùng một object**.

---

## 2. Mục đích của Singleton

Singleton thường dùng khi đối tượng đó nên là “trung tâm dùng chung”, ví dụ:

* cấu hình hệ thống
* logger
* cache dùng chung
* kết nối hoặc quản lý tài nguyên
* bộ quản lý session, setting, thống kê

Ý tưởng là:

* chỉ tạo 1 lần
* dùng lại nhiều lần
* tránh lãng phí bộ nhớ
* tránh trạng thái bị lệch giữa nhiều object

---

## 3. Singleton hoạt động như thế nào

Một Singleton chuẩn thường có 3 phần:

### a) Constructor là `private`

Để code bên ngoài không thể gọi `new`.

### b) Có một biến `static` giữ instance duy nhất

Biến này thuộc về lớp, không thuộc về object.

### c) Có một method `static` để lấy instance

Thường tên là `getInstance()`.

---

## 4. Ví dụ cơ bản nhất

```Java
public class Singleton {
    private static Singleton instance;

    private Singleton() {
        // constructor private
    }

    public static Singleton getInstance() {
        if (instance == null) {
            instance = new Singleton();
        }
        return instance;
    }
}
```

### Cách dùng

```Java
public class Main {
    public static void main(String[] args) {
        Singleton s1 = Singleton.getInstance();
        Singleton s2 = Singleton.getInstance();

        System.out.println(s1 == s2); // true
    }
}
```

Kết quả là `true`, vì cả hai biến cùng trỏ tới một object.

---

## 5. Giải thích từng dòng

### `private static Singleton instance;`

* `static`: biến thuộc về class, dùng chung cho toàn bộ chương trình
* `instance`: nơi lưu object duy nhất

### `private Singleton()`

* constructor private
* bên ngoài không thể viết `new Singleton()`

### `public static Singleton getInstance()`

* cho phép truy cập object duy nhất từ bên ngoài
* nếu chưa có thì tạo mới
* nếu có rồi thì trả lại object cũ

---

## 6. Có mấy cách viết Singleton trong Java

Có nhiều cách, từ đơn giản đến an toàn hơn.

---

# Cách 1: Eager Initialization

Tạo object ngay khi class được nạp.

```Java
public class Singleton {
    private static final Singleton instance = new Singleton();

    private Singleton() {
    }

    public static Singleton getInstance() {
        return instance;
    }
}
```

## Ưu điểm

* đơn giản
* thread-safe trong đa số trường hợp vì class loading của Java an toàn

## Nhược điểm

* object được tạo ngay cả khi chưa dùng tới
* có thể tốn tài nguyên nếu object nặng

---

# Cách 2: Lazy Initialization

Chỉ tạo khi cần dùng lần đầu.

```Java
public class Singleton {
    private static Singleton instance;

    private Singleton() {
    }

    public static Singleton getInstance() {
        if (instance == null) {
            instance = new Singleton();
        }
        return instance;
    }
}
```

## Ưu điểm

* chỉ tạo khi cần
* tiết kiệm tài nguyên hơn eager

## Nhược điểm

* **không an toàn trong môi trường đa luồng**

Ví dụ:

* Thread A vào `getInstance()`, thấy `instance == null`
* Thread B cũng vào cùng lúc, cũng thấy `instance == null`
* cả hai cùng tạo object
* thế là không còn “single” nữa

---

# Cách 3: Thread-safe bằng `synchronized`

```Java
public class Singleton {
    private static Singleton instance;

    private Singleton() {
    }

    public static synchronized Singleton getInstance() {
        if (instance == null) {
            instance = new Singleton();
        }
        return instance;
    }
}
```

## Ưu điểm

* an toàn với đa luồng

## Nhược điểm

* chậm hơn một chút vì mỗi lần gọi đều phải khóa method

---

# Cách 4: Double-Checked Locking

Đây là cách phổ biến hơn khi muốn vừa lazy vừa giảm chi phí `synchronized`.

```Java
public class Singleton {
    private static volatile Singleton instance;

    private Singleton() {
    }

    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}
```

## Vì sao cần `volatile`?

`volatile` giúp tránh lỗi liên quan đến việc Java/JVM tối ưu thứ tự thao tác, đảm bảo object được tạo hoàn chỉnh trước khi thread khác nhìn thấy nó.

## Ưu điểm

* thread-safe
* chỉ khóa khi cần khởi tạo lần đầu
* hiệu năng tốt hơn `synchronized` toàn bộ method

## Nhược điểm

* code khó hiểu hơn người mới

---

# Cách 5: Bill Pugh Singleton

Đây là cách rất hay trong Java.

```Java
public class Singleton {
    private Singleton() {
    }

    private static class Holder {
        private static final Singleton INSTANCE = new Singleton();
    }

    public static Singleton getInstance() {
        return Holder.INSTANCE;
    }
}
```

## Vì sao cách này tốt?

* lazy initialization
* thread-safe
* không cần `synchronized`
* tận dụng cơ chế class loading của Java

Nhiều người đánh giá đây là một trong các cách đẹp và hiệu quả nhất.

---

# Cách 6: Dùng `enum`

Đây là cách cực kỳ an toàn trong Java.

```Java
public enum Singleton {
    INSTANCE;

    public void doSomething() {
        System.out.println("Hello Singleton");
    }
}
```

## Cách dùng

```Java
public class Main {
    public static void main(String[] args) {
        Singleton.INSTANCE.doSomething();
    }
}
```

## Ưu điểm rất mạnh

* thread-safe
* chống phá vỡ Singleton do serialization
* chống tạo thêm object bằng reflection tốt hơn cách thường
* code ngắn

## Nhược điểm

* hơi khác kiểu class truyền thống
* không phù hợp nếu bạn muốn class kế thừa từ lớp khác

---

## 7. Vấn đề của Singleton trong thực tế

Singleton nghe rất tiện, nhưng không phải lúc nào cũng tốt.

### a) Global state

Singleton thường giống một biến toàn cục đội lốt object.

Hậu quả:

* nhiều nơi phụ thuộc vào nó
* khó kiểm soát trạng thái
* dễ gây lỗi “chỗ này sửa, chỗ kia hỏng”

### b) Khó test

Ví dụ class A dùng thẳng `Singleton.getInstance()` thì khi unit test, bạn khó thay thế bằng mock object.

### c) Phụ thuộc chặt

Code bị gắn cứng vào Singleton, khó mở rộng.

### d) Dễ bị lạm dụng

Nhiều người thấy tiện nên cái gì cũng biến thành Singleton, khiến thiết kế kém linh hoạt.

---

## 8. Khi nào nên dùng Singleton

Nên dùng khi:

* thực sự chỉ cần một đối tượng duy nhất
* đối tượng đó đại diện cho tài nguyên dùng chung
* trạng thái dùng chung là hợp lý
* bạn muốn kiểm soát việc khởi tạo tập trung

Ví dụ phù hợp:

* logger
* config manager
* cache manager
* registry
* service rất đơn giản, không có nhiều dependency

---

## 9. Khi nào không nên dùng

Không nên dùng khi:

* object có thể cần nhiều phiên bản khác nhau
* bạn cần unit test linh hoạt
* bạn đang dùng Spring hoặc framework có Dependency Injection
* class chứa nhiều trạng thái thay đổi liên tục
* bạn chỉ dùng nó vì “muốn gọi ở đâu cũng được”

Trong các ứng dụng Java hiện đại, đặc biệt với **Spring**, nhiều trường hợp bạn không cần tự viết Singleton, vì Spring mặc định đã quản lý bean theo kiểu singleton rồi.

Ví dụ:

```Java
@Service
public class UserService {
}
```

Trong Spring, mặc định `UserService` thường là một singleton bean.

---

## 10. Singleton có thể bị phá vỡ như thế nào

Dù bạn viết Singleton, vẫn có vài cách làm hỏng nó nếu không cẩn thận.

### a) Reflection

Reflection có thể gọi constructor private nếu cố tình mở quyền truy cập.

### b) Serialization

Nếu object được ghi ra file rồi đọc lại, có thể sinh ra object mới.

### c) Clone

Nếu class cho phép clone, có thể tạo ra bản sao.

---

## 11. Cách chống các vấn đề đó

### Chống serialization

Thêm `readResolve()`:

```Java
public class Singleton implements java.io.Serializable {
    private static final Singleton instance = new Singleton();

    private Singleton() {
    }

    public static Singleton getInstance() {
        return instance;
    }

    protected Object readResolve() {
        return instance;
    }
}
```

### Chống clone

Override `clone()` để ném lỗi hoặc trả về cùng instance.

```Java
@Override
protected Object clone() throws CloneNotSupportedException {
    throw new CloneNotSupportedException();
}
```

### Chống reflection

Có thể kiểm tra trong constructor:

```Java
public class Singleton {
    private static boolean created = false;

    private Singleton() {
        if (created) {
            throw new RuntimeException("Singleton already created");
        }
        created = true;
    }
}
```

Nhưng cách này vẫn không “vững” bằng `enum`.

---

## 12. So sánh nhanh các cách viết

### Eager

* dễ viết
* thread-safe
* không lazy

### Lazy đơn giản

* dễ hiểu
* không thread-safe

### `synchronized`

* thread-safe
* hơi chậm hơn

### Double-Checked Locking

* thread-safe
* hiệu năng tốt
* khó hiểu hơn

### Holder pattern

* đẹp
* lazy
* thread-safe
* rất đáng dùng

### `enum`

* ngắn
* cực an toàn
* rất mạnh trong Java

---

## 13. Nên chọn cách nào

Trong thực tế:

* muốn đơn giản: **Eager Initialization**
* muốn lazy + đẹp + thread-safe: **Holder pattern**
* muốn chống serialization/reflection tốt nhất: **enum**
* không nên dùng lazy đơn giản trong code đa luồng

Lời khuyên phổ biến:

* Java thuần: ưu tiên **Holder pattern** hoặc **enum**
* Java Spring: thường để **Spring quản lý bean**, không tự viết Singleton thủ công

---

## 14. Ví dụ thực tế dễ hiểu

### Ví dụ Logger Singleton

```Java
public class Logger {
    private Logger() {
    }

    private static class Holder {
        private static final Logger INSTANCE = new Logger();
    }

    public static Logger getInstance() {
        return Holder.INSTANCE;
    }

    public void log(String message) {
        System.out.println("[LOG] " + message);
    }
}
```

### Dùng

```Java
public class Main {
    public static void main(String[] args) {
        Logger logger1 = Logger.getInstance();
        Logger logger2 = Logger.getInstance();

        logger1.log("Xin chao");
        System.out.println(logger1 == logger2); // true
    }
}
```

---

## 15. Ví dụ để thấy rõ bản chất

```Java
class President {
    private static final President instance = new President();

    private President() {
    }

    public static President getInstance() {
        return instance;
    }
}
```

Ý tưởng:

* một quốc gia chỉ có một tổng thống tại một thời điểm
* mọi nơi cần thông tin tổng thống thì đều tham chiếu cùng một đối tượng

Đây chỉ là ví dụ minh họa cho tư duy “một thực thể duy nhất”.

---

## 16. Điểm cốt lõi cần nhớ

Singleton =

* **constructor private**
* **biến static giữ instance**
* **method static trả về instance duy nhất**

Mục tiêu:

* chỉ có 1 object
* dùng chung toàn hệ thống

---

## 17. Một phiên bản khuyên dùng cho người mới

### Dùng Holder pattern

```Java
public class AppConfig {
    private AppConfig() {
    }

    private static class Holder {
        private static final AppConfig INSTANCE = new AppConfig();
    }

    public static AppConfig getInstance() {
        return Holder.INSTANCE;
    }

    public String getAppName() {
        return "My App";
    }
}
```

### Dùng

```Java
public class Main {
    public static void main(String[] args) {
        AppConfig config = AppConfig.getInstance();
        System.out.println(config.getAppName());
    }
}
```

---

## 18. Kết luận ngắn gọn

Singleton trong Java là cách đảm bảo một lớp chỉ có **một đối tượng duy nhất** và cung cấp một điểm truy cập chung tới đối tượng đó.

Nó hữu ích khi:

* cần chia sẻ cùng một tài nguyên
* muốn quản lý tập trung

Nhưng cũng cần cẩn thận vì:

* dễ làm code khó test
* dễ tạo phụ thuộc toàn cục
* không nên lạm dụng

Trong Java hiện đại, lựa chọn tốt thường là:

* **Holder pattern**
* hoặc **enum**
* còn nếu dùng Spring thì thường để framework quản lý

Mình cũng có thể viết tiếp cho bạn phần **“Singleton so với static khác nhau thế nào”** hoặc **“bài tập Singleton Java có giải thích”**.

* * *

**You:**

tiếp theo là Factory Method

* * *

**ChatGPT:**

Factory Method trong Java là một **mẫu thiết kế tạo đối tượng**.

Nói thật đơn giản: thay vì viết `new` trực tiếp ở nhiều nơi, ta **giao việc tạo object cho một method riêng**.

---

## 1. Ý tưởng cốt lõi

Giả sử bạn có nhiều loại đối tượng cùng họ, ví dụ:

* `Dog`
* `Cat`
* `Bird`

Tất cả đều là `Animal`.

Nếu code kiểu thông thường:

```Java
Animal a = new Dog();
```

thì chỗ dùng object phải biết rõ nó đang tạo `Dog`, `Cat` hay `Bird`.

Factory Method giúp chuyển phần đó thành:

```Java
Animal a = factory.createAnimal();
```

Tức là:

* nơi sử dụng **không cần quan tâm tạo cụ thể bằng cách nào**
* chỉ cần biết nó sẽ nhận được một `Animal`

---

# 2. Factory Method dùng để làm gì

Nó hữu ích khi:

* bạn không muốn code phụ thuộc chặt vào class cụ thể
* quá trình tạo object có thể thay đổi
* có nhiều loại object cùng chung interface/cha
* muốn tách phần **tạo object** khỏi phần **sử dụng object**

---

# 3. Ví dụ đời thường dễ hiểu

Hãy tưởng tượng bạn gọi đồ uống ở quán.

Bạn chỉ nói:

* “cho tôi một cà phê”
* “cho tôi một trà sữa”

Bạn **không tự pha**.

Quầy pha chế chính là “factory”.

Bạn chỉ nhận sản phẩm cuối cùng.

Trong code cũng vậy:

* code client chỉ yêu cầu object
* factory quyết định tạo object nào

---

# 4. Vì sao cần Factory Method

Nếu không dùng Factory Method, code thường như này:

```Java
if (type.equals("car")) {
    vehicle = new Car();
} else if (type.equals("bike")) {
    vehicle = new Bike();
} else if (type.equals("truck")) {
    vehicle = new Truck();
}
```

Vấn đề:

* code tạo object nằm rải rác
* thêm loại mới phải sửa nhiều nơi
* client biết quá nhiều về class cụ thể

Factory Method gom logic tạo object về một chỗ.

---

# 5. Cấu trúc của Factory Method

Thông thường sẽ có:

* **Product**: interface hoặc class cha
* **ConcreteProduct**: các class con cụ thể
* **Creator**: class khai báo factory method
* **ConcreteCreator**: class con override factory method để tạo object cụ thể

Nghe hơi lý thuyết, nên xem ví dụ sẽ dễ hơn.

---

# 6. Ví dụ chuẩn, dễ hiểu

## Bước 1: Tạo `Product`

```Java
public interface Animal {
    void speak();
}
```

## Bước 2: Tạo các `ConcreteProduct`

```Java
public class Dog implements Animal {
    @Override
    public void speak() {
        System.out.println("Gau gau");
    }
}
```

```Java
public class Cat implements Animal {
    @Override
    public void speak() {
        System.out.println("Meo meo");
    }
}
```

---

## Bước 3: Tạo `Creator`

```Java
public abstract class AnimalFactory {
    public abstract Animal createAnimal();
}
```

Đây là nơi khai báo **factory method**:

```Java
createAnimal()
```

---

## Bước 4: Tạo `ConcreteCreator`

```Java
public class DogFactory extends AnimalFactory {
    @Override
    public Animal createAnimal() {
        return new Dog();
    }
}
```

```Java
public class CatFactory extends AnimalFactory {
    @Override
    public Animal createAnimal() {
        return new Cat();
    }
}
```

---

## Bước 5: Sử dụng

```Java
public class Main {
    public static void main(String[] args) {
        AnimalFactory dogFactory = new DogFactory();
        Animal dog = dogFactory.createAnimal();
        dog.speak();

        AnimalFactory catFactory = new CatFactory();
        Animal cat = catFactory.createAnimal();
        cat.speak();
    }
}
```

---

# 7. Kết quả

```Java
Gau gau
Meo meo
```

---

# 8. Điều quan trọng ở đây là gì

Client không viết:

```Java
Dog dog = new Dog();
Cat cat = new Cat();
```

mà viết:

```Java
Animal animal = factory.createAnimal();
```

Tức là client chỉ làm việc với:

* `Animal`
* `AnimalFactory`

chứ không phụ thuộc trực tiếp quá nhiều vào class cụ thể.

---

# 9. Giải thích đúng bản chất

Factory Method không chỉ là “tạo object trong một method”.

Điểm quan trọng hơn là:

* định nghĩa **một cách chuẩn để tạo object**
* nhưng để **class con quyết định tạo object nào**

Nghĩa là:

* lớp cha nói: “muốn tạo thì gọi method này”
* lớp con nói: “tôi sẽ tạo ra loại cụ thể này”

---

# 10. Phiên bản dễ gặp hơn trong thực tế

Nhiều người mới học thường viết kiểu này:

```Java
public class AnimalFactory {
    public Animal createAnimal(String type) {
        if (type.equalsIgnoreCase("dog")) {
            return new Dog();
        } else if (type.equalsIgnoreCase("cat")) {
            return new Cat();
        }
        throw new IllegalArgumentException("Unknown animal");
    }
}
```

Dùng:

```Java
AnimalFactory factory = new AnimalFactory();

Animal a1 = factory.createAnimal("dog");
Animal a2 = factory.createAnimal("cat");

a1.speak();
a2.speak();
```

---

## Đây có phải Factory Method không?

Cách này **gần giống factory**, nhưng chính xác hơn thường được gọi là **Simple Factory** hơn là Factory Method chuẩn GoF.

Vì:

* nó dùng một class factory duy nhất
* bên trong dùng `if/else` hoặc `switch` để chọn loại object
* không có creator/concrete creator rõ ràng

Nó vẫn rất hữu ích và dễ hiểu cho người mới.

---

# 11. Phân biệt Simple Factory và Factory Method

## Simple Factory

* một factory chung
* thường nhận `String`, `enum`, `type`
* dùng `if/else` hoặc `switch`
* dễ viết, dễ hiểu

## Factory Method

* dùng kế thừa
* mỗi factory con tạo một loại object riêng
* đúng mẫu thiết kế hơn
* dễ mở rộng theo hướng OOP hơn

---

# 12. Ví dụ khác: Notification

Giả sử bạn có hệ thống gửi thông báo:

* Email
* SMS
* Push Notification

## Product

```Java
public interface Notification {
    void send();
}
```

## ConcreteProduct

```Java
public class EmailNotification implements Notification {
    @Override
    public void send() {
        System.out.println("Send email");
    }
}
```

```Java
public class SmsNotification implements Notification {
    @Override
    public void send() {
        System.out.println("Send SMS");
    }
}
```

## Creator

```Java
public abstract class NotificationFactory {
    public abstract Notification createNotification();

    public void notifyUser() {
        Notification notification = createNotification();
        notification.send();
    }
}
```

Chú ý đoạn này rất hay:

```Java
public void notifyUser() {
    Notification notification = createNotification();
    notification.send();
}
```

Ở đây class cha dùng factory method bên trong logic chung.

## ConcreteCreator

```Java
public class EmailNotificationFactory extends NotificationFactory {
    @Override
    public Notification createNotification() {
        return new EmailNotification();
    }
}
```

```Java
public class SmsNotificationFactory extends NotificationFactory {
    @Override
    public Notification createNotification() {
        return new SmsNotification();
    }
}
```

## Sử dụng

```Java
public class Main {
    public static void main(String[] args) {
        NotificationFactory factory1 = new EmailNotificationFactory();
        factory1.notifyUser();

        NotificationFactory factory2 = new SmsNotificationFactory();
        factory2.notifyUser();
    }
}
```

---

# 13. Vì sao ví dụ này “đúng chất” Factory Method hơn

Vì lớp cha `NotificationFactory` không biết chính xác tạo loại thông báo nào, nhưng nó biết quy trình chung:

* tạo notification
* gọi `send()`

Còn lớp con quyết định:

* tạo `EmailNotification`
* hay `SmsNotification`

Đây chính là tinh thần của Factory Method:  
**đẩy việc tạo đối tượng xuống lớp con**.

---

# 14. Ưu điểm của Factory Method

## a) Giảm phụ thuộc vào class cụ thể

Client làm việc với interface/abstract class thay vì class cụ thể.

## b) Dễ mở rộng

Muốn thêm loại mới, thường chỉ cần thêm:

* một product mới
* một factory mới

Ít phải sửa code cũ hơn.

## c) Tách phần tạo object khỏi phần sử dụng

Code rõ ràng hơn, dễ bảo trì hơn.

## d) Tuân theo Open/Closed Principle

Mở để mở rộng, đóng để sửa đổi.

---

# 15. Nhược điểm

## a) Nhiều class hơn

Chỉ để tạo object mà phải thêm abstract class, subclass, interface... nên code dài hơn.

## b) Có thể hơi over-engineering

Với bài toán nhỏ, dùng Factory Method có thể làm code phức tạp không cần thiết.

## c) Khó hiểu với người mới

Vì phải hiểu:

* interface
* abstract class
* kế thừa
* đa hình

---

# 16. Khi nào nên dùng

Nên dùng khi:

* có nhiều class cùng chung interface
* object cần tạo có thể thay đổi theo ngữ cảnh
* bạn muốn code client không gắn cứng với `new SomeClass()`
* muốn dễ mở rộng thêm loại mới

Ví dụ phù hợp:

* tạo loại document (`PdfDocument`, `WordDocument`)
* tạo loại button theo hệ điều hành
* tạo parser theo loại file
* tạo notification theo kênh gửi
* tạo payment method

---

# 17. Khi nào không nên dùng

Không nên dùng khi:

* chỉ có 1 loại object
* số loại object rất ít và hầu như không đổi
* bài toán nhỏ, đơn giản
* chỉ cần gọi `new` là đủ rõ ràng

---

# 18. So sánh với `new`

## Không dùng Factory Method

```Java
Payment payment = new CreditCardPayment();
payment.pay();
```

## Dùng Factory Method

```Java
PaymentFactory factory = new CreditCardPaymentFactory();
Payment payment = factory.createPayment();
payment.pay();
```

Khác biệt lớn nhất không phải là “ít code hơn”, mà là:

* code client không phụ thuộc trực tiếp vào `CreditCardPayment`
* sau này đổi loại payment dễ hơn

---

# 19. So sánh với Singleton

Bạn vừa học Singleton, nên nối tiếp sẽ rất dễ.

## Singleton

Trả lời câu hỏi:  
**“Lớp này chỉ nên có mấy object?”**

Đáp án:

* chỉ 1 object duy nhất

## Factory Method

Trả lời câu hỏi:  
**“Tạo object bằng cách nào để linh hoạt và ít phụ thuộc?”**

Đáp án:

* tạo qua factory method thay vì `new` trực tiếp

### Tóm gọn:

* Singleton: kiểm soát **số lượng instance**
* Factory Method: kiểm soát **cách tạo instance**

---

# 20. So sánh với Abstract Factory

Đây là chỗ hay bị nhầm.

## Factory Method

Tạo **một loại sản phẩm** thông qua method

Ví dụ:

* tạo `Button`

## Abstract Factory

Tạo **cả một họ sản phẩm liên quan**

Ví dụ:

* `Button`
* `Checkbox`
* `Textbox`

đều theo cùng một theme như:

* Windows
* Mac
* Dark theme

Nói ngắn:

* Factory Method: tạo **một sản phẩm**
* Abstract Factory: tạo **một nhóm sản phẩm**

---

# 21. Ví dụ rất thực tế: Dialog và Button

## Product

```Java
public interface Button {
    void render();
}
```

## ConcreteProduct

```Java
public class WindowsButton implements Button {
    @Override
    public void render() {
        System.out.println("Render Windows button");
    }
}
```

```Java
public class HtmlButton implements Button {
    @Override
    public void render() {
        System.out.println("Render HTML button");
    }
}
```

## Creator

```Java
public abstract class Dialog {
    public abstract Button createButton();

    public void renderWindow() {
        Button button = createButton();
        button.render();
    }
}
```

## ConcreteCreator

```Java
public class WindowsDialog extends Dialog {
    @Override
    public Button createButton() {
        return new WindowsButton();
    }
}
```

```Java
public class WebDialog extends Dialog {
    @Override
    public Button createButton() {
        return new HtmlButton();
    }
}
```

## Dùng

```Java
public class Main {
    public static void main(String[] args) {
        Dialog dialog = new WindowsDialog();
        dialog.renderWindow();

        dialog = new WebDialog();
        dialog.renderWindow();
    }
}
```

---

# 22. Đây là điểm “ăn tiền” của Factory Method

Nhìn vào:

```Java
Button button = createButton();
```

Lớp cha không biết cụ thể là `WindowsButton` hay `HtmlButton`.

Nhưng nó vẫn làm việc được vì cả hai đều là `Button`.

Đó là **đa hình + đóng gói logic khởi tạo**.

---

# 23. Hình dung cực ngắn

Factory Method giống như:

* bạn gọi món theo **menu**
* bếp quyết định cách làm cụ thể
* bạn chỉ nhận đúng món thuộc loại đã yêu cầu

Client chỉ cần:

* “tôi cần một `Product`”

Factory sẽ lo:

* “phải tạo `ConcreteProduct` nào”

---

# 24. Một mẫu code ngắn gọn dễ nhớ

```Java
interface Product {
    void use();
}

class ProductA implements Product {
    public void use() {
        System.out.println("Using Product A");
    }
}

class ProductB implements Product {
    public void use() {
        System.out.println("Using Product B");
    }
}

abstract class Creator {
    public abstract Product createProduct();
}

class CreatorA extends Creator {
    public Product createProduct() {
        return new ProductA();
    }
}

class CreatorB extends Creator {
    public Product createProduct() {
        return new ProductB();
    }
}

public class Main {
    public static void main(String[] args) {
        Creator creator = new CreatorA();
        Product p1 = creator.createProduct();
        p1.use();

        creator = new CreatorB();
        Product p2 = creator.createProduct();
        p2.use();
    }
}
```

---

# 25. Cách nhớ nhanh

Factory Method =

* có **interface/class cha cho sản phẩm**
* có **các sản phẩm cụ thể**
* có **method tạo object**
* method đó thường nằm trong **abstract creator**
* **class con quyết định tạo sản phẩm nào**

---

# 26. Sai lầm người mới hay gặp

## a) Nghĩ rằng cứ có method tạo object là Factory Method

Không hẳn. Nếu chỉ là:

```Java
public User createUser() {
    return new User();
}
```

thì đó chưa chắc là Factory Method đúng nghĩa.

## b) Lạm dụng cho bài toán quá nhỏ

Tạo thêm quá nhiều class trong khi chỉ cần `new`.

## c) Nhầm với Abstract Factory

Factory Method tạo 1 sản phẩm; Abstract Factory tạo cả họ sản phẩm.

## d) Nhầm với Singleton

Factory Method không giới hạn số lượng object.

---

# 27. Kết luận dễ nhớ

Factory Method trong Java là mẫu thiết kế giúp **đóng gói việc tạo object vào một method**, đồng thời cho phép **lớp con quyết định sẽ tạo loại object cụ thể nào**.

Nó giúp:

* giảm phụ thuộc vào class cụ thể
* dễ mở rộng
* rõ ràng hơn trong việc quản lý khởi tạo object

Nhưng đổi lại:

* nhiều class hơn
* có thể hơi nặng với bài toán nhỏ

---

# 28. Công thức nhớ 1 câu

**Đừng `new` trực tiếp ở client khi việc tạo object có thể thay đổi; hãy để factory method tạo giúp bạn.**

---

Mình có thể làm tiếp phần **Abstract Factory** theo đúng kiểu dễ hiểu như trên, hoặc viết bảng **so sánh Singleton vs Factory Method vs Abstract Factory** để bạn học một mạch.

* * *

**You:**

tiếp tục Abstract Factory

* * *

**ChatGPT:**

Abstract Factory trong Java là mẫu thiết kế dùng để **tạo ra cả một nhóm object liên quan với nhau**, mà không cần chỉ rõ class cụ thể.

Nói thật dễ hiểu:

* **Factory Method**: tạo **một** sản phẩm
* **Abstract Factory**: tạo **một họ sản phẩm**

---

# 1. Ý tưởng cốt lõi

Giả sử bạn đang làm giao diện cho 2 nền tảng:

* Windows
* Mac

Mỗi nền tảng có nhiều thành phần giao diện:

* Button
* Checkbox

Ta muốn:

* nếu chọn **Windows**, thì tạo ra `WindowsButton` và `WindowsCheckbox`
* nếu chọn **Mac**, thì tạo ra `MacButton` và `MacCheckbox`

Điểm quan trọng là các sản phẩm phải **đồng bộ cùng một họ**.

Abstract Factory giúp làm việc đó.

---

# 2. Hình dung đời thường

Hãy tưởng tượng bạn mua **combo nội thất** theo phong cách.

## Bộ hiện đại

* ghế hiện đại
* bàn hiện đại
* tủ hiện đại

## Bộ cổ điển

* ghế cổ điển
* bàn cổ điển
* tủ cổ điển

Bạn không muốn bị trộn kiểu như:

* ghế hiện đại
* bàn cổ điển
* tủ hiện đại

Abstract Factory giống như một “nhà cung cấp bộ sản phẩm đồng bộ”.

---

# 3. Khi nào cần Abstract Factory

Dùng khi:

* bạn có **nhiều loại sản phẩm liên quan**
* các sản phẩm đó tạo thành **một họ**
* bạn muốn đảm bảo chúng **đi cùng nhau**
* bạn muốn đổi cả bộ chỉ bằng cách đổi factory

---

# 4. Cấu trúc cơ bản

Abstract Factory thường có:

* **Abstract Products**: interface cho từng loại sản phẩm
* **Concrete Products**: các sản phẩm cụ thể
* **Abstract Factory**: interface tạo các loại sản phẩm
* **Concrete Factory**: factory cụ thể tạo ra cả bộ sản phẩm cùng họ

---

# 5. Ví dụ chuẩn: GUI Windows và Mac

---

## Bước 1: Tạo các loại sản phẩm trừu tượng

### Button

```Java
public interface Button {
    void paint();
}
```

### Checkbox

```Java
public interface Checkbox {
    void paint();
}
```

---

## Bước 2: Tạo sản phẩm cụ thể cho Windows

```Java
public class WindowsButton implements Button {
    @Override
    public void paint() {
        System.out.println("Render Windows Button");
    }
}
```

```Java
public class WindowsCheckbox implements Checkbox {
    @Override
    public void paint() {
        System.out.println("Render Windows Checkbox");
    }
}
```

---

## Bước 3: Tạo sản phẩm cụ thể cho Mac

```Java
public class MacButton implements Button {
    @Override
    public void paint() {
        System.out.println("Render Mac Button");
    }
}
```

```Java
public class MacCheckbox implements Checkbox {
    @Override
    public void paint() {
        System.out.println("Render Mac Checkbox");
    }
}
```

---

## Bước 4: Tạo Abstract Factory

```Java
public interface GUIFactory {
    Button createButton();
    Checkbox createCheckbox();
}
```

Đây là điểm mấu chốt.

Factory này không chỉ tạo 1 sản phẩm, mà tạo được **nhiều sản phẩm liên quan**:

* button
* checkbox

---

## Bước 5: Tạo Concrete Factory

### WindowsFactory

```Java
public class WindowsFactory implements GUIFactory {
    @Override
    public Button createButton() {
        return new WindowsButton();
    }

    @Override
    public Checkbox createCheckbox() {
        return new WindowsCheckbox();
    }
}
```

### MacFactory

```Java
public class MacFactory implements GUIFactory {
    @Override
    public Button createButton() {
        return new MacButton();
    }

    @Override
    public Checkbox createCheckbox() {
        return new MacCheckbox();
    }
}
```

---

## Bước 6: Client sử dụng

```Java
public class Application {
    private Button button;
    private Checkbox checkbox;

    public Application(GUIFactory factory) {
        button = factory.createButton();
        checkbox = factory.createCheckbox();
    }

    public void paint() {
        button.paint();
        checkbox.paint();
    }
}
```

---

## Bước 7: Main

```Java
public class Main {
    public static void main(String[] args) {
        GUIFactory factory;

        String os = "Windows";

        if (os.equalsIgnoreCase("Windows")) {
            factory = new WindowsFactory();
        } else {
            factory = new MacFactory();
        }

        Application app = new Application(factory);
        app.paint();
    }
}
```

---

# 6. Điều hay ở ví dụ này

`Application` không cần biết:

* `WindowsButton`
* `MacButton`
* `WindowsCheckbox`
* `MacCheckbox`

Nó chỉ biết:

* `Button`
* `Checkbox`
* `GUIFactory`

Nghĩa là client làm việc với **abstraction**, không phụ thuộc class cụ thể.

---

# 7. Vì sao gọi là “Abstract Factory”

Vì factory này là **factory trừu tượng** mô tả cách tạo ra **một bộ sản phẩm**.

Ví dụ:

```Java
public interface GUIFactory {
    Button createButton();
    Checkbox createCheckbox();
}
```

Đây chưa nói rõ tạo button nào, checkbox nào.

Factory cụ thể sẽ quyết định:

* `WindowsFactory` tạo bộ Windows
* `MacFactory` tạo bộ Mac

---

# 8. So với Factory Method

Đây là phần rất quan trọng vì 2 mẫu này dễ nhầm.

## Factory Method

Tạo **một sản phẩm**

Ví dụ:

```Java
Button createButton();
```

Mỗi class con quyết định tạo một loại button.

---

## Abstract Factory

Tạo **một họ sản phẩm**

Ví dụ:

```Java
Button createButton();
Checkbox createCheckbox();
TextBox createTextBox();
```

Một factory tạo ra cả bộ:

* WindowsButton
* WindowsCheckbox
* WindowsTextBox

hoặc cả bộ:

* MacButton
* MacCheckbox
* MacTextBox

---

# 9. Cách nhớ cực nhanh

## Factory Method

“Cho tôi một món.”

## Abstract Factory

“Cho tôi cả combo cùng style.”

---

# 10. Ví dụ khác: Furniture

Giả sử bạn có 2 phong cách nội thất:

* Modern
* Victorian

Và 2 loại sản phẩm:

* Chair
* Sofa

---

## Abstract Products

```Java
public interface Chair {
    void sitOn();
}
```

```Java
public interface Sofa {
    void lieOn();
}
```

---

## Concrete Products - Modern

```Java
public class ModernChair implements Chair {
    @Override
    public void sitOn() {
        System.out.println("Sit on modern chair");
    }
}
```

```Java
public class ModernSofa implements Sofa {
    @Override
    public void lieOn() {
        System.out.println("Lie on modern sofa");
    }
}
```

---

## Concrete Products - Victorian

```Java
public class VictorianChair implements Chair {
    @Override
    public void sitOn() {
        System.out.println("Sit on victorian chair");
    }
}
```

```Java
public class VictorianSofa implements Sofa {
    @Override
    public void lieOn() {
        System.out.println("Lie on victorian sofa");
    }
}
```

---

## Abstract Factory

```Java
public interface FurnitureFactory {
    Chair createChair();
    Sofa createSofa();
}
```

---

## Concrete Factories

```Java
public class ModernFurnitureFactory implements FurnitureFactory {
    @Override
    public Chair createChair() {
        return new ModernChair();
    }

    @Override
    public Sofa createSofa() {
        return new ModernSofa();
    }
}
```

```Java
public class VictorianFurnitureFactory implements FurnitureFactory {
    @Override
    public Chair createChair() {
        return new VictorianChair();
    }

    @Override
    public Sofa createSofa() {
        return new VictorianSofa();
    }
}
```

---

## Client

```Java
public class FurnitureStore {
    private Chair chair;
    private Sofa sofa;

    public FurnitureStore(FurnitureFactory factory) {
        chair = factory.createChair();
        sofa = factory.createSofa();
    }

    public void testFurniture() {
        chair.sitOn();
        sofa.lieOn();
    }
}
```

---

## Main

```Java
public class Main {
    public static void main(String[] args) {
        FurnitureFactory factory = new ModernFurnitureFactory();
        FurnitureStore store = new FurnitureStore(factory);
        store.testFurniture();
    }
}
```

---

# 11. Lợi ích lớn nhất của Abstract Factory

## a) Đảm bảo sản phẩm cùng họ

Không bị lẫn:

* `WindowsButton` + `MacCheckbox`
* `ModernChair` + `VictorianSofa`

## b) Dễ thay cả bộ

Chỉ cần đổi factory:

```Java
FurnitureFactory factory = new VictorianFurnitureFactory();
```

là toàn bộ sản phẩm đổi theo.

## c) Giảm phụ thuộc vào class cụ thể

Client chỉ cần biết interface.

## d) Dễ mở rộng theo họ sản phẩm

Muốn thêm họ mới, ví dụ `ArtDeco`, chỉ cần thêm:

* `ArtDecoChair`
* `ArtDecoSofa`
* `ArtDecoFurnitureFactory`

---

# 12. Nhược điểm

## a) Số lượng class tăng nhiều

Mỗi họ sản phẩm cần nhiều class.

## b) Khó mở rộng theo loại sản phẩm mới

Ví dụ hiện có:

* Button
* Checkbox

Nếu muốn thêm `TextBox`, bạn phải sửa:

* `GUIFactory`
* `WindowsFactory`
* `MacFactory`
* thêm các `TextBox` cụ thể

Tức là:

* thêm **họ mới** thì dễ
* thêm **loại sản phẩm mới** thì mệt hơn

Đây là nhược điểm kinh điển của Abstract Factory.

---

# 13. Khi nào nên dùng

Nên dùng khi:

* có nhiều họ sản phẩm liên quan
* cần đảm bảo các object sinh ra tương thích với nhau
* muốn đổi cả bộ cấu hình/sản phẩm theo ngữ cảnh
* hệ thống có nhiều theme, nhiều platform, nhiều “family”

Ví dụ:

* giao diện Windows/Mac/Linux
* light theme/dark theme
* adapter cho nhiều database
* nhiều loại widget theo hệ điều hành
* nhiều bộ parser/serializer theo định dạng

---

# 14. Khi nào không nên dùng

Không nên dùng khi:

* chỉ có một loại sản phẩm
* không có khái niệm “họ sản phẩm”
* số lượng class ít, bài toán nhỏ
* việc dùng factory làm code rườm rà hơn lợi ích mang lại

---

# 15. So sánh nhanh 3 mẫu bạn vừa học

## Singleton

Giải quyết:

* một lớp có bao nhiêu object?

Trả lời:

* chỉ một object duy nhất

---

## Factory Method

Giải quyết:

* tạo một object như thế nào cho linh hoạt?

Trả lời:

* dùng method tạo object, thường để lớp con quyết định

---

## Abstract Factory

Giải quyết:

* tạo cả một nhóm object liên quan như thế nào?

Trả lời:

* dùng một factory tạo ra cả họ sản phẩm đồng bộ

---

# 16. Bảng so sánh rất dễ nhớ

| Mẫu thiết kế | Mục tiêu |
| --- | --- |
| Singleton | Đảm bảo chỉ có 1 instance |
| Factory Method | Tạo 1 sản phẩm linh hoạt |
| Abstract Factory | Tạo cả họ sản phẩm liên quan |

---

# 17. Mối quan hệ giữa Factory Method và Abstract Factory

Abstract Factory thường **bên trong có nhiều factory method**.

Ví dụ:

```Java
public interface GUIFactory {
    Button createButton();
    Checkbox createCheckbox();
}
```

Mỗi method như:

* `createButton()`
* `createCheckbox()`

có thể xem là một factory method.

Nên có thể hiểu:

* **Factory Method** là tạo 1 sản phẩm
* **Abstract Factory** là gom nhiều factory method lại để tạo một họ sản phẩm

---

# 18. Ví dụ thực tế dễ hiểu hơn

Giả sử bạn viết app thương mại điện tử hỗ trợ 2 thị trường:

* Việt Nam
* Nhật Bản

Mỗi thị trường có bộ thành phần riêng:

* hóa đơn
* phương thức thanh toán
* cách tính thuế

Khi đó có thể có:

```Java
public interface MarketFactory {
    Invoice createInvoice();
    PaymentProcessor createPaymentProcessor();
    TaxCalculator createTaxCalculator();
}
```

### VietnamFactory tạo:

* `VietnamInvoice`
* `VietnamPaymentProcessor`
* `VietnamTaxCalculator`

### JapanFactory tạo:

* `JapanInvoice`
* `JapanPaymentProcessor`
* `JapanTaxCalculator`

Đây là Abstract Factory rất thực tế.

---

# 19. Sai lầm người mới hay gặp

## a) Nghĩ rằng nhiều factory là Abstract Factory

Không phải. Phải có ý tưởng **họ sản phẩm liên quan**.

## b) Nhầm với Factory Method

Nếu chỉ tạo một object, đó thường chưa phải Abstract Factory.

## c) Lạm dụng

Bài toán nhỏ mà tạo quá nhiều interface và class.

## d) Không thấy “family”

Nếu sản phẩm không liên quan nhau, Abstract Factory không còn hợp lý.

---

# 20. Một mẫu code ngắn gọn dễ nhớ

```Java
interface Button {
    void paint();
}

interface Checkbox {
    void paint();
}

class WinButton implements Button {
    public void paint() {
        System.out.println("Windows Button");
    }
}

class WinCheckbox implements Checkbox {
    public void paint() {
        System.out.println("Windows Checkbox");
    }
}

class MacButton implements Button {
    public void paint() {
        System.out.println("Mac Button");
    }
}

class MacCheckbox implements Checkbox {
    public void paint() {
        System.out.println("Mac Checkbox");
    }
}

interface GUIFactory {
    Button createButton();
    Checkbox createCheckbox();
}

class WinFactory implements GUIFactory {
    public Button createButton() {
        return new WinButton();
    }

    public Checkbox createCheckbox() {
        return new WinCheckbox();
    }
}

class MacFactory implements GUIFactory {
    public Button createButton() {
        return new MacButton();
    }

    public Checkbox createCheckbox() {
        return new MacCheckbox();
    }
}

public class Main {
    public static void main(String[] args) {
        GUIFactory factory = new WinFactory();

        Button button = factory.createButton();
        Checkbox checkbox = factory.createCheckbox();

        button.paint();
        checkbox.paint();
    }
}
```

---

# 21. Công thức nhớ 1 câu

**Factory Method tạo một món; Abstract Factory tạo cả bộ món cùng style.**

---

# 22. Kết luận

Abstract Factory trong Java là mẫu thiết kế giúp bạn tạo ra **cả một họ đối tượng liên quan với nhau**, mà client chỉ làm việc với interface, không phụ thuộc vào class cụ thể.

Nó đặc biệt hữu ích khi:

* có nhiều họ sản phẩm
* cần các sản phẩm tương thích nhau
* muốn đổi cả bộ chỉ bằng cách đổi factory

Nhưng đổi lại:

* code nhiều hơn
* số lượng class tăng
* khó thêm loại sản phẩm mới

---

# 23. Chốt cực ngắn để nhớ

* **Singleton**: 1 object duy nhất
* **Factory Method**: tạo 1 object linh hoạt
* **Abstract Factory**: tạo cả nhóm object liên quan

Nếu bạn muốn, bước tiếp theo hợp lý nhất là **Builder**, vì nó cũng thuộc nhóm tạo object và rất hay bị so sánh với Factory.

* * *

**You:**

tiếp theo Builder

* * *

**ChatGPT:**

Builder trong Java là mẫu thiết kế dùng để **tạo object từng bước một**, đặc biệt hữu ích khi object:

* có nhiều thuộc tính
* có nhiều tham số tùy chọn
* constructor quá dài, khó đọc
* dễ truyền nhầm thứ tự tham số

Nói ngắn gọn:

**Builder giúp tạo object rõ ràng, dễ đọc, ít lỗi hơn.**

---

# 1. Vấn đề trước khi có Builder

Giả sử có lớp `User`:

```Java
public class User {
    private String name;
    private int age;
    private String email;
    private String phone;
    private String address;

    public User(String name, int age, String email, String phone, String address) {
        this.name = name;
        this.age = age;
        this.email = email;
        this.phone = phone;
        this.address = address;
    }
}
```

Tạo object kiểu này:

```Java
User user = new User("Cat", 25, "cat@gmail.com", "0123456789", "Ha Noi");
```

Thoạt nhìn thì vẫn ổn. Nhưng nếu class có 8, 10, 12 field thì sao?

```Java
User user = new User("Cat", 25, "cat@gmail.com", "0123456789", "Ha Noi", true, "admin", "avatar.png");
```

Lúc này bắt đầu có vấn đề:

* khó nhớ thứ tự tham số
* khó đọc
* dễ truyền nhầm
* khó biết tham số nào là bắt buộc, tham số nào là tùy chọn

Đây gọi là tình trạng kiểu “constructor quá tải” hoặc “telescoping constructor”.

---

# 2. Builder giải quyết gì

Builder cho phép viết kiểu này:

```Java
User user = new User.Builder()
        .name("Cat")
        .age(25)
        .email("cat@gmail.com")
        .phone("0123456789")
        .address("Ha Noi")
        .build();
```

Nhìn vào là hiểu ngay:

* đang set `name`
* đang set `age`
* đang set `email`

Không cần nhớ thứ tự.

---

# 3. Ý tưởng cốt lõi của Builder

Thay vì nhồi hết dữ liệu vào constructor một lần, ta:

* tạo một đối tượng builder
* set từng thuộc tính từng bước
* cuối cùng gọi `build()` để tạo object hoàn chỉnh

Builder giống như việc lắp ráp một món đồ:

* gắn từng bộ phận
* kiểm tra đủ chưa
* xong mới hoàn thiện sản phẩm

---

# 4. Ví dụ cơ bản, dễ hiểu

## Cách viết lớp `User` với Builder

```Java
public class User {
    private String name;
    private int age;
    private String email;
    private String phone;
    private String address;

    private User(Builder builder) {
        this.name = builder.name;
        this.age = builder.age;
        this.email = builder.email;
        this.phone = builder.phone;
        this.address = builder.address;
    }

    public static class Builder {
        private String name;
        private int age;
        private String email;
        private String phone;
        private String address;

        public Builder name(String name) {
            this.name = name;
            return this;
        }

        public Builder age(int age) {
            this.age = age;
            return this;
        }

        public Builder email(String email) {
            this.email = email;
            return this;
        }

        public Builder phone(String phone) {
            this.phone = phone;
            return this;
        }

        public Builder address(String address) {
            this.address = address;
            return this;
        }

        public User build() {
            return new User(this);
        }
    }
}
```

---

## Cách dùng

```Java
public class Main {
    public static void main(String[] args) {
        User user = new User.Builder()
                .name("Cat")
                .age(25)
                .email("cat@gmail.com")
                .phone("0123456789")
                .address("Ha Noi")
                .build();
    }
}
```

---

# 5. Giải thích cách hoạt động

## `private User(Builder builder)`

Constructor của `User` nhận builder để lấy dữ liệu từ builder sang object thật.

## `public static class Builder`

Đây là class dùng để xây object.

## Các method như:

```Java
public Builder name(String name) {
    this.name = name;
    return this;
}
```

`return this` giúp gọi nối tiếp:

```Java
new User.Builder().name("Cat").age(25).email("a@gmail.com")
```

Cách này gọi là **method chaining**.

## `build()`

Đây là bước cuối cùng để tạo object hoàn chỉnh.

---

# 6. Lợi ích lớn nhất của Builder

## a) Code dễ đọc hơn

So sánh:

### Constructor dài:

```Java
User user = new User("Cat", 25, "cat@gmail.com", "0123", "Ha Noi");
```

### Builder:

```Java
User user = new User.Builder()
        .name("Cat")
        .age(25)
        .email("cat@gmail.com")
        .phone("0123")
        .address("Ha Noi")
        .build();
```

Builder rõ ràng hơn rất nhiều.

---

## b) Không cần nhớ thứ tự tham số

Với constructor, chỉ cần đảo nhầm là lỗi logic.

Ví dụ:

```Java
new User("Cat", 25, "0123", "cat@gmail.com", "Ha Noi");
```

Có thể vẫn compile được nếu kiểu dữ liệu giống nhau, nhưng sai ý nghĩa.

Builder thì khó nhầm hơn vì có tên method rõ ràng.

---

## c) Hỗ trợ tham số tùy chọn rất tốt

Ví dụ không cần `phone`:

```Java
User user = new User.Builder()
        .name("Cat")
        .email("cat@gmail.com")
        .build();
```

Rất tự nhiên.

---

## d) Dễ thêm validate trước khi build

Ví dụ kiểm tra `name` không được rỗng.

```Java
public User build() {
    if (name == null || name.isEmpty()) {
        throw new IllegalStateException("Name is required");
    }
    return new User(this);
}
```

---

## e) Rất phù hợp với immutable object

Builder thường đi cùng object bất biến.

---

# 7. Builder rất hợp với immutable object

Immutable object là object mà sau khi tạo xong thì **không thể sửa nữa**.

Ví dụ:

```Java
public class User {
    private final String name;
    private final int age;
    private final String email;

    private User(Builder builder) {
        this.name = builder.name;
        this.age = builder.age;
        this.email = builder.email;
    }

    public static class Builder {
        private String name;
        private int age;
        private String email;

        public Builder name(String name) {
            this.name = name;
            return this;
        }

        public Builder age(int age) {
            this.age = age;
            return this;
        }

        public Builder email(String email) {
            this.email = email;
            return this;
        }

        public User build() {
            return new User(this);
        }
    }
}
```

Ở đây:

* field là `final`
* không có setter
* sau khi tạo xong thì không đổi được

Đây là cách viết rất đẹp và an toàn.

---

# 8. Ví dụ thực tế hơn: Pizza

Giả sử pizza có:

* size
* cheese
* pepperoni
* mushroom
* olive

Ta không muốn constructor kiểu:

```Java
Pizza p = new Pizza("Large", true, false, true, false);
```

Khó đọc.

Dùng Builder:

```Java
Pizza pizza = new Pizza.Builder()
        .size("Large")
        .cheese(true)
        .mushroom(true)
        .build();
```

Rõ hơn rất nhiều.

---

## Code ví dụ

```Java
public class Pizza {
    private String size;
    private boolean cheese;
    private boolean pepperoni;
    private boolean mushroom;
    private boolean olive;

    private Pizza(Builder builder) {
        this.size = builder.size;
        this.cheese = builder.cheese;
        this.pepperoni = builder.pepperoni;
        this.mushroom = builder.mushroom;
        this.olive = builder.olive;
    }

    public static class Builder {
        private String size;
        private boolean cheese;
        private boolean pepperoni;
        private boolean mushroom;
        private boolean olive;

        public Builder size(String size) {
            this.size = size;
            return this;
        }

        public Builder cheese(boolean cheese) {
            this.cheese = cheese;
            return this;
        }

        public Builder pepperoni(boolean pepperoni) {
            this.pepperoni = pepperoni;
            return this;
        }

        public Builder mushroom(boolean mushroom) {
            this.mushroom = mushroom;
            return this;
        }

        public Builder olive(boolean olive) {
            this.olive = olive;
            return this;
        }

        public Pizza build() {
            return new Pizza(this);
        }
    }
}
```

---

# 9. Builder chuẩn GoF và Builder kiểu phổ biến trong Java hiện đại

Có 2 cách hiểu về Builder.

## Cách 1: Builder theo GoF

Mẫu thiết kế gốc tập trung vào việc:

* xây một object phức tạp theo từng bước
* cùng một quy trình build nhưng có thể tạo ra biểu diễn khác nhau

Ví dụ:

* xây nhà
* lắp xe
* tạo tài liệu HTML / PDF / Text từ cùng dữ liệu

## Cách 2: Builder kiểu Java hiện đại

Thường dùng để giải quyết vấn đề:

* constructor quá nhiều tham số
* tạo immutable object đẹp hơn

Trong Java thực tế, khi nói “Builder”, nhiều người đang nói tới kiểu thứ 2.

---

# 10. Builder kiểu GoF dễ hiểu

Ví dụ xây nhà.

Có các bước:

* xây tường
* xây mái
* lắp cửa
* sơn nhà

Nhưng có thể tạo ra:

* nhà gỗ
* nhà bê tông

## Builder interface

```Java
public interface HouseBuilder {
    void buildWalls();
    void buildRoof();
    void buildDoors();
    House getResult();
}
```

## Concrete Builder

```Java
public class WoodenHouseBuilder implements HouseBuilder {
    private House house = new House();

    @Override
    public void buildWalls() {
        house.setWalls("Wooden Walls");
    }

    @Override
    public void buildRoof() {
        house.setRoof("Wooden Roof");
    }

    @Override
    public void buildDoors() {
        house.setDoors("Wooden Doors");
    }

    @Override
    public House getResult() {
        return house;
    }
}
```

## Director

```Java
public class HouseDirector {
    public void construct(HouseBuilder builder) {
        builder.buildWalls();
        builder.buildRoof();
        builder.buildDoors();
    }
}
```

## Dùng

```Java
public class Main {
    public static void main(String[] args) {
        HouseBuilder builder = new WoodenHouseBuilder();
        HouseDirector director = new HouseDirector();

        director.construct(builder);

        House house = builder.getResult();
    }
}
```

---

# 11. `Director` là gì

Trong Builder chuẩn, `Director` là class điều khiển thứ tự build.

Nó nói:

* làm bước 1
* bước 2
* bước 3

Còn `Builder` thực hiện chi tiết từng bước.

Nói đơn giản:

* `Director` = người chỉ huy
* `Builder` = người thi công

Trong Java đời thường, nhiều code Builder không cần `Director`.

---

# 12. Khi nào nên dùng Builder

Builder rất hợp khi:

* object có nhiều thuộc tính
* có nhiều tham số tùy chọn
* constructor quá dài
* muốn code dễ đọc
* muốn tạo immutable object
* cần quá trình build từng bước

---

# 13. Khi nào không cần Builder

Không nên dùng nếu:

* object rất đơn giản, chỉ có 2–3 field
* constructor đã rõ ràng
* thêm Builder làm code dài không cần thiết

Ví dụ:

```Java
Point p = new Point(10, 20);
```

Trường hợp này không cần Builder.

---

# 14. So sánh Builder với Factory Method

Hai mẫu này dễ bị nhầm vì đều tạo object.

## Factory Method

Tập trung vào:

* **tạo loại object nào**

Ví dụ:

* tạo `Dog`
* tạo `Cat`

## Builder

Tập trung vào:

* **tạo object từng bước như thế nào**

Ví dụ:

* tạo `User` với name, age, email, address...
* tạo `Pizza` với topping khác nhau

### Tóm gọn:

* Factory Method: chọn **loại sản phẩm**
* Builder: lắp ráp **chi tiết sản phẩm**

---

# 15. So sánh Builder với Abstract Factory

## Abstract Factory

Tạo ra **cả họ object liên quan**

Ví dụ:

* `WindowsButton`
* `WindowsCheckbox`

## Builder

Tạo ra **một object phức tạp** từng bước

Ví dụ:

* một `User`
* một `Pizza`
* một `House`

---

# 16. So sánh Builder với constructor thường

## Constructor thường

```Java
User user = new User("Cat", 25, "cat@gmail.com", "0123", "Ha Noi");
```

## Builder

```Java
User user = new User.Builder()
        .name("Cat")
        .age(25)
        .email("cat@gmail.com")
        .phone("0123")
        .address("Ha Noi")
        .build();
```

Builder thắng ở:

* dễ đọc
* ít nhầm
* dễ thêm field mới
* hỗ trợ optional field tốt hơn

---

# 17. Một ví dụ rất thực tế: `StringBuilder`

Trong Java, `StringBuilder` không phải là Builder pattern theo nghĩa textbook đầy đủ, nhưng cái tên giúp bạn dễ hình dung ý tưởng “xây dần”.

```Java
StringBuilder sb = new StringBuilder();
sb.append("Hello");
sb.append(" ");
sb.append("World");

System.out.println(sb.toString());
```

Bạn xây chuỗi từng bước, rồi lấy kết quả cuối cùng.

Tinh thần khá giống Builder.

---

# 18. Builder với Lombok

Trong Java hiện đại, nếu dùng Lombok, có thể viết Builder rất gọn:

```Java
import lombok.Builder;
import lombok.ToString;

@Builder
@ToString
public class User {
    private String name;
    private int age;
    private String email;
}
```

Dùng:

```Java
User user = User.builder()
        .name("Cat")
        .age(25)
        .email("cat@gmail.com")
        .build();
```

Đây là cách rất phổ biến trong project thực tế.

---

# 19. Sai lầm người mới hay gặp

## a) Dùng Builder cho class quá đơn giản

Làm code dài hơn lợi ích nhận được.

## b) Quên validate trong `build()`

Dẫn tới object tạo ra không hợp lệ.

## c) Builder nhưng object vẫn đầy setter

Lúc này mất bớt ý nghĩa rõ ràng và an toàn.

## d) Không phân biệt Builder với Factory

Builder là lắp ráp chi tiết, Factory là tạo object theo loại/cách chọn.

---

# 20. Một phiên bản Builder “đẹp” nên có

Ví dụ:

* field bắt buộc được truyền vào Builder constructor
* field tùy chọn set bằng method
* validate trong `build()`
* object bất biến

## Ví dụ

```Java
public class User {
    private final String name;
    private final String email;
    private final int age;
    private final String phone;

    private User(Builder builder) {
        this.name = builder.name;
        this.email = builder.email;
        this.age = builder.age;
        this.phone = builder.phone;
    }

    public static class Builder {
        private final String name;
        private final String email;
        private int age;
        private String phone;

        public Builder(String name, String email) {
            this.name = name;
            this.email = email;
        }

        public Builder age(int age) {
            this.age = age;
            return this;
        }

        public Builder phone(String phone) {
            this.phone = phone;
            return this;
        }

        public User build() {
            if (name == null || name.isEmpty()) {
                throw new IllegalStateException("Name is required");
            }
            if (email == null || email.isEmpty()) {
                throw new IllegalStateException("Email is required");
            }
            return new User(this);
        }
    }
}
```

## Dùng

```Java
User user = new User.Builder("Cat", "cat@gmail.com")
        .age(25)
        .phone("0123456789")
        .build();
```

Cách này rất thực tế vì:

* dữ liệu bắt buộc thì bắt buộc thật
* dữ liệu tùy chọn thì thêm sau

---

# 21. Ưu điểm và nhược điểm tổng hợp

## Ưu điểm

* dễ đọc
* dễ bảo trì
* ít nhầm thứ tự tham số
* hỗ trợ optional field tốt
* hợp với immutable object
* dễ validate

## Nhược điểm

* phải viết thêm code
* nhiều class hoặc nested class hơn
* hơi dư thừa với object đơn giản

---

# 22. Cách nhớ cực ngắn

Builder giống như **đặt món theo option**:

* size lớn hay nhỏ
* thêm phô mai hay không
* thêm nấm hay không

Bạn chọn từng phần, cuối cùng bấm `build()` để ra sản phẩm hoàn chỉnh.

---

# 23. Chốt 1 câu

**Builder dùng khi object phức tạp, nhiều tham số, và bạn muốn tạo nó từng bước một cho rõ ràng, an toàn, dễ đọc.**

---

# 24. Bảng nhớ nhanh 4 mẫu bạn vừa học

| Mẫu | Ý tưởng chính |
| --- | --- |
| Singleton | Chỉ có 1 object duy nhất |
| Factory Method | Tạo 1 loại object linh hoạt |
| Abstract Factory | Tạo cả họ object liên quan |
| Builder | Tạo 1 object phức tạp từng bước |

---

# 25. Kết luận

Builder trong Java là mẫu thiết kế rất hữu ích khi bạn cần tạo object có nhiều thuộc tính hoặc nhiều cấu hình khác nhau. Nó giúp code:

* sạch hơn
* dễ đọc hơn
* ít lỗi hơn
* phù hợp với immutable object

Trong thực tế Java, Builder là một trong những mẫu được dùng rất nhiều, đặc biệt với:

* DTO
* request object
* config object
* entity phức tạp
* object có nhiều optional field

Phần hợp lý tiếp theo sau Builder là **Prototype**, vì nó cũng thuộc nhóm tạo object.

* * *

**You:**

tiếp tục Prototype

* * *

**ChatGPT:**

Prototype trong Java là mẫu thiết kế dùng để **tạo object mới bằng cách sao chép từ một object đã có sẵn**, thay vì tạo lại từ đầu.

Nói thật ngắn:

**Prototype = tạo bản sao từ mẫu gốc.**

---

# 1. Ý tưởng cốt lõi

Thay vì làm:

```Java
User u1 = new User("Cat", 25, "cat@gmail.com");
User u2 = new User("Cat", 25, "cat@gmail.com");
```

ta có thể làm:

```Java
User u1 = new User("Cat", 25, "cat@gmail.com");
User u2 = u1.clone();
```

Tức là:

* `u1` là object mẫu
* `u2` là bản sao từ mẫu đó

---

# 2. Prototype dùng để làm gì

Prototype hữu ích khi:

* tạo object mới từ đầu quá tốn công hoặc tốn tài nguyên
* object có nhiều cấu hình giống nhau
* bạn muốn copy nhanh một object đang có
* muốn tránh lặp lại logic khởi tạo phức tạp

---

# 3. Ví dụ đời thường

Hãy tưởng tượng bạn có một **mẫu đơn** đã điền sẵn 90%.

Thay vì tạo đơn mới từ đầu mỗi lần, bạn chỉ cần:

* photo mẫu đó
* sửa vài chỗ cần đổi

Prototype cũng giống như vậy:

* có một object mẫu
* copy ra
* chỉnh sửa phần cần khác

---

# 4. Khi nào Prototype có ích

Ví dụ có object:

* rất nhiều field
* cấu hình phức tạp
* mất thời gian load dữ liệu
* tạo mới rất nặng

Khi đó clone từ object có sẵn thường tiện hơn nhiều.

---

# 5. Cách hiểu đơn giản nhất

Prototype trả lời câu hỏi:

**“Tôi đã có một object gần giống thứ mình cần. Có cách nào sao chép nó ra rồi chỉnh nhẹ không?”**

Nếu có, Prototype là ứng viên tốt.

---

# 6. Ví dụ cơ bản nhất

## Lớp `Person`

```Java
public class Person implements Cloneable {
    private String name;
    private int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    @Override
    public Person clone() {
        try {
            return (Person) super.clone();
        } catch (CloneNotSupportedException e) {
            throw new RuntimeException(e);
        }
    }

    public void setName(String name) {
        this.name = name;
    }

    public void showInfo() {
        System.out.println("Name: " + name + ", age: " + age);
    }
}
```

## Dùng

```Java
public class Main {
    public static void main(String[] args) {
        Person p1 = new Person("Cat", 25);
        Person p2 = p1.clone();

        p2.setName("Tom");

        p1.showInfo();
        p2.showInfo();
    }
}
```

---

# 7. Kết quả

```Java
Name: Cat, age: 25
Name: Tom, age: 25
```

Điều này cho thấy:

* `p2` là bản sao từ `p1`
* sau khi copy xong, hai object là hai object khác nhau
* sửa `p2` không làm đổi `p1` trong ví dụ đơn giản này

---

# 8. Giải thích từng phần

## `implements Cloneable`

Đây là marker interface trong Java, báo rằng object này cho phép clone.

## `super.clone()`

Gọi cơ chế clone mặc định từ `Object`.

## Vì sao phải `try-catch`

Vì `clone()` của Java có thể ném `CloneNotSupportedException`.

---

# 9. Prototype pattern không chỉ là `clone()`

Điểm quan trọng là tư duy:

* có một object mẫu
* từ mẫu đó sinh ra object mới

Có thể dùng `clone()`, nhưng cũng có thể:

* tự viết method copy
* copy constructor
* deep copy thủ công

Tức là **Prototype là ý tưởng thiết kế**, không bị khóa cứng vào đúng mỗi `Object.clone()`.

---

# 10. Vấn đề lớn nhất: Shallow Copy và Deep Copy

Đây là phần quan trọng nhất khi học Prototype.

---

## Shallow Copy là gì

Shallow copy = copy “nông”.

* field kiểu nguyên thủy như `int`, `double`, `boolean` được copy giá trị
* field kiểu object thì chỉ copy **tham chiếu**

Nghĩa là 2 object có thể vẫn trỏ chung vào cùng object con.

---

## Ví dụ shallow copy

### Lớp `Address`

```Java
public class Address {
    String city;

    public Address(String city) {
        this.city = city;
    }
}
```

### Lớp `Person`

```Java
public class Person implements Cloneable {
    String name;
    Address address;

    public Person(String name, Address address) {
        this.name = name;
        this.address = address;
    }

    @Override
    public Person clone() {
        try {
            return (Person) super.clone();
        } catch (CloneNotSupportedException e) {
            throw new RuntimeException(e);
        }
    }
}
```

### Dùng

```Java
public class Main {
    public static void main(String[] args) {
        Address address = new Address("Ha Noi");
        Person p1 = new Person("Cat", address);
        Person p2 = p1.clone();

        p2.address.city = "Da Nang";

        System.out.println(p1.address.city);
        System.out.println(p2.address.city);
    }
}
```

### Kết quả

```Java
Da Nang
Da Nang
```

---

# 11. Vì sao lại như vậy

Vì `p1` và `p2` cùng trỏ đến **cùng một object `Address`**.

Đây là hậu quả của **shallow copy**.

---

# 12. Deep Copy là gì

Deep copy = copy sâu.

Không chỉ copy object cha, mà còn copy luôn các object con bên trong.

Khi đó:

* object mới hoàn toàn độc lập
* sửa bản sao không ảnh hưởng bản gốc

---

# 13. Ví dụ deep copy

```Java
public class Address {
    String city;

    public Address(String city) {
        this.city = city;
    }

    public Address(Address other) {
        this.city = other.city;
    }
}
```

```Java
public class Person implements Cloneable {
    String name;
    Address address;

    public Person(String name, Address address) {
        this.name = name;
        this.address = address;
    }

    @Override
    public Person clone() {
        try {
            Person cloned = (Person) super.clone();
            cloned.address = new Address(this.address);
            return cloned;
        } catch (CloneNotSupportedException e) {
            throw new RuntimeException(e);
        }
    }
}
```

## Dùng

```Java
public class Main {
    public static void main(String[] args) {
        Person p1 = new Person("Cat", new Address("Ha Noi"));
        Person p2 = p1.clone();

        p2.address.city = "Da Nang";

        System.out.println(p1.address.city);
        System.out.println(p2.address.city);
    }
}
```

## Kết quả

```Java
Ha Noi
Da Nang
```

Lúc này `p1` và `p2` độc lập hơn.

---

# 14. Đây là bản chất quan trọng nhất của Prototype

Prototype không khó ở chỗ “copy object”.

Cái khó là:

**copy sâu đến mức nào để object mới thực sự an toàn và đúng ý bạn.**

---

# 15. Ví dụ rất thực tế

Giả sử bạn có class `DocumentTemplate`:

```Java
public class DocumentTemplate implements Cloneable {
    private String title;
    private String font;
    private int fontSize;

    public DocumentTemplate(String title, String font, int fontSize) {
        this.title = title;
        this.font = font;
        this.fontSize = fontSize;
    }

    @Override
    public DocumentTemplate clone() {
        try {
            return (DocumentTemplate) super.clone();
        } catch (CloneNotSupportedException e) {
            throw new RuntimeException(e);
        }
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public void show() {
        System.out.println(title + " - " + font + " - " + fontSize);
    }
}
```

## Dùng

```Java
public class Main {
    public static void main(String[] args) {
        DocumentTemplate original = new DocumentTemplate("Mau hop dong", "Arial", 12);

        DocumentTemplate copy1 = original.clone();
        copy1.setTitle("Hop dong A");

        DocumentTemplate copy2 = original.clone();
        copy2.setTitle("Hop dong B");

        original.show();
        copy1.show();
        copy2.show();
    }
}
```

Ở đây rất hợp lý:

* có 1 mẫu văn bản gốc
* clone ra nhiều bản
* chỉnh mỗi bản một ít

---

# 16. Cấu trúc Prototype pattern

Prototype thường có:

* **Prototype interface**: khai báo method clone/copy
* **Concrete Prototype**: class cụ thể có thể sao chép
* **Client**: dùng object mẫu để tạo bản sao

---

## Ví dụ cấu trúc chuẩn

### Prototype interface

```Java
public interface Prototype {
    Prototype clone();
}
```

### Concrete Prototype

```Java
public class Circle implements Prototype {
    private int radius;

    public Circle(int radius) {
        this.radius = radius;
    }

    @Override
    public Prototype clone() {
        return new Circle(this.radius);
    }

    public void draw() {
        System.out.println("Circle radius: " + radius);
    }
}
```

### Client

```Java
public class Main {
    public static void main(String[] args) {
        Circle c1 = new Circle(10);
        Circle c2 = (Circle) c1.clone();

        c1.draw();
        c2.draw();
    }
}
```

---

# 17. Tự viết method copy thường dễ kiểm soát hơn `clone()`

Trong Java, nhiều người không thích `Cloneable` + `super.clone()` vì:

* API hơi cũ
* khó kiểm soát
* dễ gây lỗi shallow copy
* xử lý checked exception hơi phiền

Nên trong thực tế, người ta hay dùng:

* copy constructor
* factory method copy
* method `copy()`
* method `clone()` tự viết theo cách riêng

---

# 18. Ví dụ copy constructor

```Java
public class Person {
    private String name;
    private int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public Person(Person other) {
        this.name = other.name;
        this.age = other.age;
    }
}
```

## Dùng

```Java
Person p1 = new Person("Cat", 25);
Person p2 = new Person(p1);
```

Cách này rất rõ ràng và dễ hiểu.

---

# 19. Ví dụ method `copy()`

```Java
public class Person {
    private String name;
    private int age;

    public Person(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public Person copy() {
        return new Person(this.name, this.age);
    }
}
```

## Dùng

```Java
Person p2 = p1.copy();
```

Nhiều khi cách này dễ đọc hơn `clone()`.

---

# 20. Khi nào nên dùng Prototype

Nên dùng khi:

* chi phí tạo object mới cao
* object có nhiều dữ liệu mặc định giống nhau
* muốn sinh nhiều object gần giống nhau từ một mẫu
* cần giảm việc lặp lại logic khởi tạo

Ví dụ:

* template tài liệu
* cấu hình mặc định
* game object, enemy, bullet, tree, effect
* object UI
* bản thiết kế, mẫu hóa đơn, form mẫu

---

# 21. Khi nào không nên dùng

Không nên dùng khi:

* object quá đơn giản, `new` trực tiếp là đủ
* object có cấu trúc tham chiếu quá phức tạp, deep copy rất rối
* clone dễ gây hiểu nhầm hoặc lỗi hơn là tạo mới

---

# 22. Ưu điểm của Prototype

## a) Tạo object nhanh từ mẫu có sẵn

Không phải cấu hình lại từ đầu.

## b) Giảm lặp code khởi tạo

Chỉ cần chuẩn bị mẫu tốt, rồi copy ra.

## c) Linh hoạt

Có thể clone rồi chỉnh chút ít theo nhu cầu.

## d) Hữu ích khi khởi tạo object tốn tài nguyên

Ví dụ load ảnh, config lớn, parsing dữ liệu phức tạp.

---

# 23. Nhược điểm của Prototype

## a) Deep copy có thể khó

Nhất là object lồng nhau nhiều tầng.

## b) Dễ lỗi nếu copy nông ngoài ý muốn

Đây là lỗi rất thường gặp.

## c) `Cloneable` trong Java không đẹp lắm

Nhiều dev Java hiện đại tránh dùng trực tiếp.

## d) Có thể khó hiểu cho người mới

Đặc biệt khi object có collection, map, list, nested object.

---

# 24. Prototype khác Builder thế nào

Bạn vừa học Builder, nên so sánh sẽ rất dễ.

## Builder

Dùng khi:

* tạo object từ đầu
* tạo từng bước
* object có nhiều tham số

Ví dụ:

* tạo `User` với name, age, email, phone

## Prototype

Dùng khi:

* đã có object mẫu
* muốn copy ra object mới

Ví dụ:

* đã có `User` mẫu rồi clone thành user khác gần giống

### Tóm gọn:

* **Builder** = xây mới từ đầu
* **Prototype** = sao chép từ mẫu có sẵn

---

# 25. Prototype khác Factory Method thế nào

## Factory Method

Tập trung vào:

* tạo **loại object nào**

Ví dụ:

* tạo `Dog`
* tạo `Cat`

## Prototype

Tập trung vào:

* tạo object mới bằng cách **copy từ object cũ**

Ví dụ:

* copy `Dog` hiện có thành một `Dog` khác

---

# 26. Prototype khác Abstract Factory thế nào

## Abstract Factory

Tạo ra **cả họ sản phẩm liên quan**

Ví dụ:

* `WindowsButton`
* `WindowsCheckbox`

## Prototype

Tạo ra **bản sao** từ một object có sẵn

Không phải để chọn họ sản phẩm, mà để nhân bản object.

---

# 27. Ví dụ rất hay: Registry của prototype

Đây là cách dùng Prototype khá chuẩn.

Ta có một nơi lưu sẵn các object mẫu. Khi cần thì lấy ra clone.

## Interface

```Java
public interface Shape {
    Shape clone();
    void draw();
}
```

## Concrete Prototype

```Java
public class Circle implements Shape {
    private String color;

    public Circle(String color) {
        this.color = color;
    }

    @Override
    public Shape clone() {
        return new Circle(this.color);
    }

    @Override
    public void draw() {
        System.out.println("Draw circle with color " + color);
    }
}
```

```Java
public class Rectangle implements Shape {
    private String color;

    public Rectangle(String color) {
        this.color = color;
    }

    @Override
    public Shape clone() {
        return new Rectangle(this.color);
    }

    @Override
    public void draw() {
        System.out.println("Draw rectangle with color " + color);
    }
}
```

## Registry

```Java
import java.util.HashMap;
import java.util.Map;

public class ShapeRegistry {
    private static final Map<String, Shape> shapes = new HashMap<>();

    static {
        shapes.put("redCircle", new Circle("Red"));
        shapes.put("blueRectangle", new Rectangle("Blue"));
    }

    public static Shape getShape(String key) {
        return shapes.get(key).clone();
    }
}
```

## Dùng

```Java
public class Main {
    public static void main(String[] args) {
        Shape s1 = ShapeRegistry.getShape("redCircle");
        Shape s2 = ShapeRegistry.getShape("blueRectangle");

        s1.draw();
        s2.draw();
    }
}
```

Đây là tư duy:

* lưu sẵn các mẫu
* khi cần thì clone từ registry

Rất đúng chất Prototype.

---

# 28. Sai lầm người mới hay gặp

## a) Nghĩ clone luôn là deep copy

Không đúng. Mặc định thường chỉ là shallow copy.

## b) Clone object có list/map nhưng không clone phần tử bên trong

Dẫn tới chia sẻ dữ liệu ngoài ý muốn.

## c) Lạm dụng `Cloneable`

Trong Java, nhiều lúc copy constructor hoặc method `copy()` dễ hiểu hơn.

## d) Không phân biệt “copy object” với “dùng chung tham chiếu”

Đây là điểm cực quan trọng.

---

# 29. Một phiên bản khuyên dùng cho người mới

Thay vì dùng `Cloneable`, bạn có thể viết kiểu này:

```Java
public class Address {
    private String city;

    public Address(String city) {
        this.city = city;
    }

    public Address(Address other) {
        this.city = other.city;
    }

    public void setCity(String city) {
        this.city = city;
    }

    public String getCity() {
        return city;
    }
}
```

```Java
public class Person {
    private String name;
    private Address address;

    public Person(String name, Address address) {
        this.name = name;
        this.address = address;
    }

    public Person(Person other) {
        this.name = other.name;
        this.address = new Address(other.address);
    }

    public Address getAddress() {
        return address;
    }
}
```

## Dùng

```Java
public class Main {
    public static void main(String[] args) {
        Person p1 = new Person("Cat", new Address("Ha Noi"));
        Person p2 = new Person(p1);

        p2.getAddress().setCity("Da Nang");

        System.out.println(p1.getAddress().getCity()); // Ha Noi
        System.out.println(p2.getAddress().getCity()); // Da Nang
    }
}
```

Cách này:

* dễ hiểu
* chủ động
* tránh rắc rối của `Cloneable`

---

# 30. Cách nhớ cực ngắn

Prototype giống như:

* có một **mẫu gốc**
* photo ra nhiều bản
* chỉnh từng bản theo nhu cầu

---

# 31. Chốt 1 câu

**Prototype dùng khi bạn muốn tạo object mới bằng cách sao chép từ một object có sẵn, thay vì khởi tạo lại từ đầu.**

---

# 32. Bảng nhớ nhanh 5 mẫu tạo object bạn vừa học

| Mẫu | Ý tưởng chính |
| --- | --- |
| Singleton | Chỉ có 1 object duy nhất |
| Factory Method | Tạo 1 loại object linh hoạt |
| Abstract Factory | Tạo cả họ object liên quan |
| Builder | Tạo 1 object phức tạp từng bước |
| Prototype | Tạo object mới bằng cách sao chép mẫu có sẵn |

---

# 33. Kết luận

Prototype trong Java là mẫu thiết kế hữu ích khi bạn cần:

* nhân bản object nhanh
* tái sử dụng cấu hình có sẵn
* giảm chi phí khởi tạo object mới
* tạo nhiều object gần giống nhau

Điểm phải nhớ kỹ nhất là:

**shallow copy và deep copy**.

Nếu nắm chắc hai khái niệm này, bạn sẽ hiểu Prototype rất vững.

Phần hợp lý tiếp theo sau Prototype là **Adapter** nếu bạn muốn chuyển sang nhóm structural patterns, hoặc mình có thể làm cho bạn một bảng tổng hợp toàn bộ **Creational Patterns** trước.

* * *

**You:**

tiếp tục Adapter

* * *

**ChatGPT:**

Adapter trong Java là mẫu thiết kế dùng để **làm cho hai interface không tương thích có thể làm việc với nhau**.

Nói rất dễ hiểu:

**Adapter = bộ chuyển đổi.**

Giống như:

* ổ cắm 3 chấu nhưng thiết bị của bạn là 2 chấu
* cần một cục chuyển đổi ở giữa

Trong code cũng vậy:

* class cũ có sẵn
* class mới đang cần một interface khác
* Adapter đứng giữa để “phiên dịch”

---

# 1. Ý tưởng cốt lõi

Giả sử hệ thống của bạn cần một đối tượng có method:

```Java
playMusic()
```

Nhưng class cũ bạn đang có lại là:

```Java
startMp3()
```

Hai bên không khớp nhau.

Adapter sẽ giúp biến:

* `startMp3()`  
    thành
* `playMusic()`

để bên client dùng được mà không cần sửa class cũ.

---

# 2. Hình dung đời thường

Ví dụ rất quen:

* laptop có cổng USB-C
* máy chiếu chỉ nhận HDMI

Bạn không đổi laptop, cũng không đập máy chiếu ra sửa.

Bạn dùng **adapter USB-C sang HDMI**.

Trong phần mềm:

* `Client` = laptop
* `Adaptee` = máy chiếu
* `Adapter` = cục chuyển đổi

---

# 3. Khi nào cần Adapter

Dùng khi:

* bạn có một class cũ rất hữu ích nhưng interface của nó không đúng với hệ thống hiện tại
* muốn tái sử dụng code cũ mà không sửa nhiều
* tích hợp thư viện bên ngoài
* kết nối hai hệ thống khác chuẩn nhau

---

# 4. Các vai trò trong Adapter

Adapter pattern thường có 3 thành phần chính:

## a) Target

Interface mà client mong muốn.

## b) Adaptee

Class sẵn có nhưng interface không đúng.

## c) Adapter

Lớp trung gian chuyển lời gọi từ `Target` sang `Adaptee`.

---

# 5. Ví dụ cơ bản nhất

Giả sử hệ thống của bạn cần `MediaPlayer`.

## Target

```Java
public interface MediaPlayer {
    void play(String fileName);
}
```

## Adaptee

Đây là class cũ có sẵn:

```Java
public class Mp3Player {
    public void playMp3(String fileName) {
        System.out.println("Playing mp3 file: " + fileName);
    }
}
```

`Mp3Player` không có method `play()` như hệ thống cần.

---

## Adapter

```Java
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

---

## Client dùng

```Java
public class Main {
    public static void main(String[] args) {
        Mp3Player oldPlayer = new Mp3Player();
        MediaPlayer player = new Mp3Adapter(oldPlayer);

        player.play("song.mp3");
    }
}
```

---

# 6. Điều gì đang xảy ra

Client gọi:

```Java
player.play("song.mp3");
```

Nhưng thực chất Adapter chuyển tiếp sang:

```Java
mp3Player.playMp3("song.mp3");
```

Tức là Adapter đóng vai trò “dịch”.

---

# 7. Sơ đồ tư duy rất ngắn

Client muốn gọi:

```Java
target.doSomething()
```

Nhưng class thật lại chỉ có:

```Java
adaptee.specificRequest()
```

Adapter làm việc này:

```Java
target.doSomething() -> adaptee.specificRequest()
```

---

# 8. Ví dụ thực tế hơn: Sạc điện thoại

Giả sử hệ thống của bạn yêu cầu mọi thiết bị sạc phải có:

```Java
charge()
```

## Target

```Java
public interface Charger {
    void charge();
}
```

## Adaptee

Nhưng bạn có điện thoại iPhone cũ chỉ hỗ trợ:

```Java
public class LightningCharger {
    public void chargeWithLightning() {
        System.out.println("Charging with Lightning");
    }
}
```

## Adapter

```Java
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

## Dùng

```Java
public class Main {
    public static void main(String[] args) {
        LightningCharger oldCharger = new LightningCharger();
        Charger charger = new LightningToChargerAdapter(oldCharger);

        charger.charge();
    }
}
```

---

# 9. Lợi ích lớn nhất của Adapter

## a) Tái sử dụng code cũ

Không cần sửa class cũ.

## b) Giảm ảnh hưởng đến code hiện tại

Không phải sửa client quá nhiều.

## c) Tích hợp hệ thống khác nhau dễ hơn

Rất hay dùng khi làm việc với thư viện bên ngoài.

## d) Tuân theo nguyên tắc mở rộng

Bạn thêm lớp adapter thay vì sửa code lõi.

---

# 10. Nhược điểm

## a) Tăng số lượng class

Có thêm lớp adapter.

## b) Có thêm một tầng trung gian

Làm hệ thống dài hơn một chút.

## c) Nếu lạm dụng sẽ rối

Quá nhiều adapter có thể làm kiến trúc khó theo dõi.

---

# 11. Có 2 kiểu Adapter trong Java

Có hai cách phổ biến:

* **Object Adapter**
* **Class Adapter**

---

# 12. Object Adapter

Đây là kiểu phổ biến nhất trong Java.

Nó dùng **composition**:

* Adapter giữ một đối tượng `Adaptee` bên trong

Ví dụ vừa rồi là Object Adapter:

```Java
private Mp3Player mp3Player;
```

Rồi gọi:

```Java
mp3Player.playMp3(fileName);
```

## Vì sao phổ biến?

Vì Java không hỗ trợ đa kế thừa class, nên composition dễ dùng hơn.

---

# 13. Class Adapter

Kiểu này dùng **inheritance**:

* Adapter kế thừa `Adaptee`
* đồng thời implement `Target`

Ví dụ:

```Java
public interface MediaPlayer {
    void play(String fileName);
}
```

```Java
public class Mp3Player {
    public void playMp3(String fileName) {
        System.out.println("Playing mp3: " + fileName);
    }
}
```

```Java
public class Mp3Adapter extends Mp3Player implements MediaPlayer {
    @Override
    public void play(String fileName) {
        playMp3(fileName);
    }
}
```

Dùng:

```Java
public class Main {
    public static void main(String[] args) {
        MediaPlayer player = new Mp3Adapter();
        player.play("song.mp3");
    }
}
```

## Nhược điểm

* bị ràng buộc vào kế thừa
* kém linh hoạt hơn object adapter

Trong Java, **object adapter thường được khuyên dùng hơn**.

---

# 14. Ví dụ rất thực tế: đọc dữ liệu nhiều nguồn

Giả sử hệ thống của bạn cần mọi nguồn dữ liệu phải có method:

```Java
readData()
```

## Target

```Java
public interface DataReader {
    String readData();
}
```

## Adaptee 1: File system cũ

```Java
public class FileReaderLegacy {
    public String readFromFile() {
        return "Data from file";
    }
}
```

## Adapter

```Java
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

## Dùng

```Java
public class Main {
    public static void main(String[] args) {
        DataReader reader = new FileReaderAdapter(new FileReaderLegacy());
        System.out.println(reader.readData());
    }
}
```

Bây giờ hệ thống có thể dùng `DataReader` thống nhất, dù phía sau là class cũ.

---

# 15. Adapter rất hay khi tích hợp thư viện bên ngoài

Ví dụ hệ thống của bạn chuẩn hóa logging bằng:

```Java
logInfo(String message)
```

Nhưng thư viện ngoài lại dùng:

```Java
writeLog(String msg)
```

Thay vì sửa khắp code để dùng `writeLog`, bạn tạo adapter.

Điều này giúp:

* code của bạn chỉ làm việc với interface nội bộ
* nếu sau này đổi thư viện, chỉ cần đổi adapter

Đây là ứng dụng rất thực tế.

---

# 16. So sánh với Decorator

Adapter và Decorator dễ nhầm vì đều có một object bên trong.

## Adapter

Mục tiêu:

* **đổi interface**

Ví dụ:

* từ `playMp3()` sang `play()`

## Decorator

Mục tiêu:

* **giữ nguyên interface nhưng thêm hành vi**

Ví dụ:

* vẫn là `play()`
* nhưng thêm log, kiểm tra quyền, cache...

### Tóm gọn:

* Adapter: đổi cách giao tiếp
* Decorator: tăng chức năng nhưng cùng giao diện

---

# 17. So sánh với Facade

## Adapter

Dùng khi:

* hai interface không tương thích

## Facade

Dùng khi:

* một hệ thống quá phức tạp
* muốn cung cấp một giao diện đơn giản hơn

### Ví dụ:

* Adapter = bộ chuyển jack cắm
* Facade = bảng điều khiển đơn giản cho cả hệ thống

---

# 18. So sánh với Bridge

## Adapter

Thường dùng để **nối code đã có sẵn** với code mới  
vì interface không khớp.

## Bridge

Dùng để **thiết kế hệ thống từ đầu** sao cho abstraction và implementation tách rời.

Nói ngắn:

* Adapter: chữa sự không tương thích
* Bridge: thiết kế để tránh bị phụ thuộc ngay từ đầu

---

# 19. Khi nào nên dùng Adapter

Nên dùng khi:

* cần dùng lại class cũ nhưng interface không khớp
* tích hợp API hoặc thư viện bên thứ ba
* muốn chuẩn hóa nhiều nguồn khác nhau về cùng một interface
* không muốn sửa code gốc vì rủi ro cao

---

# 20. Khi nào không nên dùng

Không nên dùng khi:

* bạn có quyền sửa class gốc và sửa rất dễ
* sự khác biệt quá nhỏ, không cần thêm adapter
* tạo adapter làm code phức tạp hơn lợi ích nhận được

---

# 21. Ví dụ rất gần thực tế backend

Giả sử hệ thống thanh toán của bạn muốn mọi cổng thanh toán đều theo chuẩn:

```Java
pay(double amount)
```

## Target

```Java
public interface PaymentGateway {
    void pay(double amount);
}
```

## Adaptee 1: cổng A

```Java
public class PaypalService {
    public void makePayment(double money) {
        System.out.println("Paid with PayPal: " + money);
    }
}
```

## Adapter

```Java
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

## Adaptee 2: cổng B

```Java
public class StripeService {
    public void chargeAmount(double value) {
        System.out.println("Paid with Stripe: " + value);
    }
}
```

## Adapter

```Java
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

## Client

```Java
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

## Dùng

```Java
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

---

# 22. Đây là điểm “ăn tiền” của Adapter

`CheckoutService` không cần biết:

* PayPal dùng `makePayment()`
* Stripe dùng `chargeAmount()`

Nó chỉ biết:

```Java
paymentGateway.pay(amount);
```

Adapter giúp toàn bộ hệ thống bên trên gọn, đồng nhất, ít phụ thuộc hơn.

---

# 23. Sai lầm người mới hay gặp

## a) Nhầm Adapter với sửa class cũ

Adapter là tạo lớp trung gian, không nhất thiết sửa lớp cũ.

## b) Nghĩ Adapter dùng để thêm chức năng

Không. Đó gần với Decorator hơn.

## c) Dùng Adapter cho mọi thứ

Có lúc chỉ cần đổi tên method hoặc refactor nhỏ là đủ.

## d) Không tách `Target` interface rõ ràng

Làm client vẫn phụ thuộc class cụ thể.

---

# 24. Cấu trúc chuẩn dễ nhớ

* `Client` cần dùng `Target`
* `Adaptee` có chức năng cần thiết nhưng interface khác
* `Adapter` implement `Target`
* bên trong `Adapter` gọi `Adaptee`

---

# 25. Mẫu code ngắn gọn dễ nhớ

```Java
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

# 26. Công thức nhớ 1 câu

**Adapter biến interface không tương thích thành interface mà client đang cần.**

---

# 27. Chốt cực ngắn

Adapter trong Java giống như **cục chuyển đổi giữa hai chuẩn khác nhau**. Nó rất hữu ích khi bạn muốn tận dụng code cũ hoặc tích hợp thư viện ngoài mà không muốn sửa hệ thống chính quá nhiều.

---

# 28. Bảng nhớ nhanh đến hiện tại

| Mẫu | Ý tưởng chính |
| --- | --- |
| Singleton | Chỉ có 1 object duy nhất |
| Factory Method | Tạo 1 loại object linh hoạt |
| Abstract Factory | Tạo cả họ object liên quan |
| Builder | Tạo object từng bước |
| Prototype | Sao chép object từ mẫu có sẵn |
| Adapter | Chuyển interface không tương thích thành tương thích |

---

# 29. Kết luận

Adapter là một mẫu rất thực tế và được dùng nhiều trong Java khi:

* tích hợp thư viện cũ
* chuẩn hóa nhiều API khác nhau
* giảm phụ thuộc vào code bên ngoài
* tái sử dụng class có sẵn mà không sửa nó

Nếu đi tiếp theo nhóm structural patterns, phần hợp lý nhất sau Adapter thường là **Bridge** hoặc **Decorator**.

* * *

**You:**

tiếp tục Bridge 

* * *

**ChatGPT:**

Bridge trong Java là mẫu thiết kế dùng để **tách phần trừu tượng ra khỏi phần cài đặt**, ताकि hai phần này có thể **thay đổi độc lập**.

Nói thật dễ hiểu:

**Bridge = bắc một cây cầu giữa “cái cần làm” và “cách làm”.**

---

# 1. Ý tưởng cốt lõi

Giả sử bạn có:

* nhiều loại `Remote`
* nhiều loại `Device`

Ví dụ:

* Remote thường
* Remote nâng cao

và:

* TV
* Radio

Nếu thiết kế không khéo, bạn sẽ dễ bị nổ số lượng class:

* `TvRemote`
* `RadioRemote`
* `AdvancedTvRemote`
* `AdvancedRadioRemote`

Sau này thêm `Projector` nữa thì lại phải tạo thêm nhiều class nữa.

Bridge giải quyết việc này bằng cách tách ra:

* **Abstraction**: Remote
* **Implementor**: Device

Rồi cho `Remote` giữ tham chiếu đến `Device`.

---

# 2. Hình dung đời thường

Hãy tưởng tượng:

* **thiết bị** là TV, quạt, máy chiếu
* **bộ điều khiển** là remote

Remote là phần điều khiển.  
Thiết bị là phần thực thi thật.

Bạn muốn:

* cùng một kiểu remote có thể dùng cho nhiều thiết bị
* cùng một thiết bị có thể đi với nhiều loại remote

Đó chính là tư duy của Bridge.

---

# 3. Khi nào cần Bridge

Dùng khi:

* bạn có **2 chiều thay đổi độc lập**
* nếu dùng kế thừa thuần túy sẽ sinh ra quá nhiều class
* muốn tách abstraction và implementation để mở rộng riêng từng bên

Dấu hiệu nhận biết rất hay là:

> “Nếu thêm mỗi loại A phải kết hợp với nhiều loại B, số class tăng theo kiểu nhân lên.”

---

# 4. Vấn đề nếu không dùng Bridge

Giả sử có 2 loại hình dạng:

* `Circle`
* `Square`

và 2 màu vẽ:

* `Red`
* `Blue`

Nếu dùng kế thừa theo kiểu ghép cứng, bạn có thể phải tạo:

* `RedCircle`
* `BlueCircle`
* `RedSquare`
* `BlueSquare`

Nếu thêm màu `Green`:

* `GreenCircle`
* `GreenSquare`

Nếu thêm `Triangle`:

* `RedTriangle`
* `BlueTriangle`
* `GreenTriangle`

Class tăng rất nhanh.

Bridge giúp tách:

* `Shape`
* `Color`

để không phải tạo mọi tổ hợp bằng class riêng.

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

---

## Bước 1: Implementor

```Java
public interface Color {
    String fill();
}
```

---

## Bước 2: Concrete Implementor

```Java
public class Red implements Color {
    @Override
    public String fill() {
        return "mau do";
    }
}
```

```Java
public class Blue implements Color {
    @Override
    public String fill() {
        return "mau xanh";
    }
}
```

---

## Bước 3: Abstraction

```Java
public abstract class Shape {
    protected Color color;

    protected Shape(Color color) {
        this.color = color;
    }

    public abstract void draw();
}
```

Ở đây rất quan trọng:

```Java
protected Color color;
```

`Shape` không tự quyết định màu cụ thể.  
Nó chỉ giữ một “cầu nối” sang `Color`.

---

## Bước 4: Refined Abstraction

```Java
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

```Java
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

---

## Bước 5: Dùng

```Java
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

# 7. Điều hay ở ví dụ này

Ta không cần các class như:

* `RedCircle`
* `BlueCircle`
* `RedSquare`

Ta chỉ cần:

* `Circle`, `Square`
* `Red`, `Blue`

Rồi ghép chúng lại khi chạy chương trình.

Đây chính là lợi ích lớn nhất của Bridge:  
**tách hai chiều thay đổi ra khỏi nhau**.

---

# 8. Bản chất thật sự của Bridge

Bridge không chỉ là “một class chứa object khác”.

Điểm cốt lõi là:

* có **hai hệ phân cấp độc lập**
* nối chúng bằng composition
* để mỗi hệ có thể thay đổi riêng

Tức là:

* `Shape` thay đổi độc lập với `Color`
* `Remote` thay đổi độc lập với `Device`

---

# 9. Ví dụ rất thực tế: Remote và Device

Đây là ví dụ nổi tiếng nhất của Bridge.

---

## Implementor

```Java
public interface Device {
    boolean isEnabled();
    void enable();
    void disable();
    int getVolume();
    void setVolume(int percent);
}
```

---

## Concrete Implementor: TV

```Java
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

---

## Concrete Implementor: Radio

```Java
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

---

## Abstraction: Remote

```Java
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

---

## Refined Abstraction: AdvancedRemote

```Java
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

---

## Dùng

```Java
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

# 10. Điểm “ăn tiền” của ví dụ này

`Remote` không phụ thuộc vào `Tv` hay `Radio` cụ thể.

Nó chỉ phụ thuộc vào `Device`.

Còn `Tv`, `Radio` chỉ lo phần thực thi thật.

Kết quả là:

* thêm thiết bị mới: chỉ cần thêm `Device` implementation
* thêm loại remote mới: chỉ cần thêm lớp kế thừa `Remote`

Hai bên không khóa cứng nhau.

---

# 11. Nếu không dùng Bridge thì sao

Bạn có thể phải viết:

* `TvRemote`
* `RadioRemote`
* `AdvancedTvRemote`
* `AdvancedRadioRemote`

Nếu thêm `SmartRemote`:

* `SmartTvRemote`
* `SmartRadioRemote`

Nếu thêm `Projector`:

* `ProjectorRemote`
* `AdvancedProjectorRemote`
* `SmartProjectorRemote`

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

* có hai chiều thay đổi độc lập
* kế thừa tạo ra quá nhiều class kết hợp
* muốn thay đổi implementation lúc runtime
* muốn ẩn chi tiết cài đặt khỏi abstraction

Ví dụ:

* remote và device
* shape và color
* message và sender
* notification và channel
* UI control và renderer
* document và export format

---

# 15. Khi nào không nên dùng

Không nên dùng khi:

* hệ thống rất nhỏ
* chỉ có một phía thay đổi
* không có nguy cơ bùng nổ số lượng class
* dùng kế thừa bình thường là đủ đơn giản

---

# 16. So sánh với Adapter

Đây là cặp rất dễ nhầm.

## Adapter

Mục tiêu:

* làm cho **hai interface không tương thích** làm việc được với nhau

Ví dụ:

* hệ thống cần `play()`
* class cũ chỉ có `playMp3()`

Adapter sẽ chuyển đổi interface.

## Bridge

Mục tiêu:

* **tách abstraction và implementation** để chúng thay đổi độc lập

Ví dụ:

* `Remote` tách khỏi `Device`

### Tóm gọn:

* Adapter: sửa sự không tương thích
* Bridge: thiết kế để tránh gắn chặt từ đầu

---

# 17. So sánh với Strategy

Bridge và Strategy cũng hơi giống nhau vì đều dùng composition.

## Strategy

Tập trung vào:

* thay đổi **thuật toán/hành vi**

Ví dụ:

* sắp xếp, thanh toán, nén dữ liệu

## Bridge

Tập trung vào:

* tách **hai hệ phân cấp độc lập**

Ví dụ:

* shape và color
* remote và device

### Tóm gọn:

* Strategy: thay đổi cách làm một việc
* Bridge: tách 2 chiều cấu trúc ra khỏi nhau

---

# 18. So sánh với Abstract Factory

## Abstract Factory

Dùng để tạo ra **họ object liên quan**

## Bridge

Dùng để tổ chức cấu trúc sao cho abstraction và implementation tách riêng

Tức là:

* Abstract Factory thuộc nhóm **creational**
* Bridge thuộc nhóm **structural**

---

# 19. Ví dụ thực tế backend: Notification và Channel

Giả sử bạn có:

## Loại thông báo

* AlertNotification
* PromotionNotification

## Kênh gửi

* EmailSender
* SmsSender

Nếu ghép cứng, bạn sẽ có:

* `AlertEmailNotification`
* `AlertSmsNotification`
* `PromotionEmailNotification`
* `PromotionSmsNotification`

Bridge giúp tách ra.

---

## Implementor

```Java
public interface MessageSender {
    void sendMessage(String message);
}
```

## Concrete Implementor

```Java
public class EmailSender implements MessageSender {
    @Override
    public void sendMessage(String message) {
        System.out.println("Gui email: " + message);
    }
}
```

```Java
public class SmsSender implements MessageSender {
    @Override
    public void sendMessage(String message) {
        System.out.println("Gui SMS: " + message);
    }
}
```

---

## Abstraction

```Java
public abstract class Notification {
    protected MessageSender sender;

    public Notification(MessageSender sender) {
        this.sender = sender;
    }

    public abstract void send(String message);
}
```

## Refined Abstraction

```Java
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

```Java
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

---

## Dùng

```Java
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

# 20. Tại sao đây là Bridge

Vì có 2 chiều độc lập:

* loại notification
* kênh gửi

Bạn có thể thêm:

* `ReminderNotification`
* `ZaloSender`
* `PushSender`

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

**“Mình có đang có 2 trục thay đổi độc lập không?”**

Ví dụ:

* loại đối tượng + cách hiển thị
* loại thông báo + kênh gửi
* điều khiển + thiết bị
* hình dạng + màu sắc

Nếu có, Bridge rất đáng cân nhắc.

---

# 23. Mẫu code ngắn gọn dễ nhớ

```Java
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

**Bridge tách phần “cái gì” khỏi phần “làm như thế nào”, rồi nối chúng lại bằng composition.**

---

# 25. Chốt cực ngắn

* Adapter: đổi interface để tương thích
* Bridge: tách hai chiều thay đổi để không bị ghép cứng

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

# 27. Kết luận

Bridge trong Java là mẫu thiết kế rất mạnh khi hệ thống có **hai chiều thay đổi độc lập**. Nó giúp:

* tránh bùng nổ class
* giảm phụ thuộc chặt
* tăng khả năng mở rộng
* làm thiết kế linh hoạt hơn

Nhưng nó chỉ thật sự đáng dùng khi bài toán đủ lớn và có đúng “2 trục thay đổi”.

Bước tiếp theo hợp lý nhất trong nhóm structural patterns là **Decorator**, vì nó cũng rất hay bị nhầm với Adapter và Bridge.

* * *

**You:**

tiếp tục Decorator

* * *

**ChatGPT:**

Decorator trong Java là mẫu thiết kế dùng để **gắn thêm chức năng cho object một cách linh hoạt**, **không cần sửa class gốc**.

Nói rất dễ hiểu:

**Decorator = “bọc thêm áo” cho object.**

Object gốc vẫn là object đó, nhưng sau khi bọc thêm decorator thì nó có thêm hành vi mới.

---

# 1. Ý tưởng cốt lõi

Giả sử bạn có một ly cà phê cơ bản:

* cà phê đen

Bạn muốn thêm:

* sữa
* đường
* kem

Một cách làm dở là tạo rất nhiều class:

* `SimpleCoffee`
* `MilkCoffee`
* `SugarCoffee`
* `MilkSugarCoffee`
* `MilkSugarCreamCoffee`

Số class sẽ tăng rất nhanh.

Decorator giải quyết bằng cách:

* có object gốc
* bọc thêm từng lớp chức năng bên ngoài

Ví dụ:

* cà phê gốc
* bọc thêm sữa
* bọc thêm đường
* bọc thêm kem

---

# 2. Hình dung đời thường

Rất giống việc mặc đồ:

* bạn mặc áo thun
* khoác thêm áo sơ mi
* khoác thêm áo khoác
* quàng thêm khăn

Bạn vẫn là bạn, nhưng được “trang bị thêm”.

Decorator cũng như vậy:

* object gốc giữ nguyên
* các decorator bọc bên ngoài để thêm chức năng

---

# 3. Khi nào cần Decorator

Dùng khi:

* muốn thêm chức năng cho object **tại runtime**
* không muốn sửa class gốc
* không muốn tạo quá nhiều class con bằng kế thừa
* muốn kết hợp nhiều tính năng theo nhiều cách khác nhau

---

# 4. Vấn đề nếu không dùng Decorator

Nếu dùng kế thừa thuần túy, bạn dễ bị nổ class.

Ví dụ với text:

* `PlainText`
* `BoldText`
* `ItalicText`
* `UnderlineText`
* `BoldItalicText`
* `BoldUnderlineText`
* `ItalicUnderlineText`
* `BoldItalicUnderlineText`

Số lượng class tăng theo số tổ hợp tính năng.

Decorator giúp tránh điều đó.

---

# 5. Cấu trúc của Decorator

Decorator thường có 4 phần:

## a) Component

Interface hoặc abstract class chung

## b) ConcreteComponent

Object gốc thật sự

## c) Decorator

Lớp bọc chung, giữ tham chiếu đến `Component`

## d) ConcreteDecorator

Các lớp bọc cụ thể, thêm hành vi mới

---

# 6. Ví dụ kinh điển: Coffee

Đây là ví dụ dễ hiểu nhất.

---

## Bước 1: Component

```Java
public interface Coffee {
    String getDescription();
    double getCost();
}
```

---

## Bước 2: ConcreteComponent

```Java
public class SimpleCoffee implements Coffee {
    @Override
    public String getDescription() {
        return "Ca phe";
    }

    @Override
    public double getCost() {
        return 2.0;
    }
}
```

---

## Bước 3: Decorator base

```Java
public abstract class CoffeeDecorator implements Coffee {
    protected Coffee decoratedCoffee;

    public CoffeeDecorator(Coffee coffee) {
        this.decoratedCoffee = coffee;
    }

    @Override
    public String getDescription() {
        return decoratedCoffee.getDescription();
    }

    @Override
    public double getCost() {
        return decoratedCoffee.getCost();
    }
}
```

Điểm quan trọng nhất là:

```Java
protected Coffee decoratedCoffee;
```

Decorator giữ một `Coffee` ở bên trong, rồi ủy quyền lời gọi cho object đó.

---

## Bước 4: ConcreteDecorator

### Thêm sữa

```Java
public class MilkDecorator extends CoffeeDecorator {
    public MilkDecorator(Coffee coffee) {
        super(coffee);
    }

    @Override
    public String getDescription() {
        return decoratedCoffee.getDescription() + ", sua";
    }

    @Override
    public double getCost() {
        return decoratedCoffee.getCost() + 0.5;
    }
}
```

### Thêm đường

```Java
public class SugarDecorator extends CoffeeDecorator {
    public SugarDecorator(Coffee coffee) {
        super(coffee);
    }

    @Override
    public String getDescription() {
        return decoratedCoffee.getDescription() + ", duong";
    }

    @Override
    public double getCost() {
        return decoratedCoffee.getCost() + 0.2;
    }
}
```

---

## Bước 5: Dùng

```Java
public class Main {
    public static void main(String[] args) {
        Coffee coffee = new SimpleCoffee();
        System.out.println(coffee.getDescription() + " - $" + coffee.getCost());

        coffee = new MilkDecorator(coffee);
        System.out.println(coffee.getDescription() + " - $" + coffee.getCost());

        coffee = new SugarDecorator(coffee);
        System.out.println(coffee.getDescription() + " - $" + coffee.getCost());
    }
}
```

---

# 7. Kết quả

```Java
Ca phe - $2.0
Ca phe, sua - $2.5
Ca phe, sua, duong - $2.7
```

---

# 8. Điều hay ở ví dụ này

Ta không cần tạo class như:

* `MilkCoffee`
* `SugarCoffee`
* `MilkSugarCoffee`

Ta chỉ cần:

* `SimpleCoffee`
* `MilkDecorator`
* `SugarDecorator`

Rồi bọc chúng lại theo nhu cầu.

---

# 9. Bản chất của Decorator

Decorator không thay object gốc bằng object loại hoàn toàn khác.

Nó:

* giữ cùng interface
* bọc object cũ
* thêm hành vi trước hoặc sau khi gọi object cũ

Nói đơn giản:

**Decorator vẫn “giả vờ” là cùng loại với object gốc, nhưng được nâng cấp thêm tính năng.**

---

# 10. Điểm cực quan trọng

Decorator và object gốc phải cùng chung interface.

Ví dụ:

* `SimpleCoffee` implements `Coffee`
* `MilkDecorator` cũng implements `Coffee`

Nhờ vậy client có thể dùng cả hai theo cùng một cách.

---

# 11. Ví dụ dễ hiểu hơn: Notification

Giả sử có hệ thống thông báo cơ bản:

## Component

```Java
public interface Notifier {
    void send(String message);
}
```

## ConcreteComponent

```Java
public class BasicNotifier implements Notifier {
    @Override
    public void send(String message) {
        System.out.println("Gui thong bao: " + message);
    }
}
```

---

## Decorator base

```Java
public abstract class NotifierDecorator implements Notifier {
    protected Notifier wrapped;

    public NotifierDecorator(Notifier notifier) {
        this.wrapped = notifier;
    }

    @Override
    public void send(String message) {
        wrapped.send(message);
    }
}
```

---

## ConcreteDecorator: SMS

```Java
public class SMSDecorator extends NotifierDecorator {
    public SMSDecorator(Notifier notifier) {
        super(notifier);
    }

    @Override
    public void send(String message) {
        super.send(message);
        System.out.println("Gui them SMS: " + message);
    }
}
```

## ConcreteDecorator: Email

```Java
public class EmailDecorator extends NotifierDecorator {
    public EmailDecorator(Notifier notifier) {
        super(notifier);
    }

    @Override
    public void send(String message) {
        super.send(message);
        System.out.println("Gui them Email: " + message);
    }
}
```

---

## Dùng

```Java
public class Main {
    public static void main(String[] args) {
        Notifier notifier = new BasicNotifier();

        notifier = new SMSDecorator(notifier);
        notifier = new EmailDecorator(notifier);

        notifier.send("Don hang da duoc xac nhan");
    }
}
```

---

# 12. Điều gì đang xảy ra

Khi gọi:

```Java
notifier.send(...)
```

thì luồng sẽ như sau:

* `EmailDecorator.send()`
* gọi `SMSDecorator.send()`
* gọi `BasicNotifier.send()`

Tức là các decorator bọc lồng nhau như các lớp vỏ.

---

# 13. Lợi ích lớn nhất của Decorator

## a) Thêm chức năng linh hoạt

Có thể thêm hoặc bỏ decorator khi chạy.

## b) Tránh bùng nổ class do kế thừa

Không cần mọi tổ hợp class con.

## c) Tuân theo Open/Closed Principle

Mở để mở rộng, không cần sửa class cũ.

## d) Có thể kết hợp nhiều tính năng

Bọc nhiều decorator chồng lên nhau.

---

# 14. Nhược điểm

## a) Nhiều object nhỏ

Có thể tạo ra chuỗi object bọc nhau khá dài.

## b) Debug khó hơn một chút

Vì hành vi đến từ nhiều lớp bọc.

## c) Dễ rối nếu decorator quá nhiều

Nhất là khi thứ tự bọc có ảnh hưởng kết quả.

---

# 15. Decorator khác kế thừa thế nào

## Kế thừa

Thêm chức năng bằng cách tạo subclass.

Ví dụ:

* `MilkCoffee extends SimpleCoffee`

Vấn đề:

* cứng
* khó kết hợp nhiều biến thể
* số class tăng nhanh

## Decorator

Thêm chức năng bằng cách bọc object.

Ví dụ:

* `new MilkDecorator(new SimpleCoffee())`

Linh hoạt hơn rất nhiều.

---

# 16. Decorator khác Adapter thế nào

Cặp này rất hay bị nhầm.

## Adapter

Mục tiêu:

* đổi interface để tương thích

Ví dụ:

* từ `playMp3()` sang `play()`

## Decorator

Mục tiêu:

* giữ nguyên interface nhưng thêm hành vi

Ví dụ:

* vẫn là `send()`
* nhưng gửi thêm SMS, Email, log...

### Tóm gọn:

* Adapter = đổi cách giao tiếp
* Decorator = giữ cách giao tiếp, thêm chức năng

---

# 17. Decorator khác Bridge thế nào

## Bridge

Tách abstraction và implementation thành 2 chiều độc lập.

## Decorator

Bọc thêm chức năng lên một object.

### Tóm gọn:

* Bridge = tách cấu trúc
* Decorator = tăng tính năng

---

# 18. Decorator khác Proxy thế nào

Decorator và Proxy nhìn ngoài khá giống vì đều:

* implement cùng interface
* giữ tham chiếu tới object thật

Nhưng mục tiêu khác nhau.

## Decorator

Thêm chức năng mới

Ví dụ:

* thêm log
* thêm cache
* thêm formatting

## Proxy

Kiểm soát truy cập đến object thật

Ví dụ:

* lazy loading
* kiểm tra quyền
* remote access

### Tóm gọn:

* Decorator = enhance
* Proxy = control access

---

# 19. Ví dụ thực tế trong Java IO

Đây là nơi Decorator xuất hiện rất nổi tiếng.

Ví dụ:

```Java
InputStream input = new FileInputStream("data.txt");
InputStream buffered = new BufferedInputStream(input);
DataInputStream dataInput = new DataInputStream(buffered);
```

Ở đây:

* `FileInputStream` là nguồn gốc
* `BufferedInputStream` bọc thêm khả năng buffer
* `DataInputStream` bọc thêm khả năng đọc kiểu dữ liệu

Đây là ví dụ Decorator rất điển hình trong Java chuẩn.

---

# 20. Ví dụ khác: Text formatting

Giả sử bạn có văn bản cơ bản.

## Component

```Java
public interface Text {
    String render();
}
```

## ConcreteComponent

```Java
public class PlainText implements Text {
    private String content;

    public PlainText(String content) {
        this.content = content;
    }

    @Override
    public String render() {
        return content;
    }
}
```

---

## Decorator base

```Java
public abstract class TextDecorator implements Text {
    protected Text text;

    public TextDecorator(Text text) {
        this.text = text;
    }

    @Override
    public String render() {
        return text.render();
    }
}
```

---

## ConcreteDecorator

### Bold

```Java
public class BoldDecorator extends TextDecorator {
    public BoldDecorator(Text text) {
        super(text);
    }

    @Override
    public String render() {
        return "<b>" + text.render() + "</b>";
    }
}
```

### Italic

```Java
public class ItalicDecorator extends TextDecorator {
    public ItalicDecorator(Text text) {
        super(text);
    }

    @Override
    public String render() {
        return "<i>" + text.render() + "</i>";
    }
}
```

---

## Dùng

```Java
public class Main {
    public static void main(String[] args) {
        Text text = new PlainText("Hello");
        text = new BoldDecorator(text);
        text = new ItalicDecorator(text);

        System.out.println(text.render());
    }
}
```

Kết quả:

```Java
<i><b>Hello</b></i>
```

---

# 21. Thứ tự bọc có thể quan trọng

Ví dụ:

```Java
new ItalicDecorator(new BoldDecorator(text))
```

khác với:

```Java
new BoldDecorator(new ItalicDecorator(text))
```

Trong vài trường hợp, kết quả sẽ khác.

Đây là điểm cần lưu ý khi dùng Decorator.

---

# 22. Khi nào nên dùng Decorator

Nên dùng khi:

* muốn thêm chức năng linh hoạt cho object
* muốn tránh tạo nhiều subclass
* muốn kết hợp nhiều tính năng theo nhiều cách
* muốn thêm hành vi mà không sửa class gốc

Ví dụ:

* logging
* caching
* validation
* encryption
* formatting
* stream processing

---

# 23. Khi nào không nên dùng

Không nên dùng khi:

* object rất đơn giản
* chỉ có một biến thể nhỏ, kế thừa là đủ
* số lượng decorator ít đến mức không cần thiết
* chuỗi decorator làm hệ thống khó hiểu hơn lợi ích nhận được

---

# 24. Sai lầm người mới hay gặp

## a) Nhầm Decorator với Adapter

Decorator không đổi interface.

## b) Nhầm Decorator với kế thừa bình thường

Decorator dùng composition, không phải chỉ là subclass.

## c) Quên gọi object được bọc

Ví dụ trong `send()` hay `getCost()` quên gọi `wrapped.send()` hoặc `decoratedCoffee.getCost()`.

## d) Làm decorator không cùng interface với component

Khi đó client không thể dùng thống nhất được.

---

# 25. Mẫu code ngắn gọn dễ nhớ

```Java
interface Component {
    void operation();
}

class ConcreteComponent implements Component {
    @Override
    public void operation() {
        System.out.println("Chuc nang goc");
    }
}

abstract class Decorator implements Component {
    protected Component component;

    public Decorator(Component component) {
        this.component = component;
    }

    @Override
    public void operation() {
        component.operation();
    }
}

class ConcreteDecoratorA extends Decorator {
    public ConcreteDecoratorA(Component component) {
        super(component);
    }

    @Override
    public void operation() {
        super.operation();
        System.out.println("Them chuc nang A");
    }
}

class ConcreteDecoratorB extends Decorator {
    public ConcreteDecoratorB(Component component) {
        super(component);
    }

    @Override
    public void operation() {
        super.operation();
        System.out.println("Them chuc nang B");
    }
}

public class Main {
    public static void main(String[] args) {
        Component component = new ConcreteComponent();
        component = new ConcreteDecoratorA(component);
        component = new ConcreteDecoratorB(component);

        component.operation();
    }
}
```

---

# 26. Công thức nhớ 1 câu

**Decorator giữ nguyên interface, nhưng bọc thêm hành vi mới cho object.**

---

# 27. Chốt cực ngắn

* Adapter: đổi interface
* Bridge: tách 2 chiều thay đổi
* Decorator: bọc thêm tính năng

---

# 28. Bảng nhớ nhanh đến hiện tại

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

---

# 29. Kết luận

Decorator trong Java là mẫu thiết kế rất mạnh khi bạn muốn:

* thêm hành vi mà không sửa class gốc
* kết hợp nhiều chức năng linh hoạt
* tránh bùng nổ subclass

Nó đặc biệt hữu ích trong những hệ thống cần:

* log
* cache
* format
* validate
* mở rộng stream hoặc request/response pipeline

Bước tiếp theo hợp lý trong nhóm structural patterns thường là **Facade**, vì nó khá dễ học sau Adapter, Bridge, Decorator.

* * *

**You:**

tiếp tục Facade

* * *

**ChatGPT:**

Facade trong Java là mẫu thiết kế dùng để **che giấu sự phức tạp của một hệ thống**, rồi cung cấp cho client **một giao diện đơn giản, dễ dùng hơn**.

Nói thật dễ hiểu:

**Facade = một “mặt tiền” đơn giản đứng trước một hệ thống phức tạp.**

---

# 1. Ý tưởng cốt lõi

Giả sử phía sau có rất nhiều class:

* `CPU`
* `Memory`
* `HardDrive`
* `PowerSupply`

Muốn khởi động máy tính, bạn phải gọi đúng thứ tự:

* bật nguồn
* nạp dữ liệu
* cấp bộ nhớ
* khởi động CPU

Việc này khá rối với client.

Facade sẽ cho client chỉ cần gọi:

```Java
computer.start();
```

Còn bên trong `computer.start()` sẽ tự gọi tất cả bước cần thiết.

---

# 2. Hình dung đời thường

Ví dụ bạn đi nhà hàng.

Bên trong nhà hàng có rất nhiều bộ phận:

* lễ tân
* bếp
* thu ngân
* phục vụ
* kho nguyên liệu

Nhưng bạn không làm việc trực tiếp với từng bộ phận đó.

Bạn chỉ cần nói với một người phục vụ:

* gọi món
* thanh toán
* hỏi trạng thái món ăn

Người phục vụ chính là **Facade**.

---

# 3. Khi nào cần Facade

Dùng khi:

* hệ thống có nhiều class và nhiều bước thao tác phức tạp
* client không nên biết quá nhiều chi tiết bên trong
* muốn cung cấp một API đơn giản cho phần phức tạp
* muốn giảm phụ thuộc giữa client và subsystem

---

# 4. Vấn đề nếu không dùng Facade

Không có Facade, client có thể phải viết kiểu này:

```Java
CPU cpu = new CPU();
Memory memory = new Memory();
HardDrive hardDrive = new HardDrive();

hardDrive.read();
memory.load();
cpu.execute();
```

Client phải biết:

* có những class nào
* gọi class nào trước
* thứ tự thao tác ra sao

Điều này làm code:

* khó dùng
* dễ sai
* phụ thuộc chặt vào hệ thống bên trong

---

# 5. Facade giải quyết thế nào

Ta tạo một class trung gian như:

```Java
ComputerFacade computer = new ComputerFacade();
computer.start();
```

Client chỉ dùng một class đơn giản.

Bên trong `ComputerFacade` sẽ phối hợp các subsystem.

---

# 6. Cấu trúc của Facade

Facade thường có:

## a) Subsystem classes

Các class thật sự làm việc

## b) Facade

Lớp cung cấp API đơn giản, gọi các subsystem bên trong

## c) Client

Chỉ làm việc với facade, hoặc ít nhất chủ yếu làm việc với facade

---

# 7. Ví dụ cơ bản: Computer startup

---

## Subsystem 1: CPU

```Java
public class CPU {
    public void start() {
        System.out.println("CPU started");
    }
}
```

## Subsystem 2: Memory

```Java
public class Memory {
    public void load() {
        System.out.println("Memory loaded");
    }
}
```

## Subsystem 3: HardDrive

```Java
public class HardDrive {
    public void read() {
        System.out.println("Hard drive read data");
    }
}
```

---

## Facade

```Java
public class ComputerFacade {
    private CPU cpu;
    private Memory memory;
    private HardDrive hardDrive;

    public ComputerFacade() {
        cpu = new CPU();
        memory = new Memory();
        hardDrive = new HardDrive();
    }

    public void startComputer() {
        System.out.println("Starting computer...");
        hardDrive.read();
        memory.load();
        cpu.start();
        System.out.println("Computer started");
    }
}
```

---

## Client dùng

```Java
public class Main {
    public static void main(String[] args) {
        ComputerFacade computer = new ComputerFacade();
        computer.startComputer();
    }
}
```

---

# 8. Điều hay ở ví dụ này

Client không cần biết:

* `CPU`
* `Memory`
* `HardDrive`

khởi động thế nào, thứ tự ra sao.

Nó chỉ biết:

```Java
computer.startComputer();
```

Đó chính là giá trị của Facade:  
**đơn giản hóa việc sử dụng hệ thống phức tạp**.

---

# 9. Facade không thay thế subsystem

Điểm này rất quan trọng.

Facade **không xóa bỏ** các class con bên trong.  
Các subsystem vẫn tồn tại bình thường.

Facade chỉ:

* đứng phía trước
* gom thao tác lại
* cung cấp lối vào đơn giản hơn

Tức là nếu cần, code khác vẫn có thể gọi trực tiếp subsystem.

---

# 10. Ví dụ thực tế hơn: Home Theater

Đây là ví dụ rất nổi tiếng.

Bạn có hệ thống xem phim ở nhà gồm:

* `DVDPlayer`
* `Projector`
* `SoundSystem`
* `Lights`

Muốn xem phim, phải:

* bật đèn mờ
* bật máy chiếu
* bật âm thanh
* bật đầu DVD
* play phim

Nếu để client làm từng bước thì khá mệt.

---

## Subsystems

```Java
public class DVDPlayer {
    public void on() {
        System.out.println("DVD Player on");
    }

    public void play(String movie) {
        System.out.println("Playing movie: " + movie);
    }
}
```

```Java
public class Projector {
    public void on() {
        System.out.println("Projector on");
    }
}
```

```Java
public class SoundSystem {
    public void on() {
        System.out.println("Sound system on");
    }

    public void setVolume(int level) {
        System.out.println("Volume set to " + level);
    }
}
```

```Java
public class Lights {
    public void dim() {
        System.out.println("Lights dimmed");
    }
}
```

---

## Facade

```Java
public class HomeTheaterFacade {
    private DVDPlayer dvdPlayer;
    private Projector projector;
    private SoundSystem soundSystem;
    private Lights lights;

    public HomeTheaterFacade(DVDPlayer dvdPlayer, Projector projector, SoundSystem soundSystem, Lights lights) {
        this.dvdPlayer = dvdPlayer;
        this.projector = projector;
        this.soundSystem = soundSystem;
        this.lights = lights;
    }

    public void watchMovie(String movie) {
        System.out.println("Get ready to watch a movie...");
        lights.dim();
        projector.on();
        soundSystem.on();
        soundSystem.setVolume(10);
        dvdPlayer.on();
        dvdPlayer.play(movie);
    }
}
```

---

## Dùng

```Java
public class Main {
    public static void main(String[] args) {
        DVDPlayer dvd = new DVDPlayer();
        Projector projector = new Projector();
        SoundSystem sound = new SoundSystem();
        Lights lights = new Lights();

        HomeTheaterFacade homeTheater = new HomeTheaterFacade(dvd, projector, sound, lights);
        homeTheater.watchMovie("Inception");
    }
}
```

---

# 11. Lợi ích lớn nhất của Facade

## a) Đơn giản hóa cách dùng

Client chỉ thấy vài method dễ hiểu.

## b) Giảm phụ thuộc vào subsystem

Client không cần biết quá nhiều class bên trong.

## c) Dễ bảo trì hơn

Khi hệ thống bên trong thay đổi, có thể chỉ cần sửa facade.

## d) Tăng khả năng tổ chức code

Facade giúp gom các thao tác cấp cao vào một chỗ.

---

# 12. Facade khác Adapter thế nào

Cặp này rất dễ nhầm.

## Adapter

Mục tiêu:

* làm cho interface không tương thích trở nên tương thích

Ví dụ:

* hệ thống cần `play()`
* class cũ chỉ có `playMp3()`

## Facade

Mục tiêu:

* cung cấp giao diện đơn giản cho hệ thống phức tạp

Ví dụ:

* thay vì phải gọi 5 class, chỉ cần gọi `watchMovie()`

### Tóm gọn:

* Adapter = chuyển đổi interface
* Facade = đơn giản hóa interface

---

# 13. Facade khác Decorator thế nào

## Decorator

Thêm chức năng cho một object bằng cách bọc nó

## Facade

Không thêm chức năng mới cho một object cụ thể, mà chỉ gom và che giấu độ phức tạp của nhiều object

### Tóm gọn:

* Decorator = tăng tính năng
* Facade = đơn giản cách sử dụng

---

# 14. Facade khác Proxy thế nào

## Proxy

Kiểm soát truy cập tới object thật

Ví dụ:

* lazy loading
* remote access
* security check

## Facade

Cung cấp API gọn hơn cho cả hệ thống con

### Tóm gọn:

* Proxy = đại diện để kiểm soát
* Facade = mặt tiền để đơn giản hóa

---

# 15. Facade khác Bridge thế nào

## Bridge

Tách abstraction và implementation thành 2 chiều độc lập

## Facade

Ẩn sự phức tạp của subsystem sau một giao diện đơn giản

### Tóm gọn:

* Bridge = tổ chức cấu trúc để mở rộng
* Facade = đơn giản hóa việc sử dụng

---

# 16. Khi nào nên dùng Facade

Nên dùng khi:

* một nhóm class thường được dùng chung theo một quy trình
* muốn tạo điểm vào đơn giản cho module phức tạp
* muốn tách client khỏi chi tiết cài đặt
* đang thiết kế library hoặc module để người khác dễ dùng hơn

Ví dụ:

* hệ thống thanh toán
* hệ thống gửi email
* hệ thống multimedia
* hệ thống compile/build
* quy trình tạo report
* quy trình đăng ký user

---

# 17. Ví dụ thực tế backend: Order Service

Giả sử để đặt hàng thành công, bạn phải làm nhiều bước:

* kiểm tra tồn kho
* xử lý thanh toán
* tạo đơn hàng
* gửi email xác nhận

Nếu để client gọi từng bước thì vừa rối vừa nguy hiểm.

---

## Subsystems

```Java
public class InventoryService {
    public boolean checkStock(String productId) {
        System.out.println("Checking stock for " + productId);
        return true;
    }
}
```

```Java
public class PaymentService {
    public boolean makePayment(double amount) {
        System.out.println("Processing payment: " + amount);
        return true;
    }
}
```

```Java
public class OrderService {
    public void createOrder(String productId) {
        System.out.println("Creating order for " + productId);
    }
}
```

```Java
public class EmailService {
    public void sendConfirmation() {
        System.out.println("Sending confirmation email");
    }
}
```

---

## Facade

```Java
public class OrderFacade {
    private InventoryService inventoryService;
    private PaymentService paymentService;
    private OrderService orderService;
    private EmailService emailService;

    public OrderFacade() {
        inventoryService = new InventoryService();
        paymentService = new PaymentService();
        orderService = new OrderService();
        emailService = new EmailService();
    }

    public void placeOrder(String productId, double amount) {
        if (inventoryService.checkStock(productId) && paymentService.makePayment(amount)) {
            orderService.createOrder(productId);
            emailService.sendConfirmation();
            System.out.println("Order placed successfully");
        } else {
            System.out.println("Order failed");
        }
    }
}
```

---

## Client dùng

```Java
public class Main {
    public static void main(String[] args) {
        OrderFacade facade = new OrderFacade();
        facade.placeOrder("P100", 250.0);
    }
}
```

---

# 18. Vì sao ví dụ này rất đúng chất Facade

Client chỉ cần:

```Java
facade.placeOrder(...)
```

Không cần biết bên trong là:

* kiểm kho trước
* rồi thanh toán
* rồi tạo order
* rồi gửi mail

Facade gom cả quy trình lại.

---

# 19. Một hiểu nhầm phổ biến

Nhiều người nghĩ Facade là “class God” ôm hết mọi thứ.

Không hẳn.

Facade tốt là facade:

* đơn giản
* rõ mục đích
* đại diện cho một luồng nghiệp vụ hoặc một module
* không nhét tất cả logic của cả hệ thống vào một lớp khổng lồ

Tức là:

* Facade nên là “cửa vào gọn”
* không nên thành “thùng rác logic”

---

# 20. Ưu điểm và nhược điểm

## Ưu điểm

* dễ dùng
* giảm độ phức tạp cho client
* giảm coupling với subsystem
* giúp tổ chức code tốt hơn
* phù hợp để thiết kế API/module

## Nhược điểm

* có thể trở thành class quá to nếu thiết kế kém
* có thể che giấu quá nhiều, làm client khó truy cập chức năng chi tiết nếu cần
* đôi khi thêm một tầng trừu tượng không cần thiết với hệ thống nhỏ

---

# 21. Khi nào không nên dùng

Không nên dùng khi:

* hệ thống rất nhỏ, đơn giản
* client thực sự cần điều khiển trực tiếp từng subsystem
* thêm facade chỉ làm code dài hơn mà không đơn giản hơn bao nhiêu

---

# 22. Dấu hiệu nhận biết Facade rất nhanh

Hãy tự hỏi:

**“Client có đang phải gọi quá nhiều class hoặc quá nhiều bước cho một việc rất thường gặp không?”**

Nếu có, Facade rất đáng cân nhắc.

Ví dụ:

* “xem phim”
* “đặt hàng”
* “khởi động máy”
* “gửi thông báo”
* “xuất báo cáo”

Mỗi việc này có thể là một facade method.

---

# 23. Mẫu code ngắn gọn dễ nhớ

```Java
class SubsystemA {
    void stepA() {
        System.out.println("Step A");
    }
}

class SubsystemB {
    void stepB() {
        System.out.println("Step B");
    }
}

class SubsystemC {
    void stepC() {
        System.out.println("Step C");
    }
}

class Facade {
    private SubsystemA a = new SubsystemA();
    private SubsystemB b = new SubsystemB();
    private SubsystemC c = new SubsystemC();

    public void operation() {
        a.stepA();
        b.stepB();
        c.stepC();
    }
}

public class Main {
    public static void main(String[] args) {
        Facade facade = new Facade();
        facade.operation();
    }
}
```

---

# 24. Công thức nhớ 1 câu

**Facade cung cấp một giao diện đơn giản để dùng một hệ thống phức tạp.**

---

# 25. Chốt cực ngắn

* Adapter: đổi interface
* Bridge: tách 2 chiều thay đổi
* Decorator: bọc thêm tính năng
* Facade: che sự phức tạp bằng một cửa vào đơn giản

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

---

# 27. Kết luận

Facade trong Java là mẫu thiết kế rất thực tế khi bạn muốn:

* làm API dễ dùng hơn
* ẩn bớt độ phức tạp
* gom một chuỗi thao tác phức tạp vào một method rõ nghĩa
* giảm coupling giữa client và subsystem

Nó đặc biệt hữu ích khi viết:

* service layer
* module API
* thư viện
* quy trình nghiệp vụ nhiều bước

Bước tiếp theo hợp lý trong nhóm structural patterns thường là **Proxy** hoặc **Composite**.

* * *

**You:**

tiếp tục Proxy

* * *

**ChatGPT:**

Proxy trong Java là mẫu thiết kế dùng để **đứng ra đại diện cho một object khác**, và **kiểm soát việc truy cập** đến object thật đó.

Nói thật dễ hiểu:

**Proxy = “người đại diện / người gác cổng”.**

Client không làm việc trực tiếp với object thật, mà đi qua proxy trước.

---

# 1. Ý tưởng cốt lõi

Giả sử bạn có một object thật rất mạnh nhưng:

* tạo nó tốn tài nguyên
* cần kiểm tra quyền trước khi dùng
* nằm ở máy khác
* cần ghi log mỗi lần truy cập
* cần cache

Thay vì để client gọi thẳng object thật, ta cho client gọi **Proxy**.

Proxy sẽ quyết định:

* có cho gọi tiếp không
* khi nào mới tạo object thật
* có cần log không
* có cần cache không

---

# 2. Hình dung đời thường

Ví dụ dễ hiểu nhất:

* bạn muốn gặp giám đốc
* nhưng không vào gặp trực tiếp
* bạn phải qua lễ tân hoặc trợ lý

Người trợ lý có thể:

* kiểm tra bạn là ai
* xem có lịch hẹn không
* rồi mới cho gặp giám đốc

Trong ví dụ này:

* **RealSubject** = giám đốc
* **Proxy** = trợ lý/lễ tân
* **Client** = bạn

---

# 3. Khi nào cần Proxy

Dùng khi bạn muốn:

* kiểm soát truy cập
* trì hoãn việc tạo object thật
* đại diện cho object ở xa
* thêm log, cache, bảo vệ
* che giấu việc object thật rất nặng hoặc rất đặc biệt

---

# 4. Các thành phần chính của Proxy

Proxy pattern thường có:

## a) Subject

Interface chung mà cả proxy và object thật cùng implement

## b) RealSubject

Object thật thực hiện công việc chính

## c) Proxy

Lớp đại diện, cùng interface với `RealSubject`, nhưng có thêm logic kiểm soát

---

# 5. Ví dụ cơ bản nhất

Giả sử ta có hệ thống xem ảnh.

Ảnh độ phân giải cao rất nặng, load lên khá tốn tài nguyên.

Ta không muốn load ngay từ đầu, mà chỉ load khi thực sự cần hiển thị.

---

## Subject

```Java
public interface Image {
    void display();
}
```

---

## RealSubject

```Java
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

---

## Proxy

```Java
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

---

## Client dùng

```Java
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

# 6. Điều gì xảy ra ở đây

Lần đầu gọi:

```Java
image.display();
```

Proxy thấy `realImage == null`, nên mới tạo object thật:

```Java
realImage = new RealImage(fileName);
```

Lần sau gọi lại:

* không cần load lại nữa
* chỉ hiển thị thôi

Đây là kiểu proxy rất phổ biến: **Virtual Proxy**.

---

# 7. Proxy khác gì với gọi object thật trực tiếp

## Không dùng Proxy

```Java
Image image = new RealImage("photo.jpg");
image.display();
```

Ảnh sẽ bị load ngay lúc tạo object.

## Dùng Proxy

```Java
Image image = new ProxyImage("photo.jpg");
```

Chưa load gì cả.

Chỉ khi thật sự gọi `display()` thì mới load.

---

# 8. Lợi ích của Proxy trong ví dụ này

* tiết kiệm tài nguyên
* trì hoãn khởi tạo object nặng
* tăng hiệu quả chương trình
* client vẫn dùng cùng interface `Image`

---

# 9. Các loại Proxy phổ biến

Trong thực tế có mấy loại rất hay gặp:

* **Virtual Proxy**
* **Protection Proxy**
* **Remote Proxy**
* **Caching Proxy / Smart Proxy**

---

# 10. Virtual Proxy

Đây là loại vừa ví dụ xong.

## Mục đích

* trì hoãn tạo object thật đến lúc cần

## Dùng khi

* object nặng
* load chậm
* tốn RAM / tài nguyên

Ví dụ:

* ảnh lớn
* tài liệu lớn
* video
* kết nối database/phần cứng nặng

---

# 11. Protection Proxy

Loại này dùng để **kiểm tra quyền truy cập**.

Ví dụ:

* chỉ admin mới được xóa dữ liệu
* chỉ user có quyền mới xem file bí mật

---

## Ví dụ Protection Proxy

### Subject

```Java
public interface Document {
    void open();
}
```

### RealSubject

```Java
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

### Proxy

```Java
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

### Dùng

```Java
public class Main {
    public static void main(String[] args) {
        Document doc1 = new SecureDocumentProxy("secret.pdf", "USER");
        doc1.open();

        Document doc2 = new SecureDocumentProxy("secret.pdf", "ADMIN");
        doc2.open();
    }
}
```

---

# 12. Điều hay ở Protection Proxy

Client vẫn chỉ gọi:

```Java
doc.open();
```

Nhưng phía sau proxy sẽ:

* kiểm tra role
* rồi mới quyết định có cho mở thật hay không

---

# 13. Remote Proxy

Loại này đại diện cho một object nằm ở **máy khác / server khác**.

Client tưởng như đang gọi object local, nhưng thực ra proxy sẽ:

* gửi request qua mạng
* nhận kết quả về

Đây là ý tưởng từng rất phổ biến trong:

* RMI
* RPC
* service client
* stub trong distributed systems

---

## Hình dung dễ hiểu

Bạn gọi một object:

```Java
service.getUser(123)
```

Nhưng object thật không ở trong app của bạn.  
Proxy sẽ đóng vai “người gửi thư” đến server thật.

---

# 14. Smart Proxy / Caching Proxy

Loại này thêm logic phụ như:

* đếm số lần gọi
* ghi log
* cache kết quả
* quản lý tài nguyên
* lock/unlock

Ví dụ:

* gọi API lấy tỷ giá
* nếu đã có cache thì trả luôn
* chưa có thì gọi service thật

---

# 15. Ví dụ caching proxy đơn giản

## Subject

```Java
public interface DataService {
    String getData(String key);
}
```

## RealSubject

```Java
public class RealDataService implements DataService {
    @Override
    public String getData(String key) {
        System.out.println("Fetching data from database for: " + key);
        return "Data for " + key;
    }
}
```

## Proxy

```Java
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

## Dùng

```Java
public class Main {
    public static void main(String[] args) {
        DataService service = new CachedDataProxy();

        System.out.println(service.getData("user_1"));
        System.out.println(service.getData("user_1"));
    }
}
```

---

# 16. Điều quan trọng của Proxy

Proxy và object thật **cùng chung interface**.

Ví dụ:

* `RealImage implements Image`
* `ProxyImage implements Image`

Nhờ đó client có thể dùng proxy như dùng object thật.

Đây là điểm cốt lõi.

---

# 17. Proxy khác Decorator thế nào

Đây là cặp dễ nhầm nhất.

Cả hai đều:

* cùng interface với object thật
* chứa tham chiếu đến object thật

Nhưng mục tiêu khác nhau.

## Proxy

Mục tiêu:

* **kiểm soát truy cập**
* đại diện cho object thật
* ẩn việc object thật nặng, ở xa, có quyền hạn...

## Decorator

Mục tiêu:

* **thêm chức năng mới**

### Ví dụ Proxy:

* kiểm tra quyền
* lazy loading
* remote call
* cache

### Ví dụ Decorator:

* thêm log hiển thị
* thêm định dạng
* thêm topping cho coffee

### Tóm gọn:

* Proxy = kiểm soát / đại diện
* Decorator = mở rộng hành vi

---

# 18. Proxy khác Adapter thế nào

## Adapter

Đổi interface để tương thích

## Proxy

Giữ nguyên interface, nhưng chèn một lớp đại diện ở giữa

### Tóm gọn:

* Adapter = đổi cách gọi
* Proxy = giữ nguyên cách gọi, kiểm soát truy cập

---

# 19. Proxy khác Facade thế nào

## Facade

Đơn giản hóa cả một hệ thống nhiều class

## Proxy

Đại diện cho một object cụ thể

### Tóm gọn:

* Facade = cửa vào đơn giản cho subsystem
* Proxy = người đại diện cho object thật

---

# 20. Proxy khác Bridge thế nào

## Bridge

Tách abstraction và implementation để mở rộng độc lập

## Proxy

Đứng giữa client và object thật để kiểm soát truy cập

### Tóm gọn:

* Bridge = tổ chức cấu trúc
* Proxy = kiểm soát sử dụng

---

# 21. Khi nào nên dùng Proxy

Nên dùng khi:

* object thật rất nặng, cần lazy load
* cần kiểm soát quyền truy cập
* cần làm việc với object từ xa
* cần thêm cache, log, monitoring
* muốn client không biết chi tiết đặc biệt của object thật

---

# 22. Khi nào không nên dùng

Không nên dùng khi:

* object rất đơn giản
* không cần kiểm soát gì thêm
* thêm proxy chỉ làm code vòng vo hơn mà không có giá trị rõ ràng

---

# 23. Ví dụ rất thực tế trong Java/Spring

Trong Spring, ý tưởng proxy xuất hiện rất nhiều.

Ví dụ với:

* `@Transactional`
* AOP
* security
* lazy loading

Nhiều khi bạn tưởng mình đang gọi trực tiếp method của service, nhưng thực ra Spring tạo một **proxy object** bọc xung quanh để:

* mở transaction trước
* gọi method thật
* commit/rollback sau

Ví dụ tư duy:

```Java
userService.createUser();
```

Nhìn thì như gọi trực tiếp `userService`,  
nhưng bên dưới có thể là proxy xử lý:

* transaction
* log
* security
* retry

Đây là ứng dụng cực thực tế của Proxy.

---

# 24. Ví dụ mẫu code ngắn gọn dễ nhớ

```Java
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

# 25. Công thức nhớ 1 câu

**Proxy giữ nguyên interface, nhưng đứng giữa client và object thật để kiểm soát việc truy cập.**

---

# 26. Chốt cực ngắn

* Adapter: đổi interface
* Decorator: thêm chức năng
* Facade: đơn giản hóa hệ thống
* Proxy: đại diện và kiểm soát truy cập đến object thật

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

---

# 28. Kết luận

Proxy trong Java là mẫu thiết kế rất hữu ích khi bạn cần một lớp trung gian để:

* trì hoãn khởi tạo object nặng
* kiểm tra quyền truy cập
* đại diện cho object ở xa
* thêm cache, log, transaction, monitoring

Điểm phải nhớ rõ nhất là:

**Proxy không nhằm đổi interface hay thêm tính năng kiểu trang trí, mà nhằm đại diện và kiểm soát việc truy cập đến object thật.**

Bước tiếp theo hợp lý trong nhóm structural patterns là **Composite**, vì nó rất khác Proxy và khá quan trọng.

* * *

**You:**

tiếp tục Composite

* * *

**ChatGPT:**

Composite trong Java là mẫu thiết kế dùng để **biểu diễn cấu trúc cây (tree)**, sao cho client có thể **đối xử với object đơn lẻ và object dạng nhóm theo cùng một cách**.

Nói thật dễ hiểu:

**Composite = gộp nhiều object thành dạng cây, rồi dùng thống nhất như nhau.**

---

# 1. Ý tưởng cốt lõi

Giả sử bạn có hệ thống file:

* File
* Folder

Một `Folder` có thể chứa:

* nhiều `File`
* nhiều `Folder` con

Bạn muốn viết code kiểu:

```Java
item.show();
```

và:

* nếu `item` là `File` thì hiển thị file
* nếu `item` là `Folder` thì hiển thị cả thư mục và các phần tử bên trong

Tức là client không cần quan tâm đó là:

* phần tử đơn lẻ
* hay cả một nhóm phần tử

Đó chính là Composite.

---

# 2. Hình dung đời thường

Ví dụ tổ chức công ty:

* nhân viên lẻ
* phòng ban

Một phòng ban có thể chứa:

* nhân viên
* phòng ban con

Bạn muốn tính lương hoặc in cấu trúc tổ chức bằng một cách chung.

Ví dụ:

```Java
department.showDetails();
```

hoặc:

```Java
employee.showDetails();
```

Dù là một người hay cả phòng ban, cách dùng vẫn giống nhau.

---

# 3. Khi nào cần Composite

Dùng khi:

* dữ liệu có cấu trúc cây
* muốn thao tác thống nhất với phần tử đơn và nhóm phần tử
* trong hệ thống có kiểu “part-whole”  
    tức là “thành phần - tổng thể”

Ví dụ rất hợp:

* file và folder
* menu và menu con
* component giao diện
* tổ chức công ty
* danh mục sản phẩm
* comment và reply comment
* hình vẽ nhóm và hình vẽ đơn

---

# 4. Vấn đề nếu không dùng Composite

Không có Composite, client sẽ phải phân biệt liên tục:

```Java
if (item instanceof File) {
    ...
} else if (item instanceof Folder) {
    ...
}
```

Hoặc:

* xử lý riêng file
* xử lý riêng folder
* rồi đệ quy thủ công khắp nơi

Code sẽ:

* rối hơn
* khó mở rộng
* dễ lặp logic

Composite giúp gom chúng về cùng một interface.

---

# 5. Cấu trúc của Composite

Composite thường có 3 thành phần chính:

## a) Component

Interface hoặc abstract class chung cho cả phần tử đơn và phần tử nhóm

## b) Leaf

Phần tử lá, tức là object đơn lẻ, không chứa con

Ví dụ:

* `File`
* `Employee`

## c) Composite

Phần tử nhóm, có thể chứa nhiều `Component` con

Ví dụ:

* `Folder`
* `Department`

---

# 6. Ví dụ kinh điển: File và Folder

Đây là ví dụ dễ hiểu nhất.

---

## Bước 1: Component

```Java
public interface FileSystemItem {
    void showDetails();
}
```

---

## Bước 2: Leaf

```Java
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

---

## Bước 3: Composite

```Java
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

---

## Bước 4: Dùng

```Java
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

---

# 7. Kết quả tư duy

Khi gọi:

```Java
root.showDetails();
```

nó sẽ:

* in ra folder `Root`
* duyệt các item bên trong
* nếu gặp file thì in file
* nếu gặp folder thì lại tiếp tục duyệt xuống

Đây chính là cấu trúc cây.

---

# 8. Điều hay nhất của Composite

Client không cần biết mình đang cầm:

* `FileItem`
* hay `Folder`

Nó chỉ cần biết đây là:

```Java
FileSystemItem
```

và có thể gọi:

```Java
showDetails()
```

Đó là giá trị lớn nhất của Composite:  
**xử lý thống nhất phần tử đơn và phần tử nhóm**.

---

# 9. Ví dụ thực tế hơn: Employee và Department

---

## Component

```Java
public interface OrganizationComponent {
    void showDetails();
}
```

---

## Leaf: Employee

```Java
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

---

## Composite: Department

```Java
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

---

## Dùng

```Java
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

---

# 10. Vì sao đây là Composite

Vì `Department` có thể chứa:

* `Employee`
* hoặc `Department` khác

Tức là `Composite` chứa các `Component`,  
mà bản thân `Composite` cũng là một `Component`.

Đây là điểm mấu chốt.

---

# 11. Bản chất của Composite

Composite dựa trên ý tưởng:

> Một nhóm object cũng được xem như một object.

Ví dụ:

* một file là một item
* một folder cũng là một item
* một nhân viên là một thành phần
* một phòng ban cũng là một thành phần

Nhờ vậy client có thể dùng cùng interface cho cả hai.

---

# 12. Composite thường đi cùng đệ quy

Vì dữ liệu dạng cây nên Composite thường dùng đệ quy tự nhiên.

Ví dụ trong `showDetails()`:

```Java
for (FileSystemItem item : items) {
    item.showDetails();
}
```

Nếu `item` là:

* file, nó in ra
* folder, nó lại tiếp tục duyệt các con bên trong

Đây chính là đệ quy ẩn trong đa hình.

---

# 13. Lợi ích lớn nhất của Composite

## a) Xử lý thống nhất

Client dùng cùng interface cho leaf và composite.

## b) Dễ mở rộng

Có thể thêm loại leaf/composite mới mà ít ảnh hưởng client.

## c) Phù hợp tự nhiên với cấu trúc cây

Rất hợp cho dữ liệu lồng nhau.

## d) Giảm code `if/else`

Không cần kiểm tra liên tục object là loại gì.

---

# 14. Nhược điểm

## a) Thiết kế hơi khó với người mới

Vì phải nghĩ theo cấu trúc cây và đa hình.

## b) Có thể làm interface quá chung

Đôi lúc có method hợp với composite nhưng không hợp với leaf.

Ví dụ:

* `add()`
* `remove()`

`File` thì đâu có con để add/remove.

## c) Khó ràng buộc chặt kiểu dữ liệu

Vì cả leaf và composite dùng chung một interface.

---

# 15. Vấn đề `add/remove` đặt ở đâu

Đây là câu rất hay trong Composite.

Có 2 cách thiết kế phổ biến.

---

## Cách 1: Đặt `add/remove` trong `Composite` thôi

Ví dụ như `Folder` có `add/remove`, còn `FileItem` thì không.

### Ưu điểm

* rõ ràng
* type-safe hơn

### Nhược điểm

* client đôi khi phải biết object có phải composite không

---

## Cách 2: Đặt `add/remove` trong `Component`

Ví dụ:

```Java
public interface FileSystemItem {
    void showDetails();
    void add(FileSystemItem item);
    void remove(FileSystemItem item);
}
```

Rồi `FileItem` có thể ném exception:

```Java
@Override
public void add(FileSystemItem item) {
    throw new UnsupportedOperationException();
}
```

### Ưu điểm

* giao diện thống nhất hoàn toàn

### Nhược điểm

* leaf phải chứa method không phù hợp

Trong thực tế, cả hai cách đều có thể gặp.

---

# 16. Ví dụ với cách “uniform interface”

## Component

```Java
public interface Graphic {
    void draw();
    void add(Graphic graphic);
    void remove(Graphic graphic);
}
```

## Leaf

```Java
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

## Composite

```Java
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

# 17. Ví dụ rất thực tế: Menu và MenuItem

Trong ứng dụng, menu có thể gồm:

* item thường
* menu con

Ví dụ:

* File
    * New
    * Open
    * Export
* Edit
    * Copy
    * Paste

Đây là Composite cực điển hình.

---

## Component

```Java
public interface MenuComponent {
    void display();
}
```

## Leaf

```Java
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

## Composite

```Java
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

## Dùng

```Java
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

---

# 18. Composite khác Decorator thế nào

Cả hai đều có vẻ “bọc” hoặc “chứa object”, nên dễ nhầm.

## Composite

Mục tiêu:

* biểu diễn quan hệ cây, part-whole
* nhóm nhiều object thành cấu trúc phân cấp

## Decorator

Mục tiêu:

* thêm chức năng cho một object bằng cách bọc nó

### Tóm gọn:

* Composite = cấu trúc cây
* Decorator = mở rộng hành vi

---

# 19. Composite khác Facade thế nào

## Facade

Đơn giản hóa một hệ thống phức tạp bằng một interface gọn hơn

## Composite

Biểu diễn cây đối tượng để xử lý thống nhất phần tử đơn và phần tử nhóm

### Tóm gọn:

* Facade = cửa vào đơn giản
* Composite = cấu trúc phân cấp

---

# 20. Composite khác Proxy thế nào

## Proxy

Đại diện cho object thật để kiểm soát truy cập

## Composite

Nhóm nhiều object thành một object logic lớn hơn

### Tóm gọn:

* Proxy = đại diện
* Composite = cấu trúc nhóm

---

# 21. Composite khác Bridge thế nào

## Bridge

Tách abstraction và implementation

## Composite

Tổ chức object theo dạng cây

### Tóm gọn:

* Bridge = tách 2 chiều thay đổi
* Composite = cây phân cấp

---

# 22. Khi nào nên dùng Composite

Nên dùng khi:

* dữ liệu tự nhiên là cây
* muốn xử lý leaf và group giống nhau
* có cấu trúc lồng nhau nhiều tầng
* cần đệ quy duyệt cấu trúc

Ví dụ:

* thư mục/file
* menu/menu item
* UI component/container
* biểu đồ tổ chức
* scene graph trong game/graphics
* comment/reply

---

# 23. Khi nào không nên dùng

Không nên dùng khi:

* dữ liệu không có cấu trúc cây
* quan hệ cha-con không rõ
* việc dùng chung interface làm model trở nên mơ hồ, khó hiểu hơn lợi ích mang lại

---

# 24. Sai lầm người mới hay gặp

## a) Nhầm Composite với collection bình thường

Composite không chỉ là list chứa object.  
Nó là mô hình part-whole có đa hình thống nhất.

## b) Không tạo interface chung

Khi đó client lại phải phân biệt leaf/composite thủ công.

## c) Quên tính chất đệ quy

Composite rất mạnh vì composite có thể chứa composite khác.

## d) Nhét quá nhiều method vào `Component`

Làm leaf phải implement nhiều method vô nghĩa.

---

# 25. Mẫu code ngắn gọn dễ nhớ

```Java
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

---

# 26. Công thức nhớ 1 câu

**Composite cho phép coi một nhóm object giống như một object đơn lẻ.**

---

# 27. Chốt cực ngắn

* Decorator: bọc để thêm chức năng
* Proxy: đại diện để kiểm soát truy cập
* Facade: che bớt sự phức tạp
* Composite: nhóm nhiều object thành cấu trúc cây và dùng thống nhất

---

# 28. Bảng nhớ nhanh đến hiện tại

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

# 29. Kết luận

Composite trong Java là mẫu thiết kế rất hữu ích khi bạn làm việc với dữ liệu dạng cây và muốn:

* xử lý thống nhất object đơn lẻ và object nhóm
* biểu diễn cấu trúc cha-con rõ ràng
* tận dụng đa hình và đệ quy để code gọn hơn

Điểm cốt lõi cần nhớ là:

**một nhóm object cũng được xem như một object.**

Phần tiếp theo rất hợp lý trong nhóm structural patterns là **Flyweight** hoặc **Chain of Responsibility** nếu bạn muốn chuyển sang behavioral patterns.

* * *

**You:**

tiếp tục Flyweight

* * *

**ChatGPT:**

Flyweight trong Java là mẫu thiết kế dùng để **tiết kiệm bộ nhớ** bằng cách **chia sẻ phần dữ liệu giống nhau giữa nhiều object**.

Nói rất dễ hiểu:

**Flyweight = dùng chung phần giống nhau, không tạo lại vô ích.**

---

# 1. Ý tưởng cốt lõi

Giả sử bạn có game bắn súng với:

* 10.000 viên đạn
* 20.000 cây
* 50.000 ký tự chữ trên màn hình

Nếu mỗi object đều giữ toàn bộ dữ liệu riêng của nó, bộ nhớ sẽ tăng rất nhanh.

Nhưng thực tế nhiều object có phần dữ liệu **giống nhau**.

Ví dụ 10.000 cây thông có thể cùng chung:

* hình ảnh
* màu lá
* texture
* model 3D

Chỉ khác:

* vị trí x, y
* kích thước
* góc xoay

Flyweight nói rằng:

* phần **giống nhau** thì dùng chung
* phần **khác nhau** thì truyền từ bên ngoài khi cần

---

# 2. Hình dung đời thường

Ví dụ một văn bản rất dài có hàng chục nghìn ký tự `a`.

Nếu mỗi chữ `a` là một object chứa đầy đủ:

* ký tự
* font
* size
* style
* hình dạng

thì rất tốn bộ nhớ.

Thay vào đó:

* chỉ cần **một object đại diện cho chữ `a`**
* rồi tái sử dụng nó ở nhiều vị trí khác nhau

Vị trí hiển thị nào thì truyền riêng lúc vẽ.

Đó chính là tư duy Flyweight.

---

# 3. Khi nào cần Flyweight

Dùng khi:

* có **rất nhiều object nhỏ**
* nhiều object có dữ liệu giống nhau
* bộ nhớ trở thành vấn đề
* có thể tách dữ liệu thành:
    * phần dùng chung
    * phần riêng theo từng instance

---

# 4. Hai khái niệm quan trọng nhất

Đây là phần cốt lõi nhất của Flyweight.

## a) Intrinsic State

Là **trạng thái bên trong**, có thể chia sẻ.

Ví dụ:

* loại cây
* màu chuẩn
* hình ảnh
* texture
* ký tự chữ
* font cơ bản

Phần này thường:

* không đổi
* giống nhau giữa nhiều object

---

## b) Extrinsic State

Là **trạng thái bên ngoài**, không chia sẻ.

Ví dụ:

* vị trí x, y
* kích thước
* vận tốc
* góc xoay
* màu tạm thời
* trạng thái ngữ cảnh khi dùng

Phần này thường được:

* truyền vào method khi cần dùng
* không lưu chung trong flyweight

---

# 5. Một câu cực dễ nhớ

**Flyweight = tách cái “giống nhau” ra để dùng chung, còn cái “khác nhau” thì đưa từ ngoài vào.**

---

# 6. Ví dụ rất dễ hiểu: Tree trong game

Giả sử game có rất nhiều cây.

## Nếu không dùng Flyweight

```Java
public class Tree {
    private String name;
    private String color;
    private String texture;
    private int x;
    private int y;

    public Tree(String name, String color, String texture, int x, int y) {
        this.name = name;
        this.color = color;
        this.texture = texture;
        this.x = x;
        this.y = y;
    }
}
```

Nếu có 100.000 cây cùng loại, thì:

* `name`, `color`, `texture` bị lặp lại 100.000 lần

Rất lãng phí.

---

# 7. Dùng Flyweight cho Tree

Ta tách ra:

* **TreeType** = phần dùng chung
* **Tree** = phần riêng của từng cây

---

## Flyweight

```Java
public class TreeType {
    private String name;
    private String color;
    private String texture;

    public TreeType(String name, String color, String texture) {
        this.name = name;
        this.color = color;
        this.texture = texture;
    }

    public void draw(int x, int y) {
        System.out.println("Draw tree type " + name + " at (" + x + ", " + y + ")");
    }
}
```

Ở đây:

* `name`
* `color`
* `texture`

là **intrinsic state**, được chia sẻ.

---

## Context

```Java
public class Tree {
    private int x;
    private int y;
    private TreeType type;

    public Tree(int x, int y, TreeType type) {
        this.x = x;
        this.y = y;
        this.type = type;
    }

    public void draw() {
        type.draw(x, y);
    }
}
```

Ở đây:

* `x`, `y` là **extrinsic state**
* `type` là flyweight dùng chung

---

## Flyweight Factory

```Java
import java.util.HashMap;
import java.util.Map;

public class TreeFactory {
    private static final Map<String, TreeType> treeTypes = new HashMap<>();

    public static TreeType getTreeType(String name, String color, String texture) {
        String key = name + "_" + color + "_" + texture;

        if (!treeTypes.containsKey(key)) {
            treeTypes.put(key, new TreeType(name, color, texture));
        }

        return treeTypes.get(key);
    }
}
```

Factory này đảm bảo:

* cùng một loại cây chỉ tạo **một lần**
* lần sau sẽ lấy lại object cũ

---

## Dùng

```Java
public class Main {
    public static void main(String[] args) {
        Tree tree1 = new Tree(10, 20, TreeFactory.getTreeType("Pine", "Green", "Rough"));
        Tree tree2 = new Tree(30, 40, TreeFactory.getTreeType("Pine", "Green", "Rough"));
        Tree tree3 = new Tree(50, 60, TreeFactory.getTreeType("Oak", "Dark Green", "Smooth"));

        tree1.draw();
        tree2.draw();
        tree3.draw();
    }
}
```

---

# 8. Điều hay ở ví dụ này

`tree1` và `tree2` khác vị trí, nhưng cùng dùng chung một `TreeType`:

```Java
TreeFactory.getTreeType("Pine", "Green", "Rough")
```

Tức là:

* không tạo lại dữ liệu giống nhau
* tiết kiệm bộ nhớ rất nhiều

---

# 9. Vai trò của Flyweight Factory

Factory là phần rất hay gặp trong Flyweight.

Nó có nhiệm vụ:

* kiểm tra xem flyweight đã tồn tại chưa
* nếu có rồi thì trả lại object cũ
* nếu chưa có thì tạo mới rồi lưu lại

Nói đơn giản:  
**Factory là kho lưu trữ các flyweight dùng chung.**

---

# 10. Cấu trúc của Flyweight pattern

Flyweight thường có các phần:

## a) Flyweight

Interface hoặc class chứa trạng thái dùng chung

## b) ConcreteFlyweight

Flyweight cụ thể

## c) FlyweightFactory

Quản lý và tái sử dụng flyweight

## d) Context

Object chứa trạng thái riêng và tham chiếu đến flyweight

---

# 11. Ví dụ kinh điển khác: Character trong text editor

Một trình soạn thảo văn bản có thể có hàng trăm nghìn ký tự.

Mỗi ký tự có phần dùng chung:

* ký tự `'a'`, `'b'`
* font
* style

và phần riêng:

* vị trí dòng/cột
* tọa độ trên màn hình

---

## Flyweight

```Java
public class CharacterStyle {
    private char character;
    private String font;
    private int size;

    public CharacterStyle(char character, String font, int size) {
        this.character = character;
        this.font = font;
        this.size = size;
    }

    public void display(int row, int col) {
        System.out.println("Character '" + character + "' with font " + font + " size " + size
                + " at (" + row + ", " + col + ")");
    }
}
```

---

## Factory

```Java
import java.util.HashMap;
import java.util.Map;

public class CharacterFactory {
    private static final Map<String, CharacterStyle> styles = new HashMap<>();

    public static CharacterStyle getCharacter(char ch, String font, int size) {
        String key = ch + "_" + font + "_" + size;
        if (!styles.containsKey(key)) {
            styles.put(key, new CharacterStyle(ch, font, size));
        }
        return styles.get(key);
    }
}
```

---

## Context

```Java
public class TextCharacter {
    private int row;
    private int col;
    private CharacterStyle style;

    public TextCharacter(int row, int col, CharacterStyle style) {
        this.row = row;
        this.col = col;
        this.style = style;
    }

    public void display() {
        style.display(row, col);
    }
}
```

---

# 12. Vì sao Flyweight hiệu quả

Nếu có 100.000 ký tự nhưng chỉ vài kiểu style lặp đi lặp lại, thì:

* thay vì tạo 100.000 object style
* ta chỉ tạo vài object style rồi dùng chung

Đây là cách tiết kiệm RAM rất mạnh.

---

# 13. Flyweight khác Singleton thế nào

Cặp này khá dễ nhầm ở chỗ “dùng chung object”.

## Singleton

* chỉ có **một object duy nhất** cho cả class

## Flyweight

* có **nhiều object dùng chung**, mỗi object đại diện cho một trạng thái chung nào đó

Ví dụ:

* Singleton: chỉ có 1 `ConfigManager`
* Flyweight: có thể có nhiều `TreeType`, nhưng mỗi loại cây chỉ có 1 object dùng chung

### Tóm gọn:

* Singleton = một instance duy nhất
* Flyweight = nhiều instance được chia sẻ có kiểm soát

---

# 14. Flyweight khác Factory Method thế nào

## Factory Method

Tập trung vào việc tạo object linh hoạt

## Flyweight

Tập trung vào việc **tái sử dụng object đã có** để tiết kiệm bộ nhớ

Flyweight thường dùng factory, nhưng mục tiêu khác.

### Tóm gọn:

* Factory Method = cách tạo
* Flyweight = cách chia sẻ

---

# 15. Flyweight khác Prototype thế nào

## Prototype

Tạo object mới bằng cách sao chép object mẫu

## Flyweight

Không muốn tạo mới quá nhiều, mà muốn **dùng chung object có sẵn**

### Tóm gọn:

* Prototype = nhân bản
* Flyweight = chia sẻ

---

# 16. Flyweight khác Composite thế nào

## Composite

Tổ chức object theo cấu trúc cây

## Flyweight

Tối ưu bộ nhớ bằng cách chia sẻ trạng thái chung

### Tóm gọn:

* Composite = cấu trúc cây
* Flyweight = tiết kiệm bộ nhớ

---

# 17. Khi nào nên dùng Flyweight

Nên dùng khi:

* có số lượng object cực lớn
* nhiều object giống nhau ở một số dữ liệu
* hiệu năng bộ nhớ là vấn đề thật sự
* có thể tách intrinsic và extrinsic state rõ ràng

Ví dụ:

* game objects
* ký tự trong text editor
* icon, sprite, tile
* particle effects
* bản đồ lớn có nhiều ô cùng loại
* cache metadata của object nhỏ

---

# 18. Khi nào không nên dùng

Không nên dùng khi:

* số lượng object không nhiều
* bộ nhớ không phải vấn đề
* rất khó tách state chung và state riêng
* logic chia sẻ làm code phức tạp hơn lợi ích mang lại

---

# 19. Nhược điểm của Flyweight

## a) Code phức tạp hơn

Phải tách state và quản lý factory.

## b) Cần truyền extrinsic state từ bên ngoài

Có thể làm method dài hơn hoặc khó theo dõi hơn.

## c) Nếu tách sai state sẽ gây lỗi logic

Ví dụ lỡ chia sẻ thứ lẽ ra phải riêng.

## d) Có thể không đáng với hệ thống nhỏ

Tối ưu quá sớm thường không cần thiết.

---

# 20. Ưu điểm của Flyweight

## a) Giảm rất mạnh lượng bộ nhớ dùng

Đây là lợi ích lớn nhất.

## b) Tăng hiệu quả khi có nhiều object giống nhau

Đặc biệt trong game, UI, text processing.

## c) Tận dụng cache và tái sử dụng object

Giảm chi phí tạo object lặp lại.

---

# 21. Một ví dụ ngắn cực dễ nhớ

## Không dùng Flyweight

100.000 chiếc quân cờ, mỗi quân cờ đều giữ:

* ảnh quân tốt
* màu trắng
* kiểu vẽ

=> lặp dữ liệu rất nhiều

## Dùng Flyweight

* chỉ có 1 object mô tả “quân tốt trắng”
* mỗi quân trên bàn chỉ giữ:
    * hàng
    * cột
    * tham chiếu tới object chung đó

=> nhẹ hơn rất nhiều

---

# 22. Ví dụ mẫu code ngắn gọn dễ nhớ

```Java
interface Flyweight {
    void operation(int extrinsicState);
}

class ConcreteFlyweight implements Flyweight {
    private String intrinsicState;

    public ConcreteFlyweight(String intrinsicState) {
        this.intrinsicState = intrinsicState;
    }

    @Override
    public void operation(int extrinsicState) {
        System.out.println("Intrinsic: " + intrinsicState + ", Extrinsic: " + extrinsicState);
    }
}
```

```Java
import java.util.HashMap;
import java.util.Map;

class FlyweightFactory {
    private Map<String, Flyweight> flyweights = new HashMap<>();

    public Flyweight getFlyweight(String key) {
        if (!flyweights.containsKey(key)) {
            flyweights.put(key, new ConcreteFlyweight(key));
        }
        return flyweights.get(key);
    }
}
```

```Java
public class Main {
    public static void main(String[] args) {
        FlyweightFactory factory = new FlyweightFactory();

        Flyweight f1 = factory.getFlyweight("A");
        Flyweight f2 = factory.getFlyweight("A");
        Flyweight f3 = factory.getFlyweight("B");

        f1.operation(1);
        f2.operation(2);
        f3.operation(3);

        System.out.println(f1 == f2); // true
    }
}
```

Ở đây:

* `f1` và `f2` là cùng một object
* nhưng dùng với extrinsic state khác nhau

---

# 23. Dấu hiệu nhận biết Flyweight rất nhanh

Hãy tự hỏi:

**“Mình có đang tạo ra quá nhiều object giống nhau không?”**

và:

**“Có phần dữ liệu nào lặp lại giữa chúng để tách ra dùng chung được không?”**

Nếu có, Flyweight rất đáng cân nhắc.

---

# 24. Sai lầm người mới hay gặp

## a) Không phân biệt intrinsic và extrinsic state

Đây là lỗi quan trọng nhất.

## b) Cố dùng Flyweight khi object ít

Làm code phức tạp vô ích.

## c) Nghĩ Flyweight chỉ là cache thông thường

Không hẳn. Nó là mẫu thiết kế chia sẻ trạng thái chung giữa nhiều object logic.

## d) Chia sẻ nhầm dữ liệu mutable

Nếu phần dùng chung bị thay đổi ngoài ý muốn, có thể ảnh hưởng hàng loạt object.

---

# 25. Công thức nhớ 1 câu

**Flyweight chia sẻ phần dữ liệu giống nhau giữa nhiều object để tiết kiệm bộ nhớ.**

---

# 26. Chốt cực ngắn

* Singleton: một object duy nhất
* Prototype: sao chép object
* Flyweight: dùng chung object giống nhau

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

---

# 28. Kết luận

Flyweight trong Java là mẫu thiết kế rất hữu ích khi bạn có số lượng object cực lớn và nhiều object trong số đó lặp lại cùng một phần dữ liệu. Nó giúp:

* giảm RAM
* giảm chi phí tạo object
* tối ưu hệ thống lớn

Điểm quan trọng nhất cần nhớ là:

**tách state thành phần dùng chung và phần riêng.**

Nếu học tiếp, bước rất hợp lý là sang nhóm **Behavioral Patterns**, bắt đầu với **Chain of Responsibility** hoặc **Observer**.

* * *

**You:**

tiếp tục Observer

* * *

**ChatGPT:**

Observer trong Java là mẫu thiết kế dùng để tạo quan hệ **một-nhiều** giữa các object.

Nói rất dễ hiểu:

* có **1 object chính** thay đổi trạng thái
* có **nhiều object khác** đang “theo dõi” nó
* khi object chính thay đổi, tất cả object theo dõi sẽ được **thông báo tự động**

Nói ngắn gọn:

**Observer = cơ chế đăng ký theo dõi và nhận thông báo khi có thay đổi.**

---

# 1. Hình dung đời thường

Ví dụ bạn theo dõi một kênh YouTube.

* Kênh YouTube là **Subject**
* Người đăng ký kênh là **Observers**

Khi kênh đăng video mới:

* tất cả người đăng ký sẽ nhận thông báo

Họ không cần đi kiểm tra thủ công từng phút.

Đó chính là tư duy của Observer.

---

# 2. Ý tưởng cốt lõi

Observer pattern có 2 phía:

## a) Subject

Object trung tâm, giữ danh sách người theo dõi

## b) Observer

Những object đăng ký nhận thông báo

Quy trình:

* Observer đăng ký với Subject
* Subject thay đổi trạng thái
* Subject gọi notify
* mọi Observer được cập nhật

---

# 3. Khi nào cần Observer

Dùng khi:

* một object thay đổi và nhiều object khác cần biết
* muốn cơ chế event / notification
* muốn giảm phụ thuộc chặt giữa bên phát sự kiện và bên nhận
* nhiều nơi cần phản ứng với cùng một thay đổi

Ví dụ rất hợp:

* hệ thống thông báo
* UI event
* giá cổ phiếu thay đổi
* chat app
* trạng thái đơn hàng
* nút bấm trong giao diện
* model thay đổi và view tự cập nhật

---

# 4. Vấn đề nếu không dùng Observer

Không dùng Observer, object chính có thể phải gọi trực tiếp từng đối tượng:

```Java
emailService.send();
smsService.send();
appNotificationService.send();
```

Vấn đề:

* object chính biết quá nhiều về các bên nhận
* thêm bên nhận mới phải sửa code cũ
* coupling cao

Observer giúp tách ra:

* Subject chỉ biết nó có danh sách observer
* không cần biết chi tiết từng observer làm gì

---

# 5. Cấu trúc của Observer

Observer pattern thường có:

## a) Subject interface

Khai báo:

* đăng ký observer
* hủy đăng ký
* gửi thông báo

## b) ConcreteSubject

Subject thật sự, giữ trạng thái và danh sách observer

## c) Observer interface

Khai báo method `update()`

## d) ConcreteObserver

Các observer cụ thể, phản ứng khi có thay đổi

---

# 6. Ví dụ cơ bản nhất: Channel và Subscriber

---

## Bước 1: Observer

```Java
public interface Observer {
    void update(String videoTitle);
}
```

---

## Bước 2: Subject

```Java
public interface Subject {
    void subscribe(Observer observer);
    void unsubscribe(Observer observer);
    void notifyObservers();
}
```

---

## Bước 3: ConcreteSubject

```Java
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

---

## Bước 4: ConcreteObserver

```Java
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

---

## Bước 5: Dùng

```Java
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

---

# 7. Kết quả

```Java
Channel uploaded: Observer Pattern in Java
Cat received notification: New video - Observer Pattern in Java
Tom received notification: New video - Observer Pattern in Java
```

---

# 8. Điều hay ở ví dụ này

`YouTubeChannel` không cần biết:

* subscriber là ai cụ thể
* họ xử lý thông báo kiểu gì

Nó chỉ biết:

* có danh sách `Observer`
* gọi `update()` cho từng người

Đó là điểm mạnh của Observer:  
**giảm phụ thuộc giữa bên phát và bên nhận.**

---

# 9. Một cách hiểu rất quan trọng

Observer là kiểu:

**publish-subscribe đơn giản trong cùng tiến trình**

Tức là:

* có bên phát thông tin
* có bên đăng ký nhận thông tin
* khi có thay đổi thì phát thông báo

Đây là nền tảng của rất nhiều cơ chế event.

---

# 10. Ví dụ thực tế hơn: Giá cổ phiếu

Giả sử có một mã cổ phiếu.

Khi giá thay đổi:

* app điện thoại cần cập nhật
* bảng điện tử cần cập nhật
* bot cảnh báo cần cập nhật

---

## Observer

```Java
public interface StockObserver {
    void update(double price);
}
```

## Subject

```Java
public interface StockSubject {
    void registerObserver(StockObserver observer);
    void removeObserver(StockObserver observer);
    void notifyObservers();
}
```

## ConcreteSubject

```Java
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

## ConcreteObservers

```Java
public class MobileAppDisplay implements StockObserver {
    @Override
    public void update(double price) {
        System.out.println("Mobile app updated: " + price);
    }
}
```

```Java
public class AlertSystem implements StockObserver {
    @Override
    public void update(double price) {
        if (price > 100) {
            System.out.println("Alert: price is above 100!");
        }
    }
}
```

## Dùng

```Java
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

---

# 11. Push model và Pull model

Đây là phần khá quan trọng.

Có 2 cách phổ biến để subject cập nhật observer.

---

## a) Push model

Subject gửi dữ liệu cần thiết trực tiếp cho observer

Ví dụ:

```Java
void update(String videoTitle)
```

Hoặc:

```Java
void update(double price)
```

### Ưu điểm

* đơn giản
* observer nhận ngay dữ liệu cần dùng

### Nhược điểm

* subject phải quyết định gửi gì
* đôi khi gửi thừa dữ liệu

---

## b) Pull model

Subject chỉ báo “tôi thay đổi rồi”, còn observer tự lấy dữ liệu

Ví dụ:

```Java
void update()
```

Rồi trong observer:

```Java
subject.getPrice();
```

### Ưu điểm

* linh hoạt hơn
* observer tự quyết định cần lấy gì

### Nhược điểm

* observer cần giữ tham chiếu đến subject
* có thể phải gọi thêm method để lấy dữ liệu

---

# 12. Ví dụ Pull model

## Observer

```Java
public interface Observer {
    void update();
}
```

## Subject

```Java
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

## Observer cụ thể

```Java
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

---

# 13. Observer khác gì với gọi method trực tiếp

Không dùng Observer:

* subject biết rõ email service, sms service, push service...

Dùng Observer:

* subject chỉ biết interface `Observer`

Điều này giúp:

* dễ thêm observer mới
* ít sửa code subject
* dễ mở rộng hơn

---

# 14. Ưu điểm của Observer

## a) Loose coupling

Subject không phụ thuộc chặt vào observer cụ thể.

## b) Dễ mở rộng

Muốn thêm observer mới chỉ cần implement interface `Observer`.

## c) Hỗ trợ event-driven programming

Rất phù hợp với UI, notification, message flow.

## d) Một thay đổi, nhiều phản ứng

Rất tự nhiên cho hệ thống phát sự kiện.

---

# 15. Nhược điểm của Observer

## a) Khó theo dõi luồng chương trình hơn

Một thay đổi có thể kéo theo rất nhiều observer chạy.

## b) Nếu có quá nhiều observer thì có thể ảnh hưởng hiệu năng

Nhất là notify liên tục.

## c) Dễ gây memory leak nếu không unsubscribe đúng cách

Subject giữ tham chiếu đến observer.

## d) Có thể tạo vòng lặp cập nhật

Ví dụ observer cập nhật ngược lại subject.

---

# 16. Khi nào nên dùng Observer

Nên dùng khi:

* có quan hệ một-nhiều
* cần thông báo thay đổi tự động
* muốn event-driven
* có nhiều màn hình, module, service cùng phản ứng với một sự kiện

Ví dụ:

* MVC: model thay đổi thì view cập nhật
* đơn hàng đổi trạng thái thì email, SMS, log cùng chạy
* chat room có nhiều user theo dõi
* hệ thống sensor / monitoring

---

# 17. Khi nào không nên dùng

Không nên dùng khi:

* chỉ có một nơi cần phản ứng
* luồng xử lý rất đơn giản
* việc thêm subscribe/unsubscribe làm code rối hơn lợi ích đạt được

---

# 18. Observer khác Publisher-Subscriber thế nào

Hai khái niệm này gần nhau nhưng không hoàn toàn giống.

## Observer

Thường là:

* trong cùng process
* subject giữ trực tiếp danh sách observer
* gọi method trực tiếp

## Pub-Sub

Thường là:

* qua message broker / event bus
* publisher không biết subscriber
* subscriber cũng không cần biết publisher cụ thể

Ví dụ:

* Kafka
* RabbitMQ
* Redis Pub/Sub

### Tóm gọn:

* Observer = publish-subscribe kiểu trực tiếp, đơn giản
* Pub-Sub = tách rời hơn, quy mô lớn hơn

---

# 19. Observer khác Mediator thế nào

## Observer

Một subject phát thay đổi cho nhiều observer.

## Mediator

Một mediator đứng giữa điều phối giao tiếp giữa nhiều object.

### Tóm gọn:

* Observer = thông báo thay đổi
* Mediator = trung tâm điều phối tương tác

---

# 20. Observer khác Chain of Responsibility thế nào

## Observer

Một sự kiện có thể đến **nhiều người nhận**

## Chain of Responsibility

Một request đi qua **chuỗi handler**, thường đến một handler phù hợp

### Tóm gọn:

* Observer = broadcast
* Chain = chuyền dọc theo chuỗi

---

# 21. Observer trong Java thực tế

Java cũ từng có:

* `java.util.Observer`
* `java.util.Observable`

Nhưng cặp này đã bị xem là không còn phù hợp và bị deprecate từ lâu.

Trong Java hiện đại, người ta thường:

* tự viết interface observer/subject
* hoặc dùng framework/event bus
* hoặc dùng reactive programming

Ví dụ trong GUI:

* Swing listener
* JavaFX property listener

Đều mang tinh thần Observer.

---

# 22. Ví dụ rất thực tế: Order status

Giả sử đơn hàng đổi trạng thái sang `SHIPPED`.

Nhiều thứ cần phản ứng:

* gửi email
* gửi SMS
* ghi log
* cập nhật dashboard

Dùng Observer sẽ rất hợp.

## Observer

```Java
public interface OrderObserver {
    void update(String status);
}
```

## Subject

```Java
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

## Observers

```Java
public class EmailNotifier implements OrderObserver {
    @Override
    public void update(String status) {
        System.out.println("Send email: order status = " + status);
    }
}
```

```Java
public class SmsNotifier implements OrderObserver {
    @Override
    public void update(String status) {
        System.out.println("Send SMS: order status = " + status);
    }
}
```

```Java
public class AuditLogger implements OrderObserver {
    @Override
    public void update(String status) {
        System.out.println("Log status change: " + status);
    }
}
```

## Dùng

```Java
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

---

# 23. Sai lầm người mới hay gặp

## a) Quên unsubscribe

Có thể giữ observer không còn dùng nữa.

## b) Subject biết quá nhiều về observer cụ thể

Làm mất ý nghĩa loose coupling.

## c) Notify quá nhiều lần không cần thiết

Gây lãng phí tài nguyên.

## d) Để observer cập nhật ngược lại subject bừa bãi

Có thể gây vòng lặp.

---

# 24. Mẫu code ngắn gọn dễ nhớ

```Java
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

# 25. Công thức nhớ 1 câu

**Observer cho phép nhiều object tự động nhận thông báo khi một object khác thay đổi.**

---

# 26. Chốt cực ngắn

* Facade: đơn giản hóa hệ thống
* Proxy: kiểm soát truy cập
* Composite: cấu trúc cây
* Observer: đăng ký theo dõi và nhận thông báo khi có thay đổi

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

---

# 28. Kết luận

Observer trong Java là mẫu thiết kế rất quan trọng vì nó xuất hiện ở rất nhiều nơi:

* event handling
* notification system
* UI
* MVC/MVVM
* monitoring
* domain events

Điểm cốt lõi cần nhớ là:

**một object thay đổi, nhiều object khác được thông báo tự động mà không bị phụ thuộc chặt vào nhau.**

Bước tiếp theo rất hợp lý là **Strategy**, vì nó cũng cực phổ biến và rất hay bị đem ra so với Observer trong một số hệ thống.

* * *

**You:**

tiếp tục Strategy

* * *

**ChatGPT:**

Strategy trong Java là mẫu thiết kế dùng để **đóng gói nhiều cách xử lý khác nhau** thành các class riêng, rồi cho phép **thay đổi cách xử lý đó linh hoạt khi chạy chương trình**.

Nói rất dễ hiểu:

**Strategy = tách “cách làm” ra thành từng chiến lược riêng.**

---

# 1. Ý tưởng cốt lõi

Giả sử bạn có một ứng dụng thanh toán, và người dùng có thể trả bằng:

* thẻ tín dụng
* PayPal
* chuyển khoản

Nếu viết hết vào một class:

```Java
if (paymentType.equals("CARD")) {
    ...
} else if (paymentType.equals("PAYPAL")) {
    ...
} else if (paymentType.equals("BANK")) {
    ...
}
```

thì code sẽ:

* dài
* khó mở rộng
* dễ rối khi thêm cách thanh toán mới

Strategy nói rằng:

* mỗi cách thanh toán là một **strategy**
* class chính chỉ cần gọi strategy hiện tại
* muốn đổi cách xử lý thì chỉ cần thay strategy

---

# 2. Hình dung đời thường

Ví dụ bạn đi từ nhà đến công ty.

Có nhiều cách đi:

* xe máy
* ô tô
* xe buýt
* đi bộ

Mục tiêu vẫn là:

* đến công ty

Nhưng **chiến lược thực hiện** khác nhau.

Trong ví dụ này:

* mục tiêu = “di chuyển”
* strategy = “đi bằng gì”

Bạn có thể đổi chiến lược tùy tình huống:

* trời mưa đi ô tô
* kẹt xe đi xe máy
* muốn tiết kiệm đi xe buýt

Đó chính là Strategy.

---

# 3. Khi nào cần Strategy

Dùng khi:

* có nhiều cách khác nhau để làm cùng một việc
* muốn tránh `if/else` hoặc `switch` dài
* muốn thay đổi hành vi lúc runtime
* muốn tách từng thuật toán/hành vi ra riêng cho sạch code

Ví dụ rất hợp:

* thanh toán
* sắp xếp
* nén file
* tìm đường
* xác thực
* tính thuế
* format dữ liệu
* discount / pricing rules

---

# 4. Cấu trúc của Strategy

Strategy thường có 3 phần chính:

## a) Strategy

Interface chung cho các thuật toán

## b) ConcreteStrategy

Các cách cài đặt cụ thể

## c) Context

Class sử dụng strategy

---

# 5. Ví dụ cơ bản nhất: Payment

---

## Bước 1: Strategy

```Java
public interface PaymentStrategy {
    void pay(int amount);
}
```

---

## Bước 2: Concrete Strategies

### Thanh toán bằng thẻ

```Java
public class CreditCardPayment implements PaymentStrategy {
    private String cardNumber;

    public CreditCardPayment(String cardNumber) {
        this.cardNumber = cardNumber;
    }

    @Override
    public void pay(int amount) {
        System.out.println("Paid " + amount + " using Credit Card: " + cardNumber);
    }
}
```

### Thanh toán bằng PayPal

```Java
public class PayPalPayment implements PaymentStrategy {
    private String email;

    public PayPalPayment(String email) {
        this.email = email;
    }

    @Override
    public void pay(int amount) {
        System.out.println("Paid " + amount + " using PayPal: " + email);
    }
}
```

---

## Bước 3: Context

```Java
public class ShoppingCart {
    private PaymentStrategy paymentStrategy;

    public void setPaymentStrategy(PaymentStrategy paymentStrategy) {
        this.paymentStrategy = paymentStrategy;
    }

    public void checkout(int amount) {
        if (paymentStrategy == null) {
            throw new IllegalStateException("Payment strategy is not set");
        }
        paymentStrategy.pay(amount);
    }
}
```

---

## Bước 4: Dùng

```Java
public class Main {
    public static void main(String[] args) {
        ShoppingCart cart = new ShoppingCart();

        cart.setPaymentStrategy(new CreditCardPayment("1234-5678"));
        cart.checkout(100);

        cart.setPaymentStrategy(new PayPalPayment("cat@gmail.com"));
        cart.checkout(200);
    }
}
```

---

# 6. Điều hay ở ví dụ này

`ShoppingCart` không cần biết chi tiết:

* xử lý thẻ thế nào
* xử lý PayPal thế nào

Nó chỉ biết:

```Java
paymentStrategy.pay(amount);
```

Nghĩa là:

* logic thanh toán được tách ra ngoài
* cart chỉ dùng strategy hiện tại

---

# 7. Bản chất của Strategy

Strategy giúp bạn trả lời câu hỏi:

**“Cùng một việc này, có nhiều cách làm khác nhau. Làm sao để thay đổi cách làm đó mà không sửa code chính?”**

Câu trả lời là:

* đóng gói mỗi cách làm thành một strategy riêng
* context dùng strategy thông qua interface

---

# 8. Vấn đề nếu không dùng Strategy

Ví dụ không dùng Strategy:

```Java
public class PaymentService {
    public void pay(String type, int amount) {
        if (type.equals("CARD")) {
            System.out.println("Pay by card: " + amount);
        } else if (type.equals("PAYPAL")) {
            System.out.println("Pay by PayPal: " + amount);
        } else if (type.equals("BANK")) {
            System.out.println("Pay by bank transfer: " + amount);
        }
    }
}
```

Vấn đề:

* thêm loại mới phải sửa class cũ
* class này ôm quá nhiều logic
* dễ vi phạm Open/Closed Principle

Strategy giải quyết bằng cách đẩy từng cách xử lý ra class riêng.

---

# 9. Ví dụ rất thực tế: Discount

Giả sử bạn có nhiều cách giảm giá:

* không giảm
* giảm theo phần trăm
* giảm số tiền cố định

---

## Strategy

```Java
public interface DiscountStrategy {
    double applyDiscount(double price);
}
```

---

## Concrete Strategies

```Java
public class NoDiscount implements DiscountStrategy {
    @Override
    public double applyDiscount(double price) {
        return price;
    }
}
```

```Java
public class PercentageDiscount implements DiscountStrategy {
    private double percent;

    public PercentageDiscount(double percent) {
        this.percent = percent;
    }

    @Override
    public double applyDiscount(double price) {
        return price - (price * percent / 100);
    }
}
```

```Java
public class FixedDiscount implements DiscountStrategy {
    private double amount;

    public FixedDiscount(double amount) {
        this.amount = amount;
    }

    @Override
    public double applyDiscount(double price) {
        return price - amount;
    }
}
```

---

## Context

```Java
public class PriceCalculator {
    private DiscountStrategy discountStrategy;

    public PriceCalculator(DiscountStrategy discountStrategy) {
        this.discountStrategy = discountStrategy;
    }

    public double calculate(double price) {
        return discountStrategy.applyDiscount(price);
    }
}
```

---

## Dùng

```Java
public class Main {
    public static void main(String[] args) {
        PriceCalculator calc1 = new PriceCalculator(new NoDiscount());
        System.out.println(calc1.calculate(1000));

        PriceCalculator calc2 = new PriceCalculator(new PercentageDiscount(10));
        System.out.println(calc2.calculate(1000));

        PriceCalculator calc3 = new PriceCalculator(new FixedDiscount(200));
        System.out.println(calc3.calculate(1000));
    }
}
```

---

# 10. Lợi ích lớn nhất của Strategy

## a) Thay đổi hành vi dễ dàng

Bạn có thể đổi strategy lúc chạy.

## b) Tránh `if/else` dài

Mỗi thuật toán là một class riêng.

## c) Dễ mở rộng

Muốn thêm cách xử lý mới chỉ cần thêm strategy mới.

## d) Mỗi class đơn giản hơn

Context không cần ôm toàn bộ logic.

## e) Tuân theo Open/Closed Principle

Mở để mở rộng, hạn chế sửa code cũ.

---

# 11. Nhược điểm

## a) Số lượng class tăng

Mỗi thuật toán là một class.

## b) Client phải biết chọn strategy nào

Tức là nơi dùng phải có logic lựa chọn chiến lược.

## c) Có thể hơi quá tay với bài toán nhỏ

Nếu chỉ có 1-2 cách đơn giản, có thể chưa cần Strategy.

---

# 12. Strategy khác Template Method thế nào

Đây là cặp rất hay bị nhầm.

## Strategy

* dùng **composition**
* thay đổi toàn bộ cách làm bằng cách thay object strategy

## Template Method

* dùng **inheritance**
* class cha định nghĩa khung xử lý, class con override từng bước

### Tóm gọn:

* Strategy = thay “bộ não” bằng object khác
* Template Method = giữ khung chung, thay một vài bước qua kế thừa

---

# 13. Strategy khác State thế nào

Hai mẫu này nhìn rất giống nhau về mặt code.

## Strategy

Mục tiêu:

* chọn **một cách làm** phù hợp

Ví dụ:

* thanh toán kiểu gì
* sắp xếp kiểu gì
* nén kiểu gì

## State

Mục tiêu:

* object thay đổi hành vi theo **trạng thái bên trong**

Ví dụ:

* đơn hàng: NEW, PAID, SHIPPED
* máy bán hàng: có tiền, hết hàng, đang xử lý

### Tóm gọn:

* Strategy = chọn thuật toán
* State = hành vi phụ thuộc trạng thái

---

# 14. Strategy khác Observer thế nào

## Observer

* một object thay đổi
* nhiều object khác được thông báo

## Strategy

* một object muốn làm việc gì đó
* nó dùng một thuật toán/hành vi cụ thể

### Tóm gọn:

* Observer = thông báo sự kiện
* Strategy = chọn cách xử lý

---

# 15. Strategy khác Command thế nào

## Strategy

Đóng gói **thuật toán / cách làm**

## Command

Đóng gói **một yêu cầu / hành động**

Ví dụ:

* Strategy: “sắp xếp theo quicksort hay mergesort”
* Command: “nhấn nút Save thì thực hiện lệnh lưu file”

---

# 16. Ví dụ rất thực tế: Sort strategy

Giả sử bạn có thể chọn nhiều cách sắp xếp.

## Strategy

```Java
public interface SortStrategy {
    void sort(int[] array);
}
```

## Concrete Strategies

```Java
import java.util.Arrays;

public class BubbleSortStrategy implements SortStrategy {
    @Override
    public void sort(int[] array) {
        System.out.println("Sorting using Bubble Sort");
        Arrays.sort(array); // demo cho gọn
    }
}
```

```Java
import java.util.Arrays;

public class QuickSortStrategy implements SortStrategy {
    @Override
    public void sort(int[] array) {
        System.out.println("Sorting using Quick Sort");
        Arrays.sort(array); // demo cho gọn
    }
}
```

## Context

```Java
public class Sorter {
    private SortStrategy strategy;

    public Sorter(SortStrategy strategy) {
        this.strategy = strategy;
    }

    public void setStrategy(SortStrategy strategy) {
        this.strategy = strategy;
    }

    public void sortArray(int[] array) {
        strategy.sort(array);
    }
}
```

## Dùng

```Java
public class Main {
    public static void main(String[] args) {
        Sorter sorter = new Sorter(new BubbleSortStrategy());
        sorter.sortArray(new int[]{5, 2, 9, 1});

        sorter.setStrategy(new QuickSortStrategy());
        sorter.sortArray(new int[]{8, 3, 7, 4});
    }
}
```

---

# 17. Strategy trong Java hiện đại

Trong Java 8+, Strategy còn dễ viết hơn nhờ lambda, nếu interface chỉ có một method.

Ví dụ:

```Java
public interface PaymentStrategy {
    void pay(int amount);
}
```

Ta có thể viết:

```Java
PaymentStrategy card = amount -> System.out.println("Pay by card: " + amount);
PaymentStrategy paypal = amount -> System.out.println("Pay by PayPal: " + amount);
```

Dùng:

```Java
card.pay(100);
paypal.pay(200);
```

Điều này làm Strategy rất tự nhiên trong Java hiện đại.

---

# 18. Ví dụ lambda dễ hiểu

```Java
public class Main {
    public static void main(String[] args) {
        PaymentStrategy cardStrategy = amount ->
                System.out.println("Paid " + amount + " using card");

        PaymentStrategy paypalStrategy = amount ->
                System.out.println("Paid " + amount + " using PayPal");

        ShoppingCart cart = new ShoppingCart();

        cart.setPaymentStrategy(cardStrategy);
        cart.checkout(300);

        cart.setPaymentStrategy(paypalStrategy);
        cart.checkout(500);
    }
}
```

---

# 19. Khi nào nên dùng Strategy

Nên dùng khi:

* có nhiều biến thể của cùng một hành vi
* muốn đổi hành vi lúc runtime
* muốn tránh `if/else` lớn
* muốn tách thuật toán ra khỏi context

Ví dụ:

* thanh toán
* định giá
* route planning
* search algorithm
* compression
* filter/sort behavior
* validation rules

---

# 20. Khi nào không nên dùng

Không nên dùng khi:

* chỉ có một cách xử lý duy nhất
* khác biệt giữa các cách quá nhỏ
* việc tạo quá nhiều strategy làm code rườm rà hơn lợi ích đạt được

---

# 21. Dấu hiệu nhận biết Strategy rất nhanh

Hãy tự hỏi:

**“Có phải cùng một việc này có nhiều cách làm khác nhau, và mình muốn đổi qua lại giữa chúng không?”**

Nếu có, Strategy là ứng viên rất mạnh.

---

# 22. Sai lầm người mới hay gặp

## a) Nhầm Strategy với State

Code giống nhau, nhưng mục đích khác nhau.

## b) Dồn logic chọn strategy vào context quá nhiều

Làm context lại phình to.

## c) Tạo strategy cho bài toán quá nhỏ

Gây over-engineering.

## d) Strategy giữ quá nhiều state không cần thiết

Làm nó bớt “gọn” như một thuật toán có thể thay thế.

---

# 23. Mẫu code ngắn gọn dễ nhớ

```Java
interface Strategy {
    void execute();
}

class ConcreteStrategyA implements Strategy {
    @Override
    public void execute() {
        System.out.println("Execute strategy A");
    }
}

class ConcreteStrategyB implements Strategy {
    @Override
    public void execute() {
        System.out.println("Execute strategy B");
    }
}

class Context {
    private Strategy strategy;

    public Context(Strategy strategy) {
        this.strategy = strategy;
    }

    public void setStrategy(Strategy strategy) {
        this.strategy = strategy;
    }

    public void doWork() {
        strategy.execute();
    }
}

public class Main {
    public static void main(String[] args) {
        Context context = new Context(new ConcreteStrategyA());
        context.doWork();

        context.setStrategy(new ConcreteStrategyB());
        context.doWork();
    }
}
```

---

# 24. Công thức nhớ 1 câu

**Strategy tách nhiều cách xử lý khác nhau thành các class riêng, rồi cho phép thay đổi chúng linh hoạt.**

---

# 25. Chốt cực ngắn

* Observer: một thay đổi, nhiều nơi được báo
* Strategy: một việc, nhiều cách làm
* State: một object, nhiều trạng thái hành vi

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

---

# 27. Kết luận

Strategy trong Java là một mẫu thiết kế rất phổ biến và rất thực dụng. Nó đặc biệt hữu ích khi bạn có nhiều cách khác nhau để xử lý cùng một bài toán và muốn:

* thay đổi linh hoạt
* mở rộng dễ
* giảm `if/else`
* tách logic cho sạch

Điểm cốt lõi cần nhớ là:

**đừng nhét mọi cách làm vào một class; hãy tách từng cách làm thành strategy riêng và cho context dùng chúng qua interface.**

Bước tiếp theo rất hợp lý là **State**, vì nó cực dễ nhầm với Strategy và học liền mạch nhất.

* * *

**You:**

tiếp tục State

* * *

**ChatGPT:**

State trong Java là mẫu thiết kế dùng để **cho object thay đổi hành vi khi trạng thái bên trong của nó thay đổi**.

Nói rất dễ hiểu:

**State = cùng một object, nhưng ở trạng thái khác nhau thì hành xử khác nhau.**

---

# 1. Ý tưởng cốt lõi

Giả sử bạn có một máy bán hàng.

Máy có thể ở các trạng thái như:

* chưa có tiền
* đã có tiền
* đang giao hàng
* hết hàng

Khi người dùng bấm nút `selectProduct()`:

* nếu **chưa có tiền** → báo lỗi
* nếu **đã có tiền** → cho chọn hàng
* nếu **hết hàng** → báo hết hàng

Tức là:

* **cùng một method**
* nhưng **hành vi khác nhau tùy trạng thái**

Đó chính là State.

---

# 2. Hình dung đời thường

Ví dụ bạn có một chiếc đèn giao thông.

Nó có các trạng thái:

* đỏ
* vàng
* xanh

Cùng một sự kiện “đến chu kỳ tiếp theo”, nhưng kết quả khác nhau tùy trạng thái hiện tại:

* đỏ → xanh
* xanh → vàng
* vàng → đỏ

Đèn giao thông là một object.  
Nhưng hành vi của nó phụ thuộc vào state hiện tại.

---

# 3. Khi nào cần State

Dùng khi:

* object có nhiều trạng thái rõ ràng
* hành vi thay đổi mạnh theo trạng thái
* code đang đầy `if/else` hoặc `switch` dựa trên state
* state có thể chuyển đổi qua lại theo quy tắc

Ví dụ rất hợp:

* đơn hàng
* máy bán hàng
* media player
* tài khoản người dùng
* document workflow
* game character state
* TCP connection
* traffic light

---

# 4. Vấn đề nếu không dùng State

Không dùng State, code thường kiểu này:

```Java
public class Order {
    private String status;

    public void next() {
        if (status.equals("NEW")) {
            System.out.println("Move to PAID");
            status = "PAID";
        } else if (status.equals("PAID")) {
            System.out.println("Move to SHIPPED");
            status = "SHIPPED";
        } else if (status.equals("SHIPPED")) {
            System.out.println("Move to DELIVERED");
            status = "DELIVERED";
        } else {
            System.out.println("No next state");
        }
    }
}
```

Vấn đề:

* nhiều `if/else`
* thêm trạng thái mới phải sửa code cũ
* logic chuyển trạng thái và hành vi bị dồn vào một chỗ
* class phình to, khó bảo trì

State pattern giúp tách từng trạng thái ra thành class riêng.

---

# 5. Cấu trúc của State

State pattern thường có 3 phần chính:

## a) State

Interface chung cho các trạng thái

## b) ConcreteState

Các trạng thái cụ thể

## c) Context

Object chính, giữ state hiện tại và ủy quyền hành vi cho state đó

---

# 6. Ví dụ cơ bản nhất: Traffic Light

---

## Bước 1: State

```Java
public interface TrafficLightState {
    void next(TrafficLight context);
    String getColor();
}
```

---

## Bước 2: Concrete States

### Red

```Java
public class RedState implements TrafficLightState {
    @Override
    public void next(TrafficLight context) {
        System.out.println("Red -> Green");
        context.setState(new GreenState());
    }

    @Override
    public String getColor() {
        return "Red";
    }
}
```

### Green

```Java
public class GreenState implements TrafficLightState {
    @Override
    public void next(TrafficLight context) {
        System.out.println("Green -> Yellow");
        context.setState(new YellowState());
    }

    @Override
    public String getColor() {
        return "Green";
    }
}
```

### Yellow

```Java
public class YellowState implements TrafficLightState {
    @Override
    public void next(TrafficLight context) {
        System.out.println("Yellow -> Red");
        context.setState(new RedState());
    }

    @Override
    public String getColor() {
        return "Yellow";
    }
}
```

---

## Bước 3: Context

```Java
public class TrafficLight {
    private TrafficLightState state;

    public TrafficLight() {
        this.state = new RedState();
    }

    public void setState(TrafficLightState state) {
        this.state = state;
    }

    public void change() {
        state.next(this);
    }

    public void show() {
        System.out.println("Current color: " + state.getColor());
    }
}
```

---

## Bước 4: Dùng

```Java
public class Main {
    public static void main(String[] args) {
        TrafficLight light = new TrafficLight();

        light.show();
        light.change();

        light.show();
        light.change();

        light.show();
        light.change();

        light.show();
    }
}
```

---

# 7. Điều gì đang xảy ra

`TrafficLight` không tự viết `if state == RED`, `if state == GREEN`...

Nó chỉ gọi:

```Java
state.next(this);
```

Mỗi state tự biết:

* nó làm gì
* state tiếp theo là gì

Đây là tinh thần của State:  
**đẩy logic hành vi và chuyển trạng thái vào từng state cụ thể.**

---

# 8. Điểm quan trọng nhất của State

Một object ở trạng thái khác nhau thì:

* method giống nhau
* nhưng kết quả khác nhau

Ví dụ cùng là `pressPlay()` trên media player:

* nếu đang `Stopped` → phát nhạc
* nếu đang `Playing` → tạm dừng
* nếu đang `Paused` → tiếp tục phát

---

# 9. Ví dụ thực tế hơn: Order State

Đây là ví dụ rất hay trong backend.

Đơn hàng có thể ở các trạng thái:

* `NEW`
* `PAID`
* `SHIPPED`
* `DELIVERED`
* `CANCELLED`

Mỗi trạng thái sẽ quyết định:

* có cho thanh toán không
* có cho gửi hàng không
* có cho hủy không

---

## State

```Java
public interface OrderState {
    void pay(Order context);
    void ship(Order context);
    void cancel(Order context);
    String getStatus();
}
```

---

## ConcreteState: NewOrderState

```Java
public class NewOrderState implements OrderState {
    @Override
    public void pay(Order context) {
        System.out.println("Payment successful. Order moves to PAID");
        context.setState(new PaidOrderState());
    }

    @Override
    public void ship(Order context) {
        System.out.println("Cannot ship. Order is not paid yet");
    }

    @Override
    public void cancel(Order context) {
        System.out.println("Order cancelled");
        context.setState(new CancelledOrderState());
    }

    @Override
    public String getStatus() {
        return "NEW";
    }
}
```

---

## ConcreteState: PaidOrderState

```Java
public class PaidOrderState implements OrderState {
    @Override
    public void pay(Order context) {
        System.out.println("Order already paid");
    }

    @Override
    public void ship(Order context) {
        System.out.println("Order shipped");
        context.setState(new ShippedOrderState());
    }

    @Override
    public void cancel(Order context) {
        System.out.println("Order cancelled after payment");
        context.setState(new CancelledOrderState());
    }

    @Override
    public String getStatus() {
        return "PAID";
    }
}
```

---

## ConcreteState: ShippedOrderState

```Java
public class ShippedOrderState implements OrderState {
    @Override
    public void pay(Order context) {
        System.out.println("Order already shipped, cannot pay");
    }

    @Override
    public void ship(Order context) {
        System.out.println("Order already shipped");
    }

    @Override
    public void cancel(Order context) {
        System.out.println("Cannot cancel shipped order");
    }

    @Override
    public String getStatus() {
        return "SHIPPED";
    }
}
```

---

## ConcreteState: CancelledOrderState

```Java
public class CancelledOrderState implements OrderState {
    @Override
    public void pay(Order context) {
        System.out.println("Cancelled order cannot be paid");
    }

    @Override
    public void ship(Order context) {
        System.out.println("Cancelled order cannot be shipped");
    }

    @Override
    public void cancel(Order context) {
        System.out.println("Order already cancelled");
    }

    @Override
    public String getStatus() {
        return "CANCELLED";
    }
}
```

---

## Context

```Java
public class Order {
    private OrderState state;

    public Order() {
        this.state = new NewOrderState();
    }

    public void setState(OrderState state) {
        this.state = state;
    }

    public void pay() {
        state.pay(this);
    }

    public void ship() {
        state.ship(this);
    }

    public void cancel() {
        state.cancel(this);
    }

    public void showStatus() {
        System.out.println("Current status: " + state.getStatus());
    }
}
```

---

## Dùng

```Java
public class Main {
    public static void main(String[] args) {
        Order order = new Order();

        order.showStatus();
        order.ship();

        order.pay();
        order.showStatus();

        order.ship();
        order.showStatus();

        order.cancel();
    }
}
```

---

# 10. Điều hay ở ví dụ này

`Order` không cần viết:

* `if state == NEW`
* `if state == PAID`
* `if state == SHIPPED`

Nó chỉ ủy quyền:

```Java
state.pay(this);
state.ship(this);
state.cancel(this);
```

Từng state chịu trách nhiệm cho hành vi hợp lệ của nó.

---

# 11. State khác Strategy thế nào

Đây là cặp dễ nhầm nhất.

Về cấu trúc code, chúng rất giống nhau:

* đều có interface
* đều có các class cụ thể
* đều có context giữ một object hành vi

Nhưng mục đích khác nhau.

---

## Strategy

Mục tiêu:

* chọn **một cách làm**

Ví dụ:

* thanh toán bằng thẻ hay PayPal
* sắp xếp bằng quicksort hay mergesort

Context thường không tự đổi strategy trừ khi client đổi.

---

## State

Mục tiêu:

* object thay đổi hành vi theo **trạng thái nội bộ**

Ví dụ:

* order từ NEW sang PAID
* traffic light từ RED sang GREEN

Context hoặc state có thể **tự chuyển state**.

---

## Cách nhớ rất ngắn

* **Strategy** = “chọn cách làm”
* **State** = “đang ở trạng thái nào thì cư xử theo kiểu đó”

---

# 12. Ví dụ phân biệt nhanh

## Strategy

Bạn chọn:

* đi xe máy
* đi ô tô
* đi xe buýt

Đây là lựa chọn cách làm.

## State

Bạn là:

* đang ngủ
* đang làm việc
* đang nghỉ

Cùng một người, nhưng hành vi tùy trạng thái.

---

# 13. State khác if/else như thế nào

Bạn vẫn có thể làm bằng `if/else`, nhưng State có lợi khi:

* số trạng thái nhiều
* mỗi trạng thái có nhiều hành vi
* logic chuyển trạng thái phức tạp
* muốn mở rộng thêm state mới

Lúc đó State giúp:

* tách logic rõ ràng
* tránh một class khổng lồ đầy điều kiện

---

# 14. Lợi ích của State

## a) Loại bỏ `if/else` hoặc `switch` phức tạp

Mỗi state là một class riêng.

## b) Dễ mở rộng

Thêm state mới ít ảnh hưởng code cũ hơn.

## c) Mã rõ ràng hơn

Logic của từng trạng thái nằm đúng chỗ của nó.

## d) Hành vi và chuyển trạng thái đi cùng nhau

Rất tự nhiên.

---

# 15. Nhược điểm

## a) Tăng số lượng class

Mỗi state thường là một class.

## b) Có thể hơi nặng với bài toán nhỏ

Nếu chỉ có 2 trạng thái đơn giản, `if/else` có thể đủ.

## c) Luồng chuyển trạng thái có thể khó theo dõi nếu quá nhiều state

Nhất là khi state chuyển qua lại phức tạp.

---

# 16. Khi nào nên dùng State

Nên dùng khi:

* object có nhiều trạng thái rõ ràng
* hành vi thay đổi theo trạng thái
* transition giữa các state là phần quan trọng của bài toán
* code hiện tại đang đầy điều kiện theo state

Ví dụ:

* workflow đơn hàng
* trạng thái ticket
* media player
* TCP connection
* workflow document
* game AI state
* vending machine

---

# 17. Khi nào không nên dùng

Không nên dùng khi:

* chỉ có 1-2 trạng thái đơn giản
* logic cực nhỏ
* việc tạo nhiều class làm code dài hơn giá trị mang lại

---

# 18. Ví dụ rất thực tế: Media Player

Trình phát nhạc có thể ở:

* Stopped
* Playing
* Paused

Cùng method `pressPlay()` nhưng:

* `Stopped` → bắt đầu phát
* `Playing` → tạm dừng
* `Paused` → tiếp tục phát

Đây là bài toán State điển hình.

---

## State

```Java
public interface PlayerState {
    void pressPlay(MediaPlayer player);
    String getName();
}
```

## PlayingState

```Java
public class PlayingState implements PlayerState {
    @Override
    public void pressPlay(MediaPlayer player) {
        System.out.println("Pause music");
        player.setState(new PausedState());
    }

    @Override
    public String getName() {
        return "PLAYING";
    }
}
```

## PausedState

```Java
public class PausedState implements PlayerState {
    @Override
    public void pressPlay(MediaPlayer player) {
        System.out.println("Resume music");
        player.setState(new PlayingState());
    }

    @Override
    public String getName() {
        return "PAUSED";
    }
}
```

## StoppedState

```Java
public class StoppedState implements PlayerState {
    @Override
    public void pressPlay(MediaPlayer player) {
        System.out.println("Start music");
        player.setState(new PlayingState());
    }

    @Override
    public String getName() {
        return "STOPPED";
    }
}
```

## Context

```Java
public class MediaPlayer {
    private PlayerState state = new StoppedState();

    public void setState(PlayerState state) {
        this.state = state;
    }

    public void pressPlay() {
        state.pressPlay(this);
    }

    public void showState() {
        System.out.println("Current state: " + state.getName());
    }
}
```

---

# 19. State có thể tự chuyển trạng thái

Điểm rất đặc trưng của State là:

```Java
context.setState(new AnotherState());
```

Tức là state hiện tại có thể quyết định:

* sau hành động này thì context nên chuyển sang state nào

Đây là điều Strategy thường không nhấn mạnh.

---

# 20. Có nên dùng Singleton cho state không?

Nhiều state là stateless, ví dụ:

* `RedState`
* `GreenState`
* `PausedState`

Nếu state không chứa dữ liệu riêng, bạn có thể tái sử dụng một instance duy nhất cho mỗi state để tiết kiệm object.

Ví dụ ý tưởng:

```Java
public class RedState implements TrafficLightState {
    public static final RedState INSTANCE = new RedState();

    private RedState() {}
}
```

Đây là tối ưu thêm, không bắt buộc cho người mới học.

---

# 21. Sai lầm người mới hay gặp

## a) Nhầm State với Strategy

Nhớ rằng State gắn với **trạng thái nội bộ** và **transition**.

## b) Vẫn nhét nhiều `if/else` vào context

Như vậy mất ý nghĩa của pattern.

## c) Để state biết quá ít hoặc quá nhiều

State nên chứa logic thuộc về trạng thái đó, nhưng không nên ôm mọi thứ linh tinh.

## d) Chuyển state bừa bãi

Dẫn đến luồng workflow khó hiểu.

---

# 22. Mẫu code ngắn gọn dễ nhớ

```Java
interface State {
    void handle(Context context);
}

class StateA implements State {
    @Override
    public void handle(Context context) {
        System.out.println("Handling in State A");
        context.setState(new StateB());
    }
}

class StateB implements State {
    @Override
    public void handle(Context context) {
        System.out.println("Handling in State B");
        context.setState(new StateA());
    }
}

class Context {
    private State state;

    public Context(State state) {
        this.state = state;
    }

    public void setState(State state) {
        this.state = state;
    }

    public void request() {
        state.handle(this);
    }
}

public class Main {
    public static void main(String[] args) {
        Context context = new Context(new StateA());

        context.request();
        context.request();
        context.request();
    }
}
```

---

# 23. Công thức nhớ 1 câu

**State cho phép một object thay đổi hành vi khi trạng thái bên trong của nó thay đổi.**

---

# 24. Chốt cực ngắn

* Strategy: một việc, nhiều cách làm
* State: một object, nhiều trạng thái hành vi
* Observer: một thay đổi, nhiều nơi được báo

---

# 25. Bảng nhớ nhanh đến hiện tại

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

---

# 26. Kết luận

State trong Java rất hữu ích khi object của bạn có nhiều trạng thái và hành vi thay đổi theo từng trạng thái đó. Nó giúp:

* code sạch hơn
* tách logic theo state rõ ràng
* dễ mở rộng
* tránh `if/else` rối rắm

Điểm cốt lõi phải nhớ là:

**trạng thái không chỉ là dữ liệu; trạng thái còn quyết định cách object hành xử.**

Bước tiếp theo hợp lý nhất là **Template Method** hoặc **Command**. Nếu học liền mạch thì **Template Method** rất dễ so với Strategy và State.

* * *

**You:**

Template Method

* * *

**ChatGPT:**

Template Method trong Java là mẫu thiết kế dùng để **định nghĩa sẵn bộ khung của một quy trình**, nhưng cho phép class con **tùy biến một vài bước bên trong quy trình đó**.

Nói thật dễ hiểu:

**Template Method = giữ nguyên “khung làm việc”, chỉ thay đổi một số bước cụ thể.**

---

# 1. Ý tưởng cốt lõi

Giả sử bạn có quy trình pha đồ uống:

* đun nước
* cho nguyên liệu vào
* rót ra cốc
* thêm topping

Quy trình chung luôn gần giống nhau, nhưng chi tiết từng bước khác nhau:

* pha trà thì cho trà
* pha cà phê thì cho cà phê

Ta không muốn mỗi loại đồ uống tự viết lại toàn bộ quy trình từ đầu.

Template Method giải quyết bằng cách:

* class cha viết sẵn **khung quy trình**
* class con chỉ override những bước cần khác

---

# 2. Hình dung đời thường

Ví dụ quy trình đi thi:

* đến phòng thi
* nhận đề
* làm bài
* nộp bài
* ra về

Ai cũng theo cùng một khung này.

Nhưng phần **làm bài** thì khác:

* người làm Toán làm kiểu khác
* người làm Văn làm kiểu khác

Tức là:

* khung chung giữ nguyên
* chi tiết ở một số bước có thể thay đổi

Đó chính là Template Method.

---

# 3. Khi nào cần Template Method

Dùng khi:

* có nhiều class có **quy trình giống nhau**
* chỉ khác nhau ở một vài bước
* muốn tránh lặp code
* muốn kiểm soát thứ tự thực hiện các bước

Ví dụ rất hợp:

* xử lý file
* quy trình thanh toán
* quy trình build report
* quy trình nấu đồ uống
* import/export dữ liệu
* workflow xử lý request

---

# 4. Bản chất của Template Method

Template Method thường nằm trong **abstract class**.

Class cha sẽ có:

* một method tổng thể, ví dụ `process()`
* method này gọi các bước con theo đúng thứ tự
* một số bước đã có sẵn
* một số bước để abstract cho class con tự cài đặt

Tức là:

* **cha giữ khung**
* **con điền chi tiết**

---

# 5. Cấu trúc của Template Method

Template Method pattern thường có:

## a) AbstractClass

Chứa:

* template method
* các bước chung
* các bước abstract hoặc hook

## b) ConcreteClass

Kế thừa class cha và cài đặt các bước còn thiếu

---

# 6. Ví dụ kinh điển: Beverage

Đây là ví dụ dễ hiểu nhất.

---

## Bước 1: Abstract class

```Java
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

```Java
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

```Java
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

```Java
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

```Java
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

# 7. Điều gì đang xảy ra

Khi gọi:

```Java
tea.prepareRecipe();
```

thì method này nằm ở class cha `Beverage`, nhưng khi tới bước:

```Java
brew();
addCondiments();
```

nó sẽ gọi version của class con `Tea`.

Đây là sự kết hợp của:

* kế thừa
* đa hình
* khung quy trình cố định

---

# 8. Điểm “ăn tiền” của Template Method

Class cha kiểm soát được:

* thứ tự các bước
* bước nào luôn phải có
* bước nào cho phép tùy biến

Class con chỉ tập trung vào:

* chi tiết từng bước riêng

Tức là:

* tránh lặp code
* vẫn giữ được tính mở rộng

---

# 9. Ví dụ thực tế hơn: Xử lý file

Giả sử mọi loại file đều có quy trình:

* mở file
* đọc dữ liệu
* xử lý dữ liệu
* đóng file

Khung này giống nhau, nhưng cách xử lý khác nhau.

---

## Abstract class

```Java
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

---

## Concrete class - CSV

```Java
public class CsvFileProcessor extends FileProcessor {
    @Override
    protected void processContent() {
        System.out.println("Processing CSV content");
    }
}
```

---

## Concrete class - JSON

```Java
public class JsonFileProcessor extends FileProcessor {
    @Override
    protected void processContent() {
        System.out.println("Processing JSON content");
    }
}
```

---

## Dùng

```Java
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

```Java
protected boolean customerWantsCondiments() {
    return true;
}
```

Rồi template method dùng nó:

```Java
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

* có thêm topping hay không

---

## Ví dụ đầy đủ với hook

```Java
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

```Java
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

# 11. Các loại method thường có trong Template Method

Trong abstract class thường sẽ có 3 kiểu method:

## a) Concrete method

Class cha viết sẵn đầy đủ

Ví dụ:

```Java
protected void boilWater() { ... }
```

## b) Abstract method

Bắt buộc class con phải cài đặt

Ví dụ:

```Java
protected abstract void brew();
```

## c) Hook method

Có cài đặt mặc định, class con có thể override

Ví dụ:

```Java
protected boolean customerWantsCondiments() {
    return true;
}
```

---

# 12. Template Method khác Strategy thế nào

Đây là cặp rất dễ nhầm.

## Template Method

* dùng **inheritance**
* class cha giữ khung xử lý
* class con override một số bước

## Strategy

* dùng **composition**
* hành vi được tách ra thành object riêng
* có thể thay đổi strategy lúc runtime

### Cách nhớ nhanh:

* **Template Method** = “khung cố định, thay vài bước”
* **Strategy** = “đổi cả cách làm bằng object khác”

---

# 13. Ví dụ phân biệt cực nhanh

## Template Method

Ví dụ nấu mì:

* đun nước
* cho mì vào
* chờ chín
* cho gia vị

Khung luôn thế, chỉ vài bước khác nhau.

## Strategy

Ví dụ chọn cách thanh toán:

* thẻ
* PayPal
* chuyển khoản

Tức là chọn **một cách làm** khác hẳn.

---

# 14. Template Method khác State thế nào

## State

Một object thay đổi hành vi theo trạng thái nội bộ.

## Template Method

Quy trình cố định, class con chỉ thay đổi vài bước.

### Tóm gọn:

* State = phụ thuộc trạng thái
* Template Method = phụ thuộc loại subclass

---

# 15. Template Method khác Factory Method thế nào

Hai mẫu này cũng hay đi chung.

## Factory Method

Tập trung vào **tạo object**

## Template Method

Tập trung vào **quy trình xử lý**

Tuy nhiên, Factory Method đôi khi được dùng bên trong Template Method.

Ví dụ:

* template method định nghĩa quy trình
* một bước trong đó gọi factory method để tạo object phù hợp

---

# 16. Lợi ích của Template Method

## a) Tránh lặp code

Phần chung viết một lần ở class cha.

## b) Giữ được cấu trúc quy trình nhất quán

Class con không làm sai thứ tự bước.

## c) Dễ mở rộng

Thêm class con mới để xử lý biến thể mới.

## d) Áp dụng tốt nguyên tắc Hollywood

“Đừng gọi chúng tôi, chúng tôi sẽ gọi bạn.”

Nghĩa là:

* class con không tự quyết định toàn bộ luồng
* class cha gọi ngược xuống các bước của class con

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

* có quy trình chung rõ ràng
* nhiều class chia sẻ gần như cùng luồng xử lý
* chỉ khác một vài bước
* muốn ép mọi biến thể đi theo cùng khung

Ví dụ:

* workflow xử lý file
* xuất báo cáo
* kiểm thử tự động
* quy trình build
* nấu đồ uống
* import/export dữ liệu

---

# 19. Khi nào không nên dùng

Không nên dùng khi:

* các biến thể khác nhau quá nhiều, không có khung chung rõ
* muốn thay đổi hành vi linh hoạt lúc runtime
* dùng kế thừa làm code cứng và khó thay đổi

Lúc đó Strategy thường hợp hơn.

---

# 20. Ví dụ thực tế hơn: Data Parser

Giả sử bạn có quy trình parse dữ liệu:

* load dữ liệu
* validate
* parse nội dung
* save kết quả

Khung giống nhau, nhưng parse CSV và parse XML khác nhau.

## Abstract class

```Java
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

```Java
public class CsvParser extends DataParser {
    @Override
    protected void parseContent() {
        System.out.println("Parsing CSV content");
    }
}
```

## XML parser

```Java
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

```Java
public final void process()
```

Lý do:

* không cho class con override toàn bộ method này
* giữ nguyên khung xử lý
* tránh class con phá vỡ logic tổng thể

Không bắt buộc lúc nào cũng phải `final`, nhưng thường rất hợp lý.

---

# 22. Sai lầm người mới hay gặp

## a) Nhầm Template Method với Strategy

Nhớ:

* Template Method dùng kế thừa
* Strategy dùng composition

## b) Để class cha ôm quá nhiều chi tiết

Làm class cha trở nên cồng kềnh.

## c) Tạo khung quá cứng

Class con khó mở rộng hợp lý.

## d) Override cả những method lẽ ra không nên override

Nếu cần, hãy dùng `final` cho template method.

---

# 23. Mẫu code ngắn gọn dễ nhớ

```Java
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

# 24. Công thức nhớ 1 câu

**Template Method định nghĩa sẵn khung của một thuật toán, còn class con chỉ thay đổi một vài bước bên trong khung đó.**

---

# 25. Chốt cực ngắn

* Strategy: một việc, nhiều cách làm
* State: một object, nhiều trạng thái hành vi
* Template Method: một quy trình chung, nhiều biến thể ở vài bước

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

* tái sử dụng code chung
* giữ quy trình nhất quán
* dễ mở rộng bằng subclass
* giảm lặp logic

Điểm cốt lõi cần nhớ là:

**class cha giữ khung, class con điền chi tiết.**

Bước tiếp theo hợp lý nhất sau Template Method là **Command**, vì đây là một mẫu behavioral rất phổ biến và khác khá rõ với những mẫu bạn vừa học.

* * *

**You:**

Command

* * *

**ChatGPT:**

Command trong Java là mẫu thiết kế dùng để **đóng gói một yêu cầu/hành động thành một object**.

Nói rất dễ hiểu:

**Command = biến “việc cần làm” thành một object.**

Nhờ vậy, bạn có thể:

* truyền hành động đi chỗ khác
* lưu lại hành động
* xếp hàng hành động
* undo/redo
* gán hành động cho nút bấm
* tách nơi phát lệnh khỏi nơi thực hiện lệnh

---

# 1. Ý tưởng cốt lõi

Giả sử bạn có một cái remote.

Khi bấm nút:

* nút 1 bật đèn
* nút 2 tắt đèn
* nút 3 bật quạt

Nếu code thẳng trong nút bấm, nút sẽ phải biết rất rõ:

* gọi object nào
* gọi method nào
* truyền tham số gì

Command pattern nói rằng:

* mỗi hành động là một object riêng
* nút bấm chỉ cần gọi:

```Java
command.execute();
```

Nó không cần biết bên dưới là:

* bật đèn
* tắt đèn
* mở nhạc
* lưu file

---

# 2. Hình dung đời thường

Ví dụ bạn đi ăn ở nhà hàng.

Có các vai trò:

* **khách hàng** gọi món
* **nhân viên phục vụ** nhận order
* **bếp** thực hiện nấu món

Trong đó:

* tờ order chính là **Command**
* khách không vào bếp nấu
* phục vụ không tự nấu
* phục vụ chỉ cầm “lệnh” đưa cho bếp

Đây là cách rất đúng chất Command:

* người ra lệnh
* lệnh
* người thực hiện

---

# 3. Khi nào cần Command

Dùng khi:

* muốn tách nơi gọi lệnh và nơi thực hiện lệnh
* muốn gán hành động linh hoạt cho button/menu/job
* muốn hỗ trợ undo/redo
* muốn queue các tác vụ
* muốn log lịch sử hành động
* muốn biến hành động thành dữ liệu có thể truyền đi/lưu lại

Ví dụ rất hợp:

* nút bấm UI
* menu action
* remote control
* editor command
* transaction
* job queue
* task scheduler

---

# 4. Các thành phần chính của Command

Command pattern thường có 4 phần:

## a) Command

Interface chung cho mọi lệnh

Ví dụ:

```Java
void execute();
```

---

## b) ConcreteCommand

Các lệnh cụ thể

Ví dụ:

* `LightOnCommand`
* `LightOffCommand`
* `SaveFileCommand`

---

## c) Receiver

Object thật sự biết cách làm việc

Ví dụ:

* `Light`
* `TextEditor`
* `MusicPlayer`

---

## d) Invoker

Nơi kích hoạt command

Ví dụ:

* button
* remote control
* menu item

---

# 5. Ví dụ cơ bản nhất: Remote điều khiển đèn

---

## Bước 1: Command

```Java
public interface Command {
    void execute();
}
```

---

## Bước 2: Receiver

```Java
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

```Java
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

```Java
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

```Java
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

```Java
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

---

# 6. Điều gì đang xảy ra

`RemoteControl` không biết gì về:

* `Light`
* `turnOn()`
* `turnOff()`

Nó chỉ biết:

```Java
command.execute();
```

Đó là điểm mạnh rất lớn của Command:  
**invoker không phụ thuộc trực tiếp vào logic thực thi.**

---

# 7. Bản chất của Command

Command giúp bạn trả lời câu hỏi:

**“Làm sao để coi một hành động cũng như một object?”**

Khi hành động là object, bạn có thể:

* truyền nó vào constructor
* lưu vào list
* cho vào queue
* gắn với button
* undo lại
* log nó

Đây là điều rất mạnh.

---

# 8. Vấn đề nếu không dùng Command

Không dùng Command, nút bấm có thể viết kiểu này:

```Java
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

* `RemoteControl` bị gắn chặt vào `Light`
* nếu muốn điều khiển quạt, loa, TV thì phải sửa class
* khó tái sử dụng
* khó mở rộng

Command giúp remote chỉ làm việc với interface `Command`.

---

# 9. Ví dụ thực tế hơn: Text Editor

Giả sử editor có các hành động:

* copy
* paste
* cut

Ta không muốn menu hoặc toolbar biết chi tiết editor làm gì.

---

## Command

```Java
public interface EditorCommand {
    void execute();
}
```

---

## Receiver

```Java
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

```Java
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

```Java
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

```Java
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

```Java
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

```Java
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

---

# 10. Điều hay ở ví dụ này

`Button` không cần biết:

* đang copy, paste hay cut
* editor là gì
* method nào được gọi

Nó chỉ biết:

```Java
command.execute();
```

Điều này làm UI rất linh hoạt.

---

# 11. Command khác Strategy thế nào

Cặp này khá dễ nhầm vì đều có interface và class cụ thể.

## Strategy

Đóng gói **một cách làm / thuật toán**

Ví dụ:

* thanh toán bằng thẻ hay PayPal
* sắp xếp kiểu quicksort hay mergesort

## Command

Đóng gói **một yêu cầu / hành động**

Ví dụ:

* bật đèn
* lưu file
* undo thao tác

### Tóm gọn:

* Strategy = “chọn cách làm”
* Command = “đóng gói việc cần làm”

---

# 12. Command khác Observer thế nào

## Observer

Một object thay đổi, nhiều object khác được báo

## Command

Một hành động được đóng gói và gọi khi cần

### Tóm gọn:

* Observer = thông báo sự kiện
* Command = biểu diễn hành động

---

# 13. Command khác State thế nào

## State

Object thay đổi hành vi theo trạng thái bên trong

## Command

Đóng gói hành động để thực thi

### Tóm gọn:

* State = object đang ở trạng thái gì
* Command = object cần làm hành động gì

---

# 14. Command khác Template Method thế nào

## Template Method

Định nghĩa khung của quy trình

## Command

Đóng gói một hành động riêng lẻ

Ví dụ:

* Template Method: khung xử lý import file
* Command: lệnh “import file này”

---

# 15. Command rất mạnh ở đâu

Command mạnh nhất khi bạn cần:

* lịch sử lệnh
* undo/redo
* macro command
* queue command
* delayed execution

Đây là những thứ if/else hay gọi method trực tiếp làm rất kém.

---

# 16. Undo trong Command

Đây là một ứng dụng rất nổi tiếng.

Ta mở rộng interface:

```Java
public interface Command {
    void execute();
    void undo();
}
```

Ví dụ bật/tắt đèn:

```Java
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

```Java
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

```Java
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

```Java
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

---

# 17. Macro Command là gì

Macro Command là một command chứa nhiều command con.

Ví dụ:

* “Good night mode” có thể gồm:
    * tắt đèn
    * tắt TV
    * khóa cửa
    * bật báo thức

Ta gom tất cả thành một command duy nhất.

---

## Interface

```Java
public interface Command {
    void execute();
}
```

## MacroCommand

```Java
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

```Java
Command goodNight = new MacroCommand(List.of(
    new LightOffCommand(light),
    new TvOffCommand(tv),
    new LockDoorCommand(door)
));
```

Chỉ cần:

```Java
goodNight.execute();
```

---

# 18. Queue Command

Vì command là object, bạn có thể cho vào queue:

```Java
Queue<Command> queue = new LinkedList<>();
queue.add(new LightOnCommand(light));
queue.add(new LightOffCommand(light));
```

Rồi xử lý sau:

```Java
while (!queue.isEmpty()) {
    queue.poll().execute();
}
```

Điều này rất hữu ích cho:

* job queue
* task scheduling
* batch processing

---

# 19. Logging / Audit

Vì command là object, bạn có thể:

* log lệnh nào đã chạy
* ai chạy
* lúc nào chạy
* replay lại nếu cần

Ví dụ:

* editor action history
* nghiệp vụ tài chính
* transaction log

Đây là lợi ích thực tế rất lớn.

---

# 20. Ví dụ thực tế backend: Order command

Giả sử hệ thống cần các hành động:

* tạo đơn hàng
* hủy đơn hàng
* xác nhận đơn hàng

---

## Receiver

```Java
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

```Java
public interface OrderCommand {
    void execute();
}
```

---

## Concrete Commands

```Java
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

```Java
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

```Java
public class OrderJobRunner {
    public void run(OrderCommand command) {
        command.execute();
    }
}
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

```Java
@FunctionalInterface
public interface Command {
    void execute();
}
```

Dùng:

```Java
Command sayHello = () -> System.out.println("Hello");
sayHello.execute();
```

Hoặc:

```Java
Button button = new Button(() -> System.out.println("Save file"));
```

Đây là Command theo phong cách Java 8+.

---

# 24. Khi nào nên dùng Command

Nên dùng khi:

* muốn biến action thành object
* cần undo/redo
* cần macro
* cần queue task
* cần log history
* muốn gán hành động cho nút/menu linh hoạt

Ví dụ:

* editor
* UI
* workflow engine
* batch job
* automation system
* remote control

---

# 25. Khi nào không nên dùng

Không nên dùng khi:

* hành động rất đơn giản
* không cần history, undo, queue, macro
* tạo quá nhiều class làm code nặng hơn giá trị mang lại

---

# 26. Sai lầm người mới hay gặp

## a) Nhầm Command với Strategy

Nhớ:

* Strategy = cách làm
* Command = việc cần làm

## b) Dồn quá nhiều logic vào invoker

Invoker chỉ nên kích hoạt command.

## c) Receiver bị lẫn vào invoker

Làm mất ý nghĩa tách biệt.

## d) Tạo command quá nhỏ cho bài toán cực đơn giản

Dễ bị over-engineering.

---

# 27. Mẫu code ngắn gọn dễ nhớ

```Java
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

---

# 28. Công thức nhớ 1 câu

**Command đóng gói một hành động/yêu cầu thành object để có thể truyền, lưu, gọi lại, undo hoặc queue nó.**

---

# 29. Chốt cực ngắn

* Strategy: chọn cách làm
* State: hành vi theo trạng thái
* Template Method: khung quy trình cố định
* Command: biến hành động thành object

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

* tách nơi gọi lệnh khỏi nơi thực thi
* gán hành động linh hoạt cho UI hoặc hệ thống
* hỗ trợ undo/redo
* queue và log các tác vụ
* gom nhiều lệnh thành macro

Điểm cốt lõi cần nhớ là:

**thay vì gọi hành động trực tiếp, hãy đóng gói hành động đó thành một object.**

Bước tiếp theo hợp lý là **Chain of Responsibility**, vì nó cũng là behavioral pattern rất phổ biến và khác rõ với Command.

* * *

**You:**

Chain of Responsibility

* * *

**ChatGPT:**

Chain of Responsibility trong Java là mẫu thiết kế dùng để **chuyển một yêu cầu qua một chuỗi các đối tượng xử lý**, và **mỗi đối tượng trong chuỗi sẽ quyết định**:

* tự xử lý yêu cầu
* hoặc chuyển tiếp cho đối tượng tiếp theo

Nói thật dễ hiểu:

**Chain of Responsibility = chuyền request qua nhiều “trạm”, ai xử lý được thì xử lý.**

---

# 1. Ý tưởng cốt lõi

Giả sử bạn gửi một yêu cầu hỗ trợ trong công ty.

Yêu cầu đó có thể đi qua:

* nhân viên support level 1
* support level 2
* quản lý
* kỹ thuật viên cao cấp

Mỗi người sẽ xem:

* việc này mình xử lý được không?
* nếu được thì xử lý
* nếu không thì chuyển cho người tiếp theo

Đó chính là Chain of Responsibility.

---

# 2. Hình dung đời thường

Ví dụ bạn xin nghỉ phép.

Đơn có thể đi qua:

* team lead
* manager
* director

Tùy số ngày nghỉ:

* nghỉ 1 ngày: team lead duyệt được
* nghỉ 3 ngày: manager duyệt
* nghỉ 10 ngày: director duyệt

Bạn không cần biết chính xác ai sẽ duyệt.  
Bạn chỉ nộp đơn vào hệ thống, rồi nó đi qua chuỗi xử lý.

Đây là tinh thần của pattern này.

---

# 3. Khi nào cần Chain of Responsibility

Dùng khi:

* có nhiều đối tượng có thể xử lý cùng một loại request
* không muốn code gọi gắn chặt vào một handler cụ thể
* muốn truyền request qua nhiều bước xử lý
* muốn dễ thêm, bớt, đổi thứ tự các bước xử lý

Ví dụ rất hợp:

* phê duyệt đơn từ
* middleware xử lý request
* logger theo cấp độ
* validation pipeline
* authentication/authorization chain
* support escalation
* filter request/response

---

# 4. Vấn đề nếu không dùng Chain of Responsibility

Không dùng pattern này, code thường kiểu:

```Java
if (days <= 1) {
    teamLead.approve(request);
} else if (days <= 5) {
    manager.approve(request);
} else {
    director.approve(request);
}
```

Vấn đề:

* nơi gọi phải biết toàn bộ logic phân quyền
* thêm cấp duyệt mới phải sửa code cũ
* logic dễ dồn cục vào một chỗ
* coupling cao

Chain of Responsibility giúp tách từng bước xử lý thành từng handler riêng.

---

# 5. Cấu trúc của Chain of Responsibility

Pattern này thường có:

## a) Handler

Interface hoặc abstract class chung cho các handler

## b) ConcreteHandler

Các handler cụ thể

## c) Client

Gửi request vào đầu chuỗi

---

# 6. Ý tưởng hoạt động

Một handler thường có:

* tham chiếu đến handler tiếp theo
* method xử lý request

Kiểu như:

```Java
if (mình xử lý được) {
    xử lý;
} else if (next != null) {
    next.handle(request);
}
```

Đây là cốt lõi của cả pattern.

---

# 7. Ví dụ cơ bản nhất: Approval Request

---

## Bước 1: Request

```Java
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

---

## Bước 2: Handler

```Java
public abstract class Approver {
    protected Approver nextApprover;

    public void setNextApprover(Approver nextApprover) {
        this.nextApprover = nextApprover;
    }

    public abstract void approve(LeaveRequest request);
}
```

---

## Bước 3: ConcreteHandlers

### TeamLead

```Java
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

### Manager

```Java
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

### Director

```Java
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

---

## Bước 4: Dùng

```Java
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

---

# 8. Điều gì đang xảy ra

Khi gọi:

```Java
teamLead.approve(request2);
```

thì:

* `TeamLead` xem có xử lý được không
* nếu không được, chuyển cho `Manager`
* `Manager` xem có xử lý được không
* nếu được, xử lý luôn

Client chỉ cần gửi request vào đầu chuỗi.

Client không cần biết:

* ai sẽ xử lý cuối cùng
* phải gọi ai tiếp theo

---

# 9. Đây là điểm mạnh nhất của Chain of Responsibility

Client **không gắn chặt** với handler cụ thể.

Nó chỉ biết:

```Java
firstHandler.handle(request);
```

Còn request đi tới đâu, ai xử lý, dừng ở đâu là việc của chuỗi.

---

# 10. Một ví dụ rất thực tế: Logger theo cấp độ

Đây là ví dụ kinh điển.

Giả sử có các mức log:

* INFO
* DEBUG
* ERROR

Ta muốn:

* logger INFO xử lý log INFO
* logger DEBUG xử lý DEBUG
* logger ERROR xử lý ERROR

---

## Logger level

```Java
public class LogLevel {
    public static final int INFO = 1;
    public static final int DEBUG = 2;
    public static final int ERROR = 3;
}
```

---

## Handler

```Java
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

---

## Concrete Handlers

```Java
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

```Java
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

```Java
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

---

## Dùng

```Java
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

---

# 11. Một biến thể quan trọng

Có 2 kiểu chuỗi xử lý rất hay gặp.

---

## Kiểu 1: Một handler xử lý rồi dừng

Ví dụ:

* đơn nghỉ phép
* một cấp duyệt xử lý xong là xong

Đây là kiểu “ai phù hợp thì xử lý”.

---

## Kiểu 2: Mỗi handler đều xử lý một phần rồi chuyển tiếp

Ví dụ:

* middleware web
* filter request
* validation pipeline

Kiểu này không phải “một người cuối cùng xử lý”, mà là “nhiều người cùng xử lý tuần tự”.

Đây cũng là Chain of Responsibility.

---

# 12. Ví dụ kiểu pipeline: Request filter

Giả sử request cần qua:

* authentication
* logging
* validation

Mỗi handler làm một việc rồi chuyển tiếp.

---

## Request

```Java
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

---

## Handler

```Java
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

---

## Concrete Handlers

```Java
public class AuthHandler extends RequestHandler {
    @Override
    protected void process(Request request) {
        System.out.println("Authenticating user: " + request.getUser());
    }
}
```

```Java
public class LogHandler extends RequestHandler {
    @Override
    protected void process(Request request) {
        System.out.println("Logging request: " + request.getData());
    }
}
```

```Java
public class ValidationHandler extends RequestHandler {
    @Override
    protected void process(Request request) {
        System.out.println("Validating request data");
    }
}
```

---

## Dùng

```Java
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

---

# 13. Điểm cần nhớ ở ví dụ pipeline

Ở đây:

* không phải một handler “giành” request
* mà nhiều handler cùng tham gia xử lý

Đây là biến thể cực phổ biến trong:

* HTTP filter
* servlet filter
* Spring Security chain
* interceptor chain

---

# 14. Chain of Responsibility khác Observer thế nào

## Observer

Một thay đổi xảy ra, nhiều object được thông báo

## Chain of Responsibility

Một request đi qua chuỗi handler

### Tóm gọn:

* Observer = broadcast
* Chain = chuyền dọc chuỗi

---

# 15. Chain of Responsibility khác Command thế nào

## Command

Đóng gói một hành động thành object

## Chain of Responsibility

Đưa request đi qua nhiều handler để xem ai xử lý

### Tóm gọn:

* Command = object hóa hành động
* Chain = chuyển hành động/request qua chuỗi

---

# 16. Chain of Responsibility khác Strategy thế nào

## Strategy

Chọn một cách làm cụ thể

## Chain of Responsibility

Không chọn trước một cách duy nhất, mà để request đi qua chuỗi handler

### Tóm gọn:

* Strategy = chọn một chiến lược
* Chain = đi qua nhiều người xử lý liên tiếp

---

# 17. Chain of Responsibility khác Decorator thế nào

Cấu trúc nhìn hơi giống nhau:

* đều có tham chiếu tới object tiếp theo
* đều gọi tiếp xuống dưới

Nhưng mục đích khác nhau.

## Decorator

* bọc object để thêm chức năng
* vẫn đại diện cho cùng một interface/object

## Chain of Responsibility

* tạo chuỗi xử lý request
* mỗi handler quyết định xử lý hay chuyển tiếp

### Tóm gọn:

* Decorator = bọc để tăng hành vi
* Chain = chuyền để xử lý request

---

# 18. Lợi ích của Chain of Responsibility

## a) Giảm coupling giữa client và handler cụ thể

Client chỉ cần biết điểm vào đầu chuỗi.

## b) Dễ thêm/bớt handler

Có thể cắm thêm bước mới khá dễ.

## c) Linh hoạt thứ tự xử lý

Chỉ cần đổi cách nối chuỗi.

## d) Phù hợp cho pipeline/middleware

Rất thực tế trong backend/web frameworks.

---

# 19. Nhược điểm

## a) Khó biết chính xác request sẽ được xử lý ở đâu

Phải lần theo chuỗi.

## b) Nếu cấu hình chuỗi sai, request có thể bị rơi

Ví dụ không handler nào xử lý.

## c) Debug có thể khó hơn

Nhất là chuỗi dài.

## d) Có thể gây dư thừa nếu bài toán nhỏ

Nếu chỉ 2 trường hợp đơn giản thì `if/else` đôi khi đủ.

---

# 20. Khi nào nên dùng

Nên dùng khi:

* có nhiều handler có thể xử lý request
* muốn tách từng bước xử lý thành module riêng
* cần middleware/filter pipeline
* muốn dễ gắn thêm logic trước/sau

Ví dụ:

* phê duyệt đơn
* logger
* request filter
* validation pipeline
* exception handling chain
* support escalation

---

# 21. Khi nào không nên dùng

Không nên dùng khi:

* chỉ có một nơi xử lý duy nhất
* luồng xử lý cực kỳ đơn giản
* việc dựng chuỗi làm code phức tạp hơn giá trị nó mang lại

---

# 22. Chain of Responsibility trong Java thực tế

Pattern này xuất hiện rất nhiều trong Java/framework:

* Servlet Filters
* Spring Security Filter Chain
* Interceptors
* Logging chains
* Exception resolvers
* Validation chains

Ví dụ trong web request:

* request vào
* qua auth filter
* qua CORS filter
* qua logging filter
* qua validation filter
* rồi mới tới controller

Đây chính là Chain of Responsibility kiểu pipeline.

---

# 23. Sai lầm người mới hay gặp

## a) Nhầm với Observer

Observer là phát thông báo cho nhiều nơi cùng lúc, còn Chain là chuyền dọc theo chuỗi.

## b) Không xử lý trường hợp cuối chuỗi

Có thể request đi hết mà không ai xử lý.

## c) Handler biết quá nhiều về handler khác

Làm chain bị phụ thuộc chặt.

## d) Chuỗi quá dài và khó quản lý

Cần đặt tên rõ ràng và cấu hình gọn.

---

# 24. Mẫu code ngắn gọn dễ nhớ

```Java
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

---

# 25. Công thức nhớ 1 câu

**Chain of Responsibility cho phép một request đi qua một chuỗi handler, mỗi handler sẽ quyết định xử lý hay chuyển tiếp.**

---

# 26. Chốt cực ngắn

* Command: biến hành động thành object
* Observer: một thay đổi, nhiều nơi được báo
* Strategy: chọn cách làm
* Chain of Responsibility: chuyền request qua chuỗi người xử lý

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

---

# 28. Kết luận

Chain of Responsibility trong Java rất hữu ích khi bạn muốn:

* tách logic xử lý thành nhiều bước/handler
* giảm phụ thuộc giữa nơi gửi request và nơi xử lý
* dễ mở rộng hệ thống bằng cách thêm/bớt handler
* xây middleware, filter, approval workflow

Điểm cốt lõi cần nhớ là:

**request không cần biết ai xử lý nó; nó chỉ đi qua chuỗi cho tới khi được xử lý hoặc hết chuỗi.**

Bước tiếp theo hợp lý nhất là **Mediator** hoặc **Iterator**. Nếu muốn học liền mạch và dễ hiểu, mình khuyên tiếp theo là **Mediator** vì nó rất hay bị nhầm với Observer và Chain.

* * *

**You:**

Mediator

* * *

**ChatGPT:**

Mediator trong Java là mẫu thiết kế dùng để **đặt một đối tượng trung gian ở giữa để điều phối giao tiếp giữa nhiều đối tượng khác**.

Nói thật dễ hiểu:

**Mediator = “người điều phối trung tâm”.**

Thay vì các object nói chuyện trực tiếp lung tung với nhau, tất cả sẽ giao tiếp thông qua mediator.

---

# 1. Ý tưởng cốt lõi

Giả sử bạn có nhiều thành phần trong một form đăng ký:

* ô nhập tên
* ô nhập email
* checkbox đồng ý điều khoản
* nút Submit

Nếu các thành phần này tự liên lạc trực tiếp với nhau, rất dễ thành mớ rối:

* ô email thay đổi thì gọi nút submit
* checkbox thay đổi thì gọi nút submit
* nút submit lại kiểm tra ô tên
* ô tên lại báo cho ô email...

Dần dần mỗi object biết quá nhiều về object khác.

Mediator giải quyết bằng cách:

* mọi component chỉ báo cho **mediator**
* mediator quyết định phải cập nhật ai, làm gì tiếp

---

# 2. Hình dung đời thường

Ví dụ rõ nhất là **tháp điều khiển sân bay**.

Có nhiều máy bay:

* cất cánh
* hạ cánh
* di chuyển trên đường băng

Nếu máy bay nào cũng tự gọi trực tiếp cho máy bay khác thì cực kỳ hỗn loạn.

Thay vào đó:

* tất cả đều liên lạc với **tháp điều khiển**
* tháp điều khiển điều phối ai đi trước, ai chờ

Trong ví dụ này:

* máy bay = các object đồng nghiệp
* tháp điều khiển = mediator

---

# 3. Khi nào cần Mediator

Dùng khi:

* có nhiều object giao tiếp phức tạp với nhau
* quan hệ giữa các object trở nên rối
* muốn giảm phụ thuộc chéo giữa các object
* muốn gom logic phối hợp về một chỗ

Ví dụ rất hợp:

* form UI
* chat room
* hệ thống điều phối workflow
* component trong dialog
* module phối hợp trong game
* hệ thống đặt lịch/phối hợp tài nguyên

---

# 4. Vấn đề nếu không dùng Mediator

Không dùng Mediator, code dễ rơi vào kiểu:

* `Button` biết `TextBox`, `CheckBox`
* `TextBox` biết `Button`, `Label`
* `CheckBox` biết `Button`
* `Label` biết `TextBox`

Kết quả:

* nhiều dependency chéo
* sửa một component kéo theo sửa nhiều chỗ
* khó tái sử dụng component riêng lẻ
* logic điều phối nằm rải rác khắp nơi

Mediator giúp gom phần “ai nói với ai, khi nào” về một chỗ.

---

# 5. Cấu trúc của Mediator

Mediator pattern thường có:

## a) Mediator

Interface hoặc abstract class trung gian

## b) ConcreteMediator

Mediator cụ thể, chứa logic điều phối

## c) Colleague

Các object tham gia giao tiếp thông qua mediator

## d) ConcreteColleague

Các object cụ thể như button, textbox, user...

---

# 6. Ý tưởng hoạt động

Thay vì object A gọi thẳng object B:

```Java
b.doSomething();
```

thì A sẽ gọi:

```Java
mediator.notify(this, "event");
```

Rồi mediator quyết định:

* có cần gọi B không
* gọi C không
* cập nhật D không

Đây là điểm cốt lõi.

---

# 7. Ví dụ cơ bản nhất: Chat Room

Đây là ví dụ rất dễ hiểu.

---

## Bước 1: Mediator

```Java
public interface ChatMediator {
    void sendMessage(String message, User sender);
    void addUser(User user);
}
```

---

## Bước 2: ConcreteMediator

```Java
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

---

## Bước 3: Colleague

```Java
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

---

## Bước 4: ConcreteColleague

```Java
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

---

## Bước 5: Dùng

```Java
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

---

# 8. Điều gì đang xảy ra

Khi `Cat` gửi tin nhắn:

```Java
cat.send("Hello everyone!");
```

`Cat` không gọi trực tiếp:

* `tom.receive(...)`
* `anna.receive(...)`

Mà gọi:

```Java
mediator.sendMessage(message, this);
```

Rồi `ChatRoom` mới điều phối gửi cho các user còn lại.

Tức là:

* user không biết nhau quá sâu
* mediator đứng giữa lo toàn bộ

---

# 9. Điểm mạnh lớn nhất của Mediator

Mediator giúp các object **không phụ thuộc trực tiếp quá nhiều vào nhau**.

Thay vì mạng quan hệ kiểu:

* A biết B, C, D
* B biết A, C
* C biết A, B, D

ta chuyển thành:

* A biết Mediator
* B biết Mediator
* C biết Mediator
* D biết Mediator

Code gọn hơn rất nhiều.

---

# 10. Ví dụ thực tế hơn: Form Dialog

Giả sử form có:

* `CheckBox` “Tôi đồng ý”
* `Button` Submit

Yêu cầu:

* nếu chưa tick checkbox thì disable Submit
* nếu tick rồi thì enable Submit

Ta không muốn checkbox biết quá nhiều về button, nên dùng mediator.

---

## Mediator

```Java
public interface DialogMediator {
    void notify(Component sender, String event);
}
```

---

## Component base

```Java
public abstract class Component {
    protected DialogMediator mediator;

    public Component(DialogMediator mediator) {
        this.mediator = mediator;
    }
}
```

---

## Button

```Java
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

---

## CheckBox

```Java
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

---

## ConcreteMediator

```Java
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

---

## Dùng

```Java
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

---

# 11. Điều hay ở ví dụ form

`CheckBox` không gọi trực tiếp:

```Java
submitButton.setEnabled(...)
```

Mà chỉ báo:

```Java
mediator.notify(this, "checked")
```

Sau đó mediator mới quyết định:

* bật nút
* tắt nút
* hoặc có thể cập nhật thêm label, message...

Đây là điều phối tập trung.

---

# 12. Mediator khác Observer thế nào

Đây là cặp rất hay bị nhầm.

## Observer

* một object thay đổi
* nhiều object khác được thông báo

Ví dụ:

* channel đăng video
* subscribers nhận thông báo

## Mediator

* nhiều object giao tiếp với nhau
* mediator đứng giữa điều phối

Ví dụ:

* các component trong dialog
* các user trong chat room

### Tóm gọn:

* Observer = phát thông báo
* Mediator = điều phối tương tác

---

# 13. Cách nhớ nhanh sự khác nhau

## Observer

“Có thay đổi, báo cho nhiều người biết.”

## Mediator

“Có nhiều người cần phối hợp, để một người đứng giữa điều phối.”

---

# 14. Mediator khác Chain of Responsibility thế nào

## Chain of Responsibility

Request đi qua một chuỗi handler

Ví dụ:

* support level 1 → level 2 → manager

## Mediator

Không chuyền dọc theo chuỗi, mà đi vào trung tâm điều phối

Ví dụ:

* user gửi message vào chat room
* chat room phân phối cho người khác

### Tóm gọn:

* Chain = chuyền qua chuỗi
* Mediator = trung tâm điều phối

---

# 15. Mediator khác Facade thế nào

Cặp này cũng dễ nhầm vì đều có “đối tượng trung gian”.

## Facade

* cung cấp giao diện đơn giản cho một hệ thống phức tạp

## Mediator

* điều phối giao tiếp giữa nhiều object ngang hàng

### Tóm gọn:

* Facade = làm cho hệ thống dễ dùng hơn
* Mediator = làm cho các object bớt phụ thuộc nhau

---

# 16. Mediator khác Command thế nào

## Command

* đóng gói hành động thành object

## Mediator

* điều phối object này nói chuyện với object kia

### Tóm gọn:

* Command = object hóa hành động
* Mediator = object hóa sự điều phối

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

* nhiều object tương tác phức tạp
* dependency giữa chúng bắt đầu rối
* muốn gom điều phối về một chỗ
* đang làm UI dialog, chat, workflow coordination

Ví dụ:

* form GUI
* chat room
* air traffic control
* game event coordination
* module phối hợp nhiều service nội bộ

---

# 20. Khi nào không nên dùng

Không nên dùng khi:

* chỉ có vài object tương tác đơn giản
* việc gọi trực tiếp rõ ràng hơn
* thêm mediator chỉ làm code vòng vèo hơn cần thiết

---

# 21. Ví dụ thực tế backend dễ hình dung

Giả sử có các module:

* `InventoryService`
* `PaymentService`
* `ShippingService`
* `NotificationService`

Nếu chúng gọi trực tiếp lung tung:

* payment xong gọi shipping
* shipping gọi notification
* inventory gọi payment rollback...

sẽ rất rối.

Bạn có thể có một `OrderProcessMediator` điều phối:

* khi thanh toán thành công
* thì trừ kho
* tạo shipment
* gửi thông báo

Như vậy từng service đơn lẻ đỡ biết quá nhiều về nhau.

---

# 22. Mẫu code ngắn gọn dễ nhớ

```Java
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

* Observer: một thay đổi, nhiều nơi được báo
* Chain of Responsibility: request đi qua chuỗi handler
* Mediator: nhiều object giao tiếp qua một trung tâm điều phối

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

* giảm coupling giữa các object
* gom logic phối hợp về một chỗ
* dễ mở rộng và dễ chỉnh luồng tương tác hơn

Điểm cốt lõi cần nhớ là:

**thay vì để các object gọi trực tiếp lẫn nhau, hãy để chúng nói chuyện qua một người điều phối trung tâm.**

Nếu bạn muốn, bước tiếp theo hợp lý là **Iterator** hoặc **Memento**. Liền mạch và dễ học tiếp thì **Iterator** thường là lựa chọn rất ổn.

* * *

**You:**

Iterator

* * *

**ChatGPT:**

Iterator trong Java là mẫu thiết kế dùng để **duyệt lần lượt các phần tử trong một tập hợp** mà **không cần lộ chi tiết bên trong tập hợp đó**.

Nói rất dễ hiểu:

**Iterator = “con trỏ đi lần lượt qua từng phần tử”.**

Bạn có thể hiểu nó giống như:

* đang có một danh sách
* cần đi từ phần tử đầu đến phần tử cuối
* nhưng không cần biết bên trong danh sách đó là:
    * mảng
    * list
    * cây
    * cấu trúc đặc biệt nào khác

---

# 1. Ý tưởng cốt lõi

Giả sử bạn có một collection chứa:

* tên sinh viên
* sản phẩm
* bài hát
* menu item

Bạn muốn làm kiểu:

```Java
while (iterator.hasNext()) {
    System.out.println(iterator.next());
}
```

Bạn chỉ quan tâm:

* còn phần tử không?
* lấy phần tử tiếp theo là gì?

Bạn **không cần biết** collection bên dưới được lưu như thế nào.

Đó chính là Iterator.

---

# 2. Hình dung đời thường

Ví dụ bạn đang lật từng trang trong một quyển sách.

Bạn chỉ cần biết:

* còn trang tiếp theo không?
* sang trang tiếp theo đi

Bạn không cần quan tâm:

* sách được in bằng công nghệ gì
* giấy được đóng gáy ra sao
* dữ liệu lưu kiểu gì

Iterator cũng giống vậy:

* cung cấp cách đi qua từng phần tử
* che giấu cấu trúc thật bên trong

---

# 3. Khi nào cần Iterator

Dùng khi:

* muốn duyệt qua các phần tử của một collection
* không muốn lộ cấu trúc nội bộ của collection
* muốn có nhiều cách duyệt khác nhau
* muốn tách logic duyệt khỏi bản thân collection

Ví dụ rất hợp:

* danh sách sản phẩm
* menu
* playlist
* file system tree
* custom collection
* duyệt cây, đồ thị, cấu trúc đặc biệt

---

# 4. Vấn đề nếu không dùng Iterator

Không dùng Iterator, bạn có thể phải viết kiểu:

```Java
for (int i = 0; i < list.size(); i++) {
    System.out.println(list.get(i));
}
```

Cách này vẫn ổn với `List`, nhưng có vấn đề:

* phụ thuộc vào việc collection có index hay không
* nếu collection là cây hoặc linked structure thì không tiện
* client biết quá nhiều về cách truy cập phần tử

Iterator giúp client chỉ dùng một giao diện thống nhất.

---

# 5. Iterator trong Java thực tế

Java đã có sẵn `Iterator` trong thư viện chuẩn:

```Java
Iterator<E>
```

với các method quen thuộc như:

* `hasNext()`
* `next()`
* `remove()` (tùy trường hợp)

Ví dụ:

```Java
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> names = new ArrayList<>();
        names.add("Cat");
        names.add("Tom");
        names.add("Anna");

        Iterator<String> iterator = names.iterator();

        while (iterator.hasNext()) {
            System.out.println(iterator.next());
        }
    }
}
```

Đây chính là Iterator pattern trong thực tế.

---

# 6. Cấu trúc của Iterator pattern

Iterator pattern thường có:

## a) Iterator

Interface duyệt phần tử

Ví dụ:

* `hasNext()`
* `next()`

## b) ConcreteIterator

Iterator cụ thể

## c) Aggregate

Collection cung cấp iterator

## d) ConcreteAggregate

Collection cụ thể chứa dữ liệu

---

# 7. Ví dụ tự cài đặt Iterator đơn giản

Giả sử ta có một collection chứa tên.

---

## Bước 1: Iterator interface

```Java
public interface MyIterator {
    boolean hasNext();
    String next();
}
```

---

## Bước 2: Aggregate interface

```Java
public interface MyCollection {
    MyIterator createIterator();
}
```

---

## Bước 3: ConcreteAggregate

```Java
public class NameCollection implements MyCollection {
    private String[] names;

    public NameCollection(String[] names) {
        this.names = names;
    }

    public String[] getNames() {
        return names;
    }

    @Override
    public MyIterator createIterator() {
        return new NameIterator(this);
    }
}
```

---

## Bước 4: ConcreteIterator

```Java
public class NameIterator implements MyIterator {
    private NameCollection collection;
    private int index = 0;

    public NameIterator(NameCollection collection) {
        this.collection = collection;
    }

    @Override
    public boolean hasNext() {
        return index < collection.getNames().length;
    }

    @Override
    public String next() {
        if (hasNext()) {
            return collection.getNames()[index++];
        }
        return null;
    }
}
```

---

## Bước 5: Dùng

```Java
public class Main {
    public static void main(String[] args) {
        String[] data = {"Cat", "Tom", "Anna"};
        NameCollection collection = new NameCollection(data);

        MyIterator iterator = collection.createIterator();

        while (iterator.hasNext()) {
            System.out.println(iterator.next());
        }
    }
}
```

---

# 8. Điều gì đang xảy ra

Client không cần truy cập trực tiếp vào mảng:

```Java
collection.getNames()[i]
```

Client chỉ làm việc với:

```Java
iterator.hasNext()
iterator.next()
```

Điều này giúp:

* code client sạch hơn
* không phụ thuộc vào chi tiết bên trong collection

---

# 9. Bản chất của Iterator

Iterator giúp trả lời câu hỏi:

**“Làm sao để duyệt qua các phần tử mà không cần biết collection thật sự được cài đặt thế nào?”**

Câu trả lời:

* collection cung cấp một iterator
* iterator giữ trạng thái duyệt hiện tại
* client chỉ gọi iterator để đi tiếp

---

# 10. Vai trò của iterator giữ trạng thái

Iterator thường giữ:

* vị trí hiện tại
* hoặc node hiện tại
* hoặc ngăn xếp nếu duyệt cây

Ví dụ đơn giản:

```Java
private int index = 0;
```

Biến này cho biết iterator đang đứng ở đâu.

Khi gọi `next()`:

* nó trả về phần tử hiện tại
* rồi tiến tới phần tử kế tiếp

---

# 11. Ví dụ thực tế hơn: Playlist

Giả sử có playlist bài hát.

---

## Iterator

```Java
public interface SongIterator {
    boolean hasNext();
    Song next();
}
```

## Song

```Java
public class Song {
    private String title;

    public Song(String title) {
        this.title = title;
    }

    public String getTitle() {
        return title;
    }
}
```

## Collection

```Java
import java.util.ArrayList;
import java.util.List;

public class Playlist {
    private List<Song> songs = new ArrayList<>();

    public void addSong(Song song) {
        songs.add(song);
    }

    public List<Song> getSongs() {
        return songs;
    }

    public SongIterator iterator() {
        return new PlaylistIterator(this);
    }
}
```

## Iterator cụ thể

```Java
public class PlaylistIterator implements SongIterator {
    private Playlist playlist;
    private int index = 0;

    public PlaylistIterator(Playlist playlist) {
        this.playlist = playlist;
    }

    @Override
    public boolean hasNext() {
        return index < playlist.getSongs().size();
    }

    @Override
    public Song next() {
        return playlist.getSongs().get(index++);
    }
}
```

## Dùng

```Java
public class Main {
    public static void main(String[] args) {
        Playlist playlist = new Playlist();
        playlist.addSong(new Song("Song A"));
        playlist.addSong(new Song("Song B"));
        playlist.addSong(new Song("Song C"));

        SongIterator iterator = playlist.iterator();

        while (iterator.hasNext()) {
            System.out.println(iterator.next().getTitle());
        }
    }
}
```

---

# 12. Iterator khác for-loop thế nào

## For-loop

Bạn thường phải biết:

* collection có index không
* size là bao nhiêu
* lấy phần tử kiểu gì

## Iterator

Bạn chỉ cần:

* còn phần tử không?
* cho tôi phần tử tiếp theo

### Tóm gọn:

* `for` = duyệt dựa trên cấu trúc
* `iterator` = duyệt qua giao diện thống nhất

---

# 13. Iterator rất mạnh khi collection phức tạp

Với `ArrayList`, có thể bạn chưa thấy hết lợi ích.

Nhưng với:

* cây
* linked list
* graph
* menu lồng nhau
* custom data structure

thì Iterator cực kỳ hữu ích.

Ví dụ collection là cây:

* client không cần biết duyệt DFS hay BFS cụ thể ra sao
* chỉ cần iterator cung cấp `next()`

---

# 14. Iterator có thể có nhiều kiểu duyệt

Đây là điểm rất hay.

Cùng một collection, bạn có thể có nhiều iterator:

* duyệt xuôi
* duyệt ngược
* duyệt chỉ phần tử chẵn
* duyệt theo DFS
* duyệt theo BFS

Tức là:

* dữ liệu giữ nguyên
* cách duyệt có thể đổi

---

# 15. Ví dụ: Iterator xuôi và ngược

## Iterator xuôi

```Java
public class ForwardIterator implements MyIterator {
    private String[] data;
    private int index = 0;

    public ForwardIterator(String[] data) {
        this.data = data;
    }

    @Override
    public boolean hasNext() {
        return index < data.length;
    }

    @Override
    public String next() {
        return data[index++];
    }
}
```

## Iterator ngược

```Java
public class ReverseIterator implements MyIterator {
    private String[] data;
    private int index;

    public ReverseIterator(String[] data) {
        this.data = data;
        this.index = data.length - 1;
    }

    @Override
    public boolean hasNext() {
        return index >= 0;
    }

    @Override
    public String next() {
        return data[index--];
    }
}
```

Cùng dữ liệu nhưng cách duyệt khác nhau.

---

# 16. Internal Iterator và External Iterator

Đây là khái niệm hay.

## a) External Iterator

Client tự điều khiển việc duyệt

Ví dụ:

```Java
while (iterator.hasNext()) {
    System.out.println(iterator.next());
}
```

Đây là loại phổ biến nhất.

---

## b) Internal Iterator

Collection tự duyệt và gọi callback cho client

Ví dụ kiểu ý tưởng:

```Java
collection.forEach(item -> System.out.println(item));
```

Ở đây client không tự điều khiển từng bước, mà collection lo phần đó.

---

# 17. Iterator trong Java hiện đại

Trong Java hiện đại, bạn rất hay gặp:

* `Iterator`
* enhanced for-loop
* `forEach`
* Stream API

Ví dụ:

```Java
for (String name : names) {
    System.out.println(name);
}
```

Bên dưới, enhanced for thực chất dựa trên `Iterator` nếu collection hỗ trợ `Iterable`.

---

# 18. `Iterable` là gì

Nếu một class implement `Iterable<T>`, nó có thể dùng trong vòng `for-each`.

Ví dụ:

```Java
public class NameCollection implements Iterable<String> {
    private List<String> names = new ArrayList<>();

    public void add(String name) {
        names.add(name);
    }

    @Override
    public Iterator<String> iterator() {
        return names.iterator();
    }
}
```

Dùng:

```Java
for (String name : collection) {
    System.out.println(name);
}
```

Đây là ứng dụng rất thực tế của Iterator pattern trong Java.

---

# 19. Iterator khác Composite thế nào

## Composite

Dùng để biểu diễn cấu trúc cây part-whole

## Iterator

Dùng để duyệt qua phần tử

Hai mẫu này hay đi cùng nhau:

* Composite tạo cây
* Iterator dùng để duyệt cây

### Tóm gọn:

* Composite = cấu trúc
* Iterator = cách duyệt

---

# 20. Iterator khác Visitor thế nào

## Iterator

Đi qua từng phần tử

## Visitor

Định nghĩa hành động áp dụng lên từng phần tử

### Tóm gọn:

* Iterator = “đi qua ai”
* Visitor = “làm gì với người đó”

---

# 21. Iterator khác Command thế nào

## Command

Biến hành động thành object

## Iterator

Biến cách duyệt thành đối tượng có trạng thái

### Tóm gọn:

* Command = object hóa hành động
* Iterator = object hóa quá trình duyệt

---

# 22. Lợi ích của Iterator

## a) Che giấu cấu trúc nội bộ collection

Client không cần biết dữ liệu lưu kiểu gì.

## b) Cung cấp cách duyệt thống nhất

Mọi collection có thể dùng chung kiểu gọi.

## c) Hỗ trợ nhiều kiểu duyệt

Xuôi, ngược, lọc, DFS, BFS...

## d) Tách logic duyệt khỏi collection

Collection tập trung giữ dữ liệu, iterator tập trung duyệt.

---

# 23. Nhược điểm

## a) Tăng thêm class / interface nếu tự cài đặt

Nhất là với collection nhỏ.

## b) Với cấu trúc đơn giản, có thể hơi dư

Ví dụ mảng rất nhỏ thì `for` đủ dùng.

## c) Nếu collection thay đổi trong khi iterator đang duyệt có thể gây lỗi

Trong Java chuẩn, điều này hay dẫn tới `ConcurrentModificationException` với một số collection.

---

# 24. Khi nào nên dùng Iterator

Nên dùng khi:

* có custom collection
* muốn ẩn cấu trúc dữ liệu
* muốn hỗ trợ nhiều cách duyệt
* muốn client không phụ thuộc vào kiểu lưu trữ

Ví dụ:

* tree structure
* custom list
* menu system
* playlist
* scene graph
* domain collection đặc biệt

---

# 25. Khi nào không nên dùng

Không nên tự cài Iterator riêng khi:

* dữ liệu rất đơn giản
* Java collection có sẵn đã đủ
* việc tự viết iterator làm code dài hơn giá trị mang lại

Nhiều lúc chỉ cần:

* `List`
* `Set`
* `Map`
* `for-each`

là đủ tốt.

---

# 26. Sai lầm người mới hay gặp

## a) Nhầm Iterator với collection

Iterator không chứa dữ liệu chính; nó chỉ giúp duyệt dữ liệu.

## b) `next()` không kiểm tra `hasNext()`

Dễ lỗi khi vượt quá phần tử cuối.

## c) Để client truy cập cả iterator lẫn cấu trúc nội bộ

Làm mất ý nghĩa ẩn chi tiết.

## d) Tự cài iterator trong khi thư viện chuẩn đã có sẵn

Không sai, nhưng thường không cần thiết.

---

# 27. Mẫu code ngắn gọn dễ nhớ

```Java
interface Iterator {
    boolean hasNext();
    Object next();
}

interface Aggregate {
    Iterator createIterator();
}

class ConcreteAggregate implements Aggregate {
    private String[] items = {"A", "B", "C"};

    public String[] getItems() {
        return items;
    }

    @Override
    public Iterator createIterator() {
        return new ConcreteIterator(this);
    }
}

class ConcreteIterator implements Iterator {
    private ConcreteAggregate aggregate;
    private int index = 0;

    public ConcreteIterator(ConcreteAggregate aggregate) {
        this.aggregate = aggregate;
    }

    @Override
    public boolean hasNext() {
        return index < aggregate.getItems().length;
    }

    @Override
    public Object next() {
        return aggregate.getItems()[index++];
    }
}

public class Main {
    public static void main(String[] args) {
        ConcreteAggregate aggregate = new ConcreteAggregate();
        Iterator iterator = aggregate.createIterator();

        while (iterator.hasNext()) {
            System.out.println(iterator.next());
        }
    }
}
```

---

# 28. Công thức nhớ 1 câu

**Iterator cung cấp cách duyệt tuần tự qua các phần tử của một collection mà không làm lộ cấu trúc bên trong.**

---

# 29. Chốt cực ngắn

* Composite: tổ chức cấu trúc cây
* Iterator: duyệt qua phần tử
* Visitor: làm một hành động trên phần tử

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
| Chain of Responsibility | Chuyền request qua chuỗi handler |
| Mediator | Điều phối giao tiếp giữa nhiều object |
| Iterator | Duyệt tuần tự qua collection mà không lộ cấu trúc |

---

# 31. Kết luận

Iterator trong Java là mẫu thiết kế rất quan trọng vì nó xuất hiện khắp nơi trong thực tế, đặc biệt qua:

* `Iterator`
* `Iterable`
* `for-each`
* collection framework

Điểm cốt lõi cần nhớ là:

**collection lo lưu dữ liệu, iterator lo duyệt dữ liệu.**

Bước tiếp theo học rất hợp lý là **Memento** hoặc **Visitor**. Nếu muốn dễ liên tưởng và thực dụng hơn, mình khuyên tiếp theo là **Memento**.

* * *

**You:**

Memento

* * *

**ChatGPT:**

Memento trong Java là mẫu thiết kế dùng để **lưu lại trạng thái trước đó của một object**, để sau này có thể **khôi phục lại đúng trạng thái đó**.

Nói thật dễ hiểu:

**Memento = chụp snapshot trạng thái để có thể quay lại sau.**

---

# 1. Ý tưởng cốt lõi

Hãy tưởng tượng bạn đang gõ văn bản trong editor.

Bạn viết:

* dòng 1
* dòng 2
* dòng 3

Rồi lỡ tay xóa mất.

Bạn muốn bấm:

* **Undo**

Để quay lại trạng thái trước đó.

Đó chính là bài toán Memento giải quyết:

* lưu trạng thái cũ
* khi cần thì phục hồi lại

---

# 2. Hình dung đời thường

Ví dụ bạn chơi game.

Bạn có thể:

* save game
* đi tiếp
* thua
* load lại save cũ

File save game chính là “memento”.

Nó lưu lại:

* máu
* vị trí
* vũ khí
* level

để sau này khôi phục.

---

# 3. Khi nào cần Memento

Dùng khi:

* muốn hỗ trợ undo/redo
* muốn lưu snapshot của object
* muốn rollback về trạng thái trước đó
* muốn khôi phục state mà không làm lộ chi tiết bên trong object

Ví dụ rất hợp:

* text editor
* game save/load
* form editing
* workflow rollback
* transaction-like state restore
* setting/config snapshot

---

# 4. Vấn đề nếu không dùng Memento

Không dùng Memento, bạn có thể lưu thủ công từng field bên ngoài:

```Java
String oldContent = editor.getContent();
```

Hoặc:

```Java
int oldX = player.getX();
int oldY = player.getY();
int oldHp = player.getHp();
```

Vấn đề:

* code bên ngoài phải biết quá nhiều field nội bộ
* nếu object có nhiều field thì rất rối
* vi phạm đóng gói
* khó bảo trì khi object thay đổi cấu trúc

Memento giúp:

* lưu trạng thái mà vẫn giữ tính đóng gói tốt hơn

---

# 5. Các thành phần chính của Memento

Pattern này thường có 3 phần:

## a) Originator

Object gốc, có trạng thái cần lưu/phục hồi

## b) Memento

Object giữ snapshot trạng thái

## c) Caretaker

Nơi giữ các memento, ví dụ history stack

---

# 6. Ý tưởng hoạt động

Quy trình thường là:

* `Originator` tạo ra một `Memento`
* `Caretaker` giữ `Memento`
* khi cần rollback, `Caretaker` đưa `Memento` lại cho `Originator`
* `Originator` khôi phục state từ memento

Nói rất ngắn:

**Originator tạo snapshot, Caretaker giữ snapshot, Originator restore snapshot.**

---

# 7. Ví dụ cơ bản nhất: Text Editor

---

## Bước 1: Memento

```Java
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

---

## Bước 2: Originator

```Java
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

---

## Bước 3: Caretaker

```Java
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

---

## Bước 4: Dùng

```Java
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

---

# 8. Điều gì đang xảy ra

Mỗi lần muốn lưu trạng thái, ta gọi:

```Java
history.push(editor.save());
```

Khi muốn quay lại:

```Java
editor.restore(history.pop());
```

Tức là:

* `TextEditor` tự biết cách biến trạng thái của mình thành memento
* `History` chỉ lưu snapshot
* `History` không cần hiểu chi tiết content bên trong editor

---

# 9. Điểm mạnh lớn nhất của Memento

Memento cho phép bạn:

* lưu trạng thái
* khôi phục trạng thái

mà không bắt code bên ngoài phải chọc sâu vào nội bộ object.

Đó là giá trị cốt lõi của pattern này.

---

# 10. Ví dụ thực tế hơn: Game Save

Giả sử nhân vật game có:

* tên
* level
* máu
* vị trí

Ta muốn save/load.

---

## Memento

```Java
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

---

## Originator

```Java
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

---

## Dùng

```Java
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

---

# 11. Đây là bản chất của Memento

Memento không phải để “copy object nói chung”.

Nó chủ yếu để:

* lưu trạng thái tại một thời điểm
* khôi phục lại đúng trạng thái đó

Nghĩa là trọng tâm là:

* **snapshot**
* **restore**

---

# 12. Memento khác Prototype thế nào

Cặp này rất dễ nhầm vì đều liên quan đến “copy”.

## Prototype

Dùng để **tạo object mới bằng cách sao chép object cũ**

Ví dụ:

* clone một `Person`
* clone một `Document`

## Memento

Dùng để **lưu trạng thái của object để sau này phục hồi**

Ví dụ:

* undo nội dung editor
* save/load trạng thái game

### Tóm gọn:

* Prototype = tạo object mới
* Memento = lưu rồi phục hồi state

---

# 13. Memento khác Command thế nào

## Command

Đóng gói hành động thành object

## Memento

Đóng gói trạng thái thành object

### Tóm gọn:

* Command = “việc cần làm”
* Memento = “trạng thái cần lưu”

Hai mẫu này hay đi cùng nhau trong hệ thống undo/redo.

---

# 14. Memento khác State thế nào

## State

Object thay đổi hành vi theo trạng thái hiện tại

## Memento

Lưu lại trạng thái để quay về sau

### Tóm gọn:

* State = trạng thái điều khiển hành vi
* Memento = snapshot của trạng thái

---

# 15. Memento khác Iterator thế nào

## Iterator

Duyệt qua collection

## Memento

Lưu và phục hồi state

Khá khác nhau hoàn toàn.

---

# 16. Undo với Memento

Đây là ứng dụng nổi tiếng nhất của Memento.

Ý tưởng:

* trước mỗi lần thay đổi, lưu snapshot
* khi undo, lấy snapshot gần nhất ra restore

Ví dụ:

1. content = `"A"` → save
2. content = `"AB"` → save
3. content = `"ABC"`

Undo:

* quay về `"AB"`
* undo nữa → quay về `"A"`

---

# 17. Redo với Memento

Muốn hỗ trợ redo, thường dùng 2 stack:

* `undoStack`
* `redoStack`

Khi undo:

* pop từ undo
* đẩy trạng thái hiện tại sang redo

Khi redo:

* pop từ redo
* đẩy trạng thái hiện tại sang undo

Đây là cách nhiều editor làm.

---

## Ý tưởng code

```Java
Stack<EditorMemento> undoStack = new Stack<>();
Stack<EditorMemento> redoStack = new Stack<>();
```

Đây không phải phần bắt buộc của pattern, nhưng là ứng dụng rất phổ biến.

---

# 18. Memento và đóng gói dữ liệu

Điểm rất hay của pattern này là:

* bên ngoài không cần biết object có field gì
* chỉ cần giữ `Memento`

Tuy nhiên trong code Java đơn giản, ta thường vẫn cho memento có getter để dễ hiểu.

Trong thiết kế chặt chẽ hơn:

* chỉ `Originator` mới được đọc/ghi chi tiết trong memento
* `Caretaker` chỉ giữ memento như một “hộp đen”

Đây mới là tinh thần đầy đủ của pattern.

---

# 19. Phiên bản “hộp đen” của Memento

Ý tưởng đúng chuẩn hơn là:

* `Caretaker` chỉ giữ `Memento`
* không biết bên trong memento chứa gì
* chỉ `Originator` mới hiểu nội dung memento

Trong Java, có thể dùng nested class hoặc access modifier để siết chặt điều này.

---

## Ví dụ ý tưởng nested class

```Java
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

* bên ngoài có thể giữ `Memento`
* nhưng không nhất thiết đọc được chi tiết bên trong dễ dàng

---

# 20. Khi nào nên dùng Memento

Nên dùng khi:

* cần undo/redo
* cần save/load snapshot
* cần rollback object về trạng thái cũ
* không muốn lộ chi tiết state cho bên ngoài

Ví dụ:

* text editor
* drawing app
* game
* workflow engine
* form wizard
* cấu hình hệ thống có rollback

---

# 21. Khi nào không nên dùng

Không nên dùng khi:

* object quá đơn giản
* không cần restore state
* snapshot quá lớn, lưu thường xuyên sẽ tốn bộ nhớ
* việc copy state tốn chi phí quá cao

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

---

# 23. Ưu điểm của Memento

## a) Hỗ trợ undo/rollback rất tốt

Đây là điểm mạnh nhất.

## b) Giữ đóng gói tốt hơn

Không cần bên ngoài biết hết nội bộ object.

## c) Tách rõ vai trò

* Originator quản lý state
* Caretaker quản lý lịch sử

---

# 24. Ví dụ thực tế hơn: Form Draft

Giả sử người dùng đang điền form:

* name
* email
* phone

Bạn muốn có nút:

* save draft
* restore draft

Bạn có thể coi draft là một memento.

Mỗi lần người dùng lưu nháp:

* tạo memento
* lưu vào đâu đó

Khi cần:

* restore lại form từ memento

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

```Java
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

* Prototype: copy để tạo object mới
* Command: đóng gói hành động
* Memento: đóng gói trạng thái để undo/restore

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

* undo/redo
* save/load
* rollback state
* lịch sử thay đổi

Điểm cốt lõi cần nhớ là:

**Memento không tập trung vào hành động hay thuật toán, mà tập trung vào việc lưu và khôi phục trạng thái.**

Nếu đi tiếp, bước rất hợp lý là **Visitor**, vì đây là một mẫu khá khác với những mẫu bạn vừa học và cũng hay xuất hiện cùng Composite/Iterator.

* * *

**You:**

Visitor

* * *

**ChatGPT:**

Visitor trong Java là mẫu thiết kế dùng để **tách một thao tác ra khỏi cấu trúc object mà thao tác đó làm việc trên**.

Nói thật dễ hiểu:

**Visitor = mang “người đi xử lý” tới từng object, thay vì nhét logic xử lý vào chính object đó.**

---

# 1. Ý tưởng cốt lõi

Giả sử bạn có một cấu trúc gồm nhiều loại phần tử:

* `Circle`
* `Rectangle`
* `Text`

Và bạn muốn làm nhiều việc khác nhau lên chúng:

* vẽ
* xuất ra XML
* tính diện tích
* kiểm tra hợp lệ

Nếu nhét tất cả logic đó vào từng class, mỗi class sẽ ngày càng phình to.

Ví dụ `Circle` có thể phải chứa:

* `draw()`
* `exportToXml()`
* `calculateArea()`
* `validate()`

Visitor nói rằng:

* giữ object dữ liệu tương đối gọn
* đưa logic xử lý ra các class visitor riêng

---

# 2. Hình dung đời thường

Ví dụ bệnh viện có nhiều loại bệnh nhân/khoa hồ sơ:

* khám tổng quát
* xét nghiệm
* chụp X-quang

Và có nhiều người đến “xử lý” hồ sơ:

* bác sĩ khám
* kế toán tính phí
* nhân viên bảo hiểm kiểm tra quyền lợi

Hồ sơ bệnh nhân vẫn vậy, nhưng mỗi “visitor” đến sẽ làm một việc khác nhau trên cùng hồ sơ.

Đó là tư duy của Visitor.

---

# 3. Khi nào cần Visitor

Dùng khi:

* bạn có một cấu trúc object ổn định
* nhưng thường xuyên muốn thêm **thao tác mới** lên cấu trúc đó
* không muốn sửa hàng loạt class mỗi lần thêm thao tác
* muốn gom logic theo từng loại xử lý thay vì rải ra trong từng object

Ví dụ rất hợp:

* cây AST trong compiler
* hệ thống tài liệu/shape
* export nhiều định dạng
* thống kê trên cây cấu trúc
* kiểm tra, validate, transform dữ liệu

---

# 4. Vấn đề nếu không dùng Visitor

Không dùng Visitor, bạn có thể có:

```Java
class Circle {
    void draw() {}
    void exportXml() {}
    void exportJson() {}
    void validate() {}
}
```

```Java
class Rectangle {
    void draw() {}
    void exportXml() {}
    void exportJson() {}
    void validate() {}
}
```

Vấn đề:

* mỗi class chứa rất nhiều hành vi không thật sự thuộc “bản chất” của nó
* thêm thao tác mới như `print()`, `compress()`, `calculateCost()` phải sửa mọi class
* code bị phân tán

Visitor giúp gom các thao tác cùng loại vào một chỗ.

---

# 5. Ý tưởng hoạt động của Visitor

Mỗi phần tử sẽ có method kiểu:

```Java
accept(visitor)
```

Khi đó:

* phần tử nhận visitor
* rồi gọi ngược lại đúng method của visitor dành cho loại của mình

Ví dụ:

* `Circle.accept(visitor)` sẽ gọi `visitor.visitCircle(this)`
* `Rectangle.accept(visitor)` sẽ gọi `visitor.visitRectangle(this)`

Điểm này rất quan trọng.

---

# 6. Cấu trúc của Visitor

Visitor pattern thường có:

## a) Visitor

Interface khai báo các method `visit(...)` cho từng loại phần tử

## b) ConcreteVisitor

Các visitor cụ thể, mỗi visitor là một loại xử lý

## c) Element

Interface cho các phần tử, thường có `accept(visitor)`

## d) ConcreteElement

Các phần tử cụ thể như `Circle`, `Rectangle`

---

# 7. Ví dụ cơ bản nhất: Shape và Visitor

---

## Bước 1: Element

```Java
public interface Shape {
    void accept(ShapeVisitor visitor);
}
```

---

## Bước 2: Concrete Elements

```Java
public class Circle implements Shape {
    private double radius;

    public Circle(double radius) {
        this.radius = radius;
    }

    public double getRadius() {
        return radius;
    }

    @Override
    public void accept(ShapeVisitor visitor) {
        visitor.visitCircle(this);
    }
}
```

```Java
public class Rectangle implements Shape {
    private double width;
    private double height;

    public Rectangle(double width, double height) {
        this.width = width;
        this.height = height;
    }

    public double getWidth() {
        return width;
    }

    public double getHeight() {
        return height;
    }

    @Override
    public void accept(ShapeVisitor visitor) {
        visitor.visitRectangle(this);
    }
}
```

---

## Bước 3: Visitor

```Java
public interface ShapeVisitor {
    void visitCircle(Circle circle);
    void visitRectangle(Rectangle rectangle);
}
```

---

## Bước 4: Concrete Visitor - Draw

```Java
public class DrawVisitor implements ShapeVisitor {
    @Override
    public void visitCircle(Circle circle) {
        System.out.println("Drawing circle with radius " + circle.getRadius());
    }

    @Override
    public void visitRectangle(Rectangle rectangle) {
        System.out.println("Drawing rectangle " + rectangle.getWidth() + " x " + rectangle.getHeight());
    }
}
```

---

## Bước 5: Concrete Visitor - Area

```Java
public class AreaVisitor implements ShapeVisitor {
    @Override
    public void visitCircle(Circle circle) {
        double area = Math.PI * circle.getRadius() * circle.getRadius();
        System.out.println("Circle area = " + area);
    }

    @Override
    public void visitRectangle(Rectangle rectangle) {
        double area = rectangle.getWidth() * rectangle.getHeight();
        System.out.println("Rectangle area = " + area);
    }
}
```

---

## Bước 6: Dùng

```Java
import java.util.Arrays;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<Shape> shapes = Arrays.asList(
                new Circle(2),
                new Rectangle(3, 4)
        );

        ShapeVisitor drawVisitor = new DrawVisitor();
        ShapeVisitor areaVisitor = new AreaVisitor();

        for (Shape shape : shapes) {
            shape.accept(drawVisitor);
        }

        System.out.println("-----");

        for (Shape shape : shapes) {
            shape.accept(areaVisitor);
        }
    }
}
```

---

# 8. Điều gì đang xảy ra

Khi gọi:

```Java
shape.accept(drawVisitor);
```

nếu `shape` là `Circle`, thì sẽ chạy:

```Java
drawVisitor.visitCircle(this);
```

nếu `shape` là `Rectangle`, thì sẽ chạy:

```Java
drawVisitor.visitRectangle(this);
```

Nhờ vậy visitor biết chính xác kiểu phần tử mà nó đang xử lý.

---

# 9. Đây là điểm quan trọng nhất của Visitor

Visitor tận dụng cái gọi là **double dispatch**.

Nói đơn giản:

* không chỉ biết “đang gọi visitor nào”
* mà còn biết “đang xử lý loại element nào”

Kết quả là:

* `Circle` đi vào `visitCircle`
* `Rectangle` đi vào `visitRectangle`

chứ không phải chỉ gọi chung chung một method.

---

# 10. Double dispatch hiểu thật đơn giản

Java bình thường thường là:

* chọn method theo kiểu object nhận lời gọi tại runtime
* còn overload thường chọn theo compile-time

Visitor lách bài toán này bằng cách:

1. `element.accept(visitor)`
2. trong `accept`, element gọi lại đúng `visitor.visitXxx(this)`

Tức là cả:

* loại visitor
* loại element

đều được xác định đúng.

Bạn không cần nhớ sâu phần này, chỉ cần hiểu:  
**Visitor giúp chạy đúng logic theo cả loại phần tử lẫn loại xử lý.**

---

# 11. Ví dụ thực tế hơn: Tài liệu

Giả sử bạn có các loại tài liệu:

* `Paragraph`
* `ImageElement`
* `Table`

Và bạn muốn thêm thao tác:

* export HTML
* export Markdown
* thống kê số lượng

Visitor cực hợp.

---

## Element

```Java
public interface DocumentElement {
    void accept(DocumentVisitor visitor);
}
```

## Concrete Elements

```Java
public class Paragraph implements DocumentElement {
    private String text;

    public Paragraph(String text) {
        this.text = text;
    }

    public String getText() {
        return text;
    }

    @Override
    public void accept(DocumentVisitor visitor) {
        visitor.visitParagraph(this);
    }
}
```

```Java
public class ImageElement implements DocumentElement {
    private String fileName;

    public ImageElement(String fileName) {
        this.fileName = fileName;
    }

    public String getFileName() {
        return fileName;
    }

    @Override
    public void accept(DocumentVisitor visitor) {
        visitor.visitImage(this);
    }
}
```

## Visitor

```Java
public interface DocumentVisitor {
    void visitParagraph(Paragraph paragraph);
    void visitImage(ImageElement image);
}
```

## HTML Export Visitor

```Java
public class HtmlExportVisitor implements DocumentVisitor {
    @Override
    public void visitParagraph(Paragraph paragraph) {
        System.out.println("<p>" + paragraph.getText() + "</p>");
    }

    @Override
    public void visitImage(ImageElement image) {
        System.out.println("<img src='" + image.getFileName() + "' />");
    }
}
```

---

# 12. Khi nào Visitor phát huy mạnh nhất

Visitor mạnh nhất khi:

* cấu trúc element ít thay đổi
* nhưng thao tác trên element thay đổi thường xuyên

Ví dụ:

* AST trong compiler: node types khá ổn định
* nhưng có thể thêm nhiều pass như:
    * type checking
    * optimization
    * code generation
    * pretty print

Lúc này mỗi pass là một visitor rất hợp lý.

---

# 13. Visitor khác Strategy thế nào

## Strategy

Đóng gói một cách làm để context chọn một trong nhiều cách

## Visitor

Đóng gói thao tác áp dụng lên nhiều loại phần tử khác nhau

### Tóm gọn:

* Strategy = “chọn cách làm cho một bài toán”
* Visitor = “đem một thao tác đi xử lý nhiều loại object”

---

# 14. Visitor khác Iterator thế nào

## Iterator

Dùng để đi qua từng phần tử

## Visitor

Dùng để làm việc gì đó với từng phần tử

Hai mẫu này hay đi cùng nhau:

* Iterator: đi qua các phần tử
* Visitor: xử lý trên các phần tử đó

### Tóm gọn:

* Iterator = đi qua
* Visitor = làm gì

---

# 15. Visitor khác Composite thế nào

## Composite

Dùng để tổ chức cấu trúc cây

## Visitor

Dùng để thêm thao tác trên các phần tử trong cấu trúc đó

Hai mẫu này cũng hay đi cùng nhau:

* Composite tạo cây
* Visitor xử lý cây

Ví dụ:

* cây biểu thức toán học
* visitor để tính giá trị, in biểu thức, optimize

---

# 16. Visitor khác Command thế nào

## Command

Đóng gói một hành động để gọi sau

## Visitor

Đóng gói một thao tác áp lên nhiều loại element

### Tóm gọn:

* Command = object hóa hành động
* Visitor = object hóa thao tác trên cấu trúc object

---

# 17. Lợi ích của Visitor

## a) Thêm thao tác mới dễ

Muốn thêm xử lý mới, chỉ cần thêm visitor mới.

Ví dụ:

* hôm nay có `DrawVisitor`
* mai thêm `ExportXmlVisitor`
* kia thêm `ValidationVisitor`

Không cần sửa `Circle`, `Rectangle` nhiều.

## b) Gom logic cùng loại vào một chỗ

Toàn bộ logic export nằm ở visitor export.  
Toàn bộ logic tính toán nằm ở visitor area.

## c) Element gọn hơn

Element tập trung vào dữ liệu/chức năng cốt lõi hơn là mọi thao tác phụ.

---

# 18. Nhược điểm rất quan trọng của Visitor

Đây là điểm phải nhớ kỹ.

Visitor **rất tốt khi thêm thao tác mới**, nhưng lại **khó khi thêm loại element mới**.

Ví dụ bạn đang có:

* `Circle`
* `Rectangle`

Nếu thêm:

* `Triangle`

thì bạn phải sửa:

* interface `ShapeVisitor`
* tất cả concrete visitors: `DrawVisitor`, `AreaVisitor`, ...

Tức là:

* thêm **visitor mới** thì dễ
* thêm **element mới** thì mệt

Đây là nhược điểm kinh điển của Visitor.

---

# 19. Một cách nhớ rất hay

Visitor phù hợp khi:

* **loại phần tử ổn định**
* **loại thao tác thay đổi thường xuyên**

Nếu ngược lại:

* phần tử thay đổi liên tục
* thao tác ít thay đổi

thì Visitor thường không hợp lắm.

---

# 20. Ví dụ cực thực tế: AST trong compiler

Giả sử có các node:

* `NumberNode`
* `AddNode`
* `MultiplyNode`

Bạn có thể cần nhiều xử lý:

* tính giá trị biểu thức
* in ra chuỗi
* tối ưu biểu thức
* sinh mã máy

Mỗi xử lý là một visitor.

Đây là nơi Visitor được dùng rất nhiều.

---

## Element

```Java
public interface Expr {
    void accept(ExprVisitor visitor);
}
```

## Concrete Elements

```Java
public class NumberNode implements Expr {
    private int value;

    public NumberNode(int value) {
        this.value = value;
    }

    public int getValue() {
        return value;
    }

    @Override
    public void accept(ExprVisitor visitor) {
        visitor.visitNumber(this);
    }
}
```

```Java
public class AddNode implements Expr {
    private Expr left;
    private Expr right;

    public AddNode(Expr left, Expr right) {
        this.left = left;
        this.right = right;
    }

    public Expr getLeft() {
        return left;
    }

    public Expr getRight() {
        return right;
    }

    @Override
    public void accept(ExprVisitor visitor) {
        visitor.visitAdd(this);
    }
}
```

## Visitor

```Java
public interface ExprVisitor {
    void visitNumber(NumberNode number);
    void visitAdd(AddNode add);
}
```

## Concrete Visitor: Print

```Java
public class PrintVisitor implements ExprVisitor {
    @Override
    public void visitNumber(NumberNode number) {
        System.out.print(number.getValue());
    }

    @Override
    public void visitAdd(AddNode add) {
        System.out.print("(");
        add.getLeft().accept(this);
        System.out.print(" + ");
        add.getRight().accept(this);
        System.out.print(")");
    }
}
```

---

# 21. Visitor có thể trả về giá trị không?

Có.

Trong ví dụ đơn giản, ta hay viết `void visit...()` để dễ hiểu.

Nhưng thực tế có thể thiết kế visitor trả về giá trị, ví dụ:

* `double`
* `String`
* `boolean`

hoặc dùng generic:

```Java
public interface Visitor<R> {
    R visitCircle(Circle circle);
    R visitRectangle(Rectangle rectangle);
}
```

Tuy nhiên với người mới học, phiên bản `void` là dễ hiểu nhất.

---

# 22. Khi nào nên dùng Visitor

Nên dùng khi:

* có cấu trúc object ổn định
* muốn thêm nhiều loại xử lý mới
* muốn tránh rải logic xử lý khắp các element
* đang làm cây AST, tài liệu, shape, cấu trúc phân cấp

Ví dụ:

* compiler/interpreter
* document export
* statistics/reporting trên cấu trúc cây
* validation nhiều loại node

---

# 23. Khi nào không nên dùng

Không nên dùng khi:

* các loại element thay đổi thường xuyên
* số lượng element mới tăng liên tục
* bài toán nhỏ, ít thao tác
* dùng Visitor làm code khó hiểu hơn lợi ích đạt được

---

# 24. Sai lầm người mới hay gặp

## a) Nhầm Visitor với Strategy

Visitor không phải chọn một thuật toán cho một context, mà là áp dụng một thao tác lên nhiều loại element.

## b) Không hiểu `accept()` để làm gì

`accept()` là chìa khóa để đưa visitor vào đúng method `visitXxx`.

## c) Dùng Visitor cho hệ quá nhỏ

Dẫn tới code dài dòng.

## d) Quên nhược điểm khi thêm element mới

Đây là trade-off lớn nhất của pattern này.

---

# 25. Mẫu code ngắn gọn dễ nhớ

```Java
interface Visitor {
    void visitElementA(ElementA a);
    void visitElementB(ElementB b);
}

interface Element {
    void accept(Visitor visitor);
}

class ElementA implements Element {
    @Override
    public void accept(Visitor visitor) {
        visitor.visitElementA(this);
    }
}

class ElementB implements Element {
    @Override
    public void accept(Visitor visitor) {
        visitor.visitElementB(this);
    }
}

class ConcreteVisitor implements Visitor {
    @Override
    public void visitElementA(ElementA a) {
        System.out.println("Processing ElementA");
    }

    @Override
    public void visitElementB(ElementB b) {
        System.out.println("Processing ElementB");
    }
}

public class Main {
    public static void main(String[] args) {
        Element[] elements = {new ElementA(), new ElementB()};
        Visitor visitor = new ConcreteVisitor();

        for (Element element : elements) {
            element.accept(visitor);
        }
    }
}
```

---

# 26. Công thức nhớ 1 câu

**Visitor tách thao tác ra khỏi cấu trúc object, rồi dùng `accept()` để áp dụng đúng thao tác lên đúng loại phần tử.**

---

# 27. Chốt cực ngắn

* Iterator: đi qua phần tử
* Visitor: làm việc trên phần tử
* Composite: tổ chức phần tử thành cây

---

# 28. Bảng nhớ nhanh đến hiện tại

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
| Visitor | Tách thao tác khỏi cấu trúc object |

---

# 29. Kết luận

Visitor trong Java là mẫu thiết kế rất mạnh khi bạn có:

* một cấu trúc object tương đối ổn định
* nhưng cần thêm nhiều thao tác mới theo thời gian

Nó giúp:

* gom logic xử lý theo từng mục đích
* giảm việc nhét quá nhiều method vào element
* rất phù hợp cho AST, tài liệu, cây object

Điểm cốt lõi phải nhớ là:

**Visitor dễ thêm thao tác mới, nhưng khó thêm loại element mới.**

Nếu bạn muốn, bước tiếp theo hợp lý nhất là mình làm cho bạn một **bảng tổng kết toàn bộ các design pattern đã học**, theo kiểu:

* mục đích
* khi nào dùng
* ví dụ thực tế
* pattern nào hay bị nhầm với pattern nào.

* * *

**You:**

DRY KISS YAGNI SOLID

* * *

**ChatGPT:**

Đây là 5 nguyên tắc/cụm nguyên tắc rất nổi tiếng trong lập trình và thiết kế phần mềm. Chúng không phải design pattern, mà là **tư duy để viết code tốt hơn**.

Mình giải thích theo kiểu đơn giản, dễ nhớ.

---

# 1. DRY

## Viết tắt của

**Don’t Repeat Yourself**

## Ý nghĩa

**Đừng lặp lại cùng một logic ở nhiều nơi.**

Nếu một đoạn kiến thức, quy tắc, hay xử lý xuất hiện ở nhiều chỗ, sau này sửa sẽ rất mệt:

* sửa sót một nơi
* các nơi khác lệch nhau
* dễ sinh bug

---

## Ví dụ không DRY

```Java
public double calculatePriceA(double price) {
    return price * 0.9;
}

public double calculatePriceB(double price) {
    return price * 0.9;
}
```

Hai nơi cùng lặp logic giảm 10%.

---

## Cách DRY hơn

```Java
public double applyDiscount(double price) {
    return price * 0.9;
}
```

Rồi các chỗ khác gọi lại method này.

---

## Lợi ích

* dễ sửa
* dễ bảo trì
* ít bug hơn
* code gọn hơn

---

## Nhưng cần cẩn thận

DRY **không có nghĩa** là cứ thấy hơi giống là ép gộp lại.

Nếu gộp quá sớm, code có thể:

* khó hiểu
* quá trừu tượng
* khó thay đổi

Nên hiểu đúng là:  
**đừng lặp lại tri thức/logic một cách vô ích.**

---

# 2. KISS

## Viết tắt của

**Keep It Simple, Stupid**

## Ý nghĩa

**Hãy giữ mọi thứ đơn giản nhất có thể.**

Đừng làm code phức tạp hơn mức cần thiết.

---

## Ví dụ

Nếu chỉ cần:

```Java
if (age >= 18) {
    return true;
}
return false;
```

thì có thể viết đơn giản hơn:

```Java
return age >= 18;
```

---

## Tư tưởng của KISS

Khi giải quyết vấn đề:

* chọn cách dễ hiểu hơn
* ít lớp hơn nếu chưa cần nhiều lớp
* ít logic vòng vo hơn
* ít “mánh kỹ thuật” hơn

---

## Dấu hiệu code không KISS

* đọc 5 phút vẫn không hiểu
* dùng quá nhiều abstraction không cần thiết
* tạo quá nhiều class cho bài toán nhỏ
* tối ưu sớm quá mức
* code “thông minh” nhưng khó maintain

---

## KISS không có nghĩa là code sơ sài

Nó có nghĩa là:  
**đủ tốt, rõ ràng, dễ hiểu, không phức tạp thừa.**

---

# 3. YAGNI

## Viết tắt của

**You Aren’t Gonna Need It**

## Ý nghĩa

**Đừng viết thứ mà hiện tại chưa cần.**

Rất nhiều người có xu hướng nghĩ:

* “mai mốt chắc sẽ cần”
* “thêm sẵn luôn cho chắc”
* “lỡ sau này mở rộng”

Kết quả:

* code phình to
* nhiều phần không dùng tới
* tăng độ phức tạp
* tốn thời gian vô ích

---

## Ví dụ

Bạn chỉ cần hỗ trợ 1 loại thanh toán là tiền mặt, nhưng lại ngồi xây:

* `PaymentFactory`
* `PaymentStrategy`
* `PaypalPayment`
* `StripePayment`
* `CryptoPayment`

trong khi hệ thống hiện tại chỉ có:

```Java
cashPayment.pay();
```

Thì rất có thể bạn đang vi phạm YAGNI.

---

## Tư tưởng của YAGNI

* chỉ làm cái đang thực sự cần
* khi nào có yêu cầu thật thì mở rộng sau
* đừng “đoán trước tương lai” quá nhiều

---

## Lợi ích

* tiết kiệm thời gian
* code gọn hơn
* đỡ phức tạp
* tập trung vào nhu cầu thật

---

# 4. SOLID

SOLID là bộ 5 nguyên tắc thiết kế hướng đối tượng.

Nó giúp code:

* dễ mở rộng
* dễ bảo trì
* ít phụ thuộc chặt
* sạch hơn

SOLID gồm:

* S = Single Responsibility Principle
* O = Open/Closed Principle
* L = Liskov Substitution Principle
* I = Interface Segregation Principle
* D = Dependency Inversion Principle

---

# 4.1. S — Single Responsibility Principle

## Ý nghĩa

**Một class chỉ nên có một lý do để thay đổi.**

Nói đơn giản:  
**một class nên tập trung vào một trách nhiệm chính.**

---

## Ví dụ chưa tốt

```Java
public class UserService {
    public void saveUser() { }
    public void sendEmail() { }
    public void generateReport() { }
}
```

Class này làm quá nhiều việc:

* lưu user
* gửi mail
* tạo báo cáo

Nếu mail thay đổi, report thay đổi, database thay đổi, class này đều phải sửa.

---

## Tốt hơn

```Java
public class UserService {
    public void saveUser() { }
}

public class EmailService {
    public void sendEmail() { }
}

public class ReportService {
    public void generateReport() { }
}
```

---

## Ý chính

Mỗi class nên làm **một việc chính** cho rõ ràng.

---

# 4.2. O — Open/Closed Principle

## Ý nghĩa

**Mở để mở rộng, đóng để sửa đổi.**

Tức là:

* khi có yêu cầu mới, nên ưu tiên **thêm code mới**
* thay vì sửa lung tung code cũ đã ổn định

---

## Ví dụ chưa tốt

```Java
public class PaymentService {
    public void pay(String type) {
        if (type.equals("CARD")) {
            System.out.println("Pay by card");
        } else if (type.equals("PAYPAL")) {
            System.out.println("Pay by PayPal");
        }
    }
}
```

Muốn thêm `BANK_TRANSFER`, lại phải sửa class này.

---

## Tốt hơn với interface

```Java
public interface PaymentMethod {
    void pay();
}
```

```Java
public class CardPayment implements PaymentMethod {
    public void pay() {
        System.out.println("Pay by card");
    }
}
```

```Java
public class PaypalPayment implements PaymentMethod {
    public void pay() {
        System.out.println("Pay by PayPal");
    }
}
```

Muốn thêm cách thanh toán mới thì tạo class mới, ít đụng code cũ hơn.

---

# 4.3. L — Liskov Substitution Principle

## Ý nghĩa

**Class con phải có thể thay thế class cha mà không làm chương trình sai.**

Nghe hơi học thuật, nhưng hiểu đơn giản là:

nếu `B` kế thừa `A`, thì ở nơi dùng `A`, thay bằng `B` vẫn phải chạy hợp lý.

---

## Ví dụ kinh điển sai

`Rectangle` và `Square`

Nếu viết:

* `Square extends Rectangle`

nhưng setter width/height của `Square` làm hành vi khác mong đợi, thì chỗ dùng `Rectangle` có thể bị sai logic.

---

## Ý chính

Đừng kế thừa chỉ vì “nghe có vẻ đúng ngoài đời”.  
Phải xem hành vi có thực sự thay thế được không.

---

## Cách nhớ

**Con phải dùng được như cha mà không gây bất ngờ.**

---

# 4.4. I — Interface Segregation Principle

## Ý nghĩa

**Không nên ép class implement những method mà nó không cần.**

Tức là:

* interface nên nhỏ, vừa đủ
* đừng tạo interface quá to

---

## Ví dụ chưa tốt

```Java
public interface Worker {
    void work();
    void eat();
}
```

Nếu có `RobotWorker`, robot không ăn, nhưng vẫn bị ép implement `eat()`.

---

## Tốt hơn

```Java
public interface Workable {
    void work();
}
```

```Java
public interface Eatable {
    void eat();
}
```

Rồi ai cần gì thì implement cái đó.

---

## Ý chính

**Tách interface theo nhu cầu thật, đừng nhồi quá nhiều vào một interface.**

---

# 4.5. D — Dependency Inversion Principle

## Ý nghĩa

**Code cấp cao không nên phụ thuộc trực tiếp vào code cấp thấp. Cả hai nên phụ thuộc vào abstraction.**

Nghe khó, nhưng hiểu đơn giản là:

* đừng gắn chặt class này vào class cụ thể khác
* hãy phụ thuộc vào interface / abstraction

---

## Ví dụ chưa tốt

```Java
public class OrderService {
    private MySqlDatabase database = new MySqlDatabase();
}
```

`OrderService` bị khóa cứng vào `MySqlDatabase`.

Nếu muốn đổi sang PostgreSQL hay MockDatabase để test sẽ rất phiền.

---

## Tốt hơn

```Java
public interface Database {
    void save();
}
```

```Java
public class MySqlDatabase implements Database {
    public void save() {
        System.out.println("Saved to MySQL");
    }
}
```

```Java
public class OrderService {
    private Database database;

    public OrderService(Database database) {
        this.database = database;
    }
}
```

Bây giờ `OrderService` chỉ phụ thuộc vào `Database`, không phụ thuộc cụ thể vào MySQL.

---

# 5. Mối liên hệ giữa DRY, KISS, YAGNI, SOLID

Chúng thường đi cùng nhau.

## DRY

Nhắc bạn:

* đừng lặp logic

## KISS

Nhắc bạn:

* giữ code đơn giản

## YAGNI

Nhắc bạn:

* đừng làm trước thứ chưa cần

## SOLID

Nhắc bạn:

* thiết kế OOP sao cho dễ mở rộng và ít phụ thuộc

---

# 6. Cách nhớ nhanh

## DRY

**Đừng lặp lại.**

## KISS

**Đơn giản thôi.**

## YAGNI

**Chưa cần thì đừng làm.**

## SOLID

**Thiết kế class/interface cho sạch và dễ mở rộng.**

---

# 7. Ví dụ tổng hợp rất dễ hiểu

Giả sử bạn đang viết chức năng gửi thông báo.

### Code tệ

* 1 class làm hết
* có `if/else` cho mọi loại thông báo
* lặp logic format message
* thêm sẵn 10 loại thông báo chưa dùng
* phụ thuộc chặt vào email service cụ thể

### Code tốt hơn

* tách trách nhiệm rõ
* dùng abstraction hợp lý
* không lặp logic format
* chỉ làm loại thông báo hiện cần
* code đơn giản, dễ hiểu

Tức là đã áp dụng:

* DRY
* KISS
* YAGNI
* SOLID

---

# 8. Sai lầm người mới hay gặp

## a) Lạm dụng DRY

Thấy hơi giống nhau là ép gộp, khiến code khó hiểu.

## b) Hiểu KISS thành “làm sơ sài”

Không phải. KISS là đơn giản nhưng vẫn đúng và sạch.

## c) Bỏ qua YAGNI

Code trước rất nhiều thứ “biết đâu sau này cần”, cuối cùng không dùng.

## d) Học SOLID như thuộc lòng lý thuyết

Quan trọng là hiểu bản chất, không phải đọc thuộc 5 chữ cái.

## e) Áp dụng cứng nhắc

Đây là nguyên tắc định hướng, không phải luật tuyệt đối.

---

# 9. Bảng tóm tắt siêu ngắn

| Nguyên tắc | Ý nghĩa ngắn |
| --- | --- |
| DRY | Đừng lặp lại logic |
| KISS | Giữ code đơn giản |
| YAGNI | Chưa cần thì đừng làm |
| SRP | Một class, một trách nhiệm chính |
| OCP | Thêm mới thay vì sửa cũ |
| LSP | Class con thay được class cha |
| ISP | Interface nhỏ, đừng ép implement thừa |
| DIP | Phụ thuộc abstraction, không phụ thuộc cụ thể |

---

# 10. Kết luận ngắn gọn

* **DRY**: đừng copy-paste logic khắp nơi
* **KISS**: chọn cách đơn giản, dễ hiểu
* **YAGNI**: đừng xây thứ chưa cần
* **SOLID**: thiết kế OOP sao cho dễ mở rộng, dễ bảo trì

Nếu bạn muốn, mình có thể làm tiếp cho bạn một phần **“so sánh DRY vs KISS vs YAGNI vs SOLID bằng ví dụ Java duy nhất”** để bạn thấy chúng áp dụng cùng nhau như thế nào.

* * *

**You:**

bảng tổng kết toàn bộ các design pattern đã học

* * *

**ChatGPT:**

Dưới đây là **bảng tổng kết toàn bộ các design pattern bạn đã học**, theo kiểu ngắn gọn nhưng đủ để ôn rất nhanh.

Mình chia thành 3 nhóm:

* **Creational**: tạo object
* **Structural**: tổ chức/cấu trúc object
* **Behavioral**: hành vi và cách object tương tác

---

# 1. Bảng tổng kết siêu ngắn

| Pattern | Nhóm | Ý tưởng cốt lõi |
| --- | --- | --- |
| Singleton | Creational | Đảm bảo chỉ có 1 instance duy nhất |
| Factory Method | Creational | Tạo 1 object thông qua factory method |
| Abstract Factory | Creational | Tạo cả họ object liên quan |
| Builder | Creational | Tạo object phức tạp từng bước |
| Prototype | Creational | Tạo object mới bằng cách sao chép mẫu |
| Adapter | Structural | Chuyển interface không tương thích thành tương thích |
| Bridge | Structural | Tách abstraction và implementation |
| Decorator | Structural | Bọc thêm chức năng cho object |
| Facade | Structural | Cung cấp giao diện đơn giản cho hệ thống phức tạp |
| Proxy | Structural | Đại diện và kiểm soát truy cập đến object thật |
| Composite | Structural | Biểu diễn cấu trúc cây part-whole |
| Flyweight | Structural | Chia sẻ trạng thái chung để tiết kiệm bộ nhớ |
| Observer | Behavioral | Một thay đổi, nhiều nơi được thông báo |
| Strategy | Behavioral | Một việc, nhiều cách làm |
| State | Behavioral | Một object, nhiều trạng thái hành vi |
| Template Method | Behavioral | Khung quy trình cố định, thay vài bước |
| Command | Behavioral | Biến hành động thành object |
| Chain of Responsibility | Behavioral | Chuyền request qua chuỗi handler |
| Mediator | Behavioral | Điều phối giao tiếp giữa nhiều object |
| Iterator | Behavioral | Duyệt qua collection mà không lộ cấu trúc |
| Memento | Behavioral | Lưu snapshot trạng thái để phục hồi |
| Visitor | Behavioral | Tách thao tác khỏi cấu trúc object |

---

# 2. Nhóm Creational Patterns

## 2.1 Singleton

**Mục đích:** chỉ cho phép một class có đúng một object.

**Khi dùng:**

* config manager
* logger
* cache manager
* resource manager

**Cách nhớ:**

* 1 class
* 1 instance duy nhất
* truy cập toàn cục

**Dễ nhầm với:** Flyweight  
Khác ở chỗ:

* Singleton: 1 object duy nhất
* Flyweight: nhiều object dùng chung có kiểm soát

---

## 2.2 Factory Method

**Mục đích:** tạo object thông qua method, để class con quyết định tạo loại nào.

**Khi dùng:**

* nhiều loại object cùng interface
* muốn tránh `new` trực tiếp ở client

**Cách nhớ:**

* tạo **1 sản phẩm**
* lớp con quyết định loại sản phẩm

**Dễ nhầm với:** Abstract Factory  
Khác ở chỗ:

* Factory Method: 1 sản phẩm
* Abstract Factory: cả họ sản phẩm

---

## 2.3 Abstract Factory

**Mục đích:** tạo ra **cả một bộ sản phẩm liên quan**.

**Khi dùng:**

* Windows UI / Mac UI
* Light theme / Dark theme
* nhiều họ sản phẩm tương thích nhau

**Cách nhớ:**

* “combo cùng style”

**Dễ nhầm với:** Factory Method  
Khác ở chỗ:

* Factory Method: 1 món
* Abstract Factory: cả combo

---

## 2.4 Builder

**Mục đích:** tạo object phức tạp từng bước.

**Khi dùng:**

* object có nhiều field
* nhiều optional parameter
* constructor dài khó đọc

**Cách nhớ:**

* build từng phần
* cuối cùng `build()`

**Dễ nhầm với:** Factory Method  
Khác ở chỗ:

* Factory: chọn loại object
* Builder: lắp ráp chi tiết object

---

## 2.5 Prototype

**Mục đích:** tạo object mới bằng cách sao chép object có sẵn.

**Khi dùng:**

* object tạo mới tốn công
* nhiều object gần giống nhau
* cần clone/copy từ mẫu

**Cách nhớ:**

* có object mẫu
* copy ra object mới

**Dễ nhầm với:** Memento  
Khác ở chỗ:

* Prototype: copy để tạo object mới
* Memento: lưu snapshot để restore

---

# 3. Nhóm Structural Patterns

## 3.1 Adapter

**Mục đích:** nối hai interface không tương thích.

**Khi dùng:**

* tích hợp thư viện cũ
* tích hợp API bên ngoài
* chuẩn hóa interface

**Cách nhớ:**

* cục chuyển đổi

**Dễ nhầm với:** Facade, Decorator  
Khác ở chỗ:

* Adapter: đổi interface
* Facade: đơn giản hóa interface
* Decorator: giữ interface, thêm tính năng

---

## 3.2 Bridge

**Mục đích:** tách phần abstraction ra khỏi implementation để thay đổi độc lập.

**Khi dùng:**

* có 2 chiều thay đổi độc lập
* tránh nổ số lượng class theo tổ hợp

**Cách nhớ:**

* tách “cái gì” khỏi “làm như thế nào”

**Dễ nhầm với:** Adapter  
Khác ở chỗ:

* Adapter: sửa sự không tương thích
* Bridge: thiết kế để không bị gắn chặt từ đầu

---

## 3.3 Decorator

**Mục đích:** bọc thêm chức năng cho object mà không sửa class gốc.

**Khi dùng:**

* thêm log
* thêm cache
* thêm formatting
* topping cho coffee

**Cách nhớ:**

* mặc thêm áo cho object

**Dễ nhầm với:** Proxy  
Khác ở chỗ:

* Decorator: thêm chức năng
* Proxy: kiểm soát truy cập

---

## 3.4 Facade

**Mục đích:** cung cấp giao diện đơn giản cho hệ thống phức tạp.

**Khi dùng:**

* quy trình nhiều bước
* subsystem nhiều class
* muốn API dễ dùng hơn

**Cách nhớ:**

* mặt tiền đơn giản phía trước hệ thống lớn

**Dễ nhầm với:** Adapter  
Khác ở chỗ:

* Adapter: đổi interface
* Facade: làm interface dễ dùng hơn

---

## 3.5 Proxy

**Mục đích:** đại diện cho object thật và kiểm soát việc truy cập.

**Khi dùng:**

* lazy loading
* security check
* remote object
* cache
* logging, transaction

**Cách nhớ:**

* người gác cổng / đại diện

**Dễ nhầm với:** Decorator  
Khác ở chỗ:

* Decorator: enhance
* Proxy: control access

---

## 3.6 Composite

**Mục đích:** biểu diễn cấu trúc cây để xử lý leaf và group giống nhau.

**Khi dùng:**

* file/folder
* menu/menu item
* org chart
* UI component/container

**Cách nhớ:**

* một nhóm object cũng được xem như một object

**Dễ nhầm với:** Iterator  
Khác ở chỗ:

* Composite: cấu trúc cây
* Iterator: cách duyệt cây

---

## 3.7 Flyweight

**Mục đích:** tiết kiệm bộ nhớ bằng cách chia sẻ phần trạng thái giống nhau.

**Khi dùng:**

* rất nhiều object nhỏ
* game objects
* text editor characters
* tile/map/sprite

**Cách nhớ:**

* phần giống nhau dùng chung
* phần khác nhau truyền từ ngoài vào

**Dễ nhầm với:** Singleton  
Khác ở chỗ:

* Singleton: 1 object duy nhất
* Flyweight: nhiều object dùng chung theo loại

---

# 4. Nhóm Behavioral Patterns

## 4.1 Observer

**Mục đích:** một object thay đổi, nhiều object khác được thông báo tự động.

**Khi dùng:**

* notification
* event handling
* stock price
* MVC/MVVM
* order status update

**Cách nhớ:**

* subscribe / notify

**Dễ nhầm với:** Mediator  
Khác ở chỗ:

* Observer: phát thông báo
* Mediator: điều phối tương tác

---

## 4.2 Strategy

**Mục đích:** đóng gói nhiều cách làm khác nhau.

**Khi dùng:**

* payment method
* discount rule
* sort algorithm
* routing algorithm

**Cách nhớ:**

* một việc, nhiều cách làm

**Dễ nhầm với:** State, Template Method  
Khác ở chỗ:

* Strategy: chọn cách làm
* State: hành vi theo trạng thái
* Template Method: khung cố định, thay vài bước

---

## 4.3 State

**Mục đích:** object thay đổi hành vi theo trạng thái bên trong.

**Khi dùng:**

* order workflow
* vending machine
* media player
* traffic light

**Cách nhớ:**

* cùng object, state khác thì cư xử khác

**Dễ nhầm với:** Strategy  
Khác ở chỗ:

* Strategy: chọn thuật toán
* State: hành vi do state hiện tại quyết định

---

## 4.4 Template Method

**Mục đích:** định nghĩa khung thuật toán, cho subclass thay vài bước.

**Khi dùng:**

* process file
* parse data
* prepare beverage
* report generation

**Cách nhớ:**

* cha giữ khung, con điền chi tiết

**Dễ nhầm với:** Strategy  
Khác ở chỗ:

* Template Method: inheritance
* Strategy: composition

---

## 4.5 Command

**Mục đích:** biến hành động thành object.

**Khi dùng:**

* button/menu action
* undo/redo
* job queue
* macro
* scheduler

**Cách nhớ:**

* “việc cần làm” là một object

**Dễ nhầm với:** Strategy  
Khác ở chỗ:

* Strategy: cách làm
* Command: hành động/lệnh

---

## 4.6 Chain of Responsibility

**Mục đích:** chuyển request qua chuỗi handler.

**Khi dùng:**

* approval workflow
* logger chain
* middleware/filter
* request validation chain

**Cách nhớ:**

* chuyền qua nhiều trạm, ai xử lý được thì xử lý

**Dễ nhầm với:** Observer  
Khác ở chỗ:

* Observer: broadcast
* Chain: chuyền dọc chuỗi

---

## 4.7 Mediator

**Mục đích:** đưa một object trung gian vào giữa để điều phối giao tiếp.

**Khi dùng:**

* chat room
* dialog/form UI
* module coordination
* air traffic control

**Cách nhớ:**

* người điều phối trung tâm

**Dễ nhầm với:** Observer  
Khác ở chỗ:

* Observer: ai thay đổi thì báo
* Mediator: ai nói với ai đều qua trung tâm

---

## 4.8 Iterator

**Mục đích:** duyệt tuần tự qua collection mà không lộ cấu trúc bên trong.

**Khi dùng:**

* custom collection
* tree traversal
* playlist/menu/data structure

**Cách nhớ:**

* còn phần tử không? đưa phần tử tiếp theo

**Dễ nhầm với:** Composite, Visitor  
Khác ở chỗ:

* Composite: tổ chức cây
* Iterator: đi qua cây
* Visitor: làm việc trên phần tử

---

## 4.9 Memento

**Mục đích:** lưu snapshot trạng thái để khôi phục sau này.

**Khi dùng:**

* undo/redo
* save/load
* rollback state
* draft/history

**Cách nhớ:**

* save game / save snapshot

**Dễ nhầm với:** Prototype  
Khác ở chỗ:

* Prototype: copy để tạo object mới
* Memento: save state để restore

---

## 4.10 Visitor

**Mục đích:** tách thao tác ra khỏi cấu trúc object.

**Khi dùng:**

* AST/compiler
* document export
* shape processing
* validation/statistics on object tree

**Cách nhớ:**

* visitor mang thao tác đi xử lý từng loại phần tử

**Dễ nhầm với:** Strategy  
Khác ở chỗ:

* Strategy: chọn một cách làm cho context
* Visitor: một thao tác áp lên nhiều loại element

---

# 5. Bảng “khi nào dùng” cực nhanh

| Tình huống | Pattern hợp lý |
| --- | --- |
| Chỉ muốn có 1 object duy nhất | Singleton |
| Muốn tạo object mà không `new` trực tiếp ở client | Factory Method |
| Muốn tạo cả bộ object cùng họ | Abstract Factory |
| Object nhiều tham số, muốn build từng bước | Builder |
| Có object mẫu và muốn copy ra object mới | Prototype |
| Hai interface không khớp nhau | Adapter |
| Có 2 chiều thay đổi độc lập | Bridge |
| Muốn thêm chức năng bằng cách bọc object | Decorator |
| Muốn ẩn sự phức tạp sau API đơn giản | Facade |
| Muốn kiểm soát truy cập vào object thật | Proxy |
| Dữ liệu dạng cây, leaf và group xử lý như nhau | Composite |
| Nhiều object giống nhau, cần tiết kiệm RAM | Flyweight |
| Một thay đổi, nhiều nơi được báo | Observer |
| Một việc có nhiều cách làm | Strategy |
| Một object có nhiều trạng thái hành vi | State |
| Quy trình chung cố định, khác vài bước | Template Method |
| Muốn biến lệnh thành object | Command |
| Request cần đi qua chuỗi xử lý | Chain of Responsibility |
| Nhiều object cần giao tiếp qua trung tâm | Mediator |
| Muốn duyệt collection mà không lộ cấu trúc | Iterator |
| Muốn lưu/khôi phục trạng thái cũ | Memento |
| Muốn thêm thao tác mới trên cấu trúc object ổn định | Visitor |

---

# 6. Bảng “pattern nào hay bị nhầm với pattern nào”

| Pattern | Hay bị nhầm với | Cách phân biệt nhanh |
| --- | --- | --- |
| Factory Method | Abstract Factory | 1 sản phẩm vs cả họ sản phẩm |
| Builder | Factory Method | build từng bước vs tạo 1 object theo loại |
| Prototype | Memento | copy object mới vs lưu trạng thái để restore |
| Adapter | Facade | đổi interface vs đơn giản hóa interface |
| Adapter | Decorator | đổi interface vs giữ interface, thêm tính năng |
| Bridge | Adapter | thiết kế tách 2 chiều vs sửa không tương thích |
| Decorator | Proxy | thêm chức năng vs kiểm soát truy cập |
| Composite | Iterator | cấu trúc cây vs cách duyệt |
| Observer | Mediator | thông báo thay đổi vs điều phối giao tiếp |
| Strategy | State | chọn cách làm vs hành vi theo trạng thái |
| Strategy | Template Method | composition vs inheritance |
| Command | Strategy | hành động/lệnh vs cách làm |
| Iterator | Visitor | đi qua phần tử vs làm việc trên phần tử |
| Visitor | Strategy | thao tác trên nhiều element vs chọn 1 cách xử lý |

---

# 7. Bảng nhớ nhanh theo câu hỏi

## Câu hỏi: “Tôi đang cần tạo object kiểu gì?”

* chỉ 1 object → **Singleton**
* tạo 1 sản phẩm linh hoạt → **Factory Method**
* tạo cả bộ sản phẩm → **Abstract Factory**
* tạo object nhiều bước → **Builder**
* tạo bằng sao chép → **Prototype**

## Câu hỏi: “Tôi đang cần tổ chức object thế nào?”

* nối interface không tương thích → **Adapter**
* tách 2 chiều thay đổi → **Bridge**
* bọc thêm hành vi → **Decorator**
* che hệ thống phức tạp → **Facade**
* đại diện/kiểm soát object → **Proxy**
* biểu diễn cây → **Composite**
* chia sẻ dữ liệu chung → **Flyweight**

## Câu hỏi: “Tôi đang cần điều khiển hành vi/luồng thế nào?”

* nhiều nơi nhận thông báo → **Observer**
* nhiều cách làm → **Strategy**
* nhiều trạng thái → **State**
* khung cố định, vài bước thay đổi → **Template Method**
* biến lệnh thành object → **Command**
* request đi qua chuỗi → **Chain of Responsibility**
* giao tiếp qua trung tâm → **Mediator**
* duyệt collection → **Iterator**
* save/restore state → **Memento**
* thêm thao tác trên cấu trúc ổn định → **Visitor**

---

# 8. Thứ tự nhớ dễ nhất

Nếu bạn muốn nhớ nhanh nhất, có thể học/ôn theo thứ tự này:

## Tạo object

* Singleton
* Factory Method
* Abstract Factory
* Builder
* Prototype

## Cấu trúc object

* Adapter
* Decorator
* Facade
* Proxy
* Composite
* Bridge
* Flyweight

## Hành vi

* Observer
* Strategy
* State
* Template Method
* Command
* Chain of Responsibility
* Mediator
* Iterator
* Memento
* Visitor

---

# 9. Cách học để không bị loạn

Một mẹo rất hiệu quả là nhớ mỗi pattern bằng 3 thứ:

## 1. Một câu ngắn

Ví dụ:

* Strategy = một việc, nhiều cách làm
* State = một object, nhiều trạng thái hành vi
* Decorator = bọc thêm chức năng

## 2. Một ví dụ đời thường

Ví dụ:

* Adapter = cục chuyển đổi
* Proxy = lễ tân/gác cổng
* Mediator = tháp điều khiển sân bay

## 3. Một pattern dễ nhầm với nó

Ví dụ:

* Strategy vs State
* Adapter vs Facade
* Decorator vs Proxy

Cách này giúp nhớ rất lâu.

---

# 10. Kết luận ngắn gọn

Bạn đã đi qua gần như toàn bộ những design pattern kinh điển quan trọng nhất.

Nếu chốt lại thật ngắn:

* **Creational**: tạo object sao cho linh hoạt
* **Structural**: ghép object sao cho hợp lý
* **Behavioral**: cho object phối hợp và hành xử sạch hơn

Và nếu chỉ giữ lại “tinh thần” của từng nhóm:

* **Creational**: tạo đúng cách
* **Structural**: nối đúng cách
* **Behavioral**: tương tác đúng cách

Mình có thể làm tiếp cho bạn một bản **“mindmap chữ”** hoặc **“bảng so sánh 21 pattern trong 1 trang A4”** để bạn ôn trước khi học hoặc phỏng vấn.