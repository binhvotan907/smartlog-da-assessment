## __Phần 4 — Đề xuất 1 widget dashboard__

### __1. Tên widget__

**FRESH On-Time Risk Monitor**

### __2. Câu hỏi widget trả lời__

Trong kỳ hiện tại, nhóm hàng `FRESH` có đang có rủi ro giao trễ không, và rủi ro tập trung ở carrier, kho hoặc khu vực giao nào?

### __3. Visualization__

Widget gồm 3 phần:

1. **KPI card:** hiển thị `FRESH On-Time %` hiện tại.  
   Lý do chọn: KPI card giúp SC Manager nhìn ngay trạng thái hiện tại của nhóm hàng `FRESH` mà không cần đọc bảng chi tiết. Đây là chỉ số chính của widget nên cần được đặt nổi bật nhất.

2. **Line chart:** hiển thị xu hướng `FRESH On-Time %` theo ngày trong 14 ngày gần nhất.  
   Lý do chọn: line chart phù hợp để theo dõi xu hướng theo thời gian, giúp biết On-Time đang cải thiện, đi ngang hay xấu đi. Khoảng 14 ngày đủ ngắn để phản ánh tình hình vận hành gần đây, nhưng đủ dài để tránh kết luận dựa trên biến động của một vài ngày riêng lẻ.

3. **Bar chart / table:** hiển thị top carrier hoặc khu vực có số đơn `FRESH` bị trễ nhiều nhất.  
   Lý do chọn: bar chart/table giúp xác định nhanh điểm cần xử lý, ví dụ carrier hoặc khu vực nào đang đóng góp nhiều nhất vào số đơn trễ. Nếu chỉ nhìn KPI tổng thì SC Manager biết vấn đề đang tồn tại, nhưng chưa biết nên hành động ở đâu.

Metric chính:

- `FRESH On-Time % = Số đơn FRESH giao đúng giờ / Tổng số đơn FRESH đủ điều kiện × 100`
- `Late FRESH shipments = Số đơn FRESH có ata_actual > eta_planned`

### __4. Mockup mô tả bằng chữ__

```text
┌──────────────────────────────────────────────────────────────┐
│ FRESH On-Time Risk Monitor                                   │
│ Cập nhật: hôm nay 08:00                                      │
├──────────────────────────────────────────────────────────────┤
│ KPI chính                                                    │
│ FRESH On-Time: 66.9%     Target: 75.0%     Status: At risk   │
├──────────────────────────────────────────────────────────────┤
│ Xu hướng 14 ngày gần nhất                                    │
│ [Line chart: FRESH On-Time % by date]                        │
├──────────────────────────────────────────────────────────────┤
│ Top điểm cần xử lý                                           │
│ Carrier / Kho / Khu vực        Late shipments    On-Time %   │
│ An Khang Transport             xx                xx%         │
│ WH002                          xx                xx%         │
│ North East - North West        xx                xx%         │
└──────────────────────────────────────────────────────────────┘
```
Target 75% trong mockup là mục tiêu ngắn hạn đề xuất dựa trên phân tích ở phần 3, không phải SLA chính thức từ dataset.

### __5. Refresh frequency__

Widget nên được cập nhật **daily** vào đầu ngày làm việc.

Lý do: `FRESH On-Time %` cần dựa trên dữ liệu giao thực tế (`ata_actual`), nên daily refresh phù hợp để SC Manager nhìn lại hiệu suất ngày hôm trước và ưu tiên xử lý trong ngày hôm nay. Nếu hệ thống Control Tower có dữ liệu gần real-time, widget có thể nâng cấp lên **hourly refresh** để cảnh báo sớm các đơn `FRESH` đang có nguy cơ trễ.

### __6. Edge case__

- Nếu không có đơn `FRESH` trong kỳ lọc, widget hiển thị:  
  **“Không có shipment FRESH trong khoảng thời gian được chọn.”**

- Nếu dữ liệu đang tải, widget hiển thị trạng thái loading:  
  **“Đang tải dữ liệu On-Time…”**

- Nếu lỗi load data, widget hiển thị:  
  **“Không thể tải dữ liệu. Vui lòng thử lại hoặc liên hệ Data/Control Tower team.”**

- Nếu có đơn thiếu `eta_planned` hoặc `ata_actual`, các đơn này không được đưa vào mẫu tính On-Time và widget hiển thị cảnh báo nhỏ:  
  **“Một số đơn bị loại khỏi KPI do thiếu thời gian giao dự kiến hoặc thời gian giao thực tế.”**

- Nếu có đơn có `ata_actual < atd_actual`, các đơn này cũng không được đưa vào mẫu tính KPI vì không hợp lý về trình tự vận hành.

### __7. Lý do chọn widget này__

Em chọn widget `FRESH On-Time Risk Monitor` vì phân tích ở phần trước cho thấy `FRESH` là nhóm hàng có OTIF thấp nhất, chỉ đạt 59,93%. Khi tách OTIF thành hai thành phần, vấn đề chính của `FRESH` nằm ở On-Time chỉ đạt 66,88%, trong khi In-Full vẫn đạt 89,56%. Điều này cho thấy ưu tiên vận hành không phải là giao đủ hàng, mà là giảm giao trễ cho nhóm `FRESH`.

Widget này hữu ích hơn một KPI card OTIF tổng vì OTIF tổng chỉ cho biết hiệu suất chung, nhưng không chỉ ra điểm cần xử lý. Với thiết kế gồm KPI card, line chart và bar chart/table, SC Manager có thể nhìn nhanh tình trạng hiện tại, xu hướng gần đây và nơi rủi ro đang tập trung. Đây là thông tin có thể chuyển thành hành động cụ thể cho team Transport, Warehouse và Carrier Management.