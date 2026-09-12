# Báo cáo bài thực hành Ngày 1 – Đọc nhãn từ đầu ra YOLO11

**Ngày chạy:** 11/09/2026

**Runtime Colab:** T4 GPU

**Python / PyTorch / Ultralytics:** `3.12.13` / `2.14.0+cpu` / `8.4.145`

**Checkpoint:** `yolo11n-cls.pt`, `yolo11n.pt`, `yolo11n-seg.pt`

## 1. Phân loại ảnh – prediction cấp ảnh

Nguồn evidence: `classification_predictions.json`, sample `traffic`.

- **Record hạng 1:** `class_id=468`, `class_name="cab"`, `rank=1`, `score=0.510915`, `taxonomy_name="ImageNet-1K"`.
- **Phạm vi record:** Record mô tả một prediction cho toàn bộ ảnh `traffic`, không mô tả riêng một xe. Ảnh có nhiều xe buýt, ô tô và người nên việc chọn một lớp duy nhất có tính mơ hồ.
- **Nguồn class list:** Danh sách lớp do taxonomy ImageNet-1K và dữ liệu dùng để huấn luyện checkpoint xác định; model không tự tạo tên lớp mới.
- **Lý do giữ ID, tên lớp và taxonomy:** `class_id` là khóa máy đọc được, `class_name` giúp con người hiểu nhãn, còn `taxonomy_name` xác định namespace của ID và tên. Giữ đủ ba trường giúp tránh nhầm cùng một ID giữa các taxonomy hoặc phiên bản khác nhau.
- **Guideline cho ảnh có nhiều chủ thể:** Guideline phải nêu rõ bài toán single-label hay multi-label; nếu là single-label thì phải có quy tắc chọn chủ thể chính, xử lý đồng chủ thể, ảnh không có lớp phù hợp và trường hợp cần chuyển reviewer.
- **Model score không phải ground truth:** `0.510915` chỉ là score model dùng để xếp hạng prediction. Nó không phải nhãn do con người xác nhận và không chứng minh `cab` là mô tả đúng nhất cho cảnh giao thông có nhiều loại xe.



## 2. Phát hiện vật thể – lớp và box cho từng object

Nguồn evidence: `detection_predictions.json` và `visuals/detection_predictions.png`, sample `kitchen`.

- **Một record:** `class_name="person"`, `score=0.912624`, `bbox_xyxy=[385.33, 69.24, 498.92, 348.92]`, `bbox_width=113.58`, `bbox_height=279.68`, đơn vị pixel.
- **Diễn giải vị trí box:** Trên ảnh kích thước `640 × 427`, box nằm ở vùng giữa lệch phải. Góc trên trái ở `(385.33, 69.24)` và góc dưới phải ở `(498.92, 348.92)`, bao quanh người đứng quay lưng trong bếp.
- **Nhiều object cùng lớp:** Mỗi object phải là một record và một box riêng, kể cả khi ba object đều có cùng `class_id`. Không gộp chúng thành một box lớn.
- **So sánh threshold:** Với sample `kitchen`, threshold `0.20` giữ 17 prediction, `0.35` giữ `11`, còn `0.60` giữ `6`.
- **Ảnh hưởng đến độ bao phủ và reviewer:** Hạ threshold từ `0.60` xuống `0.20` giữ thêm `11` prediction, có thể tăng khả năng nhìn thấy object score thấp nhưng cũng tăng false positive, box trùng và khối lượng cần kiểm tra. Reviewer vẫn phải tìm object bị bỏ sót; threshold không phải quy tắc bỏ qua ground truth.
- **Quy tắc box chặt:** Vẽ hình chữ nhật nhỏ nhất bao hết phần nhìn thấy của một object, không lấy thêm nền hoặc object lân cận; box bị giới hạn tại mép ảnh và mỗi instance có box riêng.
- **Che khuất hoặc cắt mép:** Guideline phải quy định annotator chỉ box phần nhìn thấy hay ước lượng toàn bộ object, ngưỡng phần nhìn thấy tối thiểu và cờ `occluded`/`truncated`. Ví dụ prediction `person` ở mép trái chỉ bao một phần cánh tay (`bbox_xyxy=[0.12, 263.18, 61.55, 310.78]`); nếu guideline chưa nêu cách xử lý thì phải chuyển reviewer thay vì tự suy đoán.



## 3. Phân đoạn theo từng đối tượng – polygon cho mỗi instance

Nguồn evidence: `segmentation_predictions.json` và `visuals/segmentation_prediction.png`, sample `kitchen`.

- **Một record:** `instance_id="kitchen-001"`, `class_name="person"`, `score=0.899318`, `polygon_point_count=348`; năm điểm đầu của `polygon_xy` là `[[446.0, 70.0], [445.0, 71.0], [444.0, 71.0], [443.0, 72.0], [442.0, 72.0]]`.
- **Chi tiết polygon so với box:** Box chỉ cho biết hình chữ nhật bao ngoài. Polygon đi theo hình dạng nhìn thấy của người, loại phần nền trong các góc box và cho phép tính vùng pixel của instance chính xác hơn.
- **Vai trò của** `instance_id`**:** `kitchen-001` định danh riêng instance này trong output. Hai object cùng lớp vẫn có hai `instance_id` và hai polygon khác nhau. Đây không phải `class_id` và cũng không phải tracking ID xuyên video.
- **Quy tắc biên mask:** Bám theo pixel biên nhìn thấy cuối cùng của object; không lấy bóng đổ, nền hoặc object chạm cạnh. Các lỗ và phần bị che khuất phải xử lý thống nhất theo guideline, không tự nội suy phần không nhìn thấy.
- **Vùng mờ, tiếp xúc hoặc che khuất:** Guideline phải quy định include/exclude cho vùng bán trong suốt, biên mờ, lỗ và các object chạm nhau. Nếu không thể xác định biên hoặc lớp từ ảnh, annotator đánh dấu và chuyển reviewer. Quan sát thực tế cho thấy vùng lá treo ở góc trên trái được model dự đoán là `potted plant` (`kitchen-004`, score `0.632236`), nên reviewer phải kiểm tra lại class và biên thay vì chép prediction thành ground truth.



## 4. Vòng đời và kiểm tra chất lượng

Chuỗi `ảnh thô → guideline → ground truth → huấn luyện → prediction → QC/rework` bắt đầu từ ảnh hợp lệ trong phạm vi. Guideline biến yêu cầu thành quy tắc gán nhãn; annotator tạo ground truth theo quy tắc đó. Ground truth đã QC được dùng để huấn luyện model. Prediction của model sau huấn luyện tiếp tục được so với guideline và bằng chứng trực quan; lỗi, thiếu hoặc mơ hồ được chuyển sang QC và rework, không được coi prediction là sự thật.


| Tác vụ                | Đơn vị/định dạng ground truth                                         | Lỗi hoặc điểm mơ hồ quan sát được                                                                                    | Annotator làm gì?                                                                                  | Reviewer xem gì?                                                                                          |
| --------------------- | --------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Phân loại ảnh         | Một ảnh và một `class_id` theo taxonomy nếu guideline là single-label | Ảnh `traffic` có nhiều loại xe nhưng top-1 là `cab`; chủ thể chính không duy nhất                                    | Áp dụng quy tắc chọn chủ thể chính hoặc đánh dấu ảnh mơ hồ/out-of-scope                            | Kiểm tra class theo toàn ảnh, taxonomy và cách xử lý ảnh nhiều chủ thể; không dùng score làm ground truth |
| Phát hiện vật thể     | Một record `class_id + bbox_xyxy` cho mỗi object                      | Ở mép trái chỉ thấy một phần người nhưng model vẫn tạo box `person`; các vật thể nhỏ trên bàn dễ bị nhầm hoặc bỏ sót | Gán mỗi object một box chặt riêng, đánh dấu che khuất/cắt mép và không bỏ object chỉ vì score thấp | Kiểm tra lớp, box thừa nền, box trùng, object bỏ sót và tính nhất quán của cờ che khuất/cắt mép           |
| Instance segmentation | Một record `class_id + instance_id + polygon_xy` cho mỗi instance     | Lá treo góc trên trái bị dự đoán là `potted plant`; biên các vật thể chạm nhau trên bàn khó tách                     | Vẽ mask theo phần nhìn thấy, tách từng instance và chuyển vùng không phân biệt được để review      | Kiểm tra sai class, rò mask sang nền/object khác, lỗ, biên tiếp xúc và tính nhất quán giữa các instance   |




## 5. An toàn dữ liệu

- **Một quy tắc bảo vệ dữ liệu:** Chỉ dùng ba ảnh COCO công khai đã được notebook cố định và kiểm tra SHA-256; không tải ảnh cá nhân, khuôn mặt, biển số, dữ liệu khách hàng, dữ liệu nội bộ hoặc thông tin nhạy cảm lên Colab/GitHub công khai.
- **Nếu thấy ảnh hoặc dữ liệu không đúng phạm vi:** Tôi sẽ dừng xử lý, không sao chép hoặc công khai thêm, và báo cho Lab Coach hoặc giảng viên phụ trách để xác nhận cách xử lý.



## 6. Danh sách bằng chứng

- [x] `classification_predictions.json`
- [x] `detection_predictions.json`
- [x] `segmentation_predictions.json`
- [x] `IMAGE_ATTRIBUTION.md`
- [x] `visuals/classification_top5.png`
- [x] `visuals/detection_predictions.png`
- [x] `visuals/segmentation_prediction.png`
