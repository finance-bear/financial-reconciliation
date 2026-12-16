# II. THEO DÕI KẾT QUẢ ĐỐI SOÁT TRÊN POWER BI

Power BI được sử dụng để theo dõi kết quả đối soát được lưu trữ trên Google BigQuery. Hệ thống gồm 03 dashboard, phục vụ hai nhu cầu chính là theo dõi xu hướng kết quả qua nhiều kỳ và kiểm tra chi tiết kết quả của từng tuần đối soát.

<br>

## 2.1 NGUỒN DỮ LIỆU VÀ PHẠM VI

Power BI sử dụng kết quả đối soát được lưu trữ trên Google BigQuery, gồm hai bảng order_results và settlement_results, tương ứng với cấp độ đơn hàng và đợt quyết toán.

Khác với file Excel chỉ chứa các trường hợp ngoại lệ của từng kỳ, dữ liệu trên BigQuery bao gồm toàn bộ kết quả đối soát, kể cả các bản ghi khớp. Điều này cho phép dashboard tính toán tỷ lệ ngoại lệ trên tổng số đơn hàng hoặc settlement batches và theo dõi biến động qua nhiều kỳ.

Dashboard phục vụ mục đích theo dõi và xác định phạm vi cần kiểm tra. Việc ghi nhận nguyên nhân và trạng thái xử lý từng ngoại lệ vẫn được thực hiện trong các file Excel của Finance; các cập nhật này hiện chưa được đồng bộ ngược vào BigQuery.

Xem thêm: [Đối soát và lưu trữ dữ liệu](reconciliation.md).

<br>

## 2.2 DASHBOARDS DESIGN

### 2.2.1 Overall Trend 

Dashboard Overall Trend tổng hợp kết quả đối soát ở hai cấp độ Order và Settlement tích luỹ qua các kỳ. Các chỉ số về số lượng và tỷ lệ ngoại lệ được kết hợp với xu hướng theo thời gian và cơ cấu ngoại lệ theo từng nhóm.

Dashboard này chủ yếu phục vụ việc xem xét dữ liệu tích lũy sau nhiều kỳ, chẳng hạn khi team Finance cần rà soát kết quả theo quý hoặc tổng kết cuối năm. Qua đó, team Finance có thể theo dõi biến động và nhận diện những nhóm vấn đề xuất hiện thường xuyên và đánh giá tình hình đối soát trong một giai đoạn dài hơn.

### 2.2.2 Weekly Orders Analysis

Dashboard Weekly Orders Analysis tập trung vào kết quả đối soát ở cấp độ đơn hàng giữa Internal và Payment Processor. Các ngoại lệ được phân loại theo ngày trong tuần, khoảng giá trị đơn hàng, Payment Method và Currency.

Finance sử dụng dashboard này trong quá trình kiểm tra kết quả của từng tuần, nhằm xác định nhóm giao dịch có nhiều sai lệch và ưu tiên phạm vi cần rà soát. Khi cần xem lại một tuần đã qua, dữ liệu của kỳ đó vẫn có thể được truy xuất để đối chiếu với file Order Exceptions và kết quả xử lý đã được Finance cập nhật riêng.

### 2.2.3 Weekly Settlements Analysis 

Dashboard Weekly Settlements Analysis theo dõi kết quả đối soát ở cấp độ đợt quyết toán giữa Payment Processor và Bank. Nội dung tập trung vào các batch có ngoại lệ, outstanding amount, cơ cấu sai lệch và tình trạng quyết toán đúng hạn, trễ hạn hoặc chưa được quyết toán.

Dashboard hỗ trợ Finance xác định các batch cần theo dõi hoặc follow-up, đặc biệt là những trường hợp Trễ hạn hoặc Chưa quyết toán, thiếu bản ghi tại Bank hoặc có chênh lệch về số tiền và tiền tệ. Khi cần kiểm tra lại một kỳ trước đó, Finance có thể xem dữ liệu batch trên dashboard và đối chiếu với sheet Excel Settlement Exceptions đã được cập nhật riêng.


