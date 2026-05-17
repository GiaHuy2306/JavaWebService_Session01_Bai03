### 1. Vai trò của HTTP Status Codes trong REST API

* HTTP Status Code giúp:

  * client biết request thành công hay thất bại
  * xác định loại lỗi
  * xử lý logic phù hợp

### 2. Tại sao trả về null là không tốt?

* Vấn đề:

  * Trả về null có thể gây hiểu lầm
  * không biết lỗi hay thành công
  * khó xử lí logic
  * dễ crash

### 3. Nên dùng ResponseEntity<>(HttpStatus.NOT_FOUND)

* Khi đó:
  * client biết request thất bại
  * xử lí logic phù hợp

### 4. Content Negotiation là gì?

* Content Negotiation cho phép:

  * cùng một API
    * nhưng trả về nhiều định dạng khác nhau

* Ví dụ:

  * JSON
  * XML

### 5. Vì sao cần Jackson Dataformat XML?

Spring Boot mặc định:
* chỉ hỗ trợ JSON

Muốn hỗ trợ XML cần thêm dependency:

Dependency này giúp:

* convert object Java -> XML
* tương tự Jackson convert sang JSON