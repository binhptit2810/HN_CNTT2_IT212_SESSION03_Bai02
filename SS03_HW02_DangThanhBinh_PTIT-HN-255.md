# BÀI 2: Tối ưu Prompt (Thiết kế Prompt Tóm tắt & Hệ thống hóa Tài liệu học tập)

## 1. Prompt sau khi tối ưu

```text
Hãy đóng vai một Giảng viên Java giàu kinh nghiệm, có phong cách giảng dạy trực quan, dễ hiểu cho sinh viên mới học lập trình.

Nhiệm vụ của bạn là đọc đoạn tài liệu về Java Garbage Collection (GC) được cung cấp và thực hiện các yêu cầu sau:

1. Tóm tắt nội dung dưới dạng bảng so sánh giữa Young Generation và Old Generation.
2. Bảng phải bao gồm các tiêu chí:
   - Các vùng con bên trong
   - Loại đối tượng lưu trữ
   - Điều kiện kích hoạt Garbage Collection
   - Tốc độ thực thi của Garbage Collection
3. Sử dụng ngôn ngữ đơn giản, ngắn gọn, dễ ghi nhớ.
4. Sau bảng so sánh, hãy tạo một sơ đồ ASCII để mô tả đường đi của một đối tượng từ khi được tạo bằng từ khóa new cho đến khi được thăng cấp (promoted) sang Old Generation.
5. Sơ đồ phải thể hiện rõ các bước:
   - new
   - Eden Space
   - Minor GC
   - Survivor Space
   - Nhiều lần sống sót
   - Promotion
   - Old Generation
6. Chỉ sử dụng thông tin có trong tài liệu được cung cấp.

Định dạng đầu ra:
- Phần 1: Bảng Markdown.
- Phần 2: Sơ đồ ASCII trong khối code.
- Phần 3: Tóm tắt ghi nhớ nhanh không quá 5 dòng.
```

---

## 2. Phản hồi từ AI sau khi chạy thử Prompt tối ưu

### Bảng so sánh Young Generation và Old Generation

| Tiêu chí               | Young Generation                                              | Old Generation                               |
| ---------------------- | ------------------------------------------------------------- | -------------------------------------------- |
| Các vùng con bên trong | Eden Space, Survivor S0, Survivor S1                          | Không đề cập vùng con trong tài liệu         |
| Loại đối tượng lưu trữ | Đối tượng mới được tạo và các đối tượng còn sống sau Minor GC | Các đối tượng có thời gian sống dài          |
| Điều kiện kích hoạt GC | Eden Space đầy → Minor GC                                     | Old Generation đầy → Major GC hoặc Full GC   |
| Tốc độ thực thi GC     | Nhanh hơn                                                     | Chậm hơn đáng kể                             |
| Mức độ ảnh hưởng       | Ảnh hưởng ít hơn tới ứng dụng                                 | Có thể Stop-the-World, dừng toàn bộ ứng dụng |

### Sơ đồ ASCII mô tả vòng đời của đối tượng

```text
        new
         |
         v
    +----------+
    |   Eden   |
    +----------+
         |
         | Eden đầy
         v
     Minor GC
         |
         v
 +----------------+
 | Survivor S0/S1 |
 +----------------+
         |
         | Sống sót qua
         | nhiều Minor GC
         v
     Promotion
         |
         v
 +----------------+
 | Old Generation |
 +----------------+
         |
         | Old đầy
         v
   Major / Full GC
```

### Tóm tắt ghi nhớ nhanh

- Đối tượng mới luôn được tạo ở Eden Space.
- Eden đầy sẽ kích hoạt Minor GC.
- Đối tượng sống sót được chuyển sang Survivor.
- Sau nhiều lần sống sót sẽ được Promote lên Old Generation.
- Old Generation đầy sẽ kích hoạt Major/Full GC, thường chậm hơn và có thể gây Stop-the-World.

```

```
