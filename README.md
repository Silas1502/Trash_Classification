---
title: Trash Classification API
emoji: ♻️
colorFrom: green
colorTo: blue
sdk: gradio
sdk_version: 6.32.0
python_version: 3.12.12
app_file: app.py
pinned: false
---

# Khóa Luận Tốt Nghiệp: Hệ Thống Phân Loại Rác Thải Tự Động Bằng Deep Learning & Ứng Dụng Web Fullstack

> **Sinh viên thực hiện:** Võ Minh Khôi & Phan Trần Phúc  
> **Demo Web trực tuyến:** [https://trash-classification-seven.vercel.app/](https://trash-classification-seven.vercel.app/)  
> **Tài liệu liên quan:** [Kế hoạch & kiến trúc Web](docs/PLAN_WEBSITE.md) · [Báo cáo thử nghiệm ONNX FP32](experiments/onnx_fp32/RESULTS.md)

---

## Mục lục

1. [Đặt vấn đề & Mục tiêu](#1-đặt-vấn-đề--mục-tiêu)
2. [Luồng hoạt động tổng thể của dự án](#2-luồng-hoạt-động-tổng-thể-của-dự-án)
3. [Chi tiết từng giai đoạn triển khai](#3-chi-tiết-từng-giai-đoạn-triển-khai)
   - [Giai đoạn I. Chuẩn bị dữ liệu (Bước 01 – 03)](#giai-đoạn-i-chuẩn-bị-dữ-liệu-bước-01--03)
   - [Giai đoạn II. Xây dựng và huấn luyện mô hình (Bước 04 – 05)](#giai-đoạn-ii-xây-dựng-và-huấn-luyện-mô-hình-bước-04--05)
   - [Giai đoạn III. Kiểm thử, kiểm soát an toàn và đầu ra (Bước 06 – 08)](#giai-đoạn-iii-kiểm-thử-kiểm-soát-an-toàn-và-đầu-ra-bước-06--08)
   - [Giai đoạn IV. Đánh giá và lựa chọn mô hình (Bước 09 – 12)](#giai-đoạn-iv-đánh-giá-và-lựa-chọn-mô-hình-bước-09--12)
   - [Giai đoạn V. Đóng gói & triển khai hệ thống Web Fullstack (Bước 13 – 15)](#giai-đoạn-v-đóng-gói--triển-khai-hệ-thống-web-fullstack-bước-13--15)
4. [Cấu trúc thư mục dự án](#4-cấu-trúc-thư-mục-dự-án)
5. [Hướng dẫn cài đặt & chạy cục bộ (Local)](#5-hướng-dẫn-cài-đặt--chạy-cục-bộ-local)

---

## 1. Đặt vấn đề & Mục tiêu

### Bối cảnh & Thách thức
Trong dây chuyền phân loại rác thải sinh hoạt tái chế (4 nhóm vật liệu chính: **Thủy tinh** `glass`, **Kim loại** `metal`, **Giấy** `paper`, **Nhựa** `plastic`), việc đưa mô hình học sâu (Deep Learning) từ bài toán nghiên cứu ra vận hành thực tế gặp 4 thách thức lớn:

1. **Chi phí gán nhãn dữ liệu cao:** Ảnh rác thực tế thu thập được thường lẫn nhiều ảnh trùng lặp và có số lượng lớn ảnh chưa được gán nhãn, gây tốn kém thời gian và nhân lực khi tạo lập bộ dữ liệu chuẩn.
2. **Rủi ro "lọt lưới" khi mô hình tự tin sai (Overconfidence):** Các bộ phân loại thông thường luôn chọn lớp có xác suất cao nhất ngay cả khi ảnh bị mờ, góc khuất hoặc nhiễu nền. Nếu kết nối thẳng với cơ cấu gắp tự động sẽ gây phân loại nhầm và làm lẫn tạp chất vào nguồn tái chế.
3. **Thiếu tính minh bạch (Black-box AI):** Người vận hành và người dùng cuối khó kiểm chứng mô hình đang dựa vào vật thể rác hay phông nền để đưa ra quyết định.
4. **Rào cản tài nguyên khi triển khai Web:** Runtime TensorFlow đầy đủ rất nặng (~1,3 GB package chính và đỉnh RAM > 1 GB trên máy cục bộ), khó chạy ổn định trên các nền tảng cloud miễn phí hoặc giới hạn bộ nhớ (như Render Free 512 MB RAM).

### Mục tiêu & Giải pháp tổng thể
Dự án giải quyết trọn vẹn bài toán từ khâu nghiên cứu dữ liệu, huấn luyện mô hình đến triển khai sản phẩm Web Fullstack hoàn chỉnh:
- Xây dựng quy trình **lọc trùng, phân tầng không rò rỉ dữ liệu (*Zero Data Leakage*)** và kiểm định phương pháp **gán nhãn bán tự động an toàn 2 giai đoạn (Stage 1 & Stage 2)**.
- Thiết kế kiến trúc **Hierarchical ConvNeXt-Tiny** kết hợp **Dual Pooling**, lớp góc **CosineDense** và nhánh phụ trợ siêu lớp (*Super-class Head*).
- Áp dụng **suy luận đa góc nhìn (5-View TTA)** kết hợp **Hệ thống kiểm soát an toàn 2 chốt** để chủ động phân luồng giữa **`Tự động`** (`Tu_Dong_Gap`) và **`Thủ công`** (`Chuyen_Khay_Thu_Cong`).
- Tích hợp **Explainable AI (Grad-CAM & Spatial Activation Energy Map)** giúp trực quan hóa vùng ảnh mô hình tập trung.
- Chuyển đổi sang **ONNX Runtime FP32** (giảm ~74,7% peak RAM và tăng tốc suy luận ~4,67 lần trên Windows) để đóng gói thành **ứng dụng Web Fullstack** (Next.js 16 + FastAPI + Supabase + ImageKit) phục vụ người dùng cuối.

---

## 2. Luồng hoạt động tổng thể của dự án

Toàn bộ dự án được tổ chức thành **5 giai đoạn lớn** gồm **15 bước liên hoàn**, đi từ dữ liệu thô đến khi vận hành thành hệ thống Web hoàn chỉnh:

![Sơ đồ luồng hoạt động tổng thể của dự án (5 giai đoạn - 15 bước)](Giao%20diện/luong-hoat-dong-tong-the.jpg)

| Giai đoạn | Các bước | Mục tiêu chính |
| :--- | :--- | :--- |
| **I. Chuẩn bị dữ liệu** | `01` → `03` | Xây dựng bộ dữ liệu **MyTrashNet4Class (8.061 ảnh)** từ TrashNet (2.218 ảnh) + ảnh thực tế (5.843 ảnh), lọc trùng SHA-256 & pHash, cắt U²-NetP, chia phân tầng 80/10/10 và tăng cường dữ liệu. |
| **II. Xây dựng & huấn luyện** | `04` → `05` | Thiết kế mô hình **Hierarchical ConvNeXt-Tiny** và huấn luyện **2 giai đoạn** (Warm-up Heads → Deep Fine-Tuning) với hàm mất mát đa tác vụ. |
| **III. Kiểm thử & đầu ra** | `06` → `08` | Chạy suy luận **5-View TTA**, áp dụng **bộ lọc an toàn 2 chốt** (Confidence + Margin) và phân luồng hành động `Tự động` / `Thủ công`. |
| **IV. Đánh giá & lựa chọn** | `09` → `12` | Đối sánh **ResNet-50**, **ConvNeXt-Tiny (ban đầu)** và **ConvNeXt-Tiny (sau gán nhãn giả)** trên cùng 807 ảnh Test, chọn mô hình tối ưu và tích hợp **Grad-CAM + Spatial Energy**. |
| **V. Deploy model & Web** | `13` → `15` | Chuyển đổi sang **ONNX FP32**, mã hóa/tối ưu runtime, xây dựng API **FastAPI** + giao diện **Next.js 16** + **Supabase** + **ImageKit** và triển khai vận hành thực tế. |

---

## 3. Chi tiết từng giai đoạn triển khai

### Giai đoạn I. Chuẩn bị dữ liệu (Bước 01 – 03)

#### Bước 01 — Dữ liệu đầu vào (Input)
- **Bộ dữ liệu thực nghiệm chuẩn `MyTrashNet4Class`:** Gồm **8.061 ảnh RGB** được chuẩn hóa đồng nhất thành **4 nhóm vật liệu tái chế chính** (gộp giấy & bìa carton thành lớp `paper`, loại bỏ lớp rác hỗn hợp từ bộ TrashNet gốc).
- **Nguồn gốc dữ liệu:**
  - **2.218 ảnh gốc (27,52%):** Kế thừa từ 4 danh mục tương ứng của bộ dữ liệu công khai **TrashNet** (Stanford, 2016).
  - **5.843 ảnh thực tế bổ sung (72,48%):** Thu thập từ các công cụ tìm kiếm và kho ảnh mở trực tuyến nhằm đa dạng hóa bối cảnh, góc chụp và mức độ biến dạng của vật thể.
- **Phân bố chi tiết theo từng lớp:**

| Lớp (*Sub-class*) | Tên tiếng Việt | Số lượng ảnh | Mô tả mẫu điển hình |
| :--- | :--- | :---: | :--- |
| `glass` | Thủy tinh | **2.012** | Chai, lọ và mảnh thủy tinh (độ trong, viền và phản xạ thay đổi theo ánh sáng) |
| `metal` | Kim loại | **2.016** | Lon, hộp và nắp kim loại (bề mặt bóng hoặc hoa văn in) |
| `paper` | Giấy | **2.016** | Giấy báo, giấy văn phòng, bìa và carton (nếp gấp, kết cấu sợi) |
| `plastic` | Nhựa | **2.017** | Chai nhựa trong, can nhựa đục, cốc và màng nhựa |
| **Tổng cộng** | | **8.061** | **Không có tệp nào trùng nội dung mức byte (SHA-256)** |

#### Bước 02 — Tiền xử lý dữ liệu
Thực hiện chuẩn hóa trong `notebooks/data_preparation/preparation_data.ipynb` và đồng bộ trong pipeline suy luận web (`backend/app/ml/preprocessor.py`):
1. **Lọc ảnh hỏng & khử trùng lặp:**
   - Loại bỏ ảnh lỗi và lọc trùng lặp tuyệt đối ở mức byte bằng mã băm **SHA-256**.
   - Kiểm tra độ tương đồng tri giác bằng **pHash 64-bit** kết hợp **Multi-Index Bucketing** (chia mã hex 16 ký tự thành 4 khối để lọc cặp ứng viên), sau đó kiểm tra trực quan thủ công để loại bỏ ảnh trùng thực sự.
2. **Ánh xạ phân cấp siêu lớp (*Hierarchical Mapping*):** Tổ chức nhãn 2 mức phục vụ học đa tác vụ:
   | Siêu lớp (*Super-class*) | Các lớp con (*Sub-class*) |
   | :--- | :--- |
   | `cellulose` | `paper` (Giấy, gồm cả bìa carton) |
   | `metal` | `metal` (Kim loại) |
   | `polymer_glass` | `plastic` (Nhựa), `glass` (Thủy tinh) — nhóm các vật thể dễ nhầm về dấu hiệu thị giác/trong suốt |
3. **Phân chia dữ liệu phân tầng (*Stratified Split*):** Chia theo từng lớp tỷ lệ **80/10/10** (`SEED = 42`), đảm bảo **Zero Data Leakage**:
   - **Train:** **6.448 ảnh** (80%)
   - **Validation:** **806 ảnh** (10%)
   - **Test (khóa độc lập):** **807 ảnh** (10% — gồm 201 `glass`, 202 `metal`, 202 `paper`, 202 `plastic`).
4. **Mã hóa nhãn One-hot:** Chuyển nhãn cả lớp con (4 chiều) và siêu lớp (3 chiều) sang vector One-hot để tính hàm mất mát đa tác vụ.
5. **Smart Crop theo vật thể bằng U²-NetP:** Tạo mặt nạ vùng vật thể nổi bật bằng **U²-NetP** (`u2netp.onnx`), đặt khung cắt vuông theo tâm hình chữ nhật bao quanh đường bao lớn nhất (khi triển khai web, nếu ảnh vuông sẽ giữ nguyên khung; nếu không tìm thấy đường bao đủ lớn sẽ cắt tâm ảnh).
6. **Tái định cỡ quang học (*Area Resampling*):** Resize ảnh về $320 \times 320$ pixel bằng phương pháp lấy mẫu theo diện tích (`ResizeMethod.AREA` + `antialias=True` khi huấn luyện; OpenCV `INTER_AREA` khi phục vụ ONNX) để chống răng cưa.
7. **Chuẩn hóa kênh màu:** Áp dụng hàm chuẩn hóa `preprocess_convnext` tích hợp sẵn trong mô hình.

#### Bước 03 — Tăng cường dữ liệu (*Data Augmentation*)
Chỉ áp dụng lên tập **Train** nhằm tăng khả năng tổng quát hóa và chống quá khớp:
- **Tăng cường hình học (*Geometric Augmentation*):** Lật ngang/dọc ngẫu nhiên, xoay ($\pm 25\%$), phóng to/thu nhỏ ($\pm 20\%$) và biến thiên độ tương phản.
- **Trộn ảnh nâng cao (*Mixup & CutMix*):** Áp dụng ngẫu nhiên tỷ lệ 50/50 giữa `Mixup` và `CutMix` với hệ số phân phối Beta $\alpha = 0.2$, giúp làm mềm ranh giới quyết định giữa các lớp dễ nhầm như `glass` và `plastic`.

---

### Giai đoạn II. Xây dựng và huấn luyện mô hình (Bước 04 – 05)

#### Bước 04 — Kiến trúc mô hình (*Hierarchical ConvNeXt-Tiny*)
Dự án lựa chọn **ConvNeXt-Tiny** (pre-trained ImageNet) — kiến trúc mạng tích chập hiện đại lấy cảm hứng từ Vision Transformer — làm mô hình xương sống chính:

![Sơ đồ kiến trúc Hierarchical ConvNeXt-Tiny](Giao%20diện/kien-truc-convnext-tiny.jpg)

- **Lý do ghép song song GAP + GMP:** GAP nắm giữ ngữ cảnh toàn cục của vật liệu, trong khi GMP giữ lại các đặc trưng sắc nét cục bộ (viền lon kim loại, phản xạ ánh sáng trên thủy tinh/nhựa).
- **Lý do dùng `CosineDense(scale=20.0)` ở nhánh chính:** Chuẩn hóa vector đặc trưng và trọng số theo chuẩn L2 giúp quyết định phân loại dựa trên khoảng cách góc thay vì độ lớn vector, hỗ trợ việc hiệu chuẩn ngưỡng độ tin cậy (*Confidence Gate*) ổn định hơn.
- **Lý do thêm nhánh phụ trợ siêu lớp:** Bắt buộc backbone học cấu trúc phân cấp vật liệu (phân biệt rõ nhóm giấy, nhóm kim loại và nhóm nhựa/thủy tinh trong suốt) ngay trong quá trình lan truyền ngược.

#### Bước 05 — Chiến lược huấn luyện 2 giai đoạn (*Two-Stage Training*)
- **Hàm mất mát đa tác vụ (*Multi-task Loss*):** Sử dụng `Categorical Crossentropy` kèm **Label Smoothing = `0.05`**, phân bổ trọng số:
  $$\mathcal{L}_{total} = 0.7 \times \mathcal{L}_{sub\text{-}class} + 0.3 \times \mathcal{L}_{super\text{-}class}$$
- **Giai đoạn 1 — Warm-up Heads (15 Epochs):** Đóng băng toàn bộ backbone ConvNeXt-Tiny, chỉ huấn luyện các tầng phân loại phía sau bằng optimizer **AdamW** ($lr = 3 \times 10^{-4}$), kết hợp `ReduceLROnPlateau` và `EarlyStopping` để ổn định trọng số khởi tạo mới.
- **Giai đoạn 2 — Deep Fine-Tuning (25 Epochs):** Mở khóa **40 layers đỉnh** của backbone để tinh chỉnh sâu đặc trưng rác thải, sử dụng **AdamW** kết hợp bộ suy giảm **CosineDecay** ($lr_{start} = 10^{-4}$).

---

### Giai đoạn III. Kiểm thử, kiểm soát an toàn và đầu ra (Bước 06 – 08)

#### Bước 06 — Suy luận kiểm thử đa góc nhìn (*5-View TTA Inference*)
Với mỗi ảnh đầu vào khi kiểm thử và vận hành thực tế, hệ thống sinh **5 biến thể góc nhìn** (*Test-Time Augmentation*) và tổng hợp xác suất trung bình (*Softmax Ensemble*):

| STT | Biến thể góc nhìn | Mục đích |
| :---: | :--- | :--- |
| 1 | **Original** (Ảnh gốc $320 \times 320$) | Giữ nguyên bối cảnh đầy đủ của vật thể. |
| 2 | **Horizontal Flip** (Lật ngang) | Khử nhạy cảm theo hướng đặt vật thể trái/phải. |
| 3 | **Rotate $90^\circ$** (Xoay $90^\circ$) | Bổ sung góc nhìn vuông góc trên băng chuyền. |
| 4 | **Rotate $270^\circ$** (Xoay $270^\circ$) | Đảm bảo tính bất biến theo chiều xoay. |
| 5 | **Center Crop 90%** (Cắt tâm 90% rồi resize lại) | Tập trung sát hơn vào vật thể, giảm nhiễu rìa ảnh. |

Từ phân phối xác suất tổng hợp của 5 góc nhìn, hệ thống trích xuất 3 chỉ số suy luận:
- **Confidence (`Conf`):** Xác suất cao nhất ($\max p_i$).
- **Margin:** Khoảng cách biên giữa lớp đứng đầu và lớp đứng thứ hai ($p_{(1)} - p_{(2)}$).
- **Consensus Stability (`TTA Stability`):** Tỷ lệ đồng thuận nhãn giữa 5 góc nhìn dự đoán.

#### Bước 07 — Hệ thống kiểm soát an toàn 2 chốt & Tái thẩm định thích ứng
Để ngăn ngừa rủi ro mô hình tự tin sai đi thẳng vào khay tự động, hệ thống khóa bộ ngưỡng thống kê dựa trên phân phối tập **Validation** theo công thức:
$$\tau_{conf} = \mu_c - k_1 \cdot \sigma_c \qquad \text{và} \qquad \tau_{margin} = \mu_m - k_2 \cdot \sigma_m$$

**Bộ ngưỡng thực tế đang áp dụng trên hệ thống** (nguồn: `backend/app/core/safety_thresholds.json`, phiên bản `2.0.0` khớp Model V2 — Stage 2):

| Chốt kiểm soát | Lớp áp dụng | Ngưỡng ($\tau$) | Hệ số $k$ | Ý nghĩa |
| :--- | :--- | :---: | :---: | :--- |
| **Chốt 1 — Confidence Gate** | `glass` (Thủy tinh) | **`83,92%`** (`0.8392`) | $k_1 = 1.2$ | Đảm bảo độ tự tin cao trước khi gắp tự động |
| **Chốt 1 — Confidence Gate** | `metal` (Kim loại) | **`78,39%`** (`0.7839`) | $k_1 = 2.0$ | Ngưỡng tự tin thích ứng riêng cho kim loại |
| **Chốt 1 — Confidence Gate** | `paper` (Giấy) | **`87,30%`** (`0.8730`) | $k_1 = 1.5$ | Siết chặt hơn với nhóm giấy dễ nhầm ánh sáng |
| **Chốt 1 — Confidence Gate** | `plastic` (Nhựa) | **`82,24%`** (`0.8224`) | $k_1 = 1.2$ | Kiểm soát nhầm lẫn giữa nhựa và thủy tinh |
| **Chốt 2 — Margin Gate** | *Dùng chung 4 lớp* | **`78,91%`** (`0.7891`) | $k_2 = 0.8$ | Khoảng cách rõ ràng giữa lớp Top 1 và Top 2 |

- **Chế độ mặc định trên Web (`ADAPTIVE_ASSESSMENT_ENABLED=false`):** Mẫu chỉ được chuyển sang **`Tự động`** khi thỏa mãn **đồng thời cả Chốt 1 VÀ Chốt 2** (`Conf >= τ_conf` và `Margin >= τ_margin`). Chỉ cần trượt một trong hai chốt sẽ chuyển sang **`Thủ công`**.
- **Chế độ tái thẩm định thích ứng (tùy chọn `ADAPTIVE_ASSESSMENT_ENABLED=true`):** Bổ sung 2 tầng cứu hộ có kiểm soát dựa trên điểm tổng hợp `S_composite` ($w_{conf} = 0.5, w_{margin} = 0.5$) và độ đồng thuận 5-View TTA:
  - *Tier 1 (Hard Standard Gates):* `Conf >= τ_conf` và `Margin >= τ_margin`.
  - *Tier 2 (Composite Safety Rescue):* `S_composite >= 1.0` và `Conf >= 0.70`.
  - *Tier 3 (TTA Consensus Rescue):* `S_composite >= 0.90`, `TTA_Stability >= 0.999` và `Conf >= 0.65`.
  - *Fallback:* `Chuyen_Khay_Thu_Cong`.

#### Bước 08 — Kết quả đầu ra & Phân luồng điều khiển
Mỗi dự đoán trả về đầy đủ thông tin phục vụ cả giám sát tự động và người dùng cuối:
- **Nhãn loại rác** (`Thủy tinh`, `Kim loại`, `Giấy`, `Nhựa`), điểm **Độ tin cậy**, **Margin**, chi tiết trạng thái Đạt / Chưa đạt của từng chốt định dạng `giá trị % (ngưỡng %)`.
- **Phân luồng hành động:**
  - **`Tự động` (`Tu_Dong_Gap`, trạng thái `Thành công`):** Mẫu đạt chuẩn an toàn, kích hoạt cơ cấu gắp tự động.
  - **`Thủ công` (`Chuyen_Khay_Thu_Cong`, trạng thái `Cần kiểm tra`):** Mẫu có độ bất định cao, chuyển sang khay kiểm tra thủ công.
- **Gợi ý xử lý tái chế tiếng Việt** tương ứng từng loại vật liệu (ví dụ: bọc kín thủy tinh nứt vỡ, rửa sạch lon kim loại, giữ giấy khô phẳng, làm sạch nhựa…).

---

### Giai đoạn IV. Đánh giá và lựa chọn mô hình (Bước 09 – 12)

#### Bước 09 — Đánh giá độ chính xác & Đối sánh kiến trúc
Các mô hình được thực nghiệm trên **cùng điều kiện đồng nhất**: cùng bộ dữ liệu chuẩn **8.061 ảnh** (`6.448 Train / 806 Val / 807 Test`), kích thước $320 \times 320$ (Area Resampling), cùng cấu trúc đầu ra phân cấp, suy luận **5-View TTA** và bộ lọc an toàn 2 chốt:

| Mô hình | Top-1 Accuracy (807 ảnh Test) | Accuracy luồng tự động | Lỗi lọt lưới (luồng tự động) |
| :--- | :---: | :---: | :---: |
| **ResNet-50** *(đối sánh)* | **96,03%** | 99,12% (`676/682`) | 6 ảnh |
| **ConvNeXt-Tiny (ban đầu — 100% nhãn thủ công)** | **97,40%** | 99,46% (`738/742`) | **4 ảnh** *(chặn 17/21 lỗi)* |
| **ConvNeXt-Tiny (sau gán nhãn giả — Model V2)** | **96,90%** | 99,44% (`707/711`) | **4 ảnh** *(thêm 31 ảnh kiểm tra)* |

Ngoài ra, nhóm còn thực nghiệm các nhánh biến thể mở rộng như `kltn-convnext-tiny-flat4class.ipynb` (phân loại phẳng 4 lớp) và `kltn-convnext-tiny-trashnet6class.ipynb` (TrashNet 6 lớp).

#### Bước 10 — Đánh giá độ phức tạp, hiệu năng & Gán nhãn bán tự động (*Safe Pseudo-Labeling*)
Bên cạnh các chỉ số **số tham số**, **bộ nhớ** và **latency**, dự án kiểm định phương pháp gán nhãn bán tự động 2 giai đoạn nhằm đánh giá khả năng giảm chi phí nhân lực khi mở rộng dữ liệu:
- **Giai đoạn 1 (Stage 1 — Sàng lọc dữ liệu, `kltn-convnext-tiny-stage1.ipynb`):**
  - Huấn luyện mô hình hạt giống từ **2.218 ảnh TrashNet có nhãn** (**1.885 Train / 333 Validation**), xác định bộ ngưỡng 2 chốt qua 5-View TTA trên tập Validation.
  - Sàng lọc **5.036 ảnh thực tế bổ sung**: **3.112 ảnh (61,80%)** vượt qua cả 2 chốt được gán nhãn tự động; **1.924 ảnh** còn lại được khôi phục nhãn chuẩn để mô phỏng bước kiểm tra thủ công.
- **Giai đoạn 2 (Stage 2 — Tái huấn luyện & đối soát, `kltn-convnext-tiny-stage2.ipynb`):**
  - Gộp `2.218 + 3.112 + 1.924 =` **7.254 ảnh** (chia phân tầng `SEED = 42` thành **6.448 Train / 806 Validation**) để huấn luyện **ConvNeXt-Tiny (sau gán nhãn giả)**.
  - Kiểm chứng song song với bản ban đầu trên cùng **807 ảnh Test** độc lập: đạt **96,90%** (chỉ thấp hơn bản 100% nhãn thủ công **0,50 điểm %**, tương ứng chênh lệch 4 ảnh) và giữ nguyên số lỗi lọt lưới là **4 ảnh**.
- **Mô phỏng hiệu quả thời gian & chi phí nhân công:** Với giả định **30 giây/ảnh** và **3.000 VNĐ/ảnh**, việc tự gán nhãn **3.112/5.036 ảnh** giúp giảm lý thuyết khoảng **25,9 giờ** lao động thủ công và tiết kiệm trực tiếp **~61,80%** chi phí nhân công (giảm từ `15.108.000 VNĐ` xuống còn `5.772.000 VNĐ` cho 1.924 ảnh cần kiểm tra).

#### Bước 11 — Chọn ra mô hình tối ưu nhất
Từ kết quả thực nghiệm đa tiêu chí (độ chính xác, số lỗi lọt lưới, tỷ lệ tự động hóa và mục tiêu trình diễn quy trình gán nhãn kết hợp), nhóm lựa chọn **Hierarchical ConvNeXt-Tiny (sau gán nhãn giả)** (`best_v2_convnext_retrained_inference.keras`) để đóng gói và triển khai lên hệ thống website.

#### Bước 12 — Tích hợp mô-đun giải thích trực quan (*Explainable AI*)
Để tối ưu chi phí tính toán (tránh nhân 5 lần độ trễ với TTA), mô-đun XAI chạy song song trên **ảnh $320 \times 320$ đã qua tiền xử lý cắt thông minh U²-NetP**:
- **Grad-CAM (*Gradient-weighted Class Activation Mapping*):** Tính đạo hàm riêng từ điểm số đầu ra của lớp dự đoán mục tiêu về bản đồ đặc trưng **`10 × 10 × 768`** tại tầng tích chập cuối cùng để làm nổi bật vùng có đóng góp dương vào quyết định.
- **Spatial Energy Feature Map:** Trích trực tiếp tensor đặc trưng **`10 × 10 × 768`** trước bước `Layer Normalization` nhằm bảo toàn độ lớn kích hoạt không gian, tính giá trị **RMS** qua 768 kênh, nội suy bậc ba lên $320 \times 320$ pixel và phủ bảng màu **JET** với hệ số hòa trộn **`0,48`**.

---

### Giai đoạn V. Đóng gói & triển khai hệ thống Web Fullstack (Bước 13 – 15)

#### Bước 13 — Chuyển đổi mô hình sang ONNX FP32
Để vận hành nhẹ nhàng mà **không sửa trọng số, không huấn luyện lại và giữ nguyên độ chính xác**, dự án đã xuất checkpoint gốc `.keras` (119.190.756 byte, SHA-256 `866206ad…f7b1e7a8`) sang **2 đồ thị ONNX FP32** (forward graph + gradient graph phục vụ Grad-CAM, tổng ~124,39 MiB). Toàn bộ runtime serving loại bỏ hoàn toàn TensorFlow, Keras và PyTorch (`experiments/onnx_fp32/`, `backend/onnx_fp32/`).

**Kết quả đối chứng trên 64 ảnh kiểm thử (16 ảnh/lớp) và đo tài nguyên tiến trình Python trên Windows** ([xem chi tiết](experiments/onnx_fp32/RESULTS.md)):

| Tiêu chí so sánh | TensorFlow 2.20.0 | ONNX Runtime 1.29.0 | Ghi chú / Cải thiện |
| :--- | :---: | :---: | :--- |
| **Accuracy (tập con 64 ảnh)** | 96,875% | 96,875% | **0/64** ảnh khác nhãn |
| **Macro F1 (tập con 64 ảnh)** | 0,9687347 | 0,9687347 | **0/64** khác đồng thuận TTA |
| **Khác quyết định an toàn (cả 2 chế độ)** | — | **0** | Tương đương quyết định hoàn toàn |
| **Sai số xác suất tối đa (0–1)** | — | $9,54 \times 10^{-7}$ | Ngưỡng chấp nhận $10^{-4}$ |
| **Sai số Grad-CAM chuẩn hóa (0–1)** | — | $1,86 \times 10^{-4}$ | Ngưỡng chấp nhận $5 \times 10^{-3}$ |
| **Sai số Spatial Energy chuẩn hóa (0–1)** | — | $1,07 \times 10^{-5}$ | Ngưỡng chấp nhận $10^{-3}$ |
| **RSS sau nạp mô hình** | 819,53 MiB | 195,57 MiB | **Giảm ~76,1%** |
| **Peak RAM (working set)** | 1.031,53 MiB | 260,66 MiB | **Giảm ~74,7%** |
| **Thời gian suy luận trung bình / ảnh** | 5,356 giây | 1,147 giây | **Nhanh hơn ~4,67 lần** |
| **Thời gian nạp mô hình & import** | 41,711 giây | 0,700 giây | **Nhanh hơn ~59,6 lần** |
| **Dung lượng thư mục package chính** | 1.302,42 MiB | 43,13 MiB | **Giảm ~96,7%** |

Ngoài ra, để bảo mật và dễ quản lý trên GitHub/Render, file mô hình ONNX được **mã hóa và chia nhỏ** thành các phần trong `backend/model-parts/` kèm `manifest.json`. Khi server khởi động, script `backend/start-render.sh` tự động giải mã bằng khóa bí mật (`onnx-model-key`) và xác minh toàn vẹn SHA-256 trước khi mở FastAPI.

#### Bước 14 — Triển khai hệ thống Fullstack (FE, BE, DB, Storage)

![Sơ đồ kiến trúc & luồng dữ liệu Web Fullstack](Giao%20diện/web-kien-truc.jpg)

| Thành phần | Công nghệ / Dịch vụ | Vai trò |
| :--- | :--- | :--- |
| **Frontend** | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS, Axios, Lucide React (**Vercel**) | Giao diện người dùng responsive, phân loại 1 ảnh / thư mục, camera, lịch sử, biểu đồ thống kê & xuất CSV. |
| **Backend API** | FastAPI, Uvicorn, Python 3.12, ONNX Runtime / OpenCV / Pillow (**Render Free**) | REST API `/api/v1`, tiền xử lý Smart Crop (U²-NetP), suy luận 5-View TTA, 2 chốt an toàn, sinh XAI. |
| **Demo phụ trợ** | Gradio + FastAPI + ZeroGPU (`app.py`, **Hugging Face Spaces**) | Giao diện demo nhanh phục vụ API/kiểm thử trực tuyến. |
| **Cloud Storage** | **ImageKit** *(dự phòng: Supabase Storage)* | Lưu trữ và phân phối CDN cho **Ảnh gốc**, **Grad-CAM** và **Spatial Energy**. Kèm script & SQL dọn dẹp ảnh định kỳ (`backend/scripts/prepare_imagekit_cleanup.py`, `backend/sql/imagekit_cleanup.sql`). |
| **Database** | **Supabase (PostgreSQL)** | Lưu trữ bảng lịch sử `prediction_logs` phục vụ truy vấn, lọc, thống kê và xuất báo cáo. |
| **Giám sát** | `/api/v1/health`, `SystemStatusBadge`, **UptimeRobot** | Kiểm tra định kỳ trạng thái dịch vụ Render và hiển thị trạng thái sẵn sàng của mô hình/cloud ngay trên Sidebar. |

**Danh sách API Endpoints chính (`/api/v1`):**
| Nhóm | Endpoint | Mô tả |
| :--- | :--- | :--- |
| **System** | `GET / HEAD /api/v1/health` | Kiểm tra trạng thái sống của server, mô hình và các kết nối phụ thuộc. |
| **System** | `GET /api/v1/model-info` | Trả thông tin kiến trúc, checkpoint, ngưỡng an toàn đang dùng, chế độ TTA & Smart Crop. |
| **Predict** | `POST /api/v1/predict/single` | Phân loại 1 ảnh đơn lẻ (multipart field `file`), sinh XAI, lưu ImageKit & Supabase. |
| **Predict** | `POST /api/v1/predict/batch` | Phân loại nhiều ảnh theo lô (multipart field `files`). |
| **History** | `GET /api/v1/history` | Truy vấn lịch sử phân trang, tìm kiếm theo tên file, lọc theo loại rác / luồng / thời gian. |
| **History** | `GET /api/v1/history/export` | Xuất báo cáo CSV theo bộ lọc hiện tại (múi giờ Việt Nam UTC+07:00). |
| **History** | `GET /api/v1/history/{id}`, `statistics`, `daily`, `trends` | Xem chi tiết bản ghi và dữ liệu tổng hợp phục vụ trang Thống kê. |

#### Bước 15 — Vận hành & Giao diện ứng dụng hoàn chỉnh

🌐 **Trải nghiệm trực tiếp:** [https://trash-classification-seven.vercel.app/](https://trash-classification-seven.vercel.app/)

1. **Trang Phân loại (`/classify`):**
   - **Tab Một ảnh:** Kéo thả hoặc chọn ảnh JPEG, PNG, WebP (tối đa 8 MB/ảnh), chụp trực tiếp bằng **Camera**, hoặc chọn **ảnh mẫu demo** có sẵn. Hiển thị loại rác, độ tin cậy, đánh giá từng chốt an toàn định dạng `giá trị % (ngưỡng %)`, gợi ý xử lý tái chế và trực quan hóa song song **Ảnh gốc – Grad-CAM – Spatial Energy**.
   - **Tab Nhiều ảnh:** Hỗ trợ chọn nhiều ảnh hoặc **kéo thả cả thư mục (bao gồm thư mục con)**. Frontend tự chia lô tối đa **4 ảnh/request**, cập nhật thanh tiến độ & thống kê theo từng phản hồi, hỗ trợ nút **Dừng / Tiếp tục**.

   ![Giao diện Phân loại rác thải sinh hoạt](Giao%20diện/web-phan-loai.jpg)

2. **Trang Lịch sử phân loại (`/history`):**
   - Tìm kiếm theo tên file, lọc theo loại rác, luồng xử lý (`Tự động` / `Thủ công`), khoảng thời gian (UTC+07:00) và phân trang.
   - Bấm vào từng dòng để mở cửa sổ chi tiết kèm ảnh gốc và ảnh XAI; nút **Xuất lịch sử** tải file CSV đúng theo bộ lọc hiện tại.

   ![Giao diện Lịch sử phân loại](Giao%20diện/web-lich-su.jpg)

3. **Trang Thống kê (`/statistics`) & Thanh trạng thái Sidebar:**
   - Tổng hợp số lượng ảnh đã phân loại, số ảnh xử lý `Tự động` và `Thủ công` theo mốc **`Hôm nay`**, **`1 tuần`**, **`1 tháng`**, **`3 tháng`**.
   - Biểu đồ đường xu hướng số ảnh theo thời gian, biểu đồ cột chồng so sánh `Tự động` vs `Cần kiểm tra`, cùng thống kê theo loại rác.
   - Đèn trạng thái **`Hệ thống: Sẵn sàng`** ở góc dưới Sidebar đọc trực tiếp từ `/api/v1/health`.

   ![Giao diện Thống kê phân loại](Giao%20diện/web-thong-ke.jpg)

---

## 4. Cấu trúc thư mục dự án

```text
.
├── app.py                     # Entry point Gradio + FastAPI cho Hugging Face Spaces
├── requirements.txt           # Thư viện cho Hugging Face Spaces
├── Giao diện/                 # Ảnh chụp minh họa các màn hình web & sơ đồ kiến trúc/luồng
├── docs/                      # Tài liệu luồng hoạt động, kế hoạch web, đề cương & slide
├── notebooks/                 # Jupyter Notebooks thực nghiệm nghiên cứu
│   ├── data_preparation/      # Tiền xử lý, lọc trùng lặp dữ liệu ảnh
│   ├── convnext/              # Huấn luyện ConvNeXt-Tiny (V1, Stage 1, Stage 2, Flat 4-class, TrashNet 6-class, ngưỡng)
│   └── resnet/                # Mô hình đối sánh ResNet50
├── experiments/onnx_fp32/     # Pipeline export, verify và benchmark ONNX FP32 vs TensorFlow
├── checkpoints/               # Trọng số mô hình đã huấn luyện (không push file nặng lên git)
├── data/                      # Dữ liệu ảnh và file chia tập test (không push lên git)
├── reports/                   # Báo cáo khoa học, slide thuyết trình và kết quả phân tích
├── backend/                   # FastAPI Backend (REST API, ML/ONNX inference, Supabase, ImageKit)
│   ├── app/                   # API endpoints, core config, safety gate, db adapters, ml pipeline
│   ├── onnx_fp32/             # Runtime ONNX FP32 cho production (Render)
│   ├── model-parts/           # Trọng số ONNX mã hóa chia nhỏ + manifest.json
│   ├── scripts/ & sql/        # Script và SQL dọn dẹp / quản lý tên ảnh ImageKit
│   └── tests/                 # Unit tests cho backend
└── frontend/                  # Next.js 16 Frontend (App Router, Tailwind CSS, TypeScript)
    ├── public/demo/           # Bộ ảnh mẫu demo trên giao diện
    └── src/                   # Pages (/classify, /history, /statistics), components, lib, services
```

---

## 5. Hướng dẫn cài đặt & chạy cục bộ (Local)

### 5.1. Chạy Backend (FastAPI)
Yêu cầu **Python 3.12** (xem chi tiết cấu hình `.env`, Smart Crop và triển khai Render ONNX tại [backend/README.md](backend/README.md)):

```powershell
cd backend
python -m pip install -r requirements.txt
Copy-Item .env.example .env
uvicorn app.main:app --reload
```
- Swagger UI: `http://127.0.0.1:8000/docs`
- Health check: `http://127.0.0.1:8000/api/v1/health`

*(Lưu ý: Nếu chưa cấu hình Supabase/ImageKit trong `.env`, API vẫn khởi chạy để kiểm thử; nếu thiếu checkpoint mô hình, API trả kết quả mô phỏng với `is_mock: true`.)*

### 5.2. Chạy Frontend (Next.js 16)
Yêu cầu **Node.js `>= 20.9.0`** (xem thêm tại [frontend/README.md](frontend/README.md)):

```powershell
cd frontend
npm install
npm run dev
```
- Truy cập giao diện web tại: `http://localhost:3000`
- URL API mặc định là `http://localhost:8000/api/v1` (có thể đổi qua biến `NEXT_PUBLIC_API_URL` trong `.env.local`).
- Kiểm tra kiểu & build production: `npm run typecheck` và `npm run build`.

### 5.3. Chạy thử nghiệm Notebook & ONNX
Từ thư mục gốc với Python `>= 3.10`:
- **Tiền xử lý dữ liệu:** `notebooks/data_preparation/preparation_data.ipynb`
- **Huấn luyện & đánh giá ConvNeXt-Tiny:** `notebooks/convnext/kltn-convnext-tiny.ipynb`
- **Thực nghiệm bán tự động Stage 1 & Stage 2:** `notebooks/convnext/kltn-convnext-tiny-stage1.ipynb` và `kltn-convnext-tiny-stage2.ipynb`
- **Đối sánh ResNet50:** `notebooks/resnet/kltn-resnet50.ipynb`
- **Xuất & benchmark ONNX FP32:** xem hướng dẫn tại [experiments/onnx_fp32/README.md](experiments/onnx_fp32/README.md)
