# Báo cáo Lab 04 - Spark ML

## Thành viên
| STT | Họ và tên | MSSV |
| --- | --- | --- |
| 1 | Phạm Hồng Ngân | 2312232 |
| 2 | Phan Châu Nguyên | 2312376 |
| 3 | Võ Nguyễn Tường Vi | 2313882 |


## Mục tiêu

Lab 04 yêu cầu xây dựng mô hình học máy với dữ liệu MovieLens. Nhóm thực hiện Exercise 1: phân loại một lượt đánh giá là tích cực nếu điểm rating lớn hơn hoặc bằng 4, và không tích cực nếu điểm thấp hơn 4.

## Dữ liệu và tiền xử lý

Notebook `lab4.executed.ipynb` chạy với Spark 4.3.0 và đọc dữ liệu MovieLens từ các tệp CSV cục bộ. Số lượng bản ghi ban đầu:

| Dữ liệu | Số bản ghi |
|---|---:|
| Movies | 9.742 |
| Ratings | 100.836 |
| Tags | 3.683 |

Schema được khai báo khi đọc dữ liệu: `movieId` và `userId` là số nguyên, `rating` là số thực, `timestamp` là số nguyên, còn tên phim, thể loại và tag là chuỗi. Notebook gom các tag theo phim, sau đó kết hợp ratings với thông tin phim, tag và thống kê của người dùng/phim. Nhãn được tạo bằng quy tắc `rating >= 4`.

Các đặc trưng đầu vào gồm:

- Văn bản ghép từ tên phim và các tag của phim.
- Thể loại phim, được tách thành các thể loại riêng.
- Thống kê rating theo người dùng và phim: trung bình, số lượt đánh giá và độ lệch chuẩn.

Sau khi tách thể loại, dữ liệu có 274.433 dòng, trong đó 133.342 dòng mang nhãn tích cực. Một lượt rating có thể xuất hiện ở nhiều dòng nếu phim có nhiều thể loại.

## Mô hình và thiết lập

Pipeline sử dụng `Tokenizer`, `StopWordsRemover` và `HashingTF` với 4.096 đặc trưng văn bản; thể loại được mã hóa bằng `StringIndexer` và `OneHotEncoder`. Các đặc trưng văn bản, thể loại và thống kê được ghép bằng `VectorAssembler`, sau đó đưa vào Logistic Regression.

Dữ liệu được chia ngẫu nhiên theo tỷ lệ 80/20 với seed 42. Logistic Regression chạy tối đa 30 vòng lặp và dùng `regParam = 0.05`.

## Kết quả đánh giá

| Chỉ số | Kết quả |
|---|---:|
| AUC (ROC) | 0,807141 |
| F1 | 0,731186 |
| Accuracy | 0,731142 |

Ma trận nhầm lẫn từ tập kiểm tra (hàng là nhãn thực tế, cột là dự đoán):

| Nhãn thực tế | Dự đoán 0 | Dự đoán 1 |
|---|---:|---:|
| 0 | 20.768 | 7.590 |
| 1 | 7.209 | 19.477 |

Mô hình đạt AUC khoảng 0,81, cho thấy khả năng phân biệt hai lớp khá hơn mức ngẫu nhiên. F1 và accuracy đều khoảng 0,73. Ma trận nhầm lẫn cho thấy mô hình vẫn phân loại nhầm một số lượng đáng kể ở cả hai lớp.

## Tín hiệu đặc trưng

Các đặc trưng có hệ số Logistic Regression lớn nhất trong notebook:

| Top tín hiệu dương | Hệ số | Top tín hiệu âm | Hệ số |
|---|---:|---|---:|
| `text_hash_3897` | 3,027022 | `text_hash_1930` | -2,252308 |
| `text_hash_3743` | 2,734379 | `text_hash_2929` | -2,229217 |
| `text_hash_1469` | 2,553359 | `text_hash_3026` | -2,214664 |
| `text_hash_1457` | 2,484489 | `text_hash_3923` | -2,203138 |
| `text_hash_2985` | 2,461592 | `text_hash_246` | -2,140942 |
| `text_hash_2885` | 2,453869 | `text_hash_77` | -2,047624 |
| `text_hash_1289` | 2,450890 | `text_hash_768` | -2,036934 |
| `text_hash_168` | 2,422559 | `text_hash_3707` | -1,995633 |
| `text_hash_1174` | 2,419754 | `text_hash_2176` | -1,973529 |
| `text_hash_1435` | 2,407702 | `text_hash_1464` | -1,972371 |

Các chỉ số `text_hash_*` là bucket do `HashingTF` tạo ra, không phải từ gốc có thể diễn giải trực tiếp. Vì vậy, kết quả này cho biết bucket nào liên hệ thuận hoặc nghịch với dự đoán rating tích cực, nhưng không xác định chính xác từ/tag tương ứng; hiện tượng va chạm hash cũng có thể xảy ra.


