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

# Hệ Thống Phân Loại Rác Thải Tự Động Bằng Deep Learning & Ứng Dụng Web Fullstack

> **Sinh viên thực hiện:** Võ Minh Khôi & Phan Trần Phúc  
> **Demo Web trực tuyến:** [https://trash-classification-seven.vercel.app/](https://trash-classification-seven.vercel.app/)  
> **Tài liệu liên quan:** [Luồng hoạt động mô hình](docs/Luong_hoat_dong.md) · [Kế hoạch & kiến trúc Web](docs/PLAN_WEBSITE.md) · [Báo cáo thử nghiệm ONNX FP32](experiments/onnx_fp32/RESULTS.md)

---

## 1. Đặt vấn đề & Mục tiêu

### Bối cảnh & Thách thức
Trong dây chuyền phân loại rác thải tái chế (Thủy tinh `glass`, Kim loại `metal`, Giấy `paper`, Nhựa `plastic`), việc áp dụng các mô hình thị giác máy tính gặp 4 bài toán lớn:
1. **Chi phí gán nhãn dữ liệu cao:** Dữ liệu ảnh thực tế thu thập được thường lẫn ảnh trùng lặp và có số lượng lớn ảnh chưa gán nhãn.
2. **Rủi ro "lọt lưới" khi mô hình tự tin sai:** Một mô hình phân loại thuần túy luôn xuất ra nhãn có xác suất cao nhất kể cả với mẫu mờ, góc khuất hoặc nhiễu nền. Nếu đưa thẳng vào cơ cấu gắp tự động sẽ làm lẫn tạp chất vào nguồn tái chế.
3. **Thiếu tính minh bạch (Black-box AI):** Người vận hành khó kiểm tra mô hình đang dựa vào vùng ảnh nào để đưa ra quyết định.
4. **Rào cản triển khai thực tế:** Runtime TensorFlow nặng (~1,3 GB thư viện, tiêu tốn hơn 1 GB RAM khi suy luận), khó chạy ổn định trên các nền tảng cloud giới hạn tài nguyên (như Render Free 512 MB RAM).

### Giải pháp của dự án
Dự án giải quyết trọn vẹn từ khâu nghiên cứu mô hình đến triển khai sản phẩm web hoàn chỉnh:
- Xây dựng quy trình **gán nhãn bán tự động an toàn 2 giai đoạn (Stage 1 & Stage 2)** và đối sánh kiểm định không rò rỉ dữ liệu (*Zero Data Leakage*).
- Thiết kế kiến trúc **Hierarchical ConvNeXt-Tiny** kết hợp **5-View TTA** và **Hệ thống kiểm soát an toàn 2 chốt** để tách biệt rạch ròi giữa luồng `Tự động` (`Tu_Dong_Gap`) và luồng `Thủ công` (`Chuyen_Khay_Thu_Cong`).
- Tích hợp **Explainable AI (Grad-CAM & Spatial Activation Energy Map)** minh bạch hóa vùng chú ý của mô hình.
- Chuyển đổi và đóng gói mô hình sang **ONNX Runtime FP32** giúp giảm mạnh RAM và thời gian suy luận, từ đó xây dựng hệ thống **Fullstack Web (FastAPI + Next.js 16 + Supabase + ImageKit)** sẵn sàng vận hành thực tế.

---

## 2. Quy trình dữ liệu & Nghiên cứu mô hình

### 2.1. Chuẩn bị dữ liệu & Gán nhãn bán tự động
- **Lọc trùng & Phân tầng:** Loại bỏ ảnh trùng lặp, chia tập dữ liệu phân tầng 80% Train – 10% Validation – 10% Test (`SEED = 42`), khóa chặt tập kiểm thử chuẩn độc lập (`test_set_chuan_10_percent.csv`).
- **Thử nghiệm bán tự động 2 giai đoạn (`notebooks/convnext/`):**
  - **Stage 1 (Seed Model):** Huấn luyện mô hình hạt nhân trên tập dữ liệu đã gán nhãn thủ công (`MyTrashNet_Duplicates`, ~1.512 ảnh), hiệu chuẩn ngưỡng an toàn trên tập Validation, sau đó dùng 5-View TTA + 2 chốt an toàn để gán nhãn tự động cho tập ảnh chưa gán nhãn (`MyTrashNet_Unique`, ~7.264 ảnh).
  - **Stage 2 (Model V2 vs Model V1):** Huấn luyện Model V2 từ dữ liệu gán nhãn tự động kết hợp tập mầm, đối chứng trực diện với Model V1 (100% nhãn thủ công) trên cùng tập Test chuẩn 10%.
- **Đối sánh kiến trúc:** So sánh hiệu năng và độ an toàn với các mô hình **ResNet50**, **ResNet50v2** và **EfficientNetV2-S**.

### 2.2. Kiến trúc Hierarchical ConvNeXt-Tiny & Kỹ thuật huấn luyện
1. **Tiền xử lý quang học:** Cắt thông minh theo vật thể với **U²-NetP** (`u2netp.onnx`, tùy chọn `SMART_CROP` cho ảnh không vuông) và resize về $320 \times 320$ bằng thuật toán **Area Resampling** (`ResizeMethod.AREA` / OpenCV `INTER_AREA`) chống răng cưa.
2. **Backbone & Dual Pooling:** ConvNeXt-Tiny (pre-trained ImageNet) kết hợp song song **Global Average Pooling (GAP)** và **Global Max Pooling (GMP)** $\rightarrow$ `Dense(1024)` + `LayerNormalization` + `GELU` + `Dropout(0.3)`.
3. **Đầu ra đa tác vụ phân cấp (Hierarchical Multi-task):**
   - **Sub-class Head (4 lớp con):** `glass`, `metal`, `paper`, `plastic` sử dụng chuẩn hóa L2 và lớp tích vô hướng góc `CosineDense(scale=20.0)` + Softmax.
   - **Super-class Head (3 siêu lớp):** `cellulose`, `metal`, `polymer_glass` (`Dense(256)` + `GELU` + `Dropout(0.2)` + Softmax).
4. **Tăng cường dữ liệu & Huấn luyện 2 giai đoạn:**
   - Geometric Augmentation (xoay, lật, co giãn, tương phản) + **Mixup & CutMix** ($\alpha = 0.2$), hàm mất mát Categorical Crossentropy với Label Smoothing (`0.05`, trọng số 70% Sub-class / 30% Super-class).
   - **Stage 1 (Warm-up Heads - 15 Epochs):** Đóng băng backbone, AdamW ($lr = 3\times 10^{-4}$).
   - **Stage 2 (Deep Fine-Tuning - 25 Epochs):** Mở khóa 40 layers đỉnh backbone, tối ưu với CosineDecay ($lr_{start} = 10^{-4}$).

### 2.3. Suy luận 5-View TTA & Hệ thống kiểm soát an toàn 2 chốt
- **5-View Test-Time Augmentation (TTA):** Tạo 5 góc nhìn (Gốc, Lật ngang, Xoay $90^\circ$, Xoay $270^\circ$, Center Crop 90%) $\rightarrow$ tổng hợp xác suất **Softmax Ensemble** và đo độ đồng thuận **TTA Stability**.
- **Bộ lọc an toàn 2 chốt (`backend/app/core/safety_thresholds.json`):**
  - **Chốt 1 — Độ tin cậy theo lớp ($\tau_{conf}$):** `glass: 83,92%`, `metal: 78,39%`, `paper: 87,30%`, `plastic: 82,24%`.
  - **Chốt 2 — Biên khoảng cách ($\tau_{margin} = 78,91\%$):** Chênh lệch xác suất giữa lớp Top 1 và Top 2.
  - **Phân luồng quyết định:** Đạt cả 2 chốt $\rightarrow$ `Tự động` (`Tu_Dong_Gap`, trạng thái `Thành công`). Trượt một trong hai chốt $\rightarrow$ `Thủ công` (`Chuyen_Khay_Thu_Cong`, trạng thái `Cần kiểm tra`). Hỗ trợ tùy chọn `ADAPTIVE_ASSESSMENT_ENABLED` cho cơ chế tái thẩm định thích ứng 3 cấp độ.
- **Explainable AI (XAI):** Sinh bản đồ nhiệt **Grad-CAM** và **Spatial Activation Energy Map** phủ trên ảnh crop $320 \times 320$.

---

## 3. Tối ưu hóa triển khai: Chuyển đổi ONNX FP32

Để đưa mô hình lên môi trường web với chi phí tài nguyên thấp nhất mà không đánh đổi độ chính xác, dự án đã chuyển đổi checkpoint `.keras` sang cặp đồ thị **ONNX FP32** (forward + gradient graph cho Grad-CAM), loại bỏ hoàn toàn TensorFlow/PyTorch khỏi runtime serving (`experiments/onnx_fp32/`, `backend/onnx_fp32/`).

Kết quả đối chứng trên tập con 64 ảnh kiểm thử và đo tài nguyên trên Windows ([chi tiết](experiments/onnx_fp32/RESULTS.md)):

| Chỉ số so sánh | TensorFlow 2.20.0 | ONNX Runtime 1.29.0 | Mức cải thiện |
| :--- | :---: | :---: | :---: |
| **Accuracy / Macro F1 (64 ảnh)** | 96,875% / 0,9687 | 96,875% / 0,9687 | **0/64 ảnh sai lệch nhãn & TTA** |
| **Sai số xác suất tối đa** | — | $9,54 \times 10^{-7}$ | Tương đương số học |
| **Peak RAM (working set)** | 1.031,53 MiB | 260,66 MiB | **Giảm ~74,7%** |
| **Thời gian suy luận trung bình / ảnh** | 5,356 giây | 1,147 giây | **Nhanh hơn ~4,67 lần** |
| **Thời gian nạp mô hình** | 41,711 giây | 0,700 giây | **Nhanh hơn ~59,6 lần** |
| **Dung lượng thư mục package chính** | 1.302,42 MiB | 43,13 MiB | **Giảm ~96,7%** |

Ngoài ra, trọng số ONNX được mã hóa và chia nhỏ trong `backend/model-parts/` kèm `manifest.json` để giải mã và kiểm tra toàn vẹn SHA-256 tự động khi khởi động server (`backend/start-render.sh`).

---

## 4. Kiến trúc & Tính năng Web Fullstack

🌐 **Trải nghiệm trực tiếp:** [https://trash-classification-seven.vercel.app/](https://trash-classification-seven.vercel.app/)

```text
┌────────────────────────┐      ┌─────────────────────────┐      ┌────────────────────────┐
│   Frontend (Next.js)   │────▶│    FastAPI Backend      │────▶│     ImageKit Storage   │
│  - Phân loại 1 & lô    │◀────│  - Smart Crop (U²-NetP) │◀────│  (Ảnh gốc, Grad-CAM,   │
│  - Lịch sử & Xuất CSV  │      │  - ONNX 5-View TTA      │      │   Spatial Energy)      │
│  - Thống kê trực quan  │      │  - Two-Gate Safety Core │      └────────────────────────┘
└────────────────────────┘      └─────────────────────────┘                  │
         ▲                                   │                               │ URL ảnh
         │                                   │                               ▼
         │                                   │                   ┌────────────────────────┐
         │                                   └──────────────────▶│   Supabase Database    │
         └───────────────────────────────────────────────────────│      (PostgreSQL)      │
                       Hiển thị dữ liệu & Ảnh CDN                │   (prediction_logs)    │
                                                                 └────────────────────────┘
```

### Công nghệ sử dụng
- **Frontend (`frontend/`):** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS, Axios, Lucide React — triển khai trên **Vercel**.
- **Backend (`backend/`):** FastAPI, Uvicorn, Python 3.12, ONNX Runtime / TensorFlow / PyTorch — triển khai trên **Render** (và bản demo Gradio/ZeroGPU qua `app.py` trên **Hugging Face Spaces**).
- **Database & Storage:** **Supabase PostgreSQL** lưu lịch sử phân loại; **ImageKit** (có Supabase Storage dự phòng + script/SQL dọn dẹp ảnh định kỳ `backend/scripts/prepare_imagekit_cleanup.py`, `backend/sql/imagekit_cleanup.sql`).

### Các chức năng chính & Giao diện minh họa
1. **Phân loại 1 ảnh & nhiều ảnh (`/classify`):**
   - **Tab Một ảnh:** Kéo thả hoặc tải ảnh JPEG, PNG, WebP (tối đa 8 MB/ảnh), chụp trực tiếp từ **Camera**, hoặc thử nhanh với **ảnh mẫu demo** có sẵn. Trả về nhãn loại rác, độ tin cậy, đánh giá chi tiết từng chốt an toàn (`giá trị % (ngưỡng %)`), gợi ý xử lý tái chế và trực quan hóa song song **Ảnh gốc – Grad-CAM – Spatial Energy**.
   - **Tab Nhiều ảnh:** Hỗ trợ chọn nhiều ảnh hoặc **kéo thả cả thư mục (bao gồm thư mục con)**, tự động chia lô tối đa 4 ảnh/request, cập nhật thanh tiến độ theo thời gian thực và hỗ trợ **Dừng / Tiếp tục**.

   ![Giao diện Phân loại rác thải sinh hoạt](Giao%20diện/web-phan-loai.jpg)

2. **Quản lý lịch sử & Xuất báo cáo (`/history`):**
   - Tìm kiếm theo tên file, lọc theo loại rác, luồng xử lý (`Tự động` / `Thủ công`), khoảng thời gian (múi giờ UTC+07:00), phân trang.
   - Xem modal chi tiết từng lần dự đoán kèm ảnh XAI và **xuất file CSV** theo bộ lọc hiện tại.

   ![Giao diện Lịch sử phân loại](Giao%20diện/web-lich-su.jpg)

3. **Thống kê & Giám sát hệ thống (`/statistics` & Sidebar):**
   - Biểu đồ phân bố loại rác, tỷ lệ tự động/cần kiểm tra và xu hướng theo thời gian (`Hôm nay`, `1 tuần`, `1 tháng`, `3 tháng`).
   - Đèn trạng thái `SystemStatusBadge` kết nối `/api/v1/health` theo dõi tình trạng model và dịch vụ cloud.

   ![Giao diện Thống kê phân loại](Giao%20diện/web-thong-ke.jpg)

---

## 5. Cấu trúc thư mục dự án

```text
.
├── app.py                     # Entry point Gradio + FastAPI cho Hugging Face Spaces
├── requirements.txt           # Thư viện cho Hugging Face Spaces
├── Giao diện/                 # Ảnh chụp minh họa các màn hình web
├── docs/                      # Tài liệu luồng hoạt động, kế hoạch web, đề cương & slide
├── notebooks/                 # Jupyter Notebooks thực nghiệm
│   ├── data_preparation/      # Tiền xử lý, lọc trùng lặp dữ liệu ảnh
│   ├── convnext/              # Huấn luyện ConvNeXt-Tiny (V1, Stage 1, Stage 2, ngưỡng)
│   └── resnet/                # Mô hình đối sánh ResNet50
├── experiments/onnx_fp32/     # Pipeline export, verify và benchmark ONNX FP32 vs TensorFlow
├── checkpoints/               # Trọng số mô hình đã huấn luyện (không push file nặng lên git)
├── data/                      # Dữ liệu ảnh và file chia tập test (không push lên git)
├── reports/                   # Báo cáo khoa học, slide thuyết trình và kết quả phân tích
├── backend/                   # FastAPI Backend (REST API, ML/ONNX inference, Supabase, ImageKit)
│   ├── app/                   # API endpoints, core config, safety gate, db adapters, ml pipeline
│   ├── onnx_fp32/             # Runtime ONNX FP32 cho production (Render)
│   ├── model-parts/           # Trọng số ONNX mã hóa chia nhỏ + manifest.json
│   ├── scripts/ & sql/        # Script và SQL dọn dẹp ảnh ImageKit
│   └── tests/                 # Unit tests cho backend
└── frontend/                  # Next.js 16 Frontend (App Router, Tailwind CSS, TypeScript)
    ├── public/demo/           # Bộ ảnh mẫu demo trên giao diện
    └── src/                   # Pages (/classify, /history, /statistics), components, services
```

---

## 6. Hướng dẫn cài đặt & chạy cục bộ (Local)

### 6.1. Chạy Backend (FastAPI)
Yêu cầu Python 3.12 (xem chi tiết cấu hình `.env` và chế độ ONNX tại [backend/README.md](backend/README.md)):

```powershell
cd backend
python -m pip install -r requirements.txt
Copy-Item .env.example .env
uvicorn app.main:app --reload
```
- Swagger UI: `http://127.0.0.1:8000/docs`
- Health check: `http://127.0.0.1:8000/api/v1/health`

*(Lưu ý: Nếu không cấu hình Supabase/ImageKit trong `.env`, API vẫn chạy kiểm thử được hoặc trả chế độ mock khi thiếu checkpoint.)*

### 6.2. Chạy Frontend (Next.js 16)
Yêu cầu Node.js `>= 20.9.0` (xem thêm tại [frontend/README.md](frontend/README.md)):

```powershell
cd frontend
npm install
npm run dev
```
- Truy cập giao diện web tại: `http://localhost:3000`
- Kiểm tra kiểu và build production: `npm run typecheck` và `npm run build`

### 6.3. Chạy thử nghiệm Notebook nghiên cứu
Từ thư mục gốc với Python `>= 3.10`:
- **Tiền xử lý dữ liệu:** `notebooks/data_preparation/preparation_data.ipynb`
- **Huấn luyện & đánh giá ConvNeXt-Tiny:** `notebooks/convnext/kltn-convnext-tiny.ipynb`
- **Thực nghiệm bán tự động Stage 1 & Stage 2:** `notebooks/convnext/kltn-convnext-tiny-stage1.ipynb` và `notebooks/convnext/kltn-convnext-tiny-stage2.ipynb`
