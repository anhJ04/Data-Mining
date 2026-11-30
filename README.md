# ĐỒ ÁN: TIỀN XỬ LÝ DỮ LIỆU (DATA PREPROCESSING)

## 1. Thông tin sinh viên

- **Họ và tên:** Nguyễn Thanh Trọng
- **MSSV:** 24127136
- **Link Jupyter Book:** https://anhj04.github.io/Data-Mining/

## 2. Giới thiệu đồ án

Đồ án triển khai quy trình phân tích khám phá dữ liệu (EDA) và tiền xử lý trên hai dạng dữ liệu:

- **Phần (a) – Dữ liệu dạng bảng:** Credit Card Fraud Detection.
- **Phần (b) – Dữ liệu ảnh:** Flower Classification.

Mục tiêu là khảo sát chất lượng dữ liệu, áp dụng các kỹ thuật tiền xử lý phù hợp và đánh giá định lượng ảnh hưởng của chúng đến chất lượng dữ liệu cũng như hiệu quả mô hình học máy.

## 3. Mô tả tập dữ liệu

### 3.1. Credit Card Fraud Detection

- **Nguồn:** [Kaggle – Credit Card Fraud Detection](https://www.kaggle.com/datasets/kartik2112/fraud-detection).
- **File sử dụng:** `fraud_sample.csv`, bản mẫu 100.000 giao dịch được lấy từ tập gốc. File này **đã được kèm sẵn trong repository** (thư mục `data/raw/`) nên không cần tải thêm.
- **Kích thước:** 100.000 dòng × 16 thuộc tính.
- **Nhãn:** `is_fraud` (0: Giao dịch bình thường, 1: Giao dịch gian lận).

### 3.2. Flower Classification

- **Nguồn:** [Kaggle – Flower Classification](https://www.kaggle.com/datasets/marquis03/flower-classification).
- **Số lớp:** 14 lớp hoa.
- **Định dạng:** Ảnh màu RGB.

Dataset ảnh có dung lượng lớn nên không được đưa lên GitHub. Notebook `04_EDA_image.ipynb` sẽ tự động tải dữ liệu về `data/raw/flower-classification/train` thông qua KaggleHub khi chạy lần đầu (nếu thư mục đã có ảnh thì bỏ qua bước tải).

Nếu không tải tự động được (ví dụ do mạng hoặc Kaggle từ chối truy cập), có thể tải thủ công: mở link Kaggle ở trên, chọn **Download**, giải nén và đặt thư mục `train` vào `data/raw/flower-classification/`, sau đó chạy lại notebook.

## 4. Cấu trúc dự án

```text
MSSV/
├── README.md
├── requirements.txt
├── book/
│   ├── myst.yml
│   ├── index.md
│   ├── 01_EDA_tabular.ipynb
│   ├── 02_preprocessing_tabular.ipynb
│   ├── 04_EDA_image.ipynb
│   ├── 05_preprocessing_image.ipynb
│   └── report.md
└── data/
    ├── raw/
    │   ├── fraud_sample.csv
    │   └── flower-classification/      # tự động tải, không có trên GitHub
    └── processed/
        ├── fraud_train_processed.csv
        ├── fraud_test_processed.csv
        └── flower_features_pca.npz
```

Dataset ảnh gốc được tải tự động và không được lưu trên GitHub.

## 5. Hướng dẫn cài đặt và thực thi

### 5.1. Cài đặt môi trường

Yêu cầu Python 3.10 trở lên.

```bash
# Tạo môi trường ảo
python -m venv .venv

# Kích hoạt trên Windows
.venv\Scripts\Activate.ps1

# Cài đặt thư viện
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 5.2. Chạy đồ án

Khởi chạy Jupyter Lab từ thư mục gốc:

```bash
jupyter lab
```

Mở các notebook trong thư mục `book/` và thực hiện lần lượt:

| Thứ tự | Notebook                         | Nội dung                                            |
| ------ | -------------------------------- | --------------------------------------------------- |
| 1      | `01_EDA_tabular.ipynb`           | Phân tích khám phá dữ liệu bảng                     |
| 2      | `02_preprocessing_tabular.ipynb` | Tiền xử lý và mô hình hóa dữ liệu bảng              |
| 3      | `04_EDA_image.ipynb`             | Phân tích khám phá dữ liệu ảnh (có tải dataset ảnh) |
| 4      | `05_preprocessing_image.ipynb`   | Tiền xử lý dữ liệu ảnh                              |

Tại mỗi notebook, chọn **Run All** để thực thi toàn bộ chương trình.

**Lưu ý:**

- Cần có kết nối Internet để tải dataset ảnh trong lần chạy đầu tiên.
- Các notebook cần được chạy đúng thứ tự: `05_preprocessing_image.ipynb` dùng dữ liệu ảnh đã được tải ở `04_EDA_image.ipynb`.
- Notebook `04_EDA_image.ipynb` có bước phát hiện ảnh trùng lặp bằng pHash, so sánh từng cặp trong hơn 13.000 ảnh nên thời gian chạy lâu hơn các notebook còn lại (có thể hàng chục phút tùy cấu hình máy).
- Kết quả tiền xử lý được lưu trong thư mục `data/processed/`.

## 6. Tài nguyên tham khảo

- [Credit Card Fraud Detection – Kaggle](https://www.kaggle.com/datasets/kartik2112/fraud-detection)
- [Flower Classification – Kaggle](https://www.kaggle.com/datasets/marquis03/flower-classification)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [OpenCV Documentation](https://docs.opencv.org/)
- [KaggleHub Documentation](https://github.com/Kaggle/kagglehub)

---

**Nguyễn Thanh Trọng – 24127136**
