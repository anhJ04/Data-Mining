# Đồ án Tiền xử lý dữ liệu

**Sinh viên:** Nguyễn Thanh Trọng  
**MSSV:** 24127136

## Giới thiệu

Đồ án tập trung nghiên cứu và triển khai các kỹ thuật phân tích khám phá dữ liệu (EDA) và tiền xử lý dữ liệu trên hai dạng dữ liệu: dữ liệu bảng (Tabular Data) và dữ liệu ảnh (Image Data).

Mục tiêu là tìm hiểu đặc điểm dữ liệu, xử lý các vấn đề thường gặp và đánh giá ảnh hưởng của các phương pháp tiền xử lý đến chất lượng dữ liệu cũng như hiệu quả của mô hình học máy.

## Các nội dung thực hiện

### Phần (a) – Dữ liệu dạng bảng

**Dataset:** Credit Card Fraud Detection (100.000 giao dịch, nhãn `is_fraud`).

- `01_EDA_tabular.ipynb`: Khảo sát chất lượng dữ liệu, phân phối các thuộc tính, tương quan, giá trị thiếu và mất cân bằng lớp.
- `02_preprocessing_tabular.ipynb`: Điền khuyết (Mean, Median, Mode, KNN, MICE), phát hiện ngoại lai đa phương pháp, chuẩn hóa, mã hóa thuộc tính phân loại, kiểm tra đa cộng tuyến (VIF), xây dựng pipeline và đánh giá mô hình Random Forest / Logistic Regression bằng Stratified Cross-Validation.

### Phần (b) – Dữ liệu ảnh

**Dataset:** Flower Classification (14 lớp, 13.642 ảnh).

- `04_EDA_image.ipynb`: Phân phối giá trị pixel, mất cân bằng lớp, phát hiện ảnh trùng lặp bằng pHash, phân tích độ sáng và độ tương phản.
- `05_preprocessing_image.ipynb`: Thay đổi kích thước và đo độ mất mát thông tin (SSIM, PSNR), chuyển đổi không gian màu kết hợp PCA, chuẩn hóa pixel và kiểm định KS, tăng cường dữ liệu, giảm chiều bằng PCA, phát hiện cạnh và kiểm định ANOVA.

## Cấu trúc đồ án

| Thư mục / Tệp      | Nội dung                         |
| ------------------ | -------------------------------- |
| `book/`            | Các notebook và báo cáo tổng kết |
| `book/report.md`   | Tổng kết và thảo luận kết quả    |
| `data/raw/`        | Dữ liệu gốc                      |
| `data/processed/`  | Dữ liệu sau tiền xử lý           |
| `requirements.txt` | Các thư viện cần thiết           |

## Hướng dẫn thực hiện

1. Cài đặt các thư viện trong `requirements.txt`.
2. Dữ liệu bảng (`fraud_sample.csv`) đã có sẵn trong `data/raw/`. Dữ liệu ảnh được tự động tải về khi chạy `04_EDA_image.ipynb`; chi tiết xem README ở thư mục gốc.
3. Chạy lần lượt các notebook theo thứ tự `01` → `02` → `04` → `05`, sử dụng chức năng **Run All** để thực hiện toàn bộ quy trình.

## Kết quả

Các kết quả phân tích, biểu đồ, ma trận tương quan, ma trận nhầm lẫn và đánh giá thực nghiệm được trình bày trực tiếp trong từng notebook. Phần tổng kết và thảo luận được trình bày tại [Report](report.md).
