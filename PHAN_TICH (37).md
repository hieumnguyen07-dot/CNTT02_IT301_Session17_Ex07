# Phân tích lỗi: ô "Chuyến rẻ nhất"

## 1. Cây chia và các lần trộn của mã hiện tại

Ký hiệu ngắn gọn: 101(250) = ("05:30", 250, "FT101"), 108(290) = FT108, 102(310) = FT102, 103(250) = FT103, 110(275) = FT110, 105(290) = FT105.

```
                    [101(250), 108(290), 102(310), 103(250), 110(275), 105(290)]
                   /                                                      \
     [101(250), 108(290), 102(310)]                           [103(250), 110(275), 105(290)]
     /                         \                            /                         \
```

\[101(250)\]              \[108(290), 102(310)\]           \[103(250)\]              \[110(275), 105(290)\] /                  \\                                     /                  \
\[108(290)\]            \[102(310)\]                       \[110(275)\]            \[105(290)\]

Các lần trộn (với điều kiện key(left\[i\]) < key(right\[j\]) trong mã cũ):

1. Trộn \[108(290)\] và \[102(310)\] -> \[108(290), 102(310)\] (290 < 310).
2. Trộn \[101(250)\] và \[108(290), 102(310)\] -> \[101(250), 108(290), 102(310)\] (250 < 290).
3. Trộn \[110(275)\] và \[105(290)\] -> \[110(275), 105(290)\] (275 < 290).
4. Trộn \[103(250)\] và \[110(275), 105(290)\] -> \[103(250), 110(275), 105(290)\] (250 < 275).
5. Trộn cuối \[101(250), 108(290), 102(310)\] và \[103(250), 110(275), 105(290)\]:
   * 250 < 250 là False -> lấy 103(250)
   * 250 < 275 là True  -> lấy 101(250)
   * 290 < 275 là False -> lấy 110(275)
   * 290 < 290 là False -> lấy 105(290)
   * Phần còn lại -> lấy 108(290), 102(310)
   * Kết quả mã cũ: \[103(250), 101(250), 110(275), 105(290), 108(290), 102(310)\].

## 2. Lần trộn đưa FT103 lên trước

FT103 bị đưa lên trước FT101 ở lần trộn cuối cùng (hợp nhất nửa trái \[FT101, FT108, FT102\] và nửa phải \[FT103, FT110, FT105\]). Phép so sánh quyết định là key(left\[i\]) < key(right\[j\]) với left\[0\] là FT101 (giá 250) và right\[0\] là FT103 (giá 250): biểu thức 250 < 250 trả về False, nên nhánh else chạy và chọn right\[0\] (FT103) trước.

## 3. Tính ổn định và dấu so sánh

* Tính ổn định (stability): Thuật toán sắp xếp ổn định bảo toàn thứ tự tương đối ban đầu của các phần tử có khóa (key) bằng nhau.
* Vì sao < làm mất tính ổn định: Khi khóa bằng nhau, < trả về False nên vòng trộn ưu tiên lấy phần tử từ mảng right (đứng sau trong mảng gốc) thay vì left (đứng trước).
* Vị trí cần sửa trong vòng trộn: Ở nhánh if của vòng while i < len(left) and j < len(right):, đổi thành key(left\[i\]) <= key(right\[j\]).

## 4. Vì sao lỗi không lộ khi giá khác nhau

Khi mọi chuyến đều có giá khác nhau, không bao giờ xảy ra trường hợp key(left\[i\]) == key(right\[j\]). Do đó <= và < cho cùng kết quả so sánh ở mọi bước trộn, và tính ổn định không bị kiểm thử.

## 5. Lát cắt với k âm và cách sửa

* Với k = -1, ranked\[:k\] là ranked\[:-1\], trả về mọi phần tử trừ phần tử cuối (với 6 chuyến sẽ ra 5 chuyến).
* Với k = 0, ranked\[:0\] trả về \[\] (list rỗng).
* Cách sửa: Thêm guard ở đầu cheapest(trips, k): if k <= 0: return \[\]

## 6. Dùng sorted thay thế

Có, kết quả vẫn giữ quy định cùng giá thì chuyến sớm trước. Vì Timsort của Python (sorted) là thuật toán sắp xếp ổn định, nên khi trips đã theo thứ tự giờ khởi hành, các phần tử có cùng key(t) = t\[1\] giữ nguyên thứ tự ban đầu.

## 7. Độ phức tạp và ý tưởng khi k nhỏ

* Thời gian: $O(n \log n)$ do merge_sort_by chiếm ưu thế (bước cắt ranked\[:k\] tốn $O(k)$).
* Bộ nhớ phụ: $O(n)$ cho các lát cắt/mảng trung gian của Merge sort và danh sách kết quả ranked.
* Ý tưởng khi k rất nhỏ và n lớn: Dùng heap kích thước tối đa k (ví dụ min-heap / chọn top-k bằng heapq.nsmallest(k, trips, key=lambda t: (t\[1\], idx)) hoặc duy trì max-heap/top-k có kèm chỉ số gốc để giữ ổn định) nhằm giảm thời gian xuống $O(n \log k)$ và bộ nhớ phụ xuống $O(k)$.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
| --- | --- | --- |
| cheapest(TRIPS, 0) | \[\] | \[\] |
| cheapest(TRIPS, 10) | \['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102'\] (độ dài 6) | \['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102'\] (độ dài 6) |
| cheapest(\[\], 3) | \[\] | \[\] |
| cheapest(\[("06:00", 200, "A"), ("08:00", 200, "B"), ("10:00", 200, "C")\], 2) | \['A', 'B'\] | \['A', 'B'\] |
