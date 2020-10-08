- Khi xây dựng hệ thống, nên cho người đọc hiểu được về hệ thống mà không nên cho người đọc hiểu về framework mà ta đã sử dụng.
- Kiến trúc clean của Robert C.martin (Bác của Bob) trong API project.
- Kiến trúc này sử dụng một số kiến trúc hiện đại hàng đầu như hexagonal architecture, onion architecture và screaming architecture.
- Kiến trúc này nhằm làm cho ứng dụng linh hoạt hơn trước sự thay đổi của khách hàng.

Tư tưởng chủ đạo là:
các thành phần bên ngoài như **Controllers**, **presenters**, **gateways** phụ thuộc vào **Use Cases ** và **Use Cases** phụ thuộc vào **Entities**
## Enitites và Use Cases
- Phần mềm trong layer này chứa các quy tắc nghiệp vụ dành riêng cho ứng dụng. Nó đóng gói và thực hiện tất cả các use case của hệ thống. Các use case này điều phối luồng dữ liệu đến và đi từ entities, và hướng các entities đó sử dụng các quy tắc kinh doanh của toàn bộ doanh nghiệp để phục vụ cho use case.
- 2 thành phần này là trái tim của ứng dụng:
  - Entities layers: chứa tất cả các thực thể kinh doanh để xây dựng ứng dụng.
  - Use cases layer: chứa tát cả các kịch bản kinh doanh mà ứng dụng hỗ trợ.
- 2 layers core này chứa quy tắc và logic trong kinh doanh của ứng dụng.
- 2 layers này không phụ thuộc vào bất kỳ framework nào, và nó chỉ thay đổi khi quy tắc kinh doanh thay đổi.
- các layers bên ngoài thì sẽ thấy nhiều frameworks hơn và sự thay đổi code cũng nhiều hơn theo thời gian do sự thay đổi của công nghệ cũng như sự hiệu quả của framework.
- Entities và use case là 2 layers độc lập và chỉ phụ thuộc vào bản thân nó.


### Entities layer:
```
module.exports = class Student {
  constructor(id = null, firstName, lastName, email, Enrollments) {
      this.id = id;
      this.firstName = firstName;
      this.lastName = lastName;
      this.email = email;
      this.Enrollments = Enrollments;
  }
};
 
module.exports = class Course {
  constructor(id = null, Name) {
      this.id = id;
      this.Name = Name;
  }
};
```
- Ta có thể thấy không có bất kỳ "require(...)" nào.
- Không bị ảnh hưởng bởi sự thay đổi bên ngoài như routing hoặc controllers. Ta có thể nhất quán với bất kỳ loại database nào(SQL, NoSQL).
### Use Cases
- Đây là nơi tập trung logic của mình. Mỗi use case điều phối tất cả logic cho một use case kinh doanh cụ thể. API ứng dụng ví dụ cần hỗ trợ các use cases sau:
- Lấy danh sách học sinh
- lấy một học sinh cụ thể và định danh.
- Thêm mới một học sinh

refer: https://medium.com/better-programming/node-clean-architecture-deep-dive-ab68e523554b