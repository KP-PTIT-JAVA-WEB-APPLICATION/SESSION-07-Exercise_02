# Phân tích việc lặp code `model.addAttribute("categories", ...)` trong Spring MVC

## 1. Đang vi phạm nguyên tắc lập trình nào?

Việc lặp lại cùng một đoạn code ở nhiều nơi đang vi phạm nguyên tắc nổi tiếng:

```text
DRY - Don't Repeat Yourself
```

Ý nghĩa:

* Không lặp lại cùng một logic nhiều lần.
* Mỗi kiến thức / logic nên tồn tại ở một nơi duy nhất trong hệ thống.

Trong ví dụ này, danh sách `categories` được viết lại ở cả 3 hàm GET:

* `/add`
* `/edit`
* `/search`

Điều này tạo ra code trùng lặp (duplicate code).

---

## 2. Nếu mở rộng thành 20 trang thì rủi ro bảo trì là gì?

Nếu sau này có 20 giao diện đều cần danh sách **Nhóm món ăn**, rủi ro sẽ rất lớn.

### a. Sửa một nơi nhưng quên nơi khác

Ví dụ thêm nhóm mới:

```text
Combo
```

Bạn phải sửa 20 chỗ. Chỉ cần quên 1 chỗ là dữ liệu hiển thị không đồng nhất.

---

### b. Dễ phát sinh bug giao diện

Trang A có nhóm mới, trang B chưa có.

Kết quả:

* Dropdown khác nhau
* Form add/edit/search hiển thị lệch nhau
* Người dùng khó hiểu

---

### c. Tốn thời gian bảo trì

Mỗi lần thay đổi danh mục phải tìm toàn bộ project để sửa.

Điều này làm:

* Tăng thời gian sửa lỗi
* Tăng chi phí bảo trì
* Giảm tốc độ phát triển tính năng mới

---

### d. Code khó đọc, khó mở rộng

Controller chứa quá nhiều đoạn lặp khiến file dài và rối.

Developer mới vào dự án sẽ khó nắm luồng xử lý.

---

## 3. Giải pháp tốt hơn

Nên gom logic dùng chung vào một nơi, ví dụ:

* `@ModelAttribute`
* Service lấy categories
* Enum danh mục món ăn
* Global Controller Advice

Ví dụ:

```java
@ModelAttribute("categories")
public List<String> categories(){
    return Arrays.asList("Món chính", "Đồ uống", "Tráng miệng", "Topping");
}
```

Khi đó mọi handler đều dùng lại được.

---

## 4. Kết luận

Lặp lại `model.addAttribute("categories", ...)` ở nhiều hàm là vi phạm nguyên tắc:

```text
DRY (Don't Repeat Yourself)
```

Nếu hệ thống tăng lên 20 trang, việc bảo trì sẽ dễ lỗi, tốn thời gian, dữ liệu không đồng bộ và code ngày càng khó quản lý.
