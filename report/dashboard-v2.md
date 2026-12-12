# Dashboard Hành Động v2 · Nhóm HHH

**Công cụ:** trợ giảng AI Snoop trong app Preclass · **Người dùng:** học viên AI20K tự học trước buổi lớp

> **Trạng thái: bản nháp.** Nguyên nhân `A1`, `A2` đang là giả thuyết, chờ mục 2 chốt. Các ngưỡng là đề xuất, chưa phải kết quả đo. Can thiệp chưa được triển khai.

## 1. Phạm vi và triệu chứng

*(Đỗ Minh Hiếu phụ trách)*

## 2. Chẩn đoán năm vùng và nguyên nhân gốc

*(Đỗ Minh Hiếu phụ trách)*

## 3. Khối A · Chẩn đoán và can thiệp

| Mã | Triệu chứng, vùng, workflow | Nguyên nhân gốc và bằng chứng | Framework | Can thiệp chính | Owner và dấu hiệu hoàn thành | Chỉ số |
|---|---|---|---|---|---|---|
| `A1` | Người học mở Sổ hiểu bài nhưng không viết ý nào. Vùng Con người, `W1`, bước bắt đầu viết. | **Giả thuyết:** người học không biết bắt đầu từ đâu. Log cho thấy họ dừng, không cho biết vì sao. *Chờ phỏng vấn.* | ADKAR, tạm đặt ở bậc Ability | Thêm ba câu gợi mở ngay tại ô viết: "Ý này nói về gì?", "Vì sao đúng?", "Một ví dụ của bạn?". Người học tự trả lời ít nhất một câu. | Đội sản phẩm Preclass *(cần xác nhận)*. Xong khi gợi mở hiện ở mọi ý trong phạm vi thử. | `M2`, `M4` |
| `A2` | Snoop có lúc từ chối nhầm hoặc trả lời sang câu quiz khi người học hỏi khái niệm. Vùng Tin cậy, `W2`, bước nhận câu trả lời. | **Giả thuyết:** không có lớp nào phát hiện câu trả lời lệch ngữ cảnh và chuyển cho người. Nhóm từng gặp vài ca khi đọc tin ở Day 20, chưa có tỷ lệ. *Chờ kiểm mẫu.* | Chuỗi kiểm soát tin cậy | Thêm nút "Câu trả lời chưa đúng" để chuyển câu hỏi kèm ngữ cảnh cho trợ giảng. | Trợ giảng trực *(cần xác nhận)*. Xong khi một báo lỗi thử đi trọn từ người học tới trợ giảng và quay lại. | `M1`, `M3` |

`A2` không giải thích việc bỏ dở ở `W1`. Đây là hai vấn đề ở hai workflow, cần đo riêng.

### Framework thay đổi thiết kế thế nào

**ADKAR cho `A1`.** Cùng một triệu chứng có thể đến từ các bậc khác nhau, và mỗi bậc cần một can thiệp khác. Nhóm chưa chấm điểm 1–5 vì chưa có phỏng vấn.

| Nếu người học nói | Bậc đang vướng | Can thiệp chính sẽ là |
|---|---|---|
| "Tôi mở nhầm" hoặc "không biết tab này để làm gì" | Awareness | Một câu nêu mục đích khi mở Sổ lần đầu |
| "Tôi thấy không cần viết" | Desire | Cho thấy ý đã viết được dùng lại ở đầu buổi lớp |
| "Tôi không biết viết thế nào là được" | Knowledge | Một ví dụ ngắn về một ý đạt yêu cầu |
| "Tôi biết cần viết nhưng nhìn ô trống thì không bắt đầu được" | Ability | Ba câu gợi mở *(phương án đang chọn)* |

Nếu bậc vướng không phải Ability, nhóm đổi can thiệp của `A1` trước khi chốt. Nếu nhiều bậc cùng vướng, xử lý bậc đứng trước.

**Chuỗi kiểm soát tin cậy cho `A2`.** Theo dấu lỗi qua ba thời điểm cho thấy lỗ hổng nằm **sau** khi Snoop trả lời: log của app chưa có sự kiện ghi người học đánh giá câu trả lời. Vì vậy can thiệp chính là đường báo lỗi có người nhận, thay vì chỉ sửa prompt.

## 4. Workflow trước và sau

AS-IS dựng từ bản dùng thử và mô tả dữ liệu ở Day 20; app có thể đã đổi từ đó. *Chờ đối chiếu với app hiện tại.*

### `W1` · Viết một ý trong Sổ hiểu bài

| Mục | AS-IS | TO-BE |
|---|---|---|
| Bắt đầu | Người học mở tab Sổ hiểu bài | Giữ nguyên |
| Bước 1 | Chọn một ý soạn sẵn; có thể nghe lại đoạn giảng | Giữ nguyên |
| Bước 2 | Tự viết vào ô trống. **Điểm nghẽn** | **Trả lời ít nhất một câu gợi mở bằng lời của mình** |
| Bước 3 | Bấm nhờ Snoop nhận xét | Giữ nguyên; Snoop nêu phần đúng, rồi hỏi một câu về phần thiếu |
| Bước 4 | Tự quyết có sửa lại không | Giữ nguyên; thêm nút báo nhận xét chưa đúng |
| Kết thúc | Có ít nhất một ý do người học viết được lưu | Giữ nguyên để so trước–sau |
| Bàn giao | Chưa thấy tuyến chuyển người trong tài liệu nhóm có | Theo bảng bàn giao ở mục 5 |
| Đường lui | Không rõ | Snoop lỗi: ý vẫn được lưu; người học nghe lại đoạn giảng |

### `W2` · Hỏi Snoop khi xem video

| Mục | AS-IS | TO-BE |
|---|---|---|
| Bắt đầu | Người học gửi câu hỏi tại một vị trí trong video | Giữ nguyên |
| Bước 1 | Snoop trả lời theo ngữ cảnh bài | Snoop nêu đoạn giảng làm căn cứ; không có căn cứ thì nói rõ |
| Bước 2 | Người học tự đánh giá đúng sai. **Điểm nghẽn** | Người học mở đoạn căn cứ để đối chiếu |
| Bước 3 | Câu trả lời lệch: hỏi lại hoặc bỏ qua | **Bấm "Câu trả lời chưa đúng"; câu hỏi chuyển cho trợ giảng** |
| Kết thúc | Người học nhận câu trả lời cho câu đã hỏi | Giữ nguyên; người học xác nhận đã được giải đáp, hoặc trợ giảng đã phản hồi |
| Bàn giao | Chưa thấy tuyến chuyển người trong tài liệu nhóm có | Theo bảng bàn giao ở mục 5 |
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
| Khi có câu trả lời | Phải kèm đoạn giảng làm căn cứ. Không có căn cứ thì nói chưa đủ căn cứ và mời chuyển trợ giảng. Không đưa đáp án bài chưa nộp. | Đội sản phẩm | `M1` trên mẫu kiểm |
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
| **Ngày 30** · Nền và baseline | Chốt nguyên nhân `A1`. Đo baseline `M1`, `M2`, `M4`. Cử trợ giảng nhận lỗi. Chạy thử đường báo lỗi. | Nhóm HHH chẩn đoán và đo; đội sản phẩm dựng; trợ giảng nhận lỗi | Ghi chú phỏng vấn; mẫu ngẫu nhiên 50 câu trả lời; số người mở và viết | Đủ baseline; có người nhận lỗi; báo lỗi thử đi trọn tuyến | Không mở pilot. Thiếu người nhận lỗi thì chỉ thử `W1`, chưa đổi `W2`. |
| **Ngày 60** · Pilot nhỏ | Bật câu gợi mở và nút báo lỗi ở phạm vi thử. Kiểm mẫu hằng tuần. | Đội sản phẩm; trợ giảng trực | `M1`–`M4` của pilot | 0 lỗi nghiêm trọng chưa xử lý; `M1` ≥ 85%; `M3` ≥ 90% (nếu có báo lỗi); `M2` cao hơn baseline | `M1` hoặc `M3` thấp: thu hẹp phạm vi, sửa rồi đo lại. Có lỗi nghiêm trọng: tắt Snoop ở phần bài đó. `M2` không tăng: quay lại bảng ADKAR. |
| **Ngày 90** · Quyết định | So trước–sau cùng định nghĩa. Chốt người vận hành. | Người phụ trách sản phẩm; nhóm HHH tổng hợp | `M1`–`M4`; tải công việc của trợ giảng | Giữ điều kiện ngày 60; `M2` tăng ≥ 10 điểm % so với baseline; `M4` không giảm; có người vận hành | Chất lượng đạt nhưng `M2` chưa đạt: sửa thêm một vòng 30 ngày. Vẫn không đạt: dừng câu gợi mở, trở về Sổ hiện tại. Không có người vận hành: không mở rộng. |

**Cách so trước–sau**
- Mỗi kỳ chấm `M1` trên 50 câu chọn ngẫu nhiên, cùng một bộ tiêu chí.
- Cần ít nhất 30 người mở Sổ mới kết luận về `M2`. Chưa đủ thì kéo dài kỳ đo, không kết luận.
- Trước và sau là các bài học khác nhau, nên độ khó có thể làm lệch kết quả. Nếu được, so thêm với một lớp học cùng bài nhưng chưa bật thay đổi.
- Không có báo lỗi nào thì `M3` ghi "không có mẫu", không ghi 0% hay 100%. Khi đó dựa vào `M1` và kiểm xem người học có thấy nút báo lỗi không.

**Ưu tiên khi số trái chiều:** lỗi nghiêm trọng, rồi `M1` và `M3`, rồi `M4`, sau cùng mới tới `M2`. Nhiều người viết hơn không bù được cho câu trả lời sai.

## 7. Khối B · Đo lường và quyết định

*(Nguyễn Quang Huy phụ trách. Định nghĩa mà mục 3–6 đang dùng, cần thống nhất:)*

- `M1` (sản phẩm): số câu trả lời của Snoop đạt tiêu chí / số câu trong mẫu kiểm ngẫu nhiên.
- `M2` (workflow): số người viết ít nhất một ý / số người mở Sổ trong kỳ.
- `M3` (workflow): số báo lỗi được phản hồi đúng hạn / số báo lỗi nhận được trong kỳ.
- `M4` (workflow): số ý do người học tự diễn đạt, không chép câu gợi mở hay bài giảng / số ý trong mẫu kiểm.
