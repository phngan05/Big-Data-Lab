# Báo cáo Lab 03 - GraphFrames

## Thành viên

| STT | Họ và tên | MSSV |
| --- | --- | --- |
| 1 | Phạm Hồng Ngân | 2312232 |
| 2 | Phan Châu Nguyên | 2312376 |
| 3 | Võ Nguyễn Tường Vi | 2313882 |


## Exercise 1 - Popularity bias: in-degree và weighted in-degree

`inDegree` đếm số người dùng riêng biệt đã đánh giá phim. `weightedInDegree`
tính tổng trọng số rating đi vào phim. Bảng dưới đây là 10 phim đứng đầu theo
từng chỉ số:

### Top phim theo in-degree

| Hạng | Movie ID | Phim | In-degree |
| ---: | ---: | --- | ---: |
| 1 | 356 | Forrest Gump (1994) | 329 |
| 2 | 318 | Shawshank Redemption, The (1994) | 317 |
| 3 | 296 | Pulp Fiction (1994) | 307 |
| 4 | 593 | Silence of the Lambs, The (1991) | 279 |
| 5 | 2571 | Matrix, The (1999) | 278 |
| 6 | 260 | Star Wars: Episode IV - A New Hope (1977) | 251 |
| 7 | 480 | Jurassic Park (1993) | 238 |
| 8 | 110 | Braveheart (1995) | 237 |
| 9 | 589 | Terminator 2: Judgment Day (1991) | 224 |
| 10 | 527 | Schindler's List (1993) | 220 |

### Top phim theo weighted in-degree

| Hạng | Movie ID | Phim | Weighted in-degree |
| ---: | ---: | --- | ---: |
| 1 | 318 | Shawshank Redemption, The (1994) | 1404.0 |
| 2 | 356 | Forrest Gump (1994) | 1370.0 |
| 3 | 296 | Pulp Fiction (1994) | 1288.5 |
| 4 | 2571 | Matrix, The (1999) | 1165.5 |
| 5 | 593 | Silence of the Lambs, The (1991) | 1161.0 |
| 6 | 260 | Star Wars: Episode IV - A New Hope (1977) | 1062.0 |
| 7 | 110 | Braveheart (1995) | 955.5 |
| 8 | 2959 | Fight Club (1999) | 931.5 |
| 9 | 527 | Schindler's List (1993) | 929.5 |
| 10 | 480 | Jurassic Park (1993) | 892.5 |

Forrest Gump có nhiều người đánh giá nhất trong kết quả này, còn
Shawshank Redemption có tổng điểm rating cao nhất. Hai chỉ số đo hai khía
cạnh khác nhau của độ phổ biến: số lượng người đánh giá và tổng điểm rating.

## Exercise 2 - Global PageRank

Notebook tính PageRank trên đồ thị user → movie với xác suất reset `0.15`
trong 10 vòng lặp, sau đó xếp hạng các đỉnh phim. Kết quả top 10:

| Hạng | Movie ID | Phim | PageRank |
| ---: | ---: | --- | ---: |
| 1 | 318 | Shawshank Redemption, The (1994) | 4.544090 |
| 2 | 356 | Forrest Gump (1994) | 4.227459 |
| 3 | 296 | Pulp Fiction (1994) | 4.022161 |
| 4 | 593 | Silence of the Lambs, The (1991) | 3.793750 |
| 5 | 2571 | Matrix, The (1999) | 3.548455 |
| 6 | 110 | Braveheart (1995) | 3.446472 |
| 7 | 527 | Schindler's List (1993) | 3.319967 |
| 8 | 260 | Star Wars: Episode IV - A New Hope (1977) | 3.145995 |
| 9 | 480 | Jurassic Park (1993) | 3.088182 |
| 10 | 150 | Apollo 13 (1995) | 3.058880 |

PageRank đưa Shawshank Redemption lên đầu, trong khi Forrest Gump dẫn đầu
theo số lượng người đánh giá. Vì đồ thị có cả user và movie vertices, điểm
PageRank biểu thị mức độ quan trọng tương đối trong toàn đồ thị, không phải
điểm rating trung bình.

## Exercise 3 - Bonus: polarized movie pairs

Với mỗi phim, notebook ghép hai người dùng khác nhau và đếm các cặp có
chênh lệch rating ít nhất 3 điểm. Điều kiện `userId` thứ nhất nhỏ hơn
`userId` thứ hai giúp mỗi cặp chỉ được đếm một lần. Top 10 phim:

| Hạng | Movie ID | Phim | Số cặp rating chênh lệch ≥ 3 |
| ---: | ---: | --- | ---: |
| 1 | 296 | Pulp Fiction (1994) | 3083 |
| 2 | 2571 | Matrix, The (1999) | 2633 |
| 3 | 527 | Schindler's List (1993) | 1747 |
| 4 | 356 | Forrest Gump (1994) | 1569 |
| 5 | 110 | Braveheart (1995) | 1555 |
| 6 | 2858 | American Beauty (1999) | 1499 |
| 7 | 260 | Star Wars: Episode IV - A New Hope (1977) | 1485 |
| 8 | 593 | Silence of the Lambs, The (1991) | 1402 |
| 9 | 4993 | Lord of the Rings: The Fellowship of the Ring, The (2001) | 1178 |
| 10 | 780 | Independence Day (a.k.a. ID4) (1996) | 1166 |

Pulp Fiction có số cặp rating chênh lệch lớn nhất trong kết quả. Đây là số
cặp người dùng có ý kiến khác biệt, không phải số ratings hoặc số người dùng
duy nhất.

## Tổng kết

Các phép đo đều đưa nhiều phim phổ biến như Shawshank Redemption, Forrest
Gump và Pulp Fiction lên nhóm đầu, nhưng thứ hạng thay đổi theo cách định
nghĩa chỉ số. In-degree đo độ phủ người đánh giá; weighted in-degree cộng
điểm rating; PageRank xét vị trí của phim trong đồ thị user–movie; polarized
pairs tìm các phim có nhiều đánh giá trái chiều.
