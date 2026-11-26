# Báo cáo Day 14 — Nguyễn Minh Hiếu — 2A202603169
- Mã học viên dùng với `--student`: `169`
- `seed_tag` trong `frames_A.txt`: `393590736f`
- Tập A: s02f19, s04f12, s05f34

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: score_thr
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Qua kết quả rà soát tập A, mô hình PointPillars tạo ra 98 cuboid, trong đó có 12 box thừa và 1 box bị bỏ sót. Một số box thừa xuất hiện tại khu vực cây xanh, hàng rào và xe mang cảm biến LiDAR. Các box này phần lớn có confidence thấp hoặc trung bình, nhưng không phải tất cả đều có ít điểm LiDAR.
- Tôi dự đoán tăng score_thr từ 0.1 lên khoảng 0.3–0.4 sẽ giúp loại bỏ một phần box nhiễu, giảm số lượng cuboid cần xóa và giảm tổng chi phí sửa nhãn. Tăng min_points cũng có thể loại bỏ các box thưa điểm, nhưng hiệu quả có thể thấp hơn vì một số box nhiễu chứa khá nhiều điểm LiDAR. Tuy nhiên, nếu tăng ngưỡng confidence quá cao, mô hình có thể bỏ sót các vật thể ở xa hoặc bị che khuất, làm tăng chi phí thêm nhãn. Vì vậy, cần thực hiện sweep để xác định cấu hình cân bằng giữa việc loại bỏ box thừa và giữ lại vật thể thật.

## 2. Tập A: sửa tay và tune

| Frame | Dự đoán | Tham chiếu | Khớp | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|---:|---:|---:|
| s02f19 | 31 | 27 | 27 | 4 | 0 | 0 | 1.2 |
| s04f12 | 27 | 23 | 23 | 4 | 0 | 0 | 1.2 |
| s05f34 | 40 | 37 | 36 | 4 | 1 | 0 | 2.2 |
| **Tổng** | **98** | **87** | **86** | **12** | **1** | **0** | **4.6** |

- **Tham số đã đổi trong `best_config.json`:** Giữ nguyên `score_thr = 0.1`, tăng `min_points` từ 0 lên 5.

- **Kết quả sau khi tune:**

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc (`score_thr=0.1`, `min_points=0`) | 12 | 1 | 0 | 4.6 |
| Tối ưu (`score_thr=0.1`, `min_points=5`) | 10 | 1 | 0 | 4.0 |

Chi phí sửa nhãn giảm từ 4.6 xuống 4.0, tương đương 13.04%. Cấu hình tối ưu loại bỏ được 2 box thừa mà không làm tăng số lượng box bị bỏ sót so với nhãn tham chiếu hiện tại.

- **Kết quả leave-one-out:**

      s02f19: cấu hình chọn {'score_thr': '0.1', 'min_points': '5'} → 1.2 (tốt nhất có thể 1.2)
      s04f12: cấu hình chọn {'score_thr': '0.1', 'min_points': '5'} → 0.6 (tốt nhất có thể 0.6)
      s05f34: cấu hình chọn {'score_thr': '0.1', 'min_points': '5'} → 2.2 (tốt nhất có thể 2.2)

- **Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó:**

Kết quả leave-one-out cho thấy cấu hình tương đối ổn định trên tập A. Cả ba lần thử đều chọn cùng một cấu hình là `score_thr=0.1` và `min_points=5`, đồng thời đạt chi phí thấp nhất có thể trên từng frame được giữ lại để đánh giá.

Tôi chọn cấu hình này vì nó giúp loại bỏ một số cuboid thưa điểm, giảm chi phí xóa nhãn mà không làm tăng chi phí thêm hoặc sửa nhãn so với cấu hình mặc định.

Tuy nhiên, tập A chỉ gồm 3 frame nên chưa đủ để khẳng định khả năng tổng quát hóa trên toàn bộ dữ liệu. Ngoài ra, nhãn tham chiếu được rà soát có hỗ trợ AI từ kết quả pre-label ban đầu, nên kết quả đánh giá có thể thiên về cấu hình mặc định. Cần tiếp tục kiểm chứng trên tập B gồm 12 frame độc lập.

## 3. Trước/sau (bước 8)

![So sánh frame s04f12](../../d14_169/compare/s04f12.jpg)

- `scripts/pp_compare.py` báo giảm **13.04%** công sửa trên tập A, từ 4.6 xuống 4.0.

- **Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa:**

Dự đoán ở mục 1 chưa đúng. Ban đầu, tôi dự đoán tăng `score_thr` sẽ giúp giảm công sửa nhãn nhiều nhất. Tuy nhiên, kết quả sweep cho thấy cấu hình tốt nhất là giữ nguyên `score_thr=0.1` và tăng `min_points` từ 0 lên 5.

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Trước tune | 12 | 1 | 0 | 4.6 |
| Sau tune | 10 | 1 | 0 | 4.0 |

Cấu hình tối ưu loại bỏ được 2 box thừa tại frame `s04f12`, giúp chi phí của frame này giảm từ 1.2 xuống 0.6 (50%). Hai frame `s02f19` và `s05f34` không thay đổi.

Việc tăng `score_thr` làm mất nhiều box khớp với nhãn tham chiếu, dẫn đến tăng chi phí thêm nhãn. Trong khi đó, `min_points=5` giúp loại bỏ các box thưa điểm mà không làm tăng số box bị bỏ sót.

Kết quả cho thấy lọc theo số điểm LiDAR hiệu quả hơn lọc theo confidence trên tập A hiện tại. Tuy nhiên, tập A chỉ có 3 frame và nhãn tham chiếu được rà soát có hỗ trợ AI, nên cần kiểm chứng thêm trên tập B.

## 4. Tập B

Kết quả đánh giá 12 frame tập B bằng cấu hình `best_config.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 23 | 0 | 0 | 6.9 |

So sánh với cấu hình mặc định:

| Cấu hình | Dự đoán | Tham chiếu | Khớp | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|---:|---:|---:|
| Gốc | 368 | 338 | 338 | 30 | 0 | 0 | 9.0 |
| Tối ưu | 361 | 338 | 338 | 23 | 0 | 0 | 6.9 |

- **Loại box tốn công sửa nhất ở tập B:** Box thừa (false positive), chủ yếu là Car nhận diện nhầm xe mang cảm biến LiDAR và Cyclist nghi nhận diện nhầm cây xanh, hàng rào hoặc dải phân cách.

Trong quá trình QC có hỗ trợ AI, 13 box Car nghi ego vehicle và 10 box Cyclist nghi nhiễu đã được loại bỏ.

Cấu hình `score_thr=0.1`, `min_points=5` giúp giảm 7 box thừa so với cấu hình mặc định, giảm chi phí từ 9.0 xuống 6.9, tương đương 23.33%.

Kết quả cho thấy cấu hình được tune trên tập A có khả năng giảm công sửa nhãn trên tập B theo bộ nhãn tham chiếu hiện tại. Tuy nhiên, kết quả không có box cần thêm hoặc sửa chưa đủ để chứng minh mô hình không bỏ sót đối tượng hay sai hình học.

## 5. Giới hạn

1. Tập A chỉ gồm 3 frame và tập B gồm 12 frame, chưa đủ lớn để đánh giá khả năng tổng quát hóa trên toàn bộ dữ liệu giao thông.

2. PointPillars sử dụng trọng số pretrained trên KITTI, có sự khác biệt về môi trường giao thông và đặc điểm dữ liệu so với Data-VF. Model gốc không có lớp Truck và Bus riêng biệt.

3. Mô hình có thể nhận diện nhầm ego vehicle, cây xanh, hàng rào và dải phân cách thành các đối tượng giao thông. Việc điều chỉnh score_thr và min_points chưa giải quyết hoàn toàn những lỗi này.

4. Chi phí sửa nhãn được tính theo công thức C = 0.3 × Xóa + 1.0 × Thêm + 0.5 × Sửa. Đây là chi phí quy ước, chưa phản ánh chính xác thời gian thao tác thực tế trên CVAT.
