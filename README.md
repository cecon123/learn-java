# Java Design Patterns

Repository này tổng hợp các **Design Pattern phổ biến trong Java** theo hướng dễ học, dễ tra cứu và dễ ôn tập.

Mỗi pattern sẽ có file riêng trong thư mục [`design-patterns`](./design-patterns) để bạn có thể đọc nhanh theo từng chủ đề.

> Ghi chú: danh sách link bên dưới đang bám theo các file hiện có trong thư mục của bạn ở ảnh chụp. Nếu bạn đổi tên file, hãy cập nhật lại link tương ứng.

---

## Mục tiêu của repo

- Hệ thống lại các design pattern quan trọng
- Giải thích ngắn gọn, dễ nhớ
- Cho phép tra cứu nhanh theo từng nhóm
- Phù hợp để ôn tập, học lại hoặc dùng làm tài liệu tham khảo

---

## Cấu trúc thư mục

```bash
learn-java/
├── README.md
└── design-patterns/
    ├── FACADE.md
    ├── MEDIATOR.md
    ├── MEMENTOR.md
    ├── OBSERVER.md
    ├── PROTOTYPE.md
    ├── PROXY.md
    ├── SINGLETON.md
    ├── SOLID.md
    ├── STATE.md
    ├── STRATEGY.md
    ├── TEMPLATE_METHOD.md
    └── VISITOR.md
```

---

# Design Patterns Index

## Creational Patterns

Các pattern thuộc nhóm này tập trung vào **cách tạo object linh hoạt và dễ mở rộng**.

- [Singleton](./design-patterns/SINGLETON.md) — Đảm bảo chỉ có một instance duy nhất
- [Prototype](./design-patterns/PROTOTYPE.md) — Tạo object mới bằng cách sao chép mẫu

---

## Structural Patterns

Các pattern thuộc nhóm này tập trung vào **cách tổ chức, kết hợp và bao bọc object** để hệ thống rõ ràng hơn.

- [Facade](./design-patterns/FACADE.md) — Cung cấp giao diện đơn giản cho hệ thống phức tạp
- [Proxy](./design-patterns/PROXY.md) — Đại diện và kiểm soát truy cập đến object thật

---

## Behavioral Patterns

Các pattern thuộc nhóm này tập trung vào **hành vi và cách các object tương tác với nhau**.

- [Mediator](./design-patterns/MEDIATOR.md) — Điều phối giao tiếp giữa nhiều object
- [Memento](./design-patterns/MEMENTOR.md) — Lưu snapshot trạng thái để phục hồi
- [Observer](./design-patterns/OBSERVER.md) — Một thay đổi, nhiều nơi được thông báo
- [State](./design-patterns/STATE.md) — Một object, nhiều trạng thái hành vi
- [Strategy](./design-patterns/STRATEGY.md) — Một việc, nhiều cách làm
- [Template Method](./design-patterns/TEMPLATE_METHOD.md) — Khung quy trình cố định, thay vài bước
- [Visitor](./design-patterns/VISITOR.md) — Tách thao tác khỏi cấu trúc object

---

## Principle / Related Notes

- [SOLID](./design-patterns/SOLID.md) — 5 nguyên tắc thiết kế hướng đối tượng giúp code dễ mở rộng và bảo trì hơn

---

# Bảng tổng kết siêu ngắn

| Pattern | Nhóm | Ý tưởng cốt lõi |
| --- | --- | --- |
| Singleton | Creational | Đảm bảo chỉ có 1 instance duy nhất |
| Prototype | Creational | Tạo object mới bằng cách sao chép mẫu |
| Facade | Structural | Cung cấp giao diện đơn giản cho hệ thống phức tạp |
| Proxy | Structural | Đại diện và kiểm soát truy cập đến object thật |
| Mediator | Behavioral | Điều phối giao tiếp giữa nhiều object |
| Memento | Behavioral | Lưu snapshot trạng thái để phục hồi |
| Observer | Behavioral | Một thay đổi, nhiều nơi được thông báo |
| State | Behavioral | Một object, nhiều trạng thái hành vi |
| Strategy | Behavioral | Một việc, nhiều cách làm |
| Template Method | Behavioral | Khung quy trình cố định, thay vài bước |
| Visitor | Behavioral | Tách thao tác khỏi cấu trúc object |

---

# Khi nào dùng pattern nào?

| Tình huống | Pattern hợp lý |
| --- | --- |
| Chỉ muốn có 1 object duy nhất | Singleton |
| Có object mẫu và muốn copy ra object mới | Prototype |
| Muốn ẩn sự phức tạp sau API đơn giản | Facade |
| Muốn kiểm soát truy cập vào object thật | Proxy |
| Một thay đổi, nhiều nơi được báo | Observer |
| Một việc có nhiều cách làm | Strategy |
| Một object có nhiều trạng thái hành vi | State |
| Quy trình chung cố định, khác vài bước | Template Method |
| Nhiều object cần giao tiếp qua trung tâm | Mediator |
| Muốn lưu/khôi phục trạng thái cũ | Memento |
| Muốn thêm thao tác mới trên cấu trúc object ổn định | Visitor |

---

# Pattern nào hay bị nhầm với pattern nào?

| Pattern | Hay bị nhầm với | Cách phân biệt nhanh |
| --- | --- | --- |
| Prototype | Memento | copy object mới vs lưu trạng thái để restore |
| Observer | Mediator | thông báo thay đổi vs điều phối giao tiếp |
| Strategy | State | chọn cách làm vs hành vi theo trạng thái |
| Strategy | Template Method | composition vs inheritance |
| Visitor | Strategy | thao tác trên nhiều element vs chọn 1 cách xử lý |
| Facade | Proxy | đơn giản hóa truy cập vs kiểm soát truy cập |

---

# Gợi ý thứ tự học

## Tạo object
- [Singleton](./design-patterns/SINGLETON.md)
- [Prototype](./design-patterns/PROTOTYPE.md)

## Cấu trúc object
- [Facade](./design-patterns/FACADE.md)
- [Proxy](./design-patterns/PROXY.md)

## Hành vi
- [Observer](./design-patterns/OBSERVER.md)
- [Strategy](./design-patterns/STRATEGY.md)
- [State](./design-patterns/STATE.md)
- [Template Method](./design-patterns/TEMPLATE_METHOD.md)
- [Mediator](./design-patterns/MEDIATOR.md)
- [Memento](./design-patterns/MEMENTOR.md)
- [Visitor](./design-patterns/VISITOR.md)

---

# Cách học để không bị loạn

Một cách nhớ nhanh và hiệu quả:

1. Nhớ **1 câu ngắn** cho mỗi pattern  
   - Strategy = một việc, nhiều cách làm  
   - State = một object, nhiều trạng thái hành vi  
   - Facade = mặt tiền đơn giản cho hệ thống phức tạp  

2. Nhớ **1 ví dụ đời thường**  
   - Proxy = người gác cổng  
   - Mediator = người điều phối trung tâm  
   - Observer = subscribe / notify  

3. Nhớ **1 pattern dễ nhầm với nó**  
   - Strategy vs State  
   - Observer vs Mediator  
   - Prototype vs Memento  

---

# Kết luận ngắn gọn

Nếu tóm tắt thật nhanh:

- **Creational**: tạo object sao cho linh hoạt
- **Structural**: ghép object sao cho hợp lý
- **Behavioral**: cho object phối hợp và hành xử sạch hơn

Tinh thần cốt lõi của 3 nhóm:

- **Creational** = tạo đúng cách
- **Structural** = nối đúng cách
- **Behavioral** = tương tác đúng cách

---

# Đóng góp

Nếu bạn muốn mở rộng repo này, có thể bổ sung cho mỗi pattern:

- Mục đích
- Khi nào dùng
- Ưu / nhược điểm
- Ví dụ thực tế
- Code Java minh họa
- So sánh với các pattern dễ nhầm

---

# License

MIT
