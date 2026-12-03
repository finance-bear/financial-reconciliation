# Đối soát và lưu trữ dữ liệu

Trình bày quá trình chia dữ liệu, đối soát tài chính bằng Python và lưu trữ kết quả trên Google BigQuery. Nội dung tập trung vào logic phân loại sai lệch, cách tổ chức dữ liệu đầu ra và khả năng xử lý định kỳ, phục vụ hai nhu cầu: kiểm tra ngoại lệ của Finance và phân tích kết quả trên Power BI.

## 1. Data Split

ReconRiver Synthetic là bộ dữ liệu giả lập về hoạt động thanh toán, bao gồm ba nguồn dữ liệu có cấp độ khác nhau:

| Nguồn dữ liệu | Số dòng ban đầu | Cấp độ dữ liệu |
|---|---:|---|
| `internal_transactions.csv` | 10.000 | Đơn hàng ghi nhận nội bộ |
| `processor_transactions.csv` | 10.200 | Giao dịch thu tiền (CAPTURE) hoặc hoàn tiền (REFUND) |
| `bank_settlements.csv` | 1.499 | Bản ghi quyết toán tại ngân hàng |

Trong thực tế, Finance cần thực hiện đối soát nhiều lần khi có dữ liệu mới, đồng thời theo dõi kết quả tích lũy qua các kỳ. Vì vậy, thay vì xử lý toàn bộ bộ dữ liệu trong một lần, dữ liệu được chia thành **04 kỳ đối soát tuần (2026-01-W1 đến 2026-01-W4)** để mô phỏng nhu cầu này.

Mỗi kỳ được lưu trong một thư mục riêng trên Google Drive, bao gồm ba file giao dịch và file `expected_reconciliation.csv` tương ứng. Expected chỉ được sử dụng để kiểm chứng kết quả phân loại trên bộ dữ liệu giả lập, không tham gia vào quá trình đối soát định kỳ.

Việc chia dữ liệu và đối soát được thực hiện trên các notebook riêng, vì chia dữ liệu là thao tác phục vụ mô phỏng ban đầu, trong khi đối soát là công việc cần lặp lại mỗi kỳ.

<br>

## 2. Data Reconciliation

### 2.1. Kiểm tra và chuẩn hóa dữ liệu

Do là bộ dữ liệu giả lập, dữ liệu có chất lượng tương đối tốt. Tuy nhiên, thông tin sai lệch giữa ba nguồn là đối tượng cần phát hiện trong quá trình đối soát, không phải những giá trị cần loại bỏ trong quá trình làm sạch.

Việc kiểm tra đầu vào tập trung vào sự đầy đủ của các trường bắt buộc, bản ghi trùng lặp và tính hợp lệ của kiểu dữ liệu. Các trường thời gian được thống nhất về múi giờ UTC, các trường văn bản được chuyển sang `string`, còn số tiền được chuẩn hóa đến hai chữ số thập phân. Notebook dừng nếu dữ liệu không đáp ứng các điều kiện kiểm tra đầu vào.

### 2.2. Xác định cấp độ và quy tắc đối soát

Một đơn hàng có thể phát sinh nhiều giao dịch tại Processor, trong khi một đợt quyết toán tại Bank có thể bao gồm giao dịch của nhiều đơn hàng. Vì vậy, quá trình đối soát được chia thành **hai cấp độ độc lập**:

| Cấp độ | Nguồn đối chiếu | Khóa liên kết |
|---|---|---|
| Order Reconciliation | Internal – Processor | `merchant_order_id` |
| Settlement Reconciliation | Processor – Bank | `settlement_batch_id` |

Các trường hợp phân loại được xác định dựa trên những tình huống và quy tắc được mô tả trong `scenario_manifest.json` cùng các nhãn tham chiếu của bộ dữ liệu. Đây không phải chính sách chung áp dụng cho mọi doanh nghiệp hoặc đơn vị thanh toán.

| Quy tắc | Chính sách áp dụng trong project |
|---|---|
| Phí xử lý | 2,9% số tiền giao dịch + 0,30 đơn vị tiền tệ; làm tròn HALF_UP đến hai chữ số thập phân |
| Số tiền thực nhận | Net amount = Gross amount − Fee amount |
| Hoàn tiền | Phân biệt hoàn tiền toàn phần và một phần dựa trên số tiền đơn hàng |
| Thời hạn quyết toán | Tối đa 3 ngày lịch UTC kể từ giao dịch cuối cùng trong batch |

### 2.3. Order Reconciliation — Internal và Processor

Mục đích của đối soát cấp đơn hàng là xác định giao dịch thanh toán ghi nhận nội bộ có khớp với giao dịch tại Processor hay không, bao gồm cả các trường hợp hoàn tiền.

**Đối với giao dịch thu tiền (CAPTURE)**, hai nguồn được liên kết bằng `FULL OUTER JOIN` theo `merchant_order_id`. Khác với `INNER JOIN`, cách liên kết này giữ lại cả các đơn hàng chỉ xuất hiện ở một nguồn, giúp phát hiện giao dịch bị thiếu. Số lần thu tiền cũng được kiểm tra để nhận diện trường hợp một đơn hàng có nhiều giao dịch CAPTURE.

Việc đối chiếu tiền tệ, số tiền và phí xử lý được thực hiện theo thứ tự ưu tiên. Chẳng hạn, chênh lệch số tiền chỉ có ý nghĩa khi hai nguồn sử dụng cùng loại tiền tệ và xác định được đúng một giao dịch thu tiền. Phí xử lý được kiểm tra sau khi số tiền khớp. Công thức số tiền thực nhận cũng được kiểm tra trên dữ liệu Processor.

**Đối với giao dịch hoàn tiền (REFUND)**, số tiền hoàn lại được đối chiếu với thông tin đơn hàng tại Internal, sau khi quy đổi giá trị hoàn tiền âm về số dương. Việc phân biệt hoàn tiền toàn phần và một phần giúp tránh xem các trường hợp hoàn tiền hợp lệ là sai lệch cần Finance xử lý.

*Mỗi đơn hàng được gán một trạng thái theo thứ tự ưu tiên sau:*

| Trạng thái | Ý nghĩa |
|---|---|
| `MISSING_PROCESSOR` | Thiếu giao dịch thu tiền tại Processor |
| `MISSING_INTERNAL` | Thiếu đơn hàng tương ứng tại Internal |
| `AMBIGUOUS_MATCH` | Có nhiều giao dịch thu tiền cho cùng một đơn hàng |
| `CURRENCY_MISMATCH` | Không khớp loại tiền tệ |
| `AMOUNT_MISMATCH` | Không khớp số tiền giao dịch |
| `FEE_MISMATCH` | Phí xử lý không khớp chính sách |
| `REFUND_MISMATCH` | Hoàn tiền không hợp lệ hoặc thiếu bản ghi tương ứng |
| `REFUND_MATCHED` | Hoàn tiền toàn phần hợp lệ |
| `PARTIAL_REFUND` | Hoàn tiền một phần hợp lệ |
| `MATCHED` | Không phát hiện sai lệch |

### 2.4. Settlement Reconciliation — Processor và Bank

Dữ liệu Processor được ghi nhận theo từng giao dịch, trong khi Bank ghi nhận số tiền theo đợt quyết toán. Do đó, không thể đối chiếu trực tiếp số tiền của từng giao dịch với số tiền Bank ghi nhận.

Các giao dịch Processor được tổng hợp theo `settlement_batch_id` và `currency`, bao gồm cả CAPTURE và REFUND. Dấu của số tiền được giữ nguyên để phản ánh ảnh hưởng của hoàn tiền đến tổng tiền thực nhận. Sau khi kiểm tra mỗi batch chỉ chứa một loại tiền tệ, kết quả tổng hợp được liên kết với Bank bằng `FULL OUTER JOIN` theo mã batch.

Ngoài việc kiểm tra sự tồn tại của bản ghi tương ứng, kết quả đối soát còn dựa trên loại tiền tệ, chênh lệch giữa `credited_amount` và tổng `net_amount`, cùng số ngày từ giao dịch cuối cùng đến ngày Bank ghi nhận. Một batch có số tiền khớp vẫn có thể là ngoại lệ nếu quyết toán trễ hạn.

| Trạng thái (theo thứ tự ưu tiên) | Ý nghĩa |
|---|---|
| `MISSING_BANK_SETTLEMENT` | Thiếu bản ghi quyết toán tại Bank |
| `MISSING_PROCESSOR` | Thiếu batch tương ứng tại Processor |
| `CURRENCY_MISMATCH` | Không khớp loại tiền tệ |
| `AMOUNT_MISMATCH` | Không khớp số tiền quyết toán |
| `LATE_SETTLEMENT` | Quyết toán sau 3 ngày lịch |
| `MATCHED` | Khớp loại tiền tệ, số tiền và không trễ hạn |

<br>

## 3. Data Output & Storage

### 3.1. Tổ chức dữ liệu đầu ra

Kết quả đối soát được giữ trong hai bảng riêng do khác cấp độ dữ liệu. Việc gộp chung có thể làm lặp lại số tiền quyết toán trên nhiều đơn hàng và dẫn đến tính toán sai khi xây dựng báo cáo.

| Bảng kết quả | Cấp độ dữ liệu | Thông tin chính |
|---|---|---|
| `order_output` | Một dòng mỗi đơn hàng trong kỳ | Trạng thái, phương thức thanh toán, loại tiền tệ, số tiền hai nguồn, số lần thu tiền, chênh lệch tiền/phí và hoàn tiền |
| `settlement_output` | Một dòng mỗi batch trong kỳ | Trạng thái, số giao dịch, loại tiền tệ, tổng tiền thực nhận, tiền Bank ghi nhận, chênh lệch và số ngày quyết toán |

Cả hai bảng được bổ sung `reconciliation_period` để hỗ trợ phân tích theo kỳ và tích lũy. Tính duy nhất của mã định danh, số lượng bản ghi và sự đầy đủ của trạng thái đối soát được kiểm tra trước khi xuất dữ liệu.

Các giá trị thiếu có ý nghĩa nghiệp vụ được giữ nguyên, ví dụ thiếu bản ghi tại Bank hoặc không đủ điều kiện tính chênh lệch. Riêng số tiền hoàn lại được gán 0 khi không có giá trị hoàn tiền trong bảng tổng hợp.

### 3.2. Báo cáo Excel cho Finance

Finance chủ yếu cần kiểm tra và xử lý các giao dịch có sai lệch, thay vì xem toàn bộ kết quả đối soát. Vì vậy, mỗi kỳ có một file Excel gồm hai sheet `Order Exceptions` và `Settlement Exceptions`, chỉ chứa các ngoại lệ. Những đơn hàng hoàn tiền hợp lệ không được đưa vào danh sách này.

Ngoài thông tin giao dịch và sai lệch từ Python, file Excel bổ sung các trường theo dõi quá trình xử lý:

| Trường | Mục đích |
|---|---|
| `resolution_status` | Theo dõi trạng thái PENDING, IN_PROGRESS hoặc RESOLVED |
| `assigned_to` | Người phụ trách |
| `root_cause` | Nguyên nhân sai lệch |
| `resolution_note` | Ghi chú và kết quả xử lý |
| `resolved_at` | Thời điểm hoàn thành |

File được định dạng bằng Openpyxl, có bộ lọc, tiêu đề cố định và dropdown trạng thái. Báo cáo đã tồn tại không bị ghi đè nhằm tránh mất thông tin Finance cập nhật thủ công.

### 3.3. Lưu trữ trên Google BigQuery

Khác với báo cáo Excel chỉ chứa ngoại lệ của một kỳ, dữ liệu phục vụ Power BI cần bao gồm **toàn bộ kết quả đối soát qua nhiều kỳ**, kể cả các giao dịch khớp, để tính tỷ lệ sai lệch và theo dõi biến động theo thời gian.

Google BigQuery được sử dụng làm nơi lưu trữ tập trung. Logic đối soát vẫn được thực hiện bằng Python, không lặp lại bằng SQL. Dataset `reconciliation` gồm ba bảng:

| Bảng | Cấp độ dữ liệu | Vai trò |
|---|---|---|
| `order_results` | Đơn hàng trong kỳ | Lưu kết quả đối soát đơn hàng |
| `settlement_results` | Batch trong kỳ | Lưu kết quả đối soát quyết toán |
| `reconciliation_log` | Kỳ đối soát thành công | Lưu lịch sử xử lý, thời điểm chạy và số lượng bản ghi |

Schema được khai báo trong notebook để thống nhất kiểu dữ liệu giữa các kỳ. Các trường tiền được lưu dưới dạng `NUMERIC` với giá trị Decimal làm tròn hai chữ số thập phân; số lượng và số ngày sử dụng `INT64`, thời gian sử dụng `TIMESTAMP`.

**Quyết định xử lý chính: Lưu trữ bổ sung thay vì ghi đè**

Mỗi lần chạy, notebook đối chiếu các thư mục dữ liệu trên Google Drive với những kỳ đã ghi nhận `SUCCESS` trong `reconciliation_log`, sau đó chọn kỳ chưa xử lý đầu tiên. Nếu không có kỳ mới, chương trình dừng.

Kết quả của kỳ mới được bổ sung bằng `WRITE_APPEND` sau khi kiểm tra kỳ đó chưa tồn tại trong các bảng lưu trữ. Log chỉ ghi nhận `SUCCESS` khi cả hai bảng kết quả đã được upload thành công. Cách tổ chức này cho phép duy trì lịch sử đối soát mà không cần nhập lại dữ liệu các tuần trước.

<br>

## 4. Data Validation

### 4.1. Kiểm thử khả năng lưu trữ định kỳ

Notebook đối soát đã được chạy lần lượt trên bốn kỳ dữ liệu. Kết quả kiểm tra số lượng bản ghi bằng SQL trực tiếp trên BigQuery:

| Kỳ đối soát | Đơn hàng | Đợt quyết toán |
|---|---:|---:|
| 2026-01-W1 | 2.281 | 351 |
| 2026-01-W2 | 2.261 | 347 |
| 2026-01-W3 | 2.258 | 341 |
| 2026-01-W4 | 3.220 | 480 |
| **Tổng cộng** | **10.020** | **1.519** |

Bảng log ghi nhận đủ bốn kỳ. Khi chạy lại notebook sau W4 mà không bổ sung dữ liệu, chương trình trả về thông báo `Không có kỳ đối soát mới`. Tổng số bản ghi lưu trữ khớp với số lượng kỳ vọng, không có dấu hiệu tăng số lượng do xử lý lại.

### 4.2. Kiểm chứng độ chính xác của kết quả phân loại

Việc kiểm chứng được tách thành notebook riêng để không phụ thuộc vào quá trình chạy đối soát định kỳ. Thay vì tính toán lại trạng thái từ dữ liệu giao dịch, notebook đọc trực tiếp kết quả đã lưu trên BigQuery và đối chiếu với các file `expected_reconciliation.csv` của bốn kỳ.

Hai tập kết quả được liên kết bằng `FULL OUTER JOIN` theo kỳ đối soát, cấp độ đối soát và mã định danh (`reconciliation_period`, `result_scope`, `work_key`). Các khóa được kiểm tra tính duy nhất và sự đầy đủ trước khi liên kết. Cách kiểm chứng này tính cả trường hợp thiếu bản ghi, thừa bản ghi hoặc sai nhãn là không chính xác, thay vì chỉ đánh giá những bản ghi xuất hiện ở cả hai nguồn.

Độ chính xác được tính bằng số bản ghi có nhãn khớp chia cho tổng số bản ghi sau liên kết. Tỷ lệ tổng hợp được tính từ tổng số bản ghi, không lấy trung bình tỷ lệ của từng tuần.

| Cấp độ | Tổng số | Phân loại đúng | Phân loại sai | Accuracy |
|---|---:|---:|---:|---:|
| ORDER | 10.020 | 10.020 | 0 | 100% |
| SETTLEMENT | 1.519 | 1.519 | 0 | 100% |

Kết quả xác nhận **100% nhãn phân loại đã lưu trên BigQuery khớp với nhãn tham chiếu của bộ dữ liệu giả lập**. Đây là kiểm chứng logic phân loại theo các tình huống đã định nghĩa, không phải đánh giá độc lập trên dữ liệu thực tế hay kiểm chứng toàn bộ các trường số tiền.

<br>

## 5. Giả định và giới hạn

- Các kỳ được đối soát độc lập, chưa xử lý ngoại lệ chuyển tiếp giữa các kỳ. Mỗi batch chỉ chứa một loại tiền tệ; logic hoàn tiền giả định tối đa một bản ghi REFUND cho mỗi đơn hàng được đối chiếu. Tập đơn hàng được xây dựng từ Internal và CAPTURE.
- BigQuery lưu kết quả tại thời điểm đối soát; các cập nhật xử lý thủ công trong Excel chưa được đồng bộ ngược vào BigQuery.
- Khi upload thất bại giữa chừng, notebook dừng và thông báo lỗi nhưng chưa tự động hoàn tác dữ liệu đã lưu. Cần kiểm tra dữ liệu và báo cáo của kỳ đó trước khi chạy lại.
- Quy trình được kích hoạt bằng cách chạy notebook trên Google Colab, chưa thiết lập lịch chạy tự động. Dataset BigQuery cần được tạo trước khi chạy lần đầu.

<br>

## Python Notebooks

| Notebook | Mục đích |
|---|---|
| `data_preparation.ipynb` | Chia dữ liệu gốc thành các kỳ đối soát tuần |
| `reconciliation.ipynb` | Đối soát định kỳ, xuất Excel và lưu trữ kết quả trên BigQuery |
| `reconciliation_validation.ipynb` | Kiểm chứng nhãn phân loại đã lưu với Expected |
