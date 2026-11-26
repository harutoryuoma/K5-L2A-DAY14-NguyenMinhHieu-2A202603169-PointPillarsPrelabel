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
| Tổng | 98 | 87 | 86 | 12 | 1 | 0 | 4.6 |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_<ID>/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_<ID>/frames_B.txt --config d14_<ID>/best_config.json --gt d14_<ID>/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...
