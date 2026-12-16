# THEO DÕI KẾT QUẢ ĐỐI SOÁT TRÊN POWER BI

Power BI được sử dụng để theo dõi kết quả đối soát được lưu trữ trên
Google BigQuery. Hệ thống gồm 03 dashboard, phục vụ hai nhu cầu: theo
dõi xu hướng kết quả qua nhiều kỳ và kiểm tra chi tiết kết quả của từng
tuần đối soát.

## I. DASHBOARD

### 1.1. Overall Trend -- Theo dõi xu hướng đối soát

Dashboard `Overall Trend` tổng hợp kết quả đối soát ở hai cấp độ Order
và Settlement qua các kỳ. Các chỉ số về khối lượng, số lượng và tỷ lệ
ngoại lệ được kết hợp với xu hướng theo thời gian và cơ cấu ngoại lệ
theo từng nhóm.

Dashboard này chủ yếu phục vụ việc xem xét dữ liệu tích lũy sau nhiều
kỳ, chẳng hạn khi Finance cần rà soát kết quả theo quý hoặc tổng kết
cuối năm. Qua đó, Finance có thể theo dõi biến động của tỷ lệ ngoại lệ,
nhận diện những nhóm vấn đề xuất hiện thường xuyên và đánh giá tình hình
đối soát trong một giai đoạn dài hơn.

### 1.2. Weekly Orders Analysis -- Theo dõi ngoại lệ đơn hàng

Dashboard `Weekly Orders Analysis` tập trung vào kết quả đối soát ở cấp
độ đơn hàng giữa Internal và Payment Processor. Các ngoại lệ được phân
loại theo ngày trong tuần, khoảng giá trị đơn hàng, Payment Method và
Currency.

Finance sử dụng dashboard này trong quá trình kiểm tra kết quả của từng
tuần, nhằm xác định nhóm giao dịch có nhiều sai lệch và ưu tiên phạm vi
cần rà soát. Khi cần xem lại một tuần đã qua, dữ liệu của kỳ đó vẫn có
thể được truy xuất để đối chiếu với file `Order Exceptions` và kết quả
xử lý đã được Finance cập nhật riêng.

### 1.3. Weekly Settlements Analysis -- Theo dõi ngoại lệ quyết toán

Dashboard `Weekly Settlements Analysis` theo dõi kết quả đối soát ở cấp
độ settlement batch giữa Payment Processor và Bank. Nội dung tập trung
vào các batch có ngoại lệ, outstanding amount, cơ cấu sai lệch và tình
trạng quyết toán đúng hạn, trễ hạn hoặc chưa được quyết toán.

Dashboard hỗ trợ Finance xác định các batch cần theo dõi hoặc follow-up,
đặc biệt là những trường hợp `Late`, `Not Settled`, thiếu bản ghi tại
Bank hoặc có chênh lệch về số tiền và tiền tệ. Khi cần kiểm tra lại một
kỳ trước đó, Finance có thể xem dữ liệu batch trên dashboard và đối
chiếu với file `Settlement Exceptions` đã được cập nhật riêng.

## II. DỮ LIỆU THEO DÕI

Hai dashboard Weekly được sử dụng để theo dõi kết quả của từng kỳ đối
soát và có thể truy xuất lại các tuần trước khi cần. Dữ liệu hiển thị
trên Power BI được lấy qua Power Query từ nguồn kết quả đối soát, độc
lập với các thông tin Finance cập nhật trong file Excel theo dõi xử lý.

Vì vậy, việc cập nhật trạng thái, nguyên nhân và ghi chú xử lý trong các
file Excel không làm thay đổi dữ liệu kết quả đối soát được sử dụng trên
dashboard. Cách tách biệt này giúp Finance vừa theo dõi được kết quả ban
đầu của từng kỳ, vừa duy trì thông tin xử lý ngoại lệ riêng.

Xem thêm: [Đối soát và lưu trữ dữ liệu](reconciliation.md).
