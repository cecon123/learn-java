# Iterator Pattern trong Java

> Tài liệu này được biên soạn lại từ nội dung gốc, giữ **đầy đủ ý**, trình bày lại cho **dễ hình dung hơn**, đồng thời bổ sung **Mermaid tối ưu cho GitHub**.

---

## 1. Iterator là gì?

Iterator trong Java là mẫu thiết kế dùng để **duyệt lần lượt các phần tử trong một tập hợp** mà **không cần lộ chi tiết bên trong tập hợp đó**.

Nói rất dễ hiểu:

**Iterator = “con trỏ đi lần lượt qua từng phần tử”.**

Bạn có thể hiểu nó giống như:

- đang có một danh sách
- cần đi từ phần tử đầu đến phần tử cuối
- nhưng không cần biết bên trong danh sách đó là:
  - mảng
  - list
  - cây
  - cấu trúc đặc biệt nào khác

---

## 2. Ý tưởng cốt lõi

Giả sử bạn có một collection chứa:

- tên sinh viên
- sản phẩm
- bài hát
- menu item

Bạn muốn làm kiểu:

```java
while (iterator.hasNext()) {
    System.out.println(iterator.next());
}
```

Bạn chỉ quan tâm:

- còn phần tử không?
- lấy phần tử tiếp theo là gì?

Bạn **không cần biết** collection bên dưới được lưu như thế nào.

Đó chính là Iterator.

---

## 3. Hình dung đời thường

Ví dụ bạn đang lật từng trang trong một quyển sách.

Bạn chỉ cần biết:

- còn trang tiếp theo không?
- sang trang tiếp theo đi

Bạn không cần quan tâm:

- sách được in bằng công nghệ gì
- giấy được đóng gáy ra sao
- dữ liệu lưu kiểu gì

Iterator cũng giống vậy:

- cung cấp cách đi qua từng phần tử
- che giấu cấu trúc thật bên trong

### Mermaid minh họa

```mermaid
flowchart LR
    A[Collection] --> B[Iterator]
    B --> C{hasNext?}
    C -- Yes --> D[next()]
    D --> E[Phần tử hiện tại]
    E --> C
    C -- No --> F[Kết thúc duyệt]
```

---

## 4. Khi nào cần Iterator

Dùng khi:

- muốn duyệt qua các phần tử của một collection
- không muốn lộ cấu trúc nội bộ của collection
- muốn có nhiều cách duyệt khác nhau
- muốn tách logic duyệt khỏi bản thân collection

Ví dụ rất hợp:

- danh sách sản phẩm
- menu
- playlist
- file system tree
- custom collection
- duyệt cây, đồ thị, cấu trúc đặc biệt

---

## 5. Vấn đề nếu không dùng Iterator

Không dùng Iterator, bạn có thể phải viết kiểu:

```java
for (int i = 0; i < list.size(); i++) {
    System.out.println(list.get(i));
}
```

Cách này vẫn ổn với `List`, nhưng có vấn đề:

- phụ thuộc vào việc collection có index hay không
- nếu collection là cây hoặc linked structure thì không tiện
- client biết quá nhiều về cách truy cập phần tử

Iterator giúp client chỉ dùng một giao diện thống nhất.

### So sánh nhanh

| Không dùng Iterator | Dùng Iterator |
| --- | --- |
| Phụ thuộc cấu trúc dữ liệu | Che giấu cấu trúc dữ liệu |
| Thường cần index | Chỉ cần `hasNext()` và `next()` |
| Khó áp dụng cho cây/graph | Dùng được cho nhiều cấu trúc |
| Client biết quá nhiều | Client chỉ biết giao diện duyệt |

---

## 6. Iterator trong Java thực tế

Java đã có sẵn `Iterator` trong thư viện chuẩn:

```java
Iterator<E>
```

với các method quen thuộc như:

- `hasNext()`
- `next()`
- `remove()` (tùy trường hợp)

Ví dụ:

```java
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

## 7. Cấu trúc của Iterator pattern

Iterator pattern thường có:

### a) Iterator

Interface duyệt phần tử

Ví dụ:

- `hasNext()`
- `next()`

### b) ConcreteIterator

Iterator cụ thể.

### c) Aggregate

Collection cung cấp iterator.

### d) ConcreteAggregate

Collection cụ thể chứa dữ liệu.

### Mermaid cấu trúc pattern

```mermaid
classDiagram
    class Iterator {
        <<interface>>
        +hasNext() boolean
        +next() Object
    }

    class ConcreteIterator {
        -aggregate: ConcreteAggregate
        -index: int
        +hasNext() boolean
        +next() Object
    }

    class Aggregate {
        <<interface>>
        +createIterator() Iterator
    }

    class ConcreteAggregate {
        -items: Object[]
        +createIterator() Iterator
        +getItems() Object[]
    }

    Iterator <|.. ConcreteIterator
    Aggregate <|.. ConcreteAggregate
    ConcreteIterator --> ConcreteAggregate
    ConcreteAggregate --> Iterator
```

---

## 8. Ví dụ tự cài đặt Iterator đơn giản

Giả sử ta có một collection chứa tên.

### Bước 1: Iterator interface

```java
public interface MyIterator {
    boolean hasNext();
    String next();
}
```

### Bước 2: Aggregate interface

```java
public interface MyCollection {
    MyIterator createIterator();
}
```

### Bước 3: ConcreteAggregate

```java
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

### Bước 4: ConcreteIterator

```java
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

### Bước 5: Dùng

```java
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

## 9. Điều gì đang xảy ra

Client không cần truy cập trực tiếp vào mảng:

```java
collection.getNames()[i]
```

Client chỉ làm việc với:

```java
iterator.hasNext()
iterator.next()
```

Điều này giúp:

- code client sạch hơn
- không phụ thuộc vào chi tiết bên trong collection

### Mermaid luồng hoạt động

```mermaid
sequenceDiagram
    participant Client
    participant Collection
    participant Iterator

    Client->>Collection: createIterator()
    Collection-->>Client: Iterator
    loop Duyệt từng phần tử
        Client->>Iterator: hasNext()
        Iterator-->>Client: true/false
        Client->>Iterator: next()
        Iterator-->>Client: phần tử tiếp theo
    end
```

---

## 10. Bản chất của Iterator

Iterator giúp trả lời câu hỏi:

**“Làm sao để duyệt qua các phần tử mà không cần biết collection thật sự được cài đặt thế nào?”**

Câu trả lời:

- collection cung cấp một iterator
- iterator giữ trạng thái duyệt hiện tại
- client chỉ gọi iterator để đi tiếp

---

## 11. Vai trò của iterator giữ trạng thái

Iterator thường giữ:

- vị trí hiện tại
- hoặc node hiện tại
- hoặc ngăn xếp nếu duyệt cây

Ví dụ đơn giản:

```java
private int index = 0;
```

Biến này cho biết iterator đang đứng ở đâu.

Khi gọi `next()`:

- nó trả về phần tử hiện tại
- rồi tiến tới phần tử kế tiếp

---

## 12. Ví dụ thực tế hơn: Playlist

Giả sử có playlist bài hát.

### Iterator

```java
public interface SongIterator {
    boolean hasNext();
    Song next();
}
```

### Song

```java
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

### Collection

```java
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

### Iterator cụ thể

```java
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

### Dùng

```java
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

## 13. Iterator khác for-loop thế nào

### For-loop

Bạn thường phải biết:

- collection có index không
- size là bao nhiêu
- lấy phần tử kiểu gì

### Iterator

Bạn chỉ cần:

- còn phần tử không?
- cho tôi phần tử tiếp theo

### Tóm gọn

- `for` = duyệt dựa trên cấu trúc
- `iterator` = duyệt qua giao diện thống nhất

---

## 14. Iterator rất mạnh khi collection phức tạp

Với `ArrayList`, có thể bạn chưa thấy hết lợi ích.

Nhưng với:

- cây
- linked list
- graph
- menu lồng nhau
- custom data structure

thì Iterator cực kỳ hữu ích.

Ví dụ collection là cây:

- client không cần biết duyệt DFS hay BFS cụ thể ra sao
- chỉ cần iterator cung cấp `next()`

---

## 15. Iterator có thể có nhiều kiểu duyệt

Đây là điểm rất hay.

Cùng một collection, bạn có thể có nhiều iterator:

- duyệt xuôi
- duyệt ngược
- duyệt chỉ phần tử chẵn
- duyệt theo DFS
- duyệt theo BFS

Tức là:

- dữ liệu giữ nguyên
- cách duyệt có thể đổi

### Mermaid nhiều cách duyệt

```mermaid
flowchart TD
    A[Collection] --> B[ForwardIterator]
    A --> C[ReverseIterator]
    A --> D[DFSIterator]
    A --> E[BFSIterator]
```

---

## 16. Ví dụ: Iterator xuôi và ngược

### Iterator xuôi

```java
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

### Iterator ngược

```java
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

## 17. Internal Iterator và External Iterator

Đây là khái niệm hay.

### a) External Iterator

Client tự điều khiển việc duyệt.

Ví dụ:

```java
while (iterator.hasNext()) {
    System.out.println(iterator.next());
}
```

Đây là loại phổ biến nhất.

### b) Internal Iterator

Collection tự duyệt và gọi callback cho client.

Ví dụ kiểu ý tưởng:

```java
collection.forEach(item -> System.out.println(item));
```

Ở đây client không tự điều khiển từng bước, mà collection lo phần đó.

---

## 18. Iterator trong Java hiện đại

Trong Java hiện đại, bạn rất hay gặp:

- `Iterator`
- enhanced for-loop
- `forEach`
- Stream API

Ví dụ:

```java
for (String name : names) {
    System.out.println(name);
}
```

Bên dưới, enhanced for thực chất dựa trên `Iterator` nếu collection hỗ trợ `Iterable`.

---

## 19. `Iterable` là gì

Nếu một class implement `Iterable<T>`, nó có thể dùng trong vòng `for-each`.

Ví dụ:

```java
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

```java
for (String name : collection) {
    System.out.println(name);
}
```

Đây là ứng dụng rất thực tế của Iterator pattern trong Java.

---

## 20. Iterator khác Composite thế nào

### Composite

Dùng để biểu diễn cấu trúc cây part-whole.

### Iterator

Dùng để duyệt qua phần tử.

Hai mẫu này hay đi cùng nhau:

- Composite tạo cây
- Iterator dùng để duyệt cây

### Tóm gọn

- Composite = cấu trúc
- Iterator = cách duyệt

---

## 21. Iterator khác Visitor thế nào

### Iterator

Đi qua từng phần tử.

### Visitor

Định nghĩa hành động áp dụng lên từng phần tử.

### Tóm gọn

- Iterator = “đi qua ai”
- Visitor = “làm gì với người đó”

---

## 22. Iterator khác Command thế nào

### Command

Biến hành động thành object.

### Iterator

Biến cách duyệt thành đối tượng có trạng thái.

### Tóm gọn

- Command = object hóa hành động
- Iterator = object hóa quá trình duyệt

---

## 23. Lợi ích của Iterator

### a) Che giấu cấu trúc nội bộ collection

Client không cần biết dữ liệu lưu kiểu gì.

### b) Cung cấp cách duyệt thống nhất

Mọi collection có thể dùng chung kiểu gọi.

### c) Hỗ trợ nhiều kiểu duyệt

Xuôi, ngược, lọc, DFS, BFS...

### d) Tách logic duyệt khỏi collection

Collection tập trung giữ dữ liệu, iterator tập trung duyệt.

---

## 24. Nhược điểm

### a) Tăng thêm class / interface nếu tự cài đặt

Nhất là với collection nhỏ.

### b) Với cấu trúc đơn giản, có thể hơi dư

Ví dụ mảng rất nhỏ thì `for` đủ dùng.

### c) Nếu collection thay đổi trong khi iterator đang duyệt có thể gây lỗi

Trong Java chuẩn, điều này hay dẫn tới `ConcurrentModificationException` với một số collection.

---

## 25. Khi nào nên dùng Iterator

Nên dùng khi:

- có custom collection
- muốn ẩn cấu trúc dữ liệu
- muốn hỗ trợ nhiều cách duyệt
- muốn client không phụ thuộc vào kiểu lưu trữ

Ví dụ:

- tree structure
- custom list
- menu system
- playlist
- scene graph
- domain collection đặc biệt

---

## 26. Khi nào không nên dùng

Không nên tự cài Iterator riêng khi:

- dữ liệu rất đơn giản
- Java collection có sẵn đã đủ
- việc tự viết iterator làm code dài hơn giá trị mang lại

Nhiều lúc chỉ cần:

- `List`
- `Set`
- `Map`
- `for-each`

là đủ tốt.

---

## 27. Sai lầm người mới hay gặp

### a) Nhầm Iterator với collection

Iterator không chứa dữ liệu chính; nó chỉ giúp duyệt dữ liệu.

### b) `next()` không kiểm tra `hasNext()`

Dễ lỗi khi vượt quá phần tử cuối.

### c) Để client truy cập cả iterator lẫn cấu trúc nội bộ

Làm mất ý nghĩa ẩn chi tiết.

### d) Tự cài iterator trong khi thư viện chuẩn đã có sẵn

Không sai, nhưng thường không cần thiết.

---

## 28. Mẫu code ngắn gọn dễ nhớ

```java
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

## 29. Công thức nhớ 1 câu

**Iterator cung cấp cách duyệt tuần tự qua các phần tử của một collection mà không làm lộ cấu trúc bên trong.**

---

## 30. Chốt cực ngắn

- Composite: tổ chức cấu trúc cây
- Iterator: duyệt qua phần tử
- Visitor: làm một hành động trên phần tử

---

## 31. Bảng nhớ nhanh đến hiện tại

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

## 32. Kết luận

Iterator trong Java là mẫu thiết kế rất quan trọng vì nó xuất hiện khắp nơi trong thực tế, đặc biệt qua:

- `Iterator`
- `Iterable`
- `for-each`
- collection framework

Điểm cốt lõi cần nhớ là:

**collection lo lưu dữ liệu, iterator lo duyệt dữ liệu.**

Bước tiếp theo học rất hợp lý là **Memento** hoặc **Visitor**. Nếu muốn dễ liên tưởng và thực dụng hơn, mình khuyên tiếp theo là **Memento**.

---

## Phụ lục: Tóm tắt siêu nhanh

```mermaid
mindmap
  root((Iterator))
    Mục tiêu
      Duyệt tuần tự
      Ẩn cấu trúc nội bộ
    Thành phần
      Iterator
      ConcreteIterator
      Aggregate
      ConcreteAggregate
    Lợi ích
      Giao diện thống nhất
      Nhiều cách duyệt
      Tách logic duyệt
    Ứng dụng
      List
      Playlist
      Tree
      Graph
      Menu
    Liên quan
      Composite
      Visitor
      Command
```
