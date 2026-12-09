# Báo cáo Lab 02 - Spark Structured Streaming

## Thành viên

| STT | Họ và tên | MSSV |
| --- | --- | --- |
| 1 | Phạm Hồng Ngân | 2312232 |
| 2 | Phan Châu Nguyên | 2312376 |
| 3 | Võ Nguyễn Tường Vi | 2313882 |

## Kết quả Exercise 1 - Chuẩn bị dữ liệu streaming

Notebook đọc dữ liệu phim (`movieId`, `title`, `genres`) và khởi tạo các
stream ratings, tags. Nguồn stream được chọn bằng biến môi trường
`USE_KAFKA`; notebook có nhánh Kafka và nhánh `rate` để chạy demo. Timestamp
được chuẩn hóa thành `eventTime` cho ratings và `tagTime` cho tags để dùng
trong các phép xử lý theo event time.

Log ghi nhận các truy vấn xử lý thành công, bắt đầu xuất dữ liệu từ batch 1.
Batch 0 của cả ba exercise chưa có dữ liệu.

## Kết quả Exercise 2 - Hot genres right now

Query nối ratings với bảng movies, tách `genres` bằng `explode`, sau đó nhóm
theo thể loại để tính số lượt đánh giá (`rating_count`) và điểm trung bình
(`avg_rating`). Query dùng `outputMode("complete")`, nên mỗi batch xuất lại
toàn bộ bảng tổng hợp hiện tại.

### Top 3 thể loại theo số lượt đánh giá

| Batch | Thể loại hạng 1 | Thể loại hạng 2 | Thể loại hạng 3 |
| ---: | --- | --- | --- |
| 1 | Drama: 274 | Comedy: 200 | Thriller: 116 |
| 2 | Drama: 830 | Comedy: 675 | Thriller: 332 |
| 3 | Drama: 1368 | Comedy: 1097 | Thriller: 541 |
| 4 | Drama: 1650 | Comedy: 1323 | Romance: 665 |
| 5 | Drama: 2392 | Comedy: 1921 | Romance: 944 |
| 6 | Drama: 2836 | Comedy: 2251 | Thriller: 1114 |
| 7 | Drama: 3659 | Comedy: 2934 | Thriller: 1428 |
| 8 | Drama: 4123 | Comedy: 3306 | Romance: 1621 |
| 9 | Drama: 4479 | Comedy: 3588 | Romance: 1762 |
| 10 | Drama: 4765 | Comedy: 3818 | Romance: 1873 |
| 11 | Drama: 5549 | Comedy: 4430 | Thriller: 2172 |
| 12 | Drama: 5945 | Comedy: 4770 | Thriller: 2325 |

Drama và Comedy lần lượt đứng đầu và thứ hai ở tất cả các batch có dữ liệu.
Thể loại đứng thứ ba thay đổi giữa Thriller và Romance theo số lượng rating
tích lũy.

### Bảng tổng hợp tại batch cuối

Batch cuối được ghi trong log là batch 12:

| Thể loại | Số lượt đánh giá | Điểm trung bình |
| --- | ---: | ---: |
| Drama | 5945 | 3.012279 |
| Comedy | 4770 | 3.009329 |
| Thriller | 2325 | 2.991183 |
| Romance | 2315 | 3.013823 |
| Action | 2042 | 2.997796 |
| Crime | 1534 | 3.009452 |
| Adventure | 1465 | 2.988737 |
| Horror | 1189 | 3.014298 |
| Sci-Fi | 1102 | 3.014973 |
| Children | 836 | 2.982057 |
| Fantasy | 779 | 3.032092 |
| Mystery | 713 | 2.978962 |
| War | 533 | 3.000938 |
| Musical | 531 | 2.958569 |
| Documentary | 392 | 2.951531 |
| Animation | 388 | 3.016753 |
| Western | 248 | 3.012097 |
| Film-Noir | 155 | 3.100000 |
| IMAX | 42 | 2.904762 |

Một rating được tính cho từng thể loại của phim; do đó một phim có nhiều thể
loại có thể đóng góp vào nhiều nhóm sau khi `explode`.

## Kết quả Exercise 3 - Trending Now rail

Query gắn watermark 1 phút cho `eventTime`, nhóm rating theo cửa sổ 5 phút
và `movieId`, đếm số rating, nối với bảng movies để lấy title, rồi xếp hạng
theo `cnt` giảm dần và `movieId` tăng dần. Mỗi batch giữ tối đa ba phim cho
mỗi cửa sổ.

Log có batch 0 rỗng và các batch 1–16 đều trả về ba dòng cho cửa sổ
`{2026-12-09 20:10:00, 2026-12-09 20:15:00}`. Các kết quả thay đổi như sau:

| Batch | Hạng 1 | Hạng 2 | Hạng 3 |
| ---: | --- | --- | --- |
| 1 | Waiting to Exhale (id 4), 1 | Cutthroat Island (id 15), 1 | Othello (id 26), 1 |
| 2–3 | Toy Story (id 1), 1 | Waiting to Exhale (id 4), 1 | Tom and Huck (id 8), 1 |
| 4–5 | Toy Story (id 1), 1 | Jumanji (id 2), 1 | Waiting to Exhale (id 4), 1 |
| 6 | Toy Story (id 1), 1 | Jumanji (id 2), 1 | Grumpier Old Men (id 3), 1 |
| 7 | Cutthroat Island (id 15), 2 | Othello (id 26), 2 | Mighty Aphrodite (id 52), 2 |
| 8 | Waiting to Exhale (id 4), 2 | Tom and Huck (id 8), 2 | Dracula: Dead and Loving It (id 12), 2 |
| 9 | Toy Story (id 1), 2 | Waiting to Exhale (id 4), 2 | Father of the Bride Part II (id 5), 2 |
| 10–11 | Toy Story (id 1), 2 | Jumanji (id 2), 2 | Waiting to Exhale (id 4), 2 |
| 12 | Toy Story (id 1), 2 | Jumanji (id 2), 2 | Grumpier Old Men (id 3), 2 |
| 13 | Othello (id 26), 3 | Don't Be a Menace to South Central While Drinking Your Juice in the Hood (id 63), 3 | Bed of Roses (id 74), 3 |
| 14 | Waiting to Exhale (id 4), 3 | Tom and Huck (id 8), 3 | Cutthroat Island (id 15), 3 |
| 15 | Toy Story (id 1), 3 | Waiting to Exhale (id 4), 3 | Tom and Huck (id 8), 3 |
| 16 | Toy Story (id 1), 3 | Waiting to Exhale (id 4), 3 | Father of the Bride Part II (id 5), 3 |

Số sau mỗi phim là `cnt` trong batch tương ứng. Thứ hạng được tính trên số
lượt rating của phim trong cửa sổ; khi `cnt` bằng nhau, `movieId` tăng dần
được ưu tiên.

## Kết quả Exercise 4 - Stream-stream join ratings và tags

Ratings và tags được gắn watermark 1 phút. Hai stream được inner join theo
`movieId` và điều kiện thời gian:

```text
ratingTime >= tagTime
ratingTime <= tagTime + 10 minutes
```

Query dùng `outputMode("append")`. Batch 0 không có kết quả; từ batch 1 đến
batch 11 đều có các dòng join. Số dòng theo log:

| Batch | Số dòng |
| ---: | ---: |
| 1 | 2600 |
| 2 | 2100 |
| 3 | 1000 |
| 4 | 1900 |
| 5 | 2958 |
| 6 | 3900 |
| 7 | 3500 |
| 8 | 5000 |
| 9 | 2100 |
| 10 | 5116 |
| 11 | 7100 |

Log chỉ in tối đa 20 dòng mẫu cho mỗi batch (`only showing top 20 rows`), vì
vậy số dòng trong bảng trên là số liệu batch được ghi ở tiêu đề, không phải
số dòng mẫu hiển thị.

Các timestamp trong kết quả không phải lúc nào cũng bằng nhau. Chẳng hạn ở
batch 5, rating có thời gian `20:12:38.937` được ghép với tag lúc
`20:11:22.693`; batch 11 cũng có các rating ghép với tag ở nhiều thời điểm
khác nhau. Những cặp này vẫn nằm trong điều kiện rating đến sau tag và không
quá 10 phút. Một movie có thể ghép với nhiều tag phù hợp, như các cặp cùng
`movieId` xuất hiện trong mẫu batch 11.

## Tổng kết

Log mới ghi nhận:

- Exercise 2 có dữ liệu từ batch 1 đến batch 12; số lượng rating tích lũy
  tăng và Drama, Comedy luôn là hai thể loại dẫn đầu.
- Exercise 3 có dữ liệu từ batch 1 đến batch 16 trong cùng cửa sổ 5 phút;
  thứ hạng thay đổi theo số lượt rating và tie-break theo `movieId`.
- Exercise 4 có kết quả join từ batch 1 đến batch 11; các timestamp khác
  nhau trong những dòng ghép phù hợp với điều kiện event-time tối đa 10 phút.
