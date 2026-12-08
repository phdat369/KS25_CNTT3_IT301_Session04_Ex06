# Phân tích lỗi: giao dịch lớn nhất tháng

## 1. largest([]) và cơ sở đúng

Hiện tại hàm đang sai là do khi 0 phần tử mà chúng ta gọi thì nó bị lỗi index do chưa có trường hợp check rỗng, vì thế phải thêm trường hợp check khi không có phần tử

Cách sửa là thêm 1 câu lệnh if ở trên câu lệnh trên :

```python
if len(transactions) == 0:
        return None
if len(transactions) == 1:
        return transactions[0]
```

## 2. Cây lời gọi

| List      | Số lời gọi |
| --------- | ------------- |
| [1, 2, 3] | 7             |
| [3, 2, 1] | 3             |

## 3. Số lời gọi đo được với list tăng dần

| Độ dài | Số lời gọi |
| --------- | ------------- |
| 10        | 1023          |
| 15        | 32767         |
| 20        | 1048575       |

Vì sao list giảm dần nhanh:

## 4. Phần ghép mới; số lời gọi; Big-O

```Python
largest = largest(transactions[1:])

    if transactions[0] > largest:
        return transactions[0]

    return largest
```

Với n phần tử thì số lời gọi hàm là n và Big-O là O(n)

## 5. Chi phí sao chép lát cắt

Tương đối nhỏ

## 6. Bộ dữ liệu thử

| Đầu vào             | Kết quả mong đợi | Kết quả sau khi sửa |
| ---------------------- | -------------------- | ---------------------- |
| []                     | None                 | None                   |
| [75000]                | 75000                | 75000                  |
| [10000,20000,30000]    | 30000                | 30000                  |
| [100000,500000,500000] | 500000               | 500000                 |
