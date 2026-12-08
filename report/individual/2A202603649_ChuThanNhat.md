# Báo cáo Day 22 · Nhánh AV · Chu Thanh Nhật · 2A202603649

Môi trường: Python 3.11.9, numpy 2.4.6, CPU Intel Core i7-4700MQ (4 nhân / 8 luồng). Lệnh đã chạy: `python run_all.py all`, `python run_all.py select`, `python -m pytest -q`. Toàn bộ test bắt buộc PASS (43 passed, 1 skipped là test Bonus C không làm).

## 1. Giai đoạn gây nhiều lỗi nhất

Bảng FN theo giai đoạn và FP theo loại, seed 0–4 (từ `results.json["failures"]`):

| Mức | FN ground | FN cluster | FN size_filter | FN box_or_merge | FP near_object | FP clutter |
|---|---|---|---|---|---|---|
| easy | 0 | 2 | 0 | 40 | 105 | 2706 |
| hard | 0 | 4 | 20 | 126 | 211 | 4348 |

Nhận xét (vì sao precision thấp dù recall cao): recall cao vì mặt đường được tách tốt (FN ground = 0) nên hầu hết vật có nhãn đều thành cụm và thành hộp. Precision thấp vì số FP `clutter` rất lớn (2706 ở easy, 4348 ở hard): cột, tường, cây và chướng ngại thấp không có nhãn nhưng vẫn tạo hộp. FN chủ yếu là `box_or_merge` (40 easy, 126 hard): hộp có nhưng tâm lệch quá ngưỡng hoặc bị gộp với vật khác. Ở hard, thêm 20 FN `size_filter` do cụm bị che khuất còn quá ít điểm nên bị lọc kích thước. Vì FP clutter áp đảo, P chỉ khoảng 0,07–0,10.

## 2. Ngưỡng mặt đường và khoảng cách gom cụm

Dẫn các dòng từ `results.json["sweep"]["mean_over_seeds"]` (trung bình seed 0–4):

| Mức | Thuật toán | cluster_dist (m) | ground_dist (m) | P | R | mean IoU |
|---|---|---|---|---|---|---|
| easy | dbscan | 0,3 | 0,08 | 0,0448 | 0,8479 | 0,4172 |
| easy | dbscan | 0,5 | 0,08 | 0,0753 | 0,8229 | 0,6739 |
| easy | dbscan | 0,8 | 0,08 | 0,0869 | 0,7835 | 0,8236 |
| easy | dbscan | 0,8 | 0,30 | 0,0873 | 0,7909 | 0,8221 |
| hard | grid | 0,3 | 0,15 | 0,0732 | 0,7062 | 0,4861 |
| hard | grid | 0,5 | 0,15 | 0,0785 | 0,5721 | 0,6892 |

Tham số quan trọng hơn là **khoảng cách gom cụm**: khi `cluster_dist` tăng 0,3 → 0,8 m (easy, dbscan), mean IoU tăng 0,417 → 0,824 còn recall giảm 0,848 → 0,784. Khoảng cách nhỏ làm cụm bị tách thành nhiều mảnh, hộp nhỏ và lệch nên IoU thấp và sinh nhiều FP `near_object`; khoảng cách lớn gộp nhiều vật (hoặc vật với bối cảnh) thành một hộp to nên IoU tăng nhưng recall giảm và có thể mất vật đứng cạnh nhau. Ngược lại, ngưỡng mặt đường 0,08 → 0,30 m gần như không đổi kết quả (recall 0,7835 → 0,7909, IoU 0,8236 → 0,8221) trên dữ liệu tổng hợp vì mặt đường phẳng và ít dốc.

## 3. Grid và DBSCAN

Hai cấu hình gần nhau (easy, `cluster_dist` = 0,5 m) từ `sweep.csv`, thời gian lấy `results.json["latency"]` (ms trung bình/khung):

| Thuật toán | Khoảng cách (m) | P | R | mean IoU | ms/frame |
|---|---|---|---|---|---|
| grid | 0,5 | 0,0851 | 0,7604 | 0,8253 | 355,2 |
| dbscan | 0,5 | 0,0753 | 0,8229 | 0,6737 | 407,8 |

Nhận xét: grid nhanh hơn (khoảng 355 ms so với 408 ms) và cho mean IoU cao hơn ở cùng khoảng cách, vì grid nối các ô lân cận nên cụm liền mạch hơn. DBSCAN có recall cao hơn (0,82 so với 0,76) nhưng IoU thấp hơn do với `eps` = 0,5 m nó vẫn tách hoặc gộp khác grid, tạo hộp kém khớp hơn. Trên máy này cả hai đều chậm hơn nhiều so với mẫu trong hướng dẫn, nên chỉ so sánh tương đối trên cùng máy.

## 4. L-shape và hộp thẳng trục (AABB)

Từ `results.json["boxes"]` (seed 0–4):

| Mức | mean IoU L-shape | mean IoU AABB |
|---|---|---|
| easy | 0,6298 | 0,6077 |
| hard | 0,4849 | 0,4859 |

Khi nào L-shape không giúp: L-shape chỉ hơn khi cụm thể hiện rõ hai cạnh vuông góc hướng về cảm biến. Ở easy nó hơn AABB khoảng 0,022 IoU. Ở hard, L-shape gần như bằng AABB (0,4849 so với 0,4859, thậm chí thấp hơn một chút) vì vật bị che khuất, điểm chỉ phủ một phần thân hoặc bị gộp, nên góc quét tối ưu không ổn định và hộp nghiêng không còn bám sát hình chữ L.

## 5. Lỗi cảm biến

Recall theo loại lỗi trên dữ liệu tổng hợp (`results.json["faults"]`):

| Điều kiện | Recall | Mức giảm so với none |
|---|---|---|
| none | 0,8333 | 0,0000 |
| noise 0,05 | 0,8254 | 0,0079 |
| noise 0,10 | 0,7897 | 0,0437 |
| noise 0,20 | 0,6389 | 0,1944 |
| dropout 25% | 0,8294 | 0,0040 |
| dropout 50% | 0,7381 | 0,0952 |
| dropout 75% | 0,4246 | 0,4087 |
| sector 90° | 0,6071 | 0,2262 |

Lỗi làm recall giảm mạnh nhất là **rơi 75% số điểm** (0,833 → 0,425, giảm 0,409), sau đó là mất một cung 90° (giảm 0,226) và nhiễu Gauss 20 cm (giảm 0,194). Khi mất quá nhiều điểm, cụm không còn đủ `min_cluster`/`min_pts` hoặc hộp bị lọc kích thước, đồng thời RANSAC mặt đường kém ổn định hơn vì ít điểm ứng viên.

## 6. Đề xuất cấu hình và rủi ro còn lại

- Tiêu chí chọn (chỉ dùng seed 0–2): F1 cao nhất trên seed 0–2 do `run_all.py select` tính từ precision và recall trung bình, sau đó báo lại trên seed 3–4.
- Cấu hình chọn: easy = dbscan, `cluster_dist` 0,8 m, `ground_dist` 0,3 m; hard = grid, `cluster_dist` 0,5 m, `ground_dist` 0,15 m.
- Số đo held-out seed 3–4 (P / R / F1 / mean IoU):
  - easy: 0,0935 / 0,8154 / 0,1678 / 0,8195
  - hard: 0,0713 / 0,5000 / 0,1249 / 0,6805
- Một rủi ro còn lại khi đưa lên xe thật: pipeline cổ điển tạo rất nhiều FP trên vật không có nhãn (cột, tường, cây, chướng ngại thấp), nên precision thấp (~0,07–0,09). Trên đường thật còn có mưa, bụi, mặt đường dốc và đông xe, có thể làm RANSAC và gom cụm sai; cần thêm bước phân loại/lọc theo ngữ cảnh trước khi dùng cho quyết định an toàn.

## 7. Lệch ngoại tham số camera

Tính độ lệch khi yaw 2° ở khoảng cách 30 m: 30·tan 2° ≈ 30·0,03492 ≈ 1,05 m. Đối chiếu hai cấu hình easy (0,1 m, 2°) và (0,2 m, 5°) trong `results/extrinsic.csv`:

- Kết quả tính tay (m): 1,05
- Số đo thực nghiệm: easy (0,1 m, 2°): lệch pixel trung vị 39,87 px, IoU 2D 0,4392, recall sau hợp nhất 0,5285, precision sau hợp nhất 0,7831. easy (0,2 m, 5°): lệch pixel trung vị 97,08 px, IoU 2D 0,1650, recall sau hợp nhất 0,2683, precision sau hợp nhất 0,4177.

Vì sao tịnh tiến 0,1–0,2 m ít hại hơn quay 2–5°: tịnh tiến gây lệch **cố định** trên ảnh (khoảng 5 px ở 0,1 m, 10 px ở 0,2 m), không phụ thuộc khoảng cách. Sai yaw là sai **góc**, nên độ lệch trên mặt đất tăng theo khoảng cách (yaw 2° ở 30 m đã ~1,05 m, ở 50 m còn lớn hơn), làm hộp chiếu trượt khỏi vật và IoU 2D sụp mạnh. Vì vậy căn yaw chính xác quan trọng hơn nhiều so với tịnh tiến vài chục cm.

## 8. Hợp nhất camera và LiDAR

Từ `results/fusion.csv` (phạm vi trong tầm nhìn camera, `scope = fov`):
- easy: precision trước/sau 0,0874 → 0,9231; recall trước/sau 0,8455 → 0,7805.
- hard: precision trước/sau 0,0959 → 0,9167; recall trước/sau 0,7391 → 0,6087.

Camera ở đây là camera giả lập từ nhãn thật (lạc quan): hộp camera sinh từ nhãn ground-truth cộng nhiễu pixel và tỉ lệ bỏ sót, **không có phát hiện sai**. Vì thế lọc bằng camera loại được phần lớn FP clutter (precision tăng rất mạnh) nhưng cũng bỏ luôn một phần vật thật (recall giảm). Với camera thật, precision sẽ không tăng nhiều như vậy vì camera cũng có FP riêng.

Độ trễ (`results.json["latency"]`, p50 / p95 ms, grid và DBSCAN):
- easy: grid 357,2 / 426,2; dbscan 409,0 / 482,5.
- hard: grid 525,4 / 602,3; dbscan 608,2 / 653,4.

## Bonus (nếu làm)

Không làm bonus.

## Ghi nhận hỗ trợ

Có dùng AI để gợi ý cách triển khai các TODO, giải thích cơ chế và diễn đạt báo cáo; số liệu lấy trực tiếp từ file kết quả do mã đã chạy sinh ra, và tôi đã đọc lại để hiểu từng bước.
