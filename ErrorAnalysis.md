# Phân tích lỗi Data Binding

## 1. Lỗi name bị null

### Nguyên nhân:
- HTML dùng: name="restaurantName"
- Model dùng: name

=> Spring mapping theo key => không match => null

### Kết luận:
Field HTML phải trùng EXACT với field trong POJO

---

## 2. Lỗi checkbox boolean

### HTML hiện tại:
<input type="checkbox" name="active" value="MỞ_CỬA">

### Vấn đề:
- Checkbox gửi:
    - checked => "MỞ_CỬA"
    - unchecked => null

=> Không convert được sang boolean

---

## 3. Cách fix chuẩn

### Cách 1 (HTML thuần)
<input type="checkbox" name="active" value="true">

### Cách 2 (best practice - Thymeleaf)
th:field="*{active}"

=> Spring tự handle:
- checked => true
- unchecked => false

---

## 4. Best Practice

- Luôn dùng:
    - th:object
    - th:field
- Tránh viết name thủ công
- Dùng DTO/POJO rõ ràng
- Validate input

---

## 5. Kết luận

Lỗi do:
1. Sai naming convention
2. Sai kiểu dữ liệu checkbox

=> Fix bằng Thymeleaf binding