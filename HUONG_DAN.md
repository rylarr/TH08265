# Hướng dẫn làm đề SOF3041 cho người chưa học gì

Đề chia 4 phần: **viết test (3đ) + test cho Service (3đ+1đ) + Selenium (2đ) + CI/CD (1đ)**. Phần 1–2 chiếm 7/10 điểm và đều là JUnit, nên học kỹ 2 phần này.

## 0. Ba khái niệm cần biết

**Unit test** = một hàm nhỏ gọi hàm thật, rồi so kết quả với kết quả mong đợi.
```java
@Test
void vd() { assertEquals(600, TinhTong.tong(new int[]{100,200,300})); }
//                   ^mong đợi    ^kết quả thật
```
- `assertEquals(a, b)`: a phải bằng b. `assertTrue/False`: đúng/sai. `assertThrows(X.class, () -> code)`: code phải ném lỗi X.

**Kỹ thuật biên**: lỗi hay nằm sát ranh giới. Với khoảng 1..1000, test: `0, 1, 2, 999, 1000, 1001`.
Mẹo nhớ: *"ngay trước biên, đúng biên, ngay sau biên"* ở cả 2 đầu.

**Phân vùng tương đương**: chia đầu vào thành vùng mà cả vùng xử lý giống nhau, mỗi vùng test 1 đại diện.
Với 1..1000: vùng `<1` (sai), vùng `1..1000` (đúng), vùng `>1000` (sai).
Với điểm 0..10: `<0` (sai), `0..10` (đúng), `>10` (sai).

## 1. Chạy project này
1. Cài JDK 17+ và IntelliJ (hoặc Eclipse/NetBeans), mở thư mục project dạng **Maven** (File → Open → chọn `pom.xml`).
2. Chạy toàn bộ test: chuột phải `src/test/java` → *Run All Tests*, hoặc terminal: `mvn test`.
3. Màu xanh = pass. Thầy chấm chủ yếu nhìn cái này.

## 2. Từng phần trong đề

| Phần | File | Làm gì |
|---|---|---|
| 1 (3đ) | `TinhTong.java`, `TinhTongTest.java` | Hàm cộng các số trong mảng nằm trong 1..1000 (số ngoài khoảng bị bỏ qua). Test: biên + 3 vùng tương đương + mảng rỗng/null |
| 2 (1đ) | `SinhVien.java`, `SinhVienService.java` | Class 6 thuộc tính + hàm `sua(maSV, svMoi)` |
| 2 (2đ) | `SinhVienServiceTest.java` | Test điểm 0..10: `-0.1, 0, 0.1, 5, 9.9, 10, 10.1` |
| 2 (1đ) | `validate()` + các test `...Trong` | Chuỗi null/rỗng/khoảng trắng → ném `IllegalArgumentException` |
| 3 (2đ) | `VitimexScript.java` | Selenium: đăng ký → đăng nhập lại |
| 4 (1đ) | `.github/workflows/ci.yml` | GitHub tự chạy `mvn test` mỗi lần push |

> Đề không nói rõ "tổng từ 1–1000" nghĩa là gì. Mình hiểu: *cộng các phần tử có giá trị 1..1000*. Nếu thầy giải thích khác (ví dụ ném lỗi khi số ngoài khoảng), sửa 1 dòng `if` trong `TinhTong.java` và đổi `assertEquals(0,…)` thành `assertThrows`.

## 3. Phần 3 – Selenium (cần chỉnh khi thi)
Chạy: `mvn test -Dtest=VitimexScript` (cần Chrome).
Mình **không mở được web vitimex** từ môi trường làm bài, nên locator là đoán theo chữ "Đăng ký/Đăng nhập". Khi thi, nếu báo `NoSuchElementException`:
1. Mở web, chuột phải vào ô/nút → **Inspect**.
2. Sửa 3 hằng số `LINK_DANG_KY`, `LINK_DANG_NHAP`, `NUT_SUBMIT` ở đầu file, và thứ tự các ô trong `dien(...)` (ví dụ web chỉ có Họ tên, Email, Mật khẩu).
3. Dùng email khác mỗi lần (code đã tự tạo từ thời gian hiện tại).

## 4. Phần 4 – CI/CD (làm đúng thứ tự)
1. Vào github.com → **New repository** → đặt tên → **không** tick "Add README" → Create.
2. Trong thư mục project, mở terminal:
```bash
git init
git add .
git commit -m "bai thi SOF3041"
git branch -M main
git remote add origin https://github.com/<ten-ban>/<ten-repo>.git
git push -u origin main
```
(Lần đầu GitHub sẽ yêu cầu đăng nhập / token.)
3. File workflow đã có sẵn ở `.github/workflows/ci.yml`, nên push xong là chạy.
4. Vào repo → tab **Actions** → thấy dấu ✔ xanh là CI pass. Chụp màn hình/mở sẵn cho giám thị.

Thứ tự đề yêu cầu: tạo repo + liên kết → tạo workflow → chạy test local pass → push → xác nhận Actions.

## 5. Phân bổ 60 phút gợi ý
- 0–10': tạo project, thêm dependency JUnit (copy `pom.xml`)
- 10–25': Phần 1
- 25–40': Phần 2
- 40–50': Selenium
- 50–60': Git + CI

Trước khi thi hãy **tự gõ lại 1 lần** thay vì copy: test thường hỏi vấn đáp "tại sao chọn giá trị này".

## 6. Lưu ý
- Đổi tên thư mục project thành `<MãSV>_<NgàyThi>` đúng đề (ví dụ `PH28013_20012024`) và đặt trên Desktop.
- Mình chưa chạy được `mvn test` trong môi trường này (Maven Central bị chặn); logic Java chính đã được kiểm bằng chương trình thử riêng. Hãy chạy `mvn test` trên máy bạn trước và báo mình nếu có lỗi.
