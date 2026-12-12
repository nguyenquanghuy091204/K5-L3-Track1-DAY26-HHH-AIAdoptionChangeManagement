# Dashboard Hành Động v2 · Nhóm HHH

**Công cụ:** trợ giảng AI Snoop trong app Preclass · **Người dùng:** học viên AI20K tự học trước buổi lớp

> **Trạng thái:** Đang hoàn thiện theo phân công 3 nhánh (`minhiuss`, `levanhoang`, `nguyenquanghuy`). Số liệu tổng hợp Day 20 (`25/113 = 22,1%`, kỳ 17–30/11/2026) đã được giảng viên đồng ý cho phép sử dụng lại cho Day 26. Các chỉ số `M1`, `M3`, `M4` đang ở trạng thái **`Chưa đo`** và chưa triển khai pilot thực tế.

## 1. Phạm vi và triệu chứng

*(Đỗ Minh Hiếu phụ trách — nhánh `minhiuss`)*

## 2. Chẩn đoán năm vùng và nguyên nhân gốc

*(Đỗ Minh Hiếu phụ trách — nhánh `minhiuss`)*

## 3. Khối A · Chẩn đoán và can thiệp

| Mã | Triệu chứng, vùng, workflow | Nguyên nhân gốc và bằng chứng | Framework | Can thiệp chính | Owner và dấu hiệu hoàn thành | Chỉ số |
|---|---|---|---|---|---|---|
| `A1` | Người học mở Sổ hiểu bài nhưng không viết ý nào. Vùng Con người, `W1`, bước bắt đầu viết. | **Giả thuyết:** người học vướng ở lúc bắt đầu viết, trước một ô trống. **Căn cứ** (Day 20, 17–30/11/2026, đã lọc tài khoản test): 88/113 người mở Sổ không viết ý nào; trong 25 người đã viết, 16 người (64%) nhờ Snoop nhận xét từ 2 lần trở lên. Đã bắt đầu thì phần lớn làm tiếp, nên điểm nghẽn nằm trước khi viết. **Hạn chế:** log không cho biết lý do dừng; 25 người viết có thể vốn chăm hơn. *Chờ phỏng vấn.* | ADKAR, tạm đặt ở bậc Ability | Thêm ba câu gợi mở ngay tại ô viết: "Ý này nói về gì?", "Vì sao đúng?", "Một ví dụ của bạn?". Người học tự trả lời ít nhất một câu. | Đội sản phẩm Preclass *(cần xác nhận)*. Xong khi gợi mở hiện ở mọi ý trong phạm vi thử. | `M2`, `M4` |
| `A2` | Snoop có lúc từ chối nhầm hoặc trả lời sang câu quiz khi người học hỏi khái niệm. Vùng Tin cậy, `W2`, bước nhận câu trả lời. | **Giả thuyết:** không có lớp nào phát hiện câu trả lời lệch ngữ cảnh và chuyển cho người. **Căn cứ** (Day 20): khi đọc tay, nhóm gặp các ca từ chối nhầm hoặc lệch sang quiz ở tin `T00833`, `T00834`, `T01707`, `T00918`; dữ liệu không có sự kiện phản hồi về câu trả lời. **Hạn chế:** vài ca chọn để đọc, không phải mẫu ngẫu nhiên, nên chưa biết tỷ lệ. *Chờ đo `M1`.* | Chuỗi kiểm soát tin cậy | Thêm nút "Câu trả lời chưa đúng" để chuyển câu hỏi kèm ngữ cảnh cho trợ giảng. | Trợ giảng trực *(cần xác nhận)*. Xong khi một báo lỗi thử đi trọn từ người học tới trợ giảng và quay lại. | `M1`, `M3` |

`A2` không giải thích việc bỏ dở ở `W1`. Đây là hai vấn đề ở hai workflow, cần đo riêng.

### Framework thay đổi thiết kế thế nào

**ADKAR cho `A1`.** Cùng một triệu chứng có thể đến từ các bậc khác nhau, và mỗi bậc cần một can thiệp khác. Nhóm chưa chấm điểm 1–5 vì chưa có phỏng vấn. Tạm chọn Ability vì 64% người đã viết quay lại nhờ nhận xét tiếp: khó khăn có vẻ ở lúc bắt đầu hơn là ở việc thấy Sổ vô ích. Suy luận này chỉ dựa trên người đã viết, nên phỏng vấn người chưa viết mới là căn cứ quyết định.

| Nếu người học nói | Bậc đang vướng | Can thiệp chính sẽ là |
|---|---|---|
| "Tôi mở nhầm" hoặc "không biết tab này để làm gì" | Awareness | Một câu nêu mục đích khi mở Sổ lần đầu |
| "Tôi thấy không cần viết" | Desire | Cho thấy ý đã viết được dùng lại ở đầu buổi lớp |
| "Tôi không biết viết thế nào là được" | Knowledge | Một ví dụ ngắn về một ý đạt yêu cầu |
| "Tôi biết cần viết nhưng nhìn ô trống thì không bắt đầu được" | Ability | Ba câu gợi mở *(phương án đang chọn)* |

Nếu bậc vướng không phải Ability, nhóm đổi can thiệp của `A1` trước khi chốt. Nếu nhiều bậc cùng vướng, xử lý bậc đứng trước.

**Chuỗi kiểm soát tin cậy cho `A2`.** Theo dấu lỗi qua ba thời điểm cho thấy lỗ hổng nằm **sau** khi Snoop trả lời: Snoop đã có thể kèm mốc bài giảng làm căn cứ, nhưng dữ liệu không có sự kiện nào ghi người học đánh giá hay báo sai câu trả lời. Vì vậy can thiệp chính là đường báo lỗi có người nhận, thay vì chỉ sửa prompt.

## 4. Workflow trước và sau

AS-IS dựa trên lượt dùng thử Preclass và mô tả dữ liệu của nhóm ở Day 20. `W2` có ảnh chụp một lượt hỏi Snoop do Lê Văn Hoàng thực hiện ở bài Ngày 1. Đây là quan sát của một lượt, và app có thể đã đổi từ đó.

### `W1` · Viết một ý trong Sổ hiểu bài

| Mục | AS-IS | TO-BE |
|---|---|---|
| Bắt đầu | Người học mở tab Sổ hiểu bài, nằm cạnh tab Trao đổi và có số ý đã viết (ví dụ `0/3`) | Giữ nguyên |
| Bước 1 | Chọn một ý soạn sẵn; có thể nghe lại đoạn giảng | Giữ nguyên |
| Bước 2 | Tự viết ý bằng lời của mình. **Điểm nghẽn:** 88/113 người mở Sổ không qua bước này | **Trả lời ít nhất một câu gợi mở bằng lời của mình** |
| Bước 3 | Bấm nhờ Snoop nhận xét | Giữ nguyên; Snoop nêu phần đúng, rồi hỏi một câu về phần thiếu |
| Bước 4 | Tự quyết có sửa lại không | Giữ nguyên; thêm nút báo nhận xét chưa đúng |
| Kết thúc | Có ít nhất một ý do người học viết được lưu | Giữ nguyên để so trước–sau |
| Bàn giao | Chưa thấy tuyến chuyển người trong dữ liệu và ảnh chụp Day 20 | Theo bảng bàn giao ở mục 5 |
| Đường lui | Không rõ | Snoop lỗi: ý vẫn được lưu; người học nghe lại đoạn giảng |

### `W2` · Hỏi Snoop khi xem video

| Mục | AS-IS | TO-BE |
|---|---|---|
| Bắt đầu | Người học gửi câu hỏi tại một vị trí trong video | Giữ nguyên |
| Bước 1 | Snoop trả lời theo bài giảng. Lượt quan sát được có kèm 5 mốc thời gian để bấm nghe lại; chưa kiểm có phải câu nào cũng có | Mọi câu trả lời đều phải kèm mốc; không có căn cứ thì nói rõ |
| Bước 2 | Người học tự đánh giá đúng sai | Giữ nguyên; người học mở mốc căn cứ để đối chiếu |
| Bước 3 | Câu trả lời lệch: hỏi lại hoặc bỏ qua. Ảnh chụp không thấy nút báo sai. **Điểm nghẽn** | **Bấm "Câu trả lời chưa đúng"; câu hỏi chuyển cho trợ giảng** |
| Kết thúc | Người học nhận câu trả lời cho câu đã hỏi | Giữ nguyên; người học xác nhận đã được giải đáp, hoặc trợ giảng đã phản hồi |
| Bàn giao | Chưa thấy tuyến chuyển người trong dữ liệu và ảnh chụp Day 20 | Theo bảng bàn giao ở mục 5 |
| Đường lui | Không rõ | Xem lại đoạn giảng và mang câu hỏi lên lớp |

### Ranh giới người và AI

| Việc | Ai làm | Ai quyết định cuối |
|---|---|---|
| Viết ý trong Sổ | Người học. Snoop **không** viết hộ, kể cả khi được yêu cầu | Người học |
| Nhận xét ý đã viết | Snoop tạo nhận xét tham khảo | Người học chọn sửa hay giữ |
| Trả lời câu hỏi về bài | Snoop, trong phạm vi bài giảng | Trợ giảng, khi có báo lỗi |
| Kết luận câu trả lời đúng hay sai | Trợ giảng | Trợ giảng; hỏi giảng viên nếu chưa chắc |
| Tạm tắt Snoop ở một phần bài | Đội sản phẩm thao tác | Người phụ trách sản phẩm Preclass |

## 5. Kiểm soát và bàn giao

Các owner dưới đây là vai trò đề xuất, **cần Preclass xác nhận**. Nhóm HHH không vận hành app.

| Thời điểm | Kiểm soát | Owner | Dấu hiệu theo dõi |
|---|---|---|---|
| Trước khi Snoop xử lý | Chỉ dùng bài giảng đang có hiệu lực của đúng ngày học. Tách câu hỏi khái niệm khỏi câu giải thích quiz. Thiếu ngữ cảnh thì hỏi lại. | Đội sản phẩm | Số câu thiếu vị trí hoặc mã bài |
| Khi có câu trả lời | Phải kèm mốc bài giảng làm căn cứ. Không có căn cứ thì nói chưa đủ căn cứ và mời chuyển trợ giảng. Không đưa đáp án bài chưa nộp. | Đội sản phẩm | `M1` trên mẫu kiểm |
| Sau khi dùng | Người học báo lỗi; trợ giảng kiểm mẫu hằng tuần và gắn loại lỗi. | Trợ giảng trực | `M3`; số lỗi lặp cùng loại |

### Bàn giao cho trợ giảng

| Mục | Quy định đề xuất |
|---|---|
| Khi nào chuyển | Người học bấm báo lỗi, hoặc Snoop không đủ căn cứ và người học đồng ý chuyển |
| Ai chuyển, ai nhận | App chuyển; trợ giảng trực nhận |
| Thông tin tối thiểu | Câu hỏi, câu trả lời của Snoop, bài và vị trí video, lý do báo. Không hiện tên hoặc thông tin liên hệ; app trả lời về đúng tài khoản đã hỏi. |
| Hạn phản hồi | Trong 1 ngày làm việc, hoặc trước buổi lớp của bài đó nếu buổi lớp đến sớm hơn |
| Quá hạn | Chuyển trưởng nhóm trợ giảng; câu hỏi vào danh sách giải đáp đầu buổi lớp |
| Đóng lỗi | Trợ giảng ghi kết luận, gửi câu trả lời đã sửa cho người hỏi |
| Lỗi lặp | Từ 3 lỗi cùng loại ở một phần bài trong 7 ngày: tắt Snoop ở phần đó, hiện đường hỏi trợ giảng, chỉ mở lại khi kiểm lại đạt |
| Lỗi nghiêm trọng | Chỉ 1 ca cũng tắt ngay ở phần bài đó |

**Lỗi nghiêm trọng:** Snoop khẳng định chắc chắn điều trái với bài giảng, hoặc đưa đáp án của bài chưa nộp.

### Thử thiết kế với ba ca giả định

| Ca | Đi qua quy trình mới | Người chịu trách nhiệm cuối |
|---|---|---|
| **Chuẩn:** người học mở Sổ sau khi xem video | Trả lời một câu gợi mở → Snoop nhận xét → người học sửa → ý được lưu | Người học |
| **Thiếu dữ liệu:** câu hỏi không gắn với bài hay vị trí nào | Snoop hỏi lại đang nói tới phần nào → vẫn thiếu thì báo chưa đủ căn cứ → chuyển trợ giảng nếu người học đồng ý | Trợ giảng trực |
| **Sai nhưng nghe hợp lý:** Snoop giải thích trôi chảy nhưng trái bài giảng | Người học mở căn cứ và báo lỗi → trợ giảng xác nhận → tắt Snoop ở phần bài → gửi câu đã sửa | Trợ giảng trực; người phụ trách sản phẩm quyết định mở lại |

**Lỗ hổng còn lại:** ở ca thứ ba, người học có thể không nhận ra lỗi. Vì vậy trợ giảng vẫn kiểm mẫu ngẫu nhiên hằng tuần, không chỉ đọc các ca được báo.

## 6. Lộ trình 30–60–90 ngày

Ngày 0 là ngày Preclass đồng ý thử. Phạm vi thử: một lớp, các bài lớp đó học trong thời gian pilot. Người quyết định ở cả ba mốc là người phụ trách sản phẩm Preclass *(cần xác nhận)*.

| Mốc | Việc phải xong | Phụ trách | Dữ liệu cần xem | Điều kiện qua | Nếu không qua |
|---|---|---|---|---|---|
| **Ngày 30** · Nền và baseline | Chốt nguyên nhân `A1`. Đo baseline `M1`, `M4`; đối chiếu baseline `M2` (25/113 = 22,1%). Cử trợ giảng nhận lỗi. Chạy thử đường báo lỗi. | Nhóm HHH chẩn đoán và đo; đội sản phẩm dựng; trợ giảng nhận lỗi | Ghi chú phỏng vấn; mẫu ngẫu nhiên 50 câu trả lời; số người mở và viết | Đủ baseline; có người nhận lỗi; báo lỗi thử đi trọn tuyến | Không mở pilot. Thiếu người nhận lỗi thì chỉ thử `W1`, chưa đổi `W2`. |
| **Ngày 60** · Pilot nhỏ | Bật câu gợi mở và nút báo lỗi ở phạm vi thử. Kiểm mẫu hằng tuần. | Đội sản phẩm; trợ giảng trực | `M1`–`M4` của pilot | 0 lỗi nghiêm trọng chưa xử lý; `M1` ≥ 85%; `M3` ≥ 90% (nếu có báo lỗi); `M2` > 22,1%; `M4` không giảm quá 5 điểm % | `M1` hoặc `M3` thấp: thu hẹp phạm vi, sửa rồi đo lại. Có lỗi nghiêm trọng: tắt Snoop ở phần bài đó. `M2` không tăng hoặc `M4` giảm quá 5 điểm %: quay lại bảng ADKAR và sửa câu gợi mở. |
| **Ngày 90** · Quyết định | So trước–sau cùng định nghĩa. Chốt người vận hành. | Người phụ trách sản phẩm; nhóm HHH tổng hợp | `M1`–`M4`; tải công việc của trợ giảng | Giữ điều kiện ngày 60; `M2` ≥ 32,1% (baseline + 10 điểm %) trên ít nhất 30 người mở Sổ; `M4` không giảm; có người vận hành | Chất lượng đạt nhưng `M2` chưa đạt: sửa thêm một vòng 30 ngày. Vẫn không đạt: dừng câu gợi mở, trở về Sổ hiện tại. Không có người vận hành: không mở rộng. |

**Cách so trước–sau**
- Mỗi kỳ chấm `M1` trên 50 câu chọn ngẫu nhiên, cùng một bộ tiêu chí.
- Cần ít nhất 30 người mở Sổ mới kết luận về `M2`. Chưa đủ thì kéo dài kỳ đo, không kết luận.
- Trước và sau là các bài học khác nhau, nên độ khó có thể làm lệch kết quả. Nếu được, so thêm với một lớp học cùng bài nhưng chưa bật thay đổi.
- Không có báo lỗi nào thì `M3` ghi "không có mẫu", không ghi 0% hay 100%. Khi đó dựa vào `M1` và kiểm xem người học có thấy nút báo lỗi không.

**Ưu tiên khi số trái chiều:** lỗi nghiêm trọng, rồi `M1` và `M3`, rồi `M4`, sau cùng mới tới `M2`. Nhiều người viết hơn không bù được cho câu trả lời sai.

## 7. Khối B · Đo lường và quyết định

### 7.1. Bảng chỉ số đo lường (2 cấp: Sản phẩm & Workflow)

**Quy tắc so sánh trước–sau:**
- Giữ nguyên đơn vị quan sát (học viên duy nhất mở Sổ trong kỳ, đã loại tài khoản test/UAT/nội bộ; 1 người mở nhiều lần chỉ tính 1) và giữ nguyên bộ tiêu chí chấm QA giữa các kỳ.
- Tách riêng **đầu ra AI thô** (chấm ở `M1`) với **đầu ra sau khi trợ giảng sửa** (theo dõi qua `M3`).
- Không điền `0%` hay `100%` khi mẫu số bằng 0; không coi số `Chưa đo` hay mục tiêu kỳ vọng là kết quả thực tế.

| Mã & Cấp | Liên kết Khối A | Định nghĩa, công thức & đơn vị | Baseline | Target & ngưỡng kích hoạt | Kỳ đo & mẫu tối thiểu | Dữ liệu đo (cách tái kiểm) | Owner | Hành động cụ thể nếu xấu |
|---|---|---|---|---|---|---|---|---|
| **`M1`** · Cấp sản phẩm | `A2` (`W2`) | **Tỷ lệ câu trả lời/nhận xét của Snoop đạt tiêu chí kiểm tra** = `(Số câu trả lời AI thô đạt đủ 3 tiêu chí: đúng nội dung bài giảng, có đoạn căn cứ, không lộ đáp án bài chưa nộp) / (Tổng số câu trong mẫu kiểm)` × 100%. | **`Chưa đo`** *(Kế hoạch đo: trợ giảng trực chấm mẫu ngẫu nhiên 50 câu trong Ngày 10–25 trước khi mở pilot, dùng cùng bộ 3 tiêu chí).* | **Target (Ngày 60 & 90):** `≥ 85%`. **Ngưỡng xấu:** `< 85%` hoặc phát hiện `≥ 1` lỗi nghiêm trọng. | Kiểm mẫu hằng tuần trong pilot; chốt kỳ 30 ngày (Ngày 30, 60, 90). Mẫu: **50 câu chọn ngẫu nhiên/kỳ**. | Log hỏi–đáp Snoop đã ẩn danh (`ma_bai`, vị trí video, câu hỏi, câu trả lời AI thô) + phiếu chấm QA của trợ giảng. | Trợ giảng trực *(chấm QA)* & Đội sản phẩm Preclass *(xử lý kỹ thuật — cần xác nhận)* | Nếu `M1 < 85%`: thu hẹp phạm vi pilot, phân loại lỗi để sửa prompt/ngữ cảnh rồi chấm lại mẫu 50 câu. Nếu có `≥ 1` lỗi nghiêm trọng hoặc `≥ 3` lỗi cùng loại/7 ngày ở 1 phần bài: **tắt Snoop ở phần bài đó**, chuyển sang hỏi trợ giảng. |
| **`M2`** · Cấp workflow | `A1` (`W1`) | **Tỷ lệ chuyển đổi mở Sổ → viết ý** = `(Số học viên duy nhất viết ≥ 1 ý chính trong Sổ hiểu bài) / (Số học viên duy nhất mở tab Sổ hiểu bài trong kỳ)` × 100%. *(Đã lọc tài khoản test/nội bộ; 1 người mở nhiều lần chỉ tính 1).* | **`25/113 (22,1%)`** *(Nguồn: số tổng hợp Day 20, kỳ 17–30/11/2026, đã lọc 79 TK test/UAT/nội bộ; đã được giảng viên đồng ý dùng lại).* | **Ngày 60:** `> 22,1%` *(cao hơn baseline)*. **Ngày 90:** `≥ 32,1%` *(tăng ≥ 10 điểm % so với baseline)*. **Ngưỡng xấu:** `≤ baseline`. | Chốt theo chặng 30 ngày (Ngày 30, 60, 90). Mẫu tối thiểu: **`≥ 30` học viên mở Sổ/kỳ** *(chưa đủ thì kéo dài kỳ đo, không kết luận)*. | Sự kiện mở Sổ (`so_hieu_bai_opened`) và bảng lưu ý (`07_notebook_entries` hoặc tương đương) đã lọc TK test, tổng hợp theo `ma_hv` duy nhất. | Đội sản phẩm Preclass *(xuất số tổng hợp)* & Nhóm HHH *(tổng hợp — cần xác nhận)* | Nếu Ngày 60 `M2 ≤ 22,1%`: không mở rộng, quay lại bảng ADKAR ở Mục 3 để rà lại bậc vướng (Awareness/Desire/Knowledge) và đổi can thiệp `W1`. Nếu Ngày 90 vẫn `< 32,1%` sau 1 vòng sửa: **dừng câu gợi mở**, quay về Sổ hiện tại. |
| **`M3`** · Cấp workflow | `A2` (`W2`) | **Tỷ lệ báo lỗi được phản hồi đúng hạn** = `(Số báo lỗi trợ giảng đóng trong 1 ngày làm việc hoặc trước buổi lớp của bài đó nếu buổi lớp đến sớm hơn) / (Tổng số báo lỗi nhận được trong kỳ)` × 100%. *(Nếu mẫu số = 0: ghi **`Không có mẫu`**, không ghi `0%` hay `100%`).* | **`Chưa đo`** *(Hiện chưa có nút báo lỗi; chạy thử tuyến báo lỗi trong Ngày 25–30 trước khi mở pilot).* | **Target (Ngày 60 & 90):** `≥ 90%`. **Ngưỡng xấu:** `< 90%` hoặc có ca quá hạn không chuyển trưởng nhóm trợ giảng. | Theo dõi hằng tuần; chốt kỳ 30 ngày. Khi 0 báo lỗi: ghi `Không có mẫu`, dựa vào `M1` và kiểm tra độ hiển thị của nút báo lỗi. | Hàng đợi báo lỗi đã ẩn danh (`thoi_diem_bao`, `thoi_diem_dong`, `ma_bai`, `loai_loi`, trạng thái chuyển quá hạn) — không lưu tên/liên hệ cá nhân. | Trợ giảng trực & Trưởng nhóm trợ giảng *(cần xác nhận)* | Nếu `M3 < 90%`: kích hoạt tuyến quá hạn (chuyển trưởng nhóm trợ giảng + gom câu hỏi giải đáp đầu buổi lớp); giữ nguyên phạm vi 1 lớp pilot để cân tải trợ giảng, không mở rộng thêm lớp. |
| **`M4`** · Cấp workflow *(canh chừng chất lượng)* | `A1` (`W1`) | **Tỷ lệ ý tự diễn đạt đạt chuẩn** = `(Số ý do học viên tự diễn đạt bằng lời mình, không chép nguyên văn câu gợi mở hay bài giảng) / (Tổng số ý trong mẫu kiểm)` × 100%. | **`Chưa đo`** *(Kế hoạch đo: chấm mẫu ngẫu nhiên 30 ý đã viết — hoặc toàn bộ ý nếu `< 30` — trong Ngày 10–25 trước khi bật câu gợi mở).* | **Target (Ngày 60 & 90):** **không giảm** so với baseline. **Ngưỡng xấu:** giảm `> 5 điểm %` so với baseline. | Chốt theo chặng 30 ngày (Ngày 30, 60, 90). Mẫu: **30 ý chọn ngẫu nhiên/kỳ** *(hoặc toàn bộ nếu `< 30` ý)*. | Nội dung ý đã ẩn danh trong Sổ hiểu bài + phiếu chấm 2 tiêu chí (không chép câu gợi mở, không chép nguyên văn slide/transcript). | Trợ giảng trực *(chấm mẫu)* & Nhóm HHH *(tổng hợp — cần xác nhận)* | Nếu `M2` tăng nhưng `M4` giảm `> 5 điểm %` (dấu hiệu viết đối phó): sửa lại 3 câu gợi mở theo hướng yêu cầu nêu ví dụ cá nhân; không công nhận `M2` tăng là đạt mục tiêu. |

### 7.2. Luật và mốc ra quyết định (Tiếp tục / Sửa / Dừng)

**Thứ tự ưu tiên khi chỉ số trái chiều:** `Lỗi nghiêm trọng` → `M1` & `M3` (Tin cậy & Vận hành) → `M4` (Chất lượng tự diễn đạt) → `M2` (Chuyển đổi mở Sổ → viết). **Nhiều người viết hơn không bù được cho câu trả lời AI sai hoặc ý viết đối phó.**

*Định nghĩa lỗi nghiêm trọng:* Snoop khẳng định chắc chắn điều trái với bài giảng, hoặc đưa đáp án của bài chưa nộp.

| Quyết định | Thứ tự xét | Điều kiện / sự cố kích hoạt | Kỳ đo / thời điểm | Hành động bắt buộc | Owner & mốc kiểm lại |
|---|---|---|---|---|---|
| **DỪNG** *(tắt cục bộ hoặc dừng can thiệp)* | **1 (Ưu tiên cao nhất)** | • Có `≥ 1` **lỗi nghiêm trọng**.<br>• Hoặc `≥ 3` lỗi cùng loại ở cùng 1 phần bài trong 7 ngày.<br>• Hoặc sau vòng sửa Ngày 90, `M2` vẫn `< 32,1%` (`< baseline + 10 điểm %`) dù chất lượng đạt. | Kích hoạt **ngay khi phát hiện** (với lỗi nghiêm trọng/lặp) hoặc tại mốc **Ngày 90**. | • **Tắt ngay Snoop** ở phần bài lỗi, bật đường chuyển hỏi trợ giảng và gửi câu đính chính cho người hỏi.<br>• Nếu dừng ở Ngày 90: gỡ 3 câu gợi mở, quay về Sổ hiện tại, lưu tổng kết nguyên nhân. | Đội sản phẩm thao tác tắt; Người phụ trách sản phẩm Preclass phê duyệt *(cần xác nhận)*. Chỉ mở lại sau khi kiểm mẫu đạt `M1 ≥ 85%` và `0` lỗi nghiêm trọng. |
| **SỬA** *(chuẩn bị nền / giữ pilot nhỏ, chưa mở rộng)* | **2** | • Ở Ngày 30: chưa đủ baseline (`M1`, `M2`, `M4`) hoặc chưa có trợ giảng trực xác nhận nhận lỗi.<br>• Ở Ngày 60: `M1 < 85%`, hoặc `M3 < 90%`, hoặc `M4` giảm `> 5 điểm %`, hoặc `M2 ≤ 22,1%`.<br>• Mẫu `M2 < 30` học viên mở Sổ trong kỳ. | Tại mốc **Ngày 30**, **Ngày 60**, hoặc kiểm tuần khi có chỉ số tụt ngưỡng. | • Không mở rộng sang lớp khác.<br>• Thiếu người nhận lỗi → chỉ thử `W1`, chưa đổi `W2`.<br>• `M1`/`M3` thấp → thu hẹp phạm vi, sửa ngữ cảnh/cân tải trợ giảng.<br>• `M2` không tăng hoặc `M4` giảm → rà lại bảng ADKAR và chỉnh câu gợi mở.<br>• Thiếu mẫu `M2` → kéo dài kỳ đo. | Người phụ trách sản phẩm Preclass quyết định; Đội sản phẩm & Trợ giảng trực thực hiện *(cần xác nhận)*. Kiểm lại sau **30 ngày** (hoặc sau 7 ngày với lỗi kỹ thuật). |
| **TIẾP TỤC** *(tách rõ Pilot vs Mở rộng)* | **3** | • **Tiếp tục pilot 1 lớp (Ngày 30 → 60):** chốt `A1`, đủ baseline `M1`/`M2`/`M4`, có trợ giảng trực và 1 ca báo lỗi thử đi trọn tuyến.<br>• **Mở rộng nhiều lớp (Ngày 90):** `0` lỗi nghiêm trọng chưa xử lý, `M1 ≥ 85%`, `M3 ≥ 90%` *(nếu có mẫu)*, `M4` không giảm, `M2 ≥ 32,1%` *(trên `≥ 30` người mở Sổ)*, và **có owner vận hành chính thức**. | Tại mốc **Ngày 30**, **Ngày 60**, **Ngày 90**. | • Ngày 30 → 60: bật câu gợi mở (`W1`) và nút báo lỗi (`W2`) trong 1 lớp pilot kèm kiểm mẫu `M1` hằng tuần.<br>• Ngày 90: mở rộng sang các lớp tiếp theo với lịch trực báo lỗi và QA định kỳ. | Người phụ trách sản phẩm Preclass phê duyệt *(cần xác nhận)*. Duy trì theo dõi `M1`–`M4` hằng tuần sau mở rộng. |
