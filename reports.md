# REPORTS

Project sử dụng hai hình thức báo cáo để phục vụ việc theo dõi và xử lý
kết quả reconciliation theo tuần. File Excel được export sau mỗi kỳ
reconciliation, tập trung vào các trường hợp ngoại lệ để team Finance
theo dõi và cập nhật quá trình xử lý. Trong khi đó, Power BI khai thác
toàn bộ kết quả đối soát được lưu trữ trên Google BigQuery, cung cấp góc
nhìn theo từng tuần và xu hướng tích lũy qua nhiều kỳ.

Hai hình thức báo cáo có vai trò bổ trợ cho nhau: Excel phục vụ việc
theo dõi và xử lý từng exception, còn Power BI hỗ trợ theo dõi tình hình
reconciliation ở cấp độ tổng thể.

## I. THEO DÕI VÀ XỬ LÝ NGOẠI LỆ TRÊN EXCEL

Sau mỗi kỳ reconciliation, một file Excel được export riêng theo tuần,
ví dụ `Reconciliation_2026-01-W3.xlsx`. File chỉ bao gồm các trường hợp
ngoại lệ và được sử dụng bởi team Finance để theo dõi, phân công và cập
nhật kết quả xử lý.

Mỗi file gồm hai sheets tương ứng với hai cấp độ đối soát:

  -----------------------------------------------------------------------
  Sheet                               Nội dung
  ----------------------------------- -----------------------------------
  `Order Exceptions`                  Các ngoại lệ phát sinh ở cấp độ đơn
                                      hàng giữa Internal và Payment
                                      Processor.

  `Settlement Exceptions`             Các ngoại lệ phát sinh ở cấp độ
                                      settlement batch giữa Payment
                                      Processor và Bank.
  -----------------------------------------------------------------------

Bên cạnh thông tin giao dịch hoặc batch phục vụ việc kiểm tra, cả hai
sheets đều có các trường để Finance cập nhật quá trình xử lý, gồm
`resolution_status`, `assigned_to`, `root_cause`, `resolution_note` và
`resolved_at`. Trạng thái xử lý được theo dõi qua ba giá trị `PENDING`,
`IN_PROGRESS` và `RESOLVED`.

Việc lưu riêng file theo từng tuần giúp Finance tiếp tục cập nhật các
trường hợp còn tồn đọng và tra cứu lại kết quả xử lý của những kỳ trước
khi cần.

## II. THEO DÕI KẾT QUẢ ĐỐI SOÁT TRÊN POWER BI

Power BI được sử dụng để theo dõi kết quả đối soát được lưu trữ trên
Google BigQuery. Hệ thống gồm 03 dashboard, phục vụ hai nhu cầu chính là
theo dõi xu hướng kết quả qua nhiều kỳ và kiểm tra chi tiết kết quả của
từng tuần đối soát.

### 2.1. NGUỒN DỮ LIỆU VÀ PHẠM VI

Power BI sử dụng kết quả đối soát được lưu trữ trên Google BigQuery, gồm
hai bảng `order_results` và `settlement_results`, tương ứng với cấp độ
đơn hàng và đợt quyết toán.

Khác với file Excel chỉ chứa các trường hợp ngoại lệ của từng kỳ, dữ
liệu trên BigQuery bao gồm toàn bộ kết quả đối soát, kể cả các bản ghi
khớp. Điều này cho phép dashboard tính toán tỷ lệ ngoại lệ trên tổng số
đơn hàng hoặc settlement batches và theo dõi biến động qua nhiều kỳ.

Dashboard phục vụ mục đích theo dõi và xác định phạm vi cần kiểm tra.
Việc ghi nhận nguyên nhân và trạng thái xử lý từng ngoại lệ vẫn được
thực hiện trong các file Excel của Finance; các cập nhật này hiện chưa
được đồng bộ ngược vào BigQuery và không làm thay đổi dữ liệu hiển thị
trên Power BI.

Xem thêm: [Đối soát và lưu trữ dữ liệu](reconciliation.md).

### 2.2. DASHBOARDS DESIGN

#### 2.2.1. Overall Trend

Dashboard `Overall Trend` tổng hợp kết quả đối soát ở hai cấp độ Order
và Settlement tích lũy qua các kỳ. Các chỉ số về số lượng và tỷ lệ ngoại
lệ được kết hợp với xu hướng theo thời gian và cơ cấu ngoại lệ theo từng
nhóm.

Dashboard này chủ yếu phục vụ việc xem xét dữ liệu tích lũy sau nhiều
kỳ, chẳng hạn khi team Finance cần rà soát kết quả theo quý hoặc tổng
kết cuối năm. Qua đó, team Finance có thể theo dõi biến động, nhận diện
những nhóm vấn đề xuất hiện thường xuyên và đánh giá tình hình đối soát
trong một giai đoạn dài hơn.

#### 2.2.2. Weekly Orders Analysis

Dashboard `Weekly Orders Analysis` tập trung vào kết quả đối soát ở cấp
độ đơn hàng giữa Internal và Payment Processor. Các ngoại lệ được phân
loại theo ngày trong tuần, khoảng giá trị đơn hàng, Payment Method và
Currency.

Finance sử dụng dashboard này trong quá trình kiểm tra kết quả của từng
tuần, nhằm xác định nhóm giao dịch có nhiều sai lệch và ưu tiên phạm vi
cần rà soát. Khi cần xem lại một tuần đã qua, dữ liệu của kỳ đó vẫn có
thể được truy xuất để đối chiếu với file `Order Exceptions` và kết quả
xử lý đã được Finance cập nhật riêng.

#### 2.2.3. Weekly Settlements Analysis

Dashboard `Weekly Settlements Analysis` theo dõi kết quả đối soát ở cấp
độ đợt quyết toán giữa Payment Processor và Bank. Nội dung tập trung vào
các batch có ngoại lệ, outstanding amount, cơ cấu sai lệch và tình trạng
quyết toán đúng hạn, trễ hạn hoặc chưa được quyết toán.

Dashboard hỗ trợ Finance xác định các batch cần theo dõi hoặc follow-up,
đặc biệt là những trường hợp trễ hạn hoặc chưa quyết toán, thiếu bản ghi
tại Bank hoặc có chênh lệch về số tiền và tiền tệ. Khi cần kiểm tra lại
một kỳ trước đó, Finance có thể xem dữ liệu batch trên dashboard và đối
chiếu với sheet `Settlement Exceptions` đã được cập nhật riêng.
