# Báo cáo đồ án cá nhân: Tiền xử lý dữ liệu

**Môn học:** Khai thác dữ liệu (Data Mining) – HCMUS
**Sinh viên:** John – MSSV 24127136
**Nội dung:** Phân tích khám phá (EDA) và tiền xử lý cho hai loại dữ liệu: (a) dữ liệu dạng bảng – _Credit Card Fraud Detection_; (b) dữ liệu ảnh – _Flower Classification_.

---

## 1. Tổng quan

Đồ án thực hiện đầy đủ chuỗi công việc từ khảo sát dữ liệu thô đến chuẩn bị dữ liệu cho mô hình học máy, trên hai tập dữ liệu có bản chất khác nhau:

| Phần | Dữ liệu                            | Bài toán                                                      | Notebook                                     |
| ---- | ---------------------------------- | ------------------------------------------------------------- | -------------------------------------------- |
| (a)  | Giao dịch thẻ tín dụng (dạng bảng) | Phát hiện gian lận, phân loại nhị phân, mất cân bằng cực mạnh | `01_EDA_tabular`, `02_preprocessing_tabular` |
| (b)  | Ảnh hoa, 14 lớp                    | Phân loại ảnh đa lớp                                          | `04_EDA_image`, `05_preprocessing_image`     |

Nguyên tắc xuyên suốt: mọi kỹ thuật đều được **đo lường định lượng** (RMSE, Jaccard, VIF, F1/PR-AUC, SSIM/PSNR, KS-test, ANOVA…) và diễn giải kèm cân nhắc về nghiệp vụ, không áp dụng máy móc (ví dụ không tự động xóa ngoại lai vì điểm hiếm có thể chính là giao dịch gian lận).

---

## 2. Phần (a): Dữ liệu dạng bảng – Credit Card Fraud

### 2.1. Dữ liệu

- Dùng tệp mẫu `fraud_sample.csv`: **100.000 giao dịch × 16 thuộc tính** (15 đầu vào + nhãn `is_fraud`).
- Nhóm thuộc tính:
  - Số: `amt`, `lat`, `long`, `city_pop`, `merch_lat`, `merch_long`.
  - Phân loại: `merchant`, `category`, `gender`, `city`, `state`, `job`.
  - Thời gian: `trans_date_trans_time`, `dob`.
  - Định danh: `zip` (xử lý như biến phân loại, không phải biến số).

### 2.2. Kết quả EDA (Notebook 01)

**Chất lượng dữ liệu.** Không có dòng trùng lặp hoàn toàn, không có giá trị thiếu (0/100.000 ô), không có giá trị vi phạm miền hợp lệ (`amt ≤ 0`, vĩ độ/kinh độ ngoài khoảng cho phép đều bằng 0).

**Phân phối các biến số.**

| Biến       | Trung bình | Trung vị | Skewness | Kurtosis |
| ---------- | ---------: | -------: | -------: | -------: |
| `amt`      |      70,10 |    47,56 |    17,84 |   659,92 |
| `city_pop` |     89.262 |    2.457 |     5,65 |    38,26 |
| `long`     |     −90,28 |   −87,59 |    −1,14 |     1,80 |
| `lat`      |      38,55 |    39,35 |    −0,20 |     0,78 |

`amt` và `city_pop` lệch phải rất mạnh. Kiểm định D'Agostino–Pearson (mẫu tối đa 5.000) bác bỏ phân phối chuẩn cho cả 6 biến số (p < 0,05); kết quả này được đọc cùng histogram/boxplot vì với cỡ mẫu lớn, kiểm định rất nhạy với những sai khác nhỏ.

**Tương quan.** Hai cặp tọa độ gần như trùng tuyến tính: `lat`–`merch_lat` (Pearson 0,9936) và `long`–`merch_long` (0,9991). Đây là cơ sở để kiểm tra đa cộng tuyến bằng VIF ở Notebook 02.

**Mất cân bằng lớp.**

| Nhãn | Ý nghĩa               | Số lượng |   Tỷ lệ |
| ---- | --------------------- | -------: | ------: |
| 0    | Giao dịch bình thường |   99.402 | 99,402% |
| 1    | Giao dịch gian lận    |      598 |  0,598% |

Tỷ lệ mất cân bằng ≈ **166,22 : 1**. Một mô hình luôn đoán "bình thường" đã đạt Accuracy 99,402%, vì vậy Accuracy không được dùng làm tiêu chí chính; thay vào đó là Precision, Recall, F1 và PR-AUC.

**Quan hệ với nhãn.**

- Giá trị giao dịch: gian lận có trung bình 541,56 (trung vị 436,75) so với 67,26 (trung vị 47,31) ở nhóm bình thường, tức cao hơn hẳn nhưng hai khoảng giá trị vẫn giao nhau.
- Tỷ lệ gian lận theo danh mục dao động mạnh: cao nhất `shopping_net` (1,88%), `grocery_pos` (1,43%), `misc_net` (1,35%); thấp nhất `food_dining` (0,11%).

### 2.3. Kỹ thuật tiền xử lý và kết quả (Notebook 02)

Bên cạnh 6 thuộc tính số gốc, 5 đặc trưng thời gian được trích xuất từ `trans_date_trans_time`: giờ, ngày, tháng, thứ trong tuần, cờ cuối tuần (tổng 11 thuộc tính số và 7 thuộc tính phân loại, tức 18 cột đầu vào).

**(1) Điền khuyết có kiểm soát.** Vì dữ liệu gốc không thiếu, thực hiện thí nghiệm mô phỏng: lấy 5.000 dòng, chuẩn hóa, che ngẫu nhiên 10% ô theo cơ chế MCAR rồi so sánh các phương pháp qua RMSE trên đúng các ô bị che.

| Phương pháp | RMSE (không gian chuẩn hóa) |
| ----------- | --------------------------: |
| **MICE**    |                   **0,697** |
| KNN (k=5)   |                       0,856 |
| Mean        |                       1,036 |
| Median      |                       1,052 |
| Mode        |                       2,625 |

MICE tốt nhất vì khai thác quan hệ giữa các thuộc tính (đặc biệt cặp tọa độ tương quan mạnh); Mode kém nhất vì không phù hợp với biến liên tục. Đổi lại, MICE tốn chi phí tính toán hơn.

**(2) Phát hiện ngoại lai đa phương pháp** (5.000 dòng, RobustScaler):

| Phương pháp       | Số ngoại lai |  Tỷ lệ |
| ----------------- | -----------: | -----: |
| IQR               |        1.260 | 25,20% |
| Isolation Forest  |          690 | 13,80% |
| DBSCAN            |          203 |  4,06% |
| Z-score (\|z\|>3) |          195 |  3,90% |
| LOF               |          106 |  2,12% |

Độ tương đồng Jaccard giữa các phương pháp thấp (cao nhất IQR–Isolation Forest ≈ 0,42; thấp nhất IQR–LOF ≈ 0,06), tức mỗi thuật toán bắt một "kiểu" bất thường khác nhau. **Quyết định:** giữ nguyên dữ liệu, không xóa ngoại lai tự động, vì giao dịch giá trị lớn có thể là gian lận thật.

**(3) Chuẩn hóa.** So sánh MinMax, Standard, Robust trên `amt`. Sau chuẩn hóa vẫn còn giá trị cực đoan (max ≈ 63,85 với Standard, ≈ 123,56 với Robust), tức chuẩn hóa không loại bỏ ngoại lai. `RobustScaler` được chọn cho pipeline vì tâm/thang đo ít bị ảnh hưởng bởi đuôi dài. Kiểm định Levene cho `amt` giữa hai nhóm nhãn: statistic ≈ 3680,65, p ≈ 0 → phương sai khác biệt có ý nghĩa.

**(4) Mã hóa biến phân loại.** Biến ít mức (`category`, `gender`, `state`) dùng One-Hot; biến nhiều mức (`merchant`, `city`, `zip`, `job`) dùng Frequency Encoding (đã cài đặt thành transformer riêng, học tần suất chỉ từ tập huấn luyện). Binary Encoding được minh họa cho `zip`. One-Hot trên toàn bộ biến nhiều mức sẽ bùng nổ số chiều (zip 936 mức, city 865, merchant 693, job 482).

**(5) Đa cộng tuyến (VIF).**

| Thuộc tính                         |   VIF |
| ---------------------------------- | ----: |
| `long`, `merch_long`               | ≈ 567 |
| `lat`, `merch_lat`                 |  ≈ 78 |
| `trans_weekend`, `trans_dayofweek` | ≈ 3,1 |
| Các biến còn lại                   |   ≈ 1 |

Đa cộng tuyến nghiêm trọng ở các cặp tọa độ, ảnh hưởng chủ yếu đến mô hình tuyến tính. Hướng xử lý đề xuất: tạo đặc trưng khoảng cách giữa chủ thẻ và địa điểm giao dịch thay vì giữ cả bốn tọa độ.

### 2.4. Mô hình và đánh giá

- Quy trình: lấy mẫu phân tầng 30.000 dòng → chia Train/Test 80/20 phân tầng (24.000 / 6.000) → `ColumnTransformer` + `Pipeline` (imputer, scaler, encoder chỉ fit trên dữ liệu huấn luyện của từng fold, tránh rò rỉ) → Stratified 5-Fold CV.
- Kết quả CV:

| Mô hình             | F1-macro (TB) | F1-macro (std) | F1 lớp gian lận (TB) |
| ------------------- | ------------: | -------------: | -------------------: |
| Random Forest       |         0,665 |          0,042 |                0,332 |
| Logistic Regression |         0,492 |          0,002 |                0,057 |

- Random Forest được chọn và đánh giá trên tập Test độc lập (36 giao dịch gian lận):

| Chỉ số               | Giá trị |
| -------------------- | ------: |
| Accuracy             |  99,57% |
| Precision (gian lận) |   0,917 |
| Recall (gian lận)    |   0,306 |
| F1 (gian lận)        |   0,458 |
| F1-macro             |   0,728 |
| ROC-AUC              |   0,958 |
| PR-AUC               |   0,668 |

Ma trận nhầm lẫn: 5.963 giao dịch hợp lệ đúng, 1 cảnh báo nhầm, 11/36 gian lận được phát hiện, bỏ sót 25. Mô hình cảnh báo rất chính xác nhưng bỏ sót nhiều; nếu ưu tiên giảm thiệt hại thì cần hạ ngưỡng quyết định để tăng Recall và chấp nhận thêm false positive.

- **Dữ liệu xuất ra:** `data/processed/fraud_train_processed.csv` (24.000 × 82) và `fraud_test_processed.csv` (6.000 × 82), gồm 81 đặc trưng sau biến đổi + nhãn.

---

## 3. Phần (b): Dữ liệu ảnh – Flower Classification

### 3.1. Dữ liệu

Tập `l3llff/flowers` (Kaggle), thư mục `train/<tên_lớp>/<ảnh>.jpg`, **14 lớp, 13.642 ảnh**. Notebook tự tải về nếu chưa có trên máy.

### 3.2. Kết quả EDA (Notebook 04)

**Phân phối pixel** (lấy mẫu phân tầng tối đa 200 ảnh/lớp):

- Trung bình theo kênh khoảng 106 / 98 / 68 (R / G / B), nên cần chuẩn hóa **theo từng kênh** thay vì một giá trị chung.
- Kênh Blue lệch trái mạnh (mean ≈ 67,7 > median 46), phù hợp với ảnh hoa ngoài trời có nhiều nền lá/cỏ/đất.
- Kênh Red có đỉnh phụ ở ~255 (bão hòa do hoa sáng hoặc vùng cháy sáng); cả ba kênh đều có đỉnh gần 0 (vùng tối, bóng đổ).

**Mất cân bằng lớp.** Lớp nhiều nhất `iris` (> 1.040 ảnh), ít nhất `astilbe` (≈ 730 ảnh); tỷ lệ N_max/N_min = **1,43**, thuộc mức mất cân bằng nhẹ, chưa cần các kỹ thuật như SMOTE hay undersampling.

**Ảnh trùng lặp (pHash, ngưỡng Hamming ≤ 2).** Phát hiện **57 cặp** gần trùng trên 13.642 ảnh (≈ 0,4%), các cặp hiển thị đều có Hamming = 0, thuộc `astilbe` và `bellflower`. Rủi ro chính là rò rỉ dữ liệu nếu hai ảnh trùng rơi vào hai tập train/test khác nhau. Lưu ý pHash giống nhau chưa chắc pixel giống hệt nên nên kiểm tra trực quan trước khi loại.

**Độ sáng và độ tương phản** (50 ảnh/lớp, ảnh xám):

- Median độ sáng đa số lớp ~100–115; `sunflower` sáng nhất (~120–125), `water_lily` tối nhất (~80).
- Nhiều lớp có ngoại lai cả quá tối (~10–30) lẫn quá sáng (~220–250).
- Rủi ro: mô hình có thể học "độ sáng/nền" thay vì đặc trưng của hoa. Hướng xử lý: cân bằng histogram/CLAHE hoặc chuẩn hóa độ sáng–tương phản.

### 3.3. Kỹ thuật tiền xử lý và kết quả (Notebook 05)

**(1) Resize và độ mất mát thông tin** (100 ảnh, thu nhỏ rồi phóng lại 256×256):

| Kích thước |  SSIM | PSNR (dB) |
| ---------- | ----: | --------: |
| 32×32      | 0,422 |     19,13 |
| 64×64      | 0,631 |     21,99 |
| 128×128    | 0,821 |     25,52 |

Cả hai chỉ số tăng đều theo kích thước và chưa bão hòa; 32×32 làm mất nhiều cấu trúc (bất lợi cho việc phân biệt chi tiết cánh hoa), còn 128×128 tốn bộ nhớ/tính toán gấp 16 lần.

**(2) Không gian màu + PCA (k = 50).** Phương sai tích lũy: Grayscale ≈ 0,86 > RGB ≈ LAB ≈ 0,845 > HSV ≈ 0,81. Chênh lệch nhỏ; Grayscale cao nhất chủ yếu vì chỉ có 1 kênh (ít chiều hơn); HSV thấp nhất do kênh Hue mang tính tuần hoàn nên PCA tuyến tính biểu diễn kém.

**(3) Chuẩn hóa pixel.** Cài đặt 4 phương pháp: Min-Max [0,1], Min-Max [−1,1], Z-score toàn cục, Z-score theo kênh. Kết quả trung bình trên 100 ảnh:

| Phương pháp       |   Mean |   Std |     Min |    Max |
| ----------------- | -----: | ----: | ------: | -----: |
| MinMax [0,1]      |  0,380 | 0,226 |  0,0008 | 0,9939 |
| MinMax [−1,1]     | −0,240 | 0,453 | −0,9984 | 0,9878 |
| Z-score toàn cục  |    ≈ 0 | 1,000 |   −1,72 |   2,79 |
| Z-score theo kênh |    ≈ 0 | 1,000 |   −2,15 |   3,41 |

Min/Max ở bảng là trung bình của min/max từng ảnh, nên không chạm đúng 0/1. Max của Z-score lớn hơn |Min| nhiều, nhất quán với phân phối pixel lệch (nhiều pixel tối, đuôi sáng dài). KS-test (ảnh gốc vs ảnh chuẩn hóa) cho p ≈ 0 ở 100/100 ảnh với cả 4 phương pháp, điều này là hiển nhiên vì hai mẫu nằm trên các thang đo khác nhau; kết luận thực tế là cách chọn phương pháp nên dựa trên yêu cầu của mô hình (Z-score theo kênh cho mạng nơ-ron; Min-Max [0,1] cho mô hình nhạy thang đo), không dựa trên KS-test.

**(4) Tăng cường dữ liệu.** Chuỗi 5 phép biến đổi áp dụng nối tiếp: lật ngang → xoay 15° → crop 10% + resize → nhiễu Gaussian (σ = 5) → tăng độ sáng/tương phản (α = 1,2; β = 10). Đo MAE và SSIM so với ảnh gốc:

| Sau bước              |   MAE |  SSIM |
| --------------------- | ----: | ----: |
| Horizontal Flip       | 45,84 | 0,086 |
| Rotation 15°          | 42,92 | 0,066 |
| Crop and Resize       | 42,13 | 0,075 |
| Gaussian Noise        | 42,23 | 0,072 |
| Brightness + Contrast | 54,66 | 0,061 |

SSIM thấp vì SSIM so sánh theo từng vị trí pixel nên không bất biến với lật/xoay; các giá trị này không có nghĩa nội dung ảnh bị phá hủy. Phép lật và xoay thay đổi cấu trúc không gian nhưng giữ nguyên nhãn hoa, riêng bước Brightness + Contrast gây thay đổi cường độ lớn nhất (MAE cao nhất).

**(5) Nâng cao – PCA trên không gian đặc trưng.** Trên 200 ảnh xám 32×32 (5 lớp × 40 ảnh, 1.024 chiều): cần **87** thành phần cho 90% phương sai, **121** cho 95%, **170** cho 99%. Giảm 1.024 → 87 chiều (nén ≈ 11,8 lần) nhưng phương sai phân tán rộng, ảnh hoa không có cấu trúc chiều thấp rõ rệt. Đặc trưng PCA được lưu tại `data/processed/flower_features_pca.npz` (200 × 87).

**(6) Nâng cao – Phát hiện cạnh.** Tính Edge Density bằng Canny (ảnh xám 64×64, ngưỡng 100/200) trên cùng 5 lớp × 40 ảnh. ANOVA một chiều: F = 12,7326, p = 3,165 × 10⁻⁹ → mật độ cạnh khác biệt có ý nghĩa thống kê giữa các lớp, nên đây là đặc trưng cục bộ có giá trị phân biệt.

---

## 4. Kết luận

**Dữ liệu bảng.** Dữ liệu sạch (không thiếu, không trùng) nhưng có hai đặc điểm chi phối toàn bộ quy trình: mất cân bằng lớp cực mạnh (166 : 1) và phân phối lệch/đa cộng tuyến ở các biến số, đặc biệt `amt` và các cặp tọa độ. Pipeline cuối dùng điền khuyết trung vị, RobustScaler, One-Hot/Frequency Encoding, và Random Forest đạt PR-AUC 0,668 trên Test, nhưng Recall lớp gian lận mới ở mức 30,6%, cho thấy dư địa cải thiện lớn ở khâu xử lý mất cân bằng và chọn ngưỡng.

**Dữ liệu ảnh.** Tập ảnh khá cân bằng (1,43) nhưng cần: loại/kiểm tra 57 cặp trùng để tránh rò rỉ train–test, chuẩn hóa theo từng kênh, xử lý độ lệch sáng giữa các lớp, và chọn kích thước ảnh theo đánh đổi giữa mất mát thông tin và chi phí. Edge Density khác biệt rõ giữa các lớp, gợi ý đặc trưng cục bộ hữu ích.

**Bài học chung.** (i) Mỗi kỹ thuật tiền xử lý chỉ có giá trị khi gắn với đặc điểm dữ liệu và mục tiêu bài toán; (ii) mọi bước học tham số (scaler, imputer, encoder, PCA) phải fit trên tập huấn luyện để tránh rò rỉ; (iii) kiểm định có ý nghĩa thống kê (p ≈ 0) chưa chắc có ý nghĩa thực tiễn, cần đọc cùng biểu đồ và kích thước hiệu ứng.

## 5. Hạn chế và hướng phát triển

- Nhiều thí nghiệm dùng mẫu con để giới hạn thời gian: 5.000 dòng cho imputation/ngoại lai/VIF-theo-mẫu, 30.000 dòng cho mô hình, 100 ảnh cho resize/chuẩn hóa/augmentation, 200 ảnh (5 lớp) cho PCA và ANOVA. Kết luận trên các thí nghiệm này chưa chắc đại diện cho toàn tập; nhất là PCA bị chặn trần bởi n = 200 mẫu.
- Các mẫu 100 ảnh ở Notebook 05 lấy theo thứ tự đọc thư mục, chưa phân tầng theo lớp.
- Phần dữ liệu bảng chưa thử xử lý mất cân bằng trực tiếp (class weight, SMOTE, hạ ngưỡng) và chưa tạo đặc trưng khoảng cách địa lý đã đề xuất.
- Phần ảnh chưa chạy đánh giá phân loại cơ sở (k-NN/Logistic Regression) để lượng hóa tác động của từng bước tiền xử lý (ablation) trên accuracy/F1; chưa trực quan hóa t-SNE cho ảnh gốc và ảnh tăng cường.
- Hướng tiếp theo: thử resize 224/256 để tìm "điểm gối" SSIM/PSNR; xử lý 57 cặp ảnh trùng trước khi chia train/test; áp dụng CLAHE; thử mô hình học sâu với augmentation đã chọn.

## 6. Tái lập kết quả

- Cấu trúc thư mục: `book/` (notebook), `data/raw/` (dữ liệu gốc), `data/processed/` (đầu ra tiền xử lý).
- Dữ liệu ảnh tự tải qua `kagglehub` (`l3llff/flowers`) khi chạy Notebook 04 lần đầu; dữ liệu bảng cần đặt `fraud_sample.csv` (hoặc `creditcard.csv`) trong `data/raw/`.
- Hạt ngẫu nhiên cố định `RANDOM_STATE = 42` ở hầu hết các bước.
- Thứ tự chạy: `01` → `02` → `04` → `05`.
