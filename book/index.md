# Đồ án Tiền xử lý dữ liệu

**Sinh viên:** Nguyễn Thanh Trọng  
**MSSV:** 24127136

## Giới thiệu

Đồ án tập trung nghiên cứu và triển khai các kỹ thuật phân tích khám phá dữ liệu (EDA) và tiền xử lý dữ liệu trên hai dạng dữ liệu: dữ liệu bảng (Tabular Data) và dữ liệu ảnh (Image Data).

Mục tiêu là tìm hiểu đặc điểm dữ liệu, xử lý các vấn đề thường gặp và đánh giá ảnh hưởng của các phương pháp tiền xử lý đến chất lượng dữ liệu cũng như hiệu quả của mô hình học máy.

## Các nội dung thực hiện

### Phần (a) – Dữ liệu dạng bảng

**Dataset:** Credit Card Fraud Detection.

- `01_EDA_tabular.ipynb`: Phân tích khám phá dữ liệu, thống kê mô tả và trực quan hóa.
- `02_preprocessing_tabular.ipynb`: Xây dựng pipeline tiền xử lý, xử lý dữ liệu thiếu, ngoại lệ, mã hóa và chuẩn hóa thuộc tính.

### Phần (b) – Dữ liệu ảnh

**Dataset:** Flower Classification.

- `04_EDA_image.ipynb`: Khám phá tập dữ liệu ảnh, phân tích phân bố lớp, kích thước và đặc trưng ảnh.
- `05_preprocessing_image.ipynb`: Triển khai các kỹ thuật tiền xử lý ảnh và đánh giá tác động thông qua các chỉ số định lượng và mô hình phân loại.

## Cấu trúc đồ án

| Thư mục / Tệp      | Nội dung                      |
| ------------------ | ----------------------------- |
| `book/`            | Các notebook và báo cáo       |
| `data/raw/`        | Dữ liệu gốc                   |
| `data/processed/`  | Dữ liệu sau tiền xử lý        |
| `requirements.txt` | Các thư viện cần thiết        |
| `report.md`        | Tổng kết và thảo luận kết quả |

## Hướng dẫn thực hiện

1. Cài đặt các thư viện trong `requirements.txt`.
2. Tải dữ liệu theo hướng dẫn tại README ở thư mục gốc.
3. Chạy lần lượt các cell hoặc sử dụng chức năng **Run All** để thực hiện toàn bộ quy trình.

## Kết quả

Các kết quả phân tích, biểu đồ, ma trận dữ liệu và đánh giá thực nghiệm được trình bày trực tiếp trong từng notebook. Phần tổng kết và thảo luận được trình bày tại [Report](report.md).
