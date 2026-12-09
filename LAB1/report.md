# Báo cáo Lab 01 - Spark & Kafka

## Mục tiêu
Thực hiện các truy vấn MovieLens bằng Spark trên dữ liệu Kafka (nếu có cấu hình broker) hoặc dữ liệu CSV local.

## Kết quả thực hiện
- Chuẩn hóa schema và đọc 3 dataset movies, ratings, tags.
- Tìm 5 phim có rating trung bình cao nhất trong số phim có trên 30 lượt rating.
- Tính rating trung bình theo tag để tìm 5 tag thấp nhất.
- So sánh rating trung bình của các phim gắn tag thấp và thống kê số lượng phim.

## Cách chạy
`cd implement/LAB1; jupyter lab lab1.ipynb`. Muốn dùng Kafka, đặt biến môi trường `KAFKA_BOOTSTRAP` đến broker rồi chạy notebook.

## Nhận xét
Phân tích dùng ngưỡng đánh giá (`ratingCount > 30`) giúp giảm nhiễu từ phim ít lượt đánh giá. Kết quả tag cần được đối chiếu cùng độ phủ để tránh kết luận quá mạnh.
