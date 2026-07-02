## __Submission Summary - Smartlog DA Assessment__

### __Nội dung nộp__

Bài làm gồm 4 phần:

1. `code/01_data_profiling.ipynb` - Khám phá dữ liệu, kiểm tra date range, missing values, duplicate, outlier và các quan sát ban đầu.
2. `code/02_otif_analysis.ipynb` - Phân tích KPI OTIF, định nghĩa metric, xử lý edge case, phân tích theo tháng, nhóm hàng và nhà vận tải.
3. `code/03_sc_manager_email.ipynb` - Email trả lời SC Manager dựa trên insight chính từ phân tích OTIF.
4. `code/04_dashboard_widget.md` - Đề xuất widget dashboard cho Control Tower.

### __Dashboard__

- `dashboard/AcmeFoods_OTIF_Dashboard.pbix` - File Power BI.
- `dashboard/AcmeFoods_OTIF_Dashboard.pdf` - Bản PDF.

### __Insight chính__

OTIF tổng đạt 81,89%. Vấn đề nổi bật nhất nằm ở nhóm hàng `FRESH`, với OTIF chỉ đạt 59,93%. Khi tách OTIF thành hai phần, `FRESH` có In-Full đạt 89,56% nhưng On-Time chỉ đạt 66,88%, cho thấy vấn đề chính là giao trễ chứ không phải giao thiếu.

Theo carrier, `An Khang Transport` có OTIF thấp nhất trong các nhà vận tải xác định, đạt 57,92%. Tuy nhiên, dữ liệu hiện tại chưa đủ evidence để kết luận carrier này là nguyên nhân chính làm `FRESH` thấp; cần phân tích thêm theo carrier, kho, khu vực giao và loại xe.

### __Đề xuất hành động__

Ưu tiên trong tuần tới là cải thiện On-Time của nhóm hàng `FRESH`. Team Transport nên phân tích các đơn `FRESH` bị trễ theo carrier, khu vực giao, loại xe và kho xuất phát. Team Warehouse kiểm tra thời điểm hàng sẵn sàng và thời điểm xe rời kho. Carrier Management làm việc với carrier có On-Time thấp trong nhóm `FRESH`.

Metric theo dõi chính là `FRESH On-Time %` và `FRESH OTIF %`. Mục tiêu trong 2 tuần là nâng `FRESH On-Time %` từ 66,88% lên ít nhất 75%, đồng thời giữ In-Full không thấp hơn 89%.

### __Ghi chú__

File `03_sc_manager_email.ipynb` sử dụng các file CSV trong thư mục `output`, được tạo từ `02_otif_analysis.ipynb`.

### __Các giả định__

- Em phân tích `shipments` và `trips` riêng vì dataset không cung cấp khóa liên kết trực tiếp giữa shipment và trip.
- KPI OTIF được tính ở cấp độ shipment, không tính ở cấp độ trip.
- `eta_planned` được xem là thời điểm cam kết giao hàng để đánh giá On-Time.
- Dataset không cung cấp SLA hoặc khoảng dung sai giao trễ, nên em định nghĩa On-Time là `ata_actual <= eta_planned`.
- Đơn giao bằng hoặc nhiều hơn số lượng kế hoạch được tính là In-Full. Các trường hợp over-delivery được ghi nhận là vấn đề cần theo dõi riêng, nhưng không bị loại khỏi KPI.
- Các dòng thiếu trường cần thiết để tính OTIF hoặc có trình tự thời gian bất hợp lý (`ata_actual < atd_actual`) được loại khỏi mẫu tính KPI.
- Các giá trị bất thường như `tender_date = 1970-01-01`, VFR âm, thể tích/tải trọng quá lớn được đánh dấu để xác minh, không tự động sửa hoặc xóa nếu chưa có quy tắc nghiệp vụ chính thức.
- Mục tiêu 75% cho `FRESH On-Time %` trong phần đề xuất hành động/widget là mục tiêu ngắn hạn do em đề xuất dựa trên kết quả phân tích, không phải SLA chính thức từ dataset.