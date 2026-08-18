# 🐍 Python cơ bản — README ôn tập

Tài liệu này dùng để **ôn lại Python từ đầu khi quên cú pháp**.

> Cách học khuyến nghị: tự gõ lại code thay vì chỉ copy. Sau mỗi bài, hãy thử sửa code thành một bài khác.

---

## 📚 Mục lục

1. [`print()` – In dữ liệu](#1-print--in-dữ-liệu)
2. [Biến](#2-biến)
3. [Kiểu dữ liệu cơ bản](#3-kiểu-dữ-liệu-cơ-bản)
4. [`input()` – Nhập dữ liệu](#4-input--nhập-dữ-liệu)
5. [Phép toán](#5-phép-toán)
6. [So sánh](#6-so-sánh)
7. [`if / elif / else`](#7-if--elif--else)
8. [`and`, `or`, `not`](#8-and-or-not)
9. [`for`](#9-vòng-lặp-for)
10. [`while`](#10-vòng-lặp-while)
11. [`break`](#11-break)
12. [`continue`](#12-continue)
13. [List](#13-list)
14. [Dictionary](#14-dictionary)
15. [Function](#15-function)
16. [`import`](#16-import)
17. [`try / except`](#17-xử-lý-lỗi-cơ-bản)
18. [Bài tổng hợp](#18-bài-tổng-hợp-cực-cơ-bản)
19. [Bài tập luyện](#19-bài-tập-luyện)
20. [Thứ tự nên ôn](#-thứ-tự-nên-ôn)

---

## 1. `print()` – In dữ liệu

```python
print("Hello Python")
print("Xin chao")
print(10)
print(10 + 5)
```

`print()` dùng để **hiển thị dữ liệu ra màn hình**.

---

## 2. Biến

```python
name = "Lam"
age = 15
height = 1.70

print(name)
print(age)
print(height)
```

Ví dụ:

```python
name = "Lam"   # str
age = 15       # int
height = 1.70  # float
```

---

## 3. Kiểu dữ liệu cơ bản

```python
name = "Lam"
age = 15
height = 1.70
is_student = True

print(type(name))
print(type(age))
print(type(height))
print(type(is_student))
```

Các kiểu quan trọng:

| Kiểu | Ý nghĩa |
|---|---|
| `str` | Chuỗi |
| `int` | Số nguyên |
| `float` | Số thập phân |
| `bool` | `True` / `False` |

---

## 4. `input()` – Nhập dữ liệu

### Nhập chuỗi

```python
name = input("Nhap ten: ")

print("Xin chao", name)
```

### Nhập số nguyên

```python
age = int(input("Nhap tuoi: "))

print(age)
```

### Nhập số thực

```python
height = float(input("Nhap chieu cao: "))

print(height)
```

> **Quan trọng:** `input()` mặc định trả về `str`.

Vì vậy:

```python
age = int(input("Tuoi: "))
height = float(input("Chieu cao: "))
```

---

## 5. Phép toán

```python
a = 10
b = 3

print(a + b)
print(a - b)
print(a * b)
print(a / b)
print(a // b)
print(a % b)
print(a ** b)
```

| Toán tử | Ý nghĩa |
|---|---|
| `+` | Cộng |
| `-` | Trừ |
| `*` | Nhân |
| `/` | Chia |
| `//` | Chia lấy phần nguyên |
| `%` | Chia lấy dư |
| `**` | Lũy thừa |

---

## 6. So sánh

```python
a = 10
b = 5

print(a > b)
print(a < b)
print(a == b)
print(a != b)
print(a >= b)
print(a <= b)
```

Các phép so sánh trả về:

```python
True
False
```

---

## 7. `if / elif / else`

```python
age = int(input("Nhap tuoi: "))

if age >= 18:
    print("Nguoi lon")
elif age >= 13:
    print("Thanh thieu nien")
else:
    print("Tre em")
```

Cấu trúc:

```python
if dieu_kien:
    # code
elif dieu_kien:
    # code
else:
    # code
```

> Đây là một trong những phần quan trọng nhất của Python.

---

## 8. `and`, `or`, `not`

### `and`

```python
age = 15

if age >= 13 and age <= 18:
    print("Tuoi teen")
```

### `or`

```python
age = 20

if age < 13 or age > 18:
    print("Khong phai teen")
```

### `not`

```python
is_student = True

if not is_student:
    print("Khong phai hoc sinh")
```

---

## 9. Vòng lặp `for`

```python
for i in range(5):
    print(i)
```

Kết quả:

```text
0
1
2
3
4
```

### In từ 1 đến 10

```python
for i in range(1, 11):
    print(i)
```

### Bảng cửu chương

```python
n = int(input("Nhap n: "))

for i in range(1, 11):
    print(n, "x", i, "=", n * i)
```

---

## 10. Vòng lặp `while`

```python
i = 0

while i < 5:
    print(i)
    i += 1
```

Ghi nhớ:

```python
i += 1
```

tương đương:

```python
i = i + 1
```

---

## 11. `break`

`break` dùng để **dừng vòng lặp**.

```python
for i in range(10):
    if i == 5:
        break

    print(i)
```

---

## 12. `continue`

`continue` dùng để **bỏ qua lần lặp hiện tại**.

```python
for i in range(10):
    if i == 5:
        continue

    print(i)
```

Số `5` sẽ bị bỏ qua.

---

## 13. List

### Tạo list

```python
numbers = [10, 20, 30, 40, 50]

print(numbers)
print(numbers[0])
print(numbers[2])
```

Python bắt đầu đếm từ `0`:

```text
10 → index 0
20 → index 1
30 → index 2
```

### Thêm phần tử

```python
numbers.append(60)

print(numbers)
```

### Xóa phần tử

```python
numbers.remove(30)

print(numbers)
```

### Duyệt list

```python
for number in numbers:
    print(number)
```

---

## 14. Dictionary

### Tạo dictionary

```python
student = {
    "name": "Lam",
    "age": 15,
    "score": 9
}

print(student["name"])
print(student["age"])
print(student["score"])
```

### Thay đổi dữ liệu

```python
student["score"] = 10
```

### Thêm dữ liệu

```python
student["school"] = "ABC"
```

---

## 15. Function

### Function cơ bản

```python
def hello():
    print("Hello Python")


hello()
```

### Function có tham số

```python
def hello(name):
    print("Xin chao", name)


hello("Lam")
hello("An")
```

### Function trả về kết quả

```python
def add(a, b):
    return a + b


result = add(10, 20)

print(result)
```

---

## 16. `import`

### `math`

```python
import math

print(math.sqrt(25))
print(math.pi)
```

### `random`

```python
import random

number = random.randint(1, 100)

print(number)
```

---

## 17. Xử lý lỗi cơ bản

Dùng `try / except` để xử lý trường hợp nhập sai dữ liệu.

```python
try:
    age = int(input("Nhap tuoi: "))
    print(age)

except ValueError:
    print("Ban phai nhap so!")
```

---

# 18. Bài tổng hợp cực cơ bản

Hãy thử **tự viết lại mà không nhìn code trước**:

```python
name = input("Nhap ten: ")
age = int(input("Nhap tuoi: "))

print("Xin chao", name)
print("Tuoi:", age)

if age >= 18:
    print("Ban da truong thanh")
else:
    print("Ban chua du 18 tuoi")
```

---

# 19. Bài tập luyện

## Bài 1 — Tính tổng

```python
a = int(input("Nhap a: "))
b = int(input("Nhap b: "))

print("Tong =", a + b)
```

Sau đó tự bổ sung:

- Hiệu
- Tích
- Thương

---

## Bài 2 — Kiểm tra chẵn lẻ

```python
number = int(input("Nhap so: "))

if number % 2 == 0:
    print("So chan")
else:
    print("So le")
```

---

## Bài 3 — Tìm số lớn hơn

```python
a = int(input("Nhap a: "))
b = int(input("Nhap b: "))

if a > b:
    print("a lon hon b")
elif a < b:
    print("a nho hon b")
else:
    print("Hai so bang nhau")
```

---

## Bài 4 — In từ 1 đến 100

```python
for i in range(1, 101):
    print(i)
```

---

## Bài 5 — Tổng từ 1 đến 100

```python
total = 0

for i in range(1, 101):
    total += i

print(total)
```

---

## Bài 6 — Máy tính đơn giản

```python
a = float(input("Nhap a: "))
b = float(input("Nhap b: "))
operator = input("Nhap phep tinh (+ - * /): ")

if operator == "+":
    print(a + b)

elif operator == "-":
    print(a - b)

elif operator == "*":
    print(a * b)

elif operator == "/":
    if b != 0:
        print(a / b)
    else:
        print("Khong the chia cho 0")

else:
    print("Phep tinh khong hop le")
```

---

# 🧠 Thứ tự nên ôn

```text
1. print()
2. Biến
3. str / int / float / bool
4. input()
5. Phép toán
6. if / elif / else
7. and / or / not
8. for
9. while
10. break / continue
11. list
12. dictionary
13. function
14. import
15. try / except
```

## 🎯 Cách luyện

- Tự gõ lại từng đoạn code.
- Không nhìn code trong lần thử thứ hai.
- Sau khi chạy được, thay đổi biến và điều kiện.
- Kết hợp nhiều kiến thức thành một chương trình nhỏ.
- Khi quên cú pháp, quay lại đúng phần cần ôn thay vì học lại toàn bộ.

### Ví dụ nâng cấp

Từ máy tính đơn giản, bạn có thể phát triển thành:

```text
Máy tính nhiều phép tính
↓
Menu chương trình
↓
Vòng lặp while
↓
Hàm function
↓
Lưu lịch sử phép tính bằng list
```

---

## ✅ Mục tiêu sau khi ôn xong

Bạn nên tự viết được chương trình có:

```text
input
↓
xử lý dữ liệu
↓
if / else
↓
for / while
↓
list / dictionary
↓
function
↓
import
↓
try / except
```

Đây là nền tảng cần nắm trước khi chuyển sang **Pygame, tự động hóa, xử lý dữ liệu hoặc AI bằng Python**.
