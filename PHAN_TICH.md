# PHÂN TÍCH LỖI HÀM SPLIT_BATCHES

### 1. Lỗi chia ra số thực

Phép chia `batch / 2` trả về kiểu dữ liệu số thực (float), khiến số đơn bị lẻ như 312.5.

Cần sử dụng phép chia nguyên làm tròn lên:

```python
batch = (batch + 1) // 2
```

Ví dụ: 625 đơn chia đôi thành 313 và 312. Lô lớn nhất là 313 đơn, không bị mất đơn.

### 2. Lỗi chia thừa một lần

Với 1.000 đơn và sức chứa 500:

- Lượt 1: 1000 >= 500, chia còn 500.
- Lượt 2: 500 >= 500, tiếp tục chia còn 250.

Chương trình chia 2 lần thay vì 1 lần vì điều kiện `batch >= capacity` vẫn chia khi số đơn đã bằng sức chứa.

Cách sửa: đổi điều kiện thành:

```python
while batch > capacity:
```

### 3. Lỗi vòng lặp vô hạn khi capacity bằng 0

Khi `capacity = 0`, điều kiện `batch >= capacity` luôn đúng.

Nếu dùng phép chia nguyên, batch sẽ giảm dần về 0 rồi giữ nguyên 0. Nếu dùng phép chia thực, batch tiến dần về 0 nhưng không đạt 0 trong số bước hữu hạn.

Vì vậy vòng lặp không bao giờ kết thúc.

Cần kiểm tra trước vòng lặp:

```python
if capacity <= 0:
    return None
```

### 4. Số lần chia đôi

Với sức chứa 500:

- 1.000 đơn: chia 1 lần.
- 10.000 đơn: chia 5 lần.
- 100.000 đơn: chia 8 lần.
- 1.000.000 đơn: chia 11 lần.

Khi số đơn tăng 10 lần, số lần chia chỉ tăng khoảng 3 đến 4 lần.

### 5. Phân tích độ phức tạp Big-O

Độ phức tạp của thuật toán là O(log n) vì mỗi lần lặp, số đơn được giảm đi một nửa.

Thuật toán không phải O(n) vì không cần duyệt từng đơn hàng mà chỉ chia đôi số lượng qua mỗi lần lặp.

Không cần ghi cơ số của log trong Big-O vì các cơ số log khác nhau chỉ chênh lệch nhau một hằng số, không ảnh hưởng đến độ phức tạp tiệm cận.

### 6. Kiểm tra với 8.000.000 đơn

Ta biết 1.000.000 đơn cần 11 lần chia.

Với 8.000.000 đơn, số lần chia dự kiến là 14 lần.

Kiểm tra bằng chương trình cho kết quả:

```python
(14, 489)
```

Như vậy, sau 14 lần chia, lô lớn nhất còn 489 đơn, nhỏ hơn sức chứa 500.

### Kết luận

Cần sửa phép chia thành chia nguyên làm tròn lên, đổi điều kiện vòng lặp thành `batch > capacity`, kiểm tra `capacity` trước khi chia và cập nhật Big-O thành O(log n).

Sau khi sửa, thuật toán đảm bảo không mất đơn, không chia thừa, không bị lặp vô hạn và luôn kết thúc.