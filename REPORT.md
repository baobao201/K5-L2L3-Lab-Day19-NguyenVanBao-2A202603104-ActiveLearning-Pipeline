# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo:** `yolo26n.pt`, dùng cho baseline và các vòng train đã chạy.
- **Bộ test:** 30/30 ảnh, gồm 66 `car`, 10 `truck`, 12 `pedestrian` (88 box). Mã SHA-256 trong `labels/test.sha256` khớp `labels/test.xml`.
- **Cách chọn 20 ảnh vòng 0:** Dùng `tools/al.py init --seed 42`. Công cụ chọn ảnh trải đều các đoạn ghi và tránh các ảnh cùng đoạn ghi cách nhau dưới 3 giây. Danh sách nằm trong `selections/round0.txt`.
- **Quy ước tự thêm khi gán nhãn:** N/A — chưa ghi nhận quy ước ngoài `docs/GUIDELINE.md`.

## 2. Kết quả từng phase

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.679 | 0.745 | 0.830 | 0.785 | 0.879 | 0.440 | 0.718 |
| round0 | 20 | 0.695 | 0.816 | 0.705 | 0.756 | 0.899 | 0.530 | 0.655 |
| round1 | 35 | 0.706 | 0.819 | 0.773 | 0.795 | 0.933 | 0.449 | 0.736 |
| round2 | 50 | 0.685 | 0.779 | 0.761 | 0.770 | 0.929 | 0.435 | 0.692 |

Bảng được sinh từ `results/summary.md`; chạy lại `python tools/al.py summary` sau khi unpack kết quả vòng mới.

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round0 | 20 / 20 | N/A — gán nhãn từ đầu, không có pre-label để so sánh | N/A — round0 được chọn bằng seed, chưa có model trước vòng này |
| round1 | 15 / 15 | 53 / 0 / 0 / 0 / 3 | `d19_093.jpg` (0.9068), `d19_127.jpg` (0.8670): điểm bất định cao theo `results/round0/scores.csv`; điểm không tự giải thích nguyên nhân hình ảnh |
| round2 | 15 / 15 | 42 / 0 / 0 / 0 / 0 | `d19_172.jpg` (0.6445), `d19_012.jpg` (0.6209), `d19_157.jpg` (0.6125): điểm cao nhất trong danh sách được chọn theo `results/round1/scores.csv` |

## 4. Phân tích

- **So sánh với baseline COCO:** mAP50 lần lượt là 0.679 (baseline), 0.695 (round0), 0.706 (round1), rồi giảm còn 0.685 (round2). Round2 so với baseline có AP50 `car` 0.879 → 0.929 (+0.050), `truck` 0.440 → 0.435 (-0.005), và `pedestrian` 0.718 → 0.692 (-0.026). Tất cả được đo trên cùng bộ test đã khóa.
- **Lớp cải thiện/kém nhất:** Round2, `car` vẫn cao hơn baseline; `truck` và `pedestrian` thấp hơn baseline và round2 có 5 FN truck, 11 FN pedestrian. Ở confidence từ 0.25, round2 chỉ có 1 TP pedestrian (recall 0.083), dù AP50 tính cả dự đoán confidence thấp hơn. Kết quả cho thấy thêm dữ liệu không đảm bảo mAP tăng ở mọi vòng, nhất là với lớp ít mẫu.
- **Ví dụ bỏ sót:** `d19_042.jpg` — round1 bỏ sót hai pedestrian trong nhãn test. Người ở xa, nhỏ và bị cây/cột che một phần có thể khiến model khó nhận diện. Round1 có `FN = 11` cho pedestrian.
- **Ví dụ nhận nhầm:** `d19_084.jpg` — round1 dự đoán `truck` (confidence 0.79) trên chiếc pickup được gán `car` theo guideline. Hình dáng pickup có thể khiến model nhầm giữa hai lớp. Round1 có `FP = 4` cho truck.
- **Ảnh model chọn so với vòng 0:** Round0 lấy mẫu trải đều theo seed 42; vòng 1 chọn 15 ảnh chưa gán có điểm bất định cao. Round1 chọn `d19_093`, `d19_127`, `d19_091`, `d19_129`, `d19_124`, `d19_243`, `d19_271`, `d19_288`, `d19_239`, `d19_060`, `d19_051`, `d19_177`, `d19_192`, `d19_216`, `d19_230`. Round2 đã chọn 15 ảnh theo cùng nguyên tắc, nhưng chưa được gán.

CSV dự đoán chỉ ghi confidence từ 0.25; AP50 dùng thêm dự đoán dưới ngưỡng này. FN/FP nêu trên là chỉ số metrics tại ngưỡng đánh giá của công cụ.

## 5. Giới hạn

- Bộ test gồm 30 ảnh từ ba đoạn ghi. Cỡ mẫu và số đoạn ghi nhỏ, nên các chỉ số chỉ mô tả bộ test này, không đại diện cho mọi tình huống giao thông.
- **Tiến độ hiện tại:** Đã khóa test, hoàn tất round0–round2, cập nhật summary và sao chép model round2 vào `models/final.pt`. Các chỉ số chỉ dựa trên 30 ảnh test từ ba đoạn ghi. Cần chạy `python tools/al.py check`, commit và push các tệp bài làm.
