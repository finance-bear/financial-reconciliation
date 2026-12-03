# DATA PROCESSING & STORAGE

Xây dựng quy trình đối soát tài chính định kỳ bằng Python giữa ba nguồn dữ liệu: Internal, Payment Processor và Bank. Kết quả được sử dụng cho hai mục đích:

- Cung cấp danh sách ngoại lệ dưới dạng Excel để Finance kiểm tra và xử lý.
- Lưu trữ toàn bộ kết quả đối soát vào Google BigQuery để xây dựng báo cáo theo tuần và báo cáo tích lũy trên Power BI.

Quy trình được chia thành ba notebook Python với mục đích riêng biệt:

| Notebook | Mục đích |
|---|---|
| `data_preparation.ipynb` | Chia dữ liệu gốc thành các kỳ đối soát tuần |
| `reconciliation.ipynb` | Đối soát định kỳ, xuất Excel và lưu kết quả vào BigQuery |
| `reconciliation_validation.ipynb` | Kiểm chứng kết quả phân loại đã lưu trên BigQuery với nhãn Expected |

## 1. Data Split

Dữ liệu được lấy từ bộ dữ liệu giả lập ReconRiver Synthetic. Notebook chia dữ liệu gốc thành bốn kỳ đối soát (2026-01-W1 đến 2026-01-W4) để mô phỏng việc tiếp nhận dữ liệu mới mỗi tuần, thay vì xử lý toàn bộ dữ liệu trong một lần. Các file được tổ chức theo kỳ trên Google Drive.

| File | Nội dung | Cấp độ dữ liệu |
|---|---|---|
| `internal_transactions.csv` | Thông tin đơn hàng và thanh toán ghi nhận nội bộ | Đơn hàng |
| `processor_transactions.csv` | Giao dịch thu tiền (CAPTURE), hoàn tiền (REFUND), phí xử lý và thông tin quyết toán | Giao dịch |
| `bank_settlements.csv` | Số tiền và thời điểm quyết toán ghi nhận tại ngân hàng | Bản ghi quyết toán |

Mỗi thư mục tương ứng với một kỳ đối soát, ví dụ:

```text
Finance_Reconciliation/
├── data/
│   ├── 2026-01-W1/
│   │   ├── internal_transactions.csv
│   │   ├── processor_transactions.csv
│   │   ├── bank_settlements.csv
│   │   └── expected_reconciliation.csv
│   ├── 2026-01-W2/
│   ├── 2026-01-W3/
│   └── 2026-01-W4/
└── finance_reports/
```

File `expected_reconciliation.csv` cũng được chia theo kỳ tương ứng để phục vụ kiểm chứng. File này chỉ dùng để kiểm chứng logic trên dữ liệu giả lập, không phải dữ liệu đầu vào bắt buộc của notebook đối soát định kỳ.

## 2. Data Reconciliation

### 2.1. Nhận diện kỳ đối soát

Python kết nối Google Drive và BigQuery, sau đó:

1. Lấy danh sách các thư mục kỳ đối soát trên Google Drive.
2. Truy vấn bảng `reconciliation_log` để xác định các kỳ đã xử lý thành công (`SUCCESS`).
3. Chọn kỳ chưa xử lý đầu tiên theo thứ tự tên thư mục và đọc ba file CSV tương ứng.
4. Dừng chương trình nếu không có kỳ mới.

Mỗi lần chạy xử lý một kỳ đối soát; không xử lý lại các kỳ đã hoàn thành.

### 2.2. Kiểm tra và chuẩn hóa

- Kiểm tra bảng rỗng, bản ghi trùng lặp hoàn toàn, giá trị thiếu và các cột bắt buộc.
- Chuyển các trường thời gian sang `datetime` với múi giờ UTC; chuyển các cột văn bản sang `string`.
- Chuyển các trường số tiền sang dạng số và làm tròn đến hai chữ số thập phân.
- Dừng chương trình nếu dữ liệu đầu vào không đạt các điều kiện kiểm tra.

### 2.3. Logic đối soát

Các trường hợp đối soát được xác định dựa trên quy tắc nghiệp vụ trong `scenario_manifest.json` và các nhãn kỳ vọng của bộ dữ liệu gốc.

| Quy tắc | Điều kiện |
|---|---|
| Phí xử lý | 2,9% số tiền giao dịch + 0,30 đơn vị tiền tệ; làm tròn HALF_UP đến hai chữ số thập phân |
| Số tiền thực nhận | Net amount = Gross amount − Fee amount |
| Hoàn tiền toàn phần | Số tiền hoàn lại bằng số tiền đơn hàng |
| Hoàn tiền một phần | Số tiền hoàn lại lớn hơn 0 và nhỏ hơn số tiền đơn hàng |
| Thời hạn quyết toán | Tối đa 3 ngày lịch kể từ giao dịch cuối cùng trong đợt quyết toán |

#### 2.3.1. Đối soát Internal – Processor

**Mục đích:** Kiểm tra giao dịch thanh toán ghi nhận nội bộ có khớp với giao dịch thực tế tại Processor hay không.

**Giao dịch thu tiền (CAPTURE):**

- Sử dụng `FULL OUTER JOIN` (Pandas `merge(how="outer")`) theo `merchant_order_id` để giữ lại các đơn hàng không có bản ghi tương ứng ở một trong hai nguồn.
- Đếm số lần thu tiền trên mỗi đơn hàng để phát hiện giao dịch bị thiếu hoặc nghi vấn thu tiền trùng.
- Kiểm tra loại tiền tệ, số tiền giao dịch và phí xử lý theo thứ tự. Chỉ đối chiếu số tiền khi mã đơn hàng, loại tiền tệ khớp và có đúng một lần thu tiền; chỉ đối chiếu phí khi số tiền cũng khớp.
- Kiểm tra công thức số tiền thực nhận trên toàn bộ giao dịch Processor; dừng chương trình nếu phát hiện sai lệch.

**Giao dịch hoàn tiền (REFUND):**

- Liên kết các đơn hàng có trạng thái hoàn tiền trong Internal với giao dịch REFUND trong Processor theo `merchant_order_id`.
- Kiểm tra sự tồn tại của giao dịch tương ứng, loại tiền tệ và số tiền hoàn lại. Chuyển số tiền REFUND từ âm sang dương để đối chiếu.

**Phân loại kết quả:** Mỗi đơn hàng được gán một trạng thái theo thứ tự ưu tiên sau:

| Trạng thái | Ý nghĩa |
|---|---|
| `MISSING_PROCESSOR` | Thiếu giao dịch thu tiền tại Processor |
| `MISSING_INTERNAL` | Thiếu đơn hàng tương ứng tại Internal |
| `AMBIGUOUS_MATCH` | Một đơn hàng có nhiều giao dịch thu tiền |
| `CURRENCY_MISMATCH` | Không khớp loại tiền tệ |
| `AMOUNT_MISMATCH` | Không khớp số tiền giao dịch |
| `FEE_MISMATCH` | Phí xử lý không khớp chính sách |
| `REFUND_MISMATCH` | Giao dịch hoàn tiền không hợp lệ hoặc thiếu bản ghi tương ứng |
| `REFUND_MATCHED` | Hoàn tiền toàn phần hợp lệ |
| `PARTIAL_REFUND` | Hoàn tiền một phần hợp lệ |
| `MATCHED` | Không phát hiện sai lệch |

#### 2.3.2. Đối soát Processor – Bank

**Mục đích:** Kiểm tra số tiền Processor dự kiến quyết toán có khớp với số tiền Bank thực tế ghi nhận và có đúng hạn hay không.

- Tổng hợp giao dịch Processor theo `settlement_batch_id` và `currency`, bao gồm cả CAPTURE và REFUND (giữ nguyên dấu của số tiền).
- Tính tổng số tiền thực nhận (`net_amount`), số giao dịch và thời điểm giao dịch cuối cùng. Kiểm tra mỗi batch chỉ chứa một loại tiền tệ.
- Liên kết kết quả tổng hợp với Bank bằng `FULL OUTER JOIN` theo `settlement_batch_id`.
- Đối chiếu loại tiền tệ, số tiền quyết toán và thời hạn quyết toán theo thứ tự. Chênh lệch số tiền = `credited_amount` − tổng `net_amount`. Số ngày quyết toán được tính theo ngày lịch UTC từ giao dịch cuối cùng đến ngày Bank ghi nhận.

| Trạng thái (theo thứ tự ưu tiên) | Ý nghĩa |
|---|---|
| `MISSING_BANK_SETTLEMENT` | Thiếu bản ghi quyết toán tại Bank |
| `MISSING_PROCESSOR` | Thiếu đợt quyết toán tương ứng tại Processor |
| `CURRENCY_MISMATCH` | Không khớp loại tiền tệ |
| `AMOUNT_MISMATCH` | Không khớp số tiền quyết toán |
| `LATE_SETTLEMENT` | Quyết toán sau 3 ngày lịch |
| `MATCHED` | Khớp loại tiền tệ, số tiền và không trễ hạn |

## 3. Data Output & Storage

### 3.1. Chuẩn bị dữ liệu đầu ra

Kết quả được tổng hợp thành hai bảng riêng biệt do khác cấp độ dữ liệu:

| DataFrame | Cấp độ | Thông tin chính |
|---|---|---|
| `order_output` | Một dòng mỗi đơn hàng trong kỳ | Mã đơn hàng, trạng thái đối soát, thời gian, phương thức thanh toán, loại tiền tệ, số tiền Internal và tổng tiền CAPTURE tại Processor, số lần thu tiền, chênh lệch số tiền/phí, số tiền hoàn lại |
| `settlement_output` | Một dòng mỗi đợt quyết toán trong kỳ | Mã batch, mã bản ghi Bank, trạng thái đối soát, số giao dịch, thời gian giao dịch cuối cùng và quyết toán, loại tiền tệ, tổng tiền thực nhận, tiền Bank ghi nhận, chênh lệch và số ngày quyết toán |

Cả hai bảng được bổ sung `reconciliation_period` để phục vụ phân tích theo tuần và tích lũy. Kiểm tra mã định danh không trùng, số dòng khớp với số mã duy nhất của kết quả liên kết và không thiếu trạng thái đối soát.

Giữ giá trị thiếu phát sinh từ đối soát nếu có ý nghĩa nghiệp vụ (ví dụ thiếu bản ghi Bank hoặc không đủ điều kiện tính chênh lệch). Riêng `refund_amount` được gán 0 khi không có giá trị hoàn tiền trong bảng tổng hợp.

### 3.2. Xuất báo cáo Excel cho Finance

Mỗi kỳ xuất một file `finance_reports/Reconciliation_<period>.xlsx` gồm hai sheet:

| Sheet | Dữ liệu |
|---|---|
| Order Exceptions | Đơn hàng có ngoại lệ; không bao gồm MATCHED, REFUND_MATCHED và PARTIAL_REFUND |
| Settlement Exceptions | Các đợt quyết toán có trạng thái khác MATCHED |

Bổ sung các cột phục vụ xử lý thủ công:

| Cột | Mục đích |
|---|---|
| `resolution_status` | Trạng thái xử lý: PENDING, IN_PROGRESS, RESOLVED (dropdown; mặc định PENDING) |
| `assigned_to` | Người phụ trách |
| `root_cause` | Nguyên nhân sai lệch |
| `resolution_note` | Ghi chú và kết quả xử lý |
| `resolved_at` | Thời điểm hoàn thành xử lý |

File được định dạng bằng Openpyxl, cố định tiêu đề, bật bộ lọc và điều chỉnh độ rộng cột. Script không ghi đè báo cáo đã tồn tại để tránh làm mất thông tin Finance đã cập nhật.

### 3.3. Lưu trữ dữ liệu vào Google BigQuery

BigQuery được sử dụng làm nơi lưu trữ tập trung kết quả đối soát qua nhiều kỳ, không thực hiện lại logic đối soát bằng SQL.

#### 3.3.1. Cấu trúc lưu trữ

Dataset: `reconciliation`.

| Bảng | Cấp độ dữ liệu | Mục đích |
|---|---|---|
| `order_results` | Đơn hàng trong kỳ | Lưu toàn bộ `order_output` |
| `settlement_results` | Đợt quyết toán trong kỳ | Lưu toàn bộ `settlement_output` |
| `reconciliation_log` | Kỳ đối soát thành công | Theo dõi lịch sử xử lý và nhận diện kỳ mới |

Bảng log gồm `reconciliation_period`, `processed_at`, `order_count`, `settlement_count` và `processing_status`.

#### 3.3.2. Phương thức lưu trữ

- Kết nối BigQuery từ Google Colab thông qua xác thực tài khoản Google. Dataset cần được tạo trước; script khai báo schema và khởi tạo các bảng nếu chưa tồn tại.
- Chuyển các trường số tiền sang `Decimal` (HALF_UP, hai chữ số thập phân) để lưu dưới dạng `NUMERIC`; các trường số lượng và số ngày lưu dưới dạng `INT64`, thời gian dưới dạng `TIMESTAMP`.
- Kiểm tra kỳ hiện tại chưa có dữ liệu trong cả ba bảng trước khi upload.
- Sử dụng `WRITE_APPEND` để bổ sung kết quả của kỳ mới mà không ghi đè lịch sử.
- Chỉ ghi bản ghi `SUCCESS` vào log sau khi cả hai bảng kết quả được upload thành công.

Dữ liệu BigQuery là kết quả đối soát tại thời điểm chạy. Các cập nhật xử lý ngoại lệ trong Excel chưa được đồng bộ ngược vào BigQuery trong phiên bản hiện tại. Power Query và DAX sẽ được sử dụng ở giai đoạn xây dựng báo cáo Power BI.

### 3.4. Kiểm thử lưu trữ và chạy lặp lại

Số lượng bản ghi kiểm tra trực tiếp bằng SQL trên BigQuery:

| Kỳ đối soát | Đơn hàng | Đợt quyết toán |
|---|---:|---:|
| 2026-01-W1 | 2.281 | 351 |
| 2026-01-W2 | 2.261 | 347 |
| 2026-01-W3 | 2.258 | 341 |
| 2026-01-W4 | 3.220 | 480 |
| **Tổng cộng** | **10.020** | **1.519** |

Bảng log ghi nhận đủ bốn kỳ. Sau khi xử lý W4, chạy lại notebook khi chưa bổ sung dữ liệu mới trả về thông báo `Không có kỳ đối soát mới`. Tổng số bản ghi lưu trữ khớp với số lượng kỳ vọng.

## 4. Data Validation

Notebook `reconciliation_validation.ipynb` kiểm chứng trực tiếp kết quả đã lưu trên BigQuery, không chạy lại logic đối soát, không xuất Excel và không ghi thêm dữ liệu.

### 4.1. Phương pháp kiểm chứng

- Tập hợp các file `expected_reconciliation.csv` của bốn kỳ trên Google Drive.
- Đọc trạng thái phân loại từ `order_results` và `settlement_results` trên BigQuery; thống nhất tên cột `work_key`, `result_scope` và `actual_outcome`.
- Kiểm tra khóa không thiếu và không trùng. Sử dụng `FULL OUTER JOIN` (Pandas `merge(how="outer")`) theo `reconciliation_period`, `result_scope` và `work_key` để giữ cả các bản ghi thiếu hoặc thừa.
- Một bản ghi được tính đúng khi xuất hiện ở cả hai nguồn và `actual_outcome` khớp với `expected_outcome`. Các bản ghi thiếu, thừa hoặc sai nhãn đều được tính là sai và hiển thị riêng để kiểm tra.
- Tính độ chính xác = số bản ghi đúng / tổng số bản ghi sau khi liên kết × 100%. Tổng hợp theo kỳ và cấp độ đối soát; tỷ lệ toàn bộ dữ liệu được tính trực tiếp từ số bản ghi, không lấy trung bình tỷ lệ các tuần.

### 4.2. Kết quả kiểm chứng

Kết quả chạy notebook kiểm chứng trên dữ liệu đã lưu của cả bốn kỳ:

| Cấp độ | Tổng số | Phân loại đúng | Phân loại sai | Độ chính xác |
|---|---:|---:|---:|---:|
| ORDER | 10.020 | 10.020 | 0 | 100% |
| SETTLEMENT | 1.519 | 1.519 | 0 | 100% |

Kết quả xác nhận các nhãn phân loại đã lưu khớp với nhãn tham chiếu của bộ dữ liệu giả lập. Kiểm chứng này không đánh giá toàn bộ các cột số tiền và không phải cam kết độ chính xác trên dữ liệu thực tế.

### 4.3. Giả định và giới hạn

- Đối soát theo từng kỳ độc lập, chưa xử lý các ngoại lệ chuyển tiếp giữa các kỳ.
- Mỗi batch Processor chỉ chứa một loại tiền tệ; logic hoàn tiền hiện tại giả định tối đa một bản ghi REFUND cho mỗi đơn hàng được đối chiếu và tập kết quả đơn hàng được xây dựng từ Internal và CAPTURE.
- Khi upload thất bại giữa chừng, script dừng và thông báo lỗi nhưng chưa tự động hoàn tác dữ liệu đã ghi. Cần kiểm tra dữ liệu và báo cáo Excel của kỳ đó trước khi chạy lại.
- Quy trình được kích hoạt bằng cách chạy notebook, chưa thiết lập lịch chạy tự động.
