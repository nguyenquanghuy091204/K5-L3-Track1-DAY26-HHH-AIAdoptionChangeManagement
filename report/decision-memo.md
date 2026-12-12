# Memo Quyết Định · AI Adoption & Change Management · Nhóm HHH

**Quyết định: SỬA — Chưa mở rộng; chuẩn bị nền và đo baseline 30 ngày trước khi pilot nhỏ 1 lớp** *(Đề xuất có điều kiện, chưa có kết quả pilot thực tế).*

**Phạm vi:** Trợ giảng AI **Snoop** trong app **Preclass** · Nhóm người dùng: **Học viên AI20K tự học trước buổi lớp** · 2 workflow: `W1` (viết ý trong Sổ hiểu bài rồi nhờ Snoop nhận xét) và `W2` (hỏi Snoop khi xem video). · **Đối chiếu chi tiết:** [Dashboard Hành Động v2](dashboard-v2.md).

---

## 1. Triệu chứng và nguyên nhân gốc

- **Triệu chứng (`W1`):** Trong giai đoạn 17–30/11/2026 (đã lọc 79 tài khoản test/UAT/nội bộ), có **113 học viên** mở tab Sổ hiểu bài nhưng chỉ **25 người (22,1%)** lưu ít nhất 1 ý và **88/113** không lưu ý nào *(nguồn: số tổng hợp Day 20, đã được giảng viên đồng ý cho phép sử dụng lại; 16/25 người đã viết nhờ Snoop nhận xét từ 2 lần trở lên)*.
- **Hai nguyên nhân gốc đang xử lý (tách riêng theo 2 workflow):**
  - `A1` (`W1` · Con người): Người học có thể chưa thấy ích lợi của việc viết trước buổi lớp vì ý viết ra chưa gắn với hoạt động nào trên lớp *(tạm chọn bậc **Desire** sau khi rà giao diện Preclass ngày 12/12/2026 thấy app đã có câu hỏi gợi và ghi "Không tính vào điểm hay mức nắm vững"; tuy nhiên ca phỏng vấn thật đầu tiên `N1` của nhóm lại gợi ý bậc **Knowledge**, nên cần hoàn tất `N2`, `N3` để chốt trước khi pilot)*.
  - `A2` (`W2` · Tin cậy): Người học chưa có cách báo sai cho từng câu trả lời của Snoop nên lỗi không tới được người sửa *(nhóm đọc tay 4 lượt hỏi ngày 10/11 và 18/11/2026 trong Day 20 ghi nhận Snoop từ chối nhầm hoặc lệch sang quiz; giao diện 12/12/2026 chỉ có phiếu chấm theo ngày học, chưa có tỷ lệ lỗi trên mẫu ngẫu nhiên)*.

## 2. Bằng chứng và framework đã dùng

- **Bằng chứng hiện có và giới hạn:** Tỷ lệ chuyển đổi `25/113 (22,1%)` cho thấy điểm nghẽn nằm giữa mở Sổ và lưu ý ở `W1`, nhưng **log không cho biết lý do dừng** và giao diện tháng 12 có thể đã đổi so với kỳ đo tháng 11. Nhóm mới hoàn thành **1/3 ca phỏng vấn thật (`N1`)**, chưa đủ để chốt chắc bậc ADKAR. Với `W2`, 4 ca đọc tay Day 20 cho thấy rủi ro tin cậy có tồn tại nhưng tỷ lệ đạt chuẩn `M1` hiện **`Chưa đo`**.
- **Framework áp dụng và tác động lên thiết kế:**
  - **ADKAR (cho `A1`):** Bản nháp đầu dự định thêm câu gợi mở ở bậc *Ability*. Khi đối chiếu từng bậc với giao diện thực tế ngày 12/12/2026, nhóm thấy app đã có câu hỏi gợi và ô mở sẵn *"Theo mình thì…"*, nhưng thiếu chỗ cho biết ý viết ra được dùng làm gì ở lớp → chuyển can thiệp sang bậc **Desire** (*dùng ý trong Sổ mở đầu buổi lớp*). Đồng thời giữ sẵn nhánh chuyển sang **Knowledge** (*thêm 1 ví dụ ngắn*) nếu `N2` hoặc `N3` lặp lại tín hiệu dừng ở chọn dạng ý như `N1`.
  - **Chuỗi kiểm soát tin cậy (cho `A2`):** Theo dấu 3 thời điểm cho thấy lỗ hổng nằm **sau** khi Snoop trả lời (chưa có nút báo sai theo từng câu và tuyến chuyển có người nhận), nên tập trung thiết kế đường báo lỗi gắn ngữ cảnh thay vì chỉ sửa prompt.

## 3. Can thiệp chính

- **Cho `A1` (`W1`):** Dùng ý trong Sổ để mở đầu buổi lớp — trợ giảng chọn **3 ý ẩn danh** (được học viên cho phép dùng) để chữa trong **5 phút đầu giờ**, và cập nhật lời mời viết trong app nói rõ điều này. Snoop chỉ nhận xét, **không viết hộ và không tự chọn ý**. *Owner:* Trợ giảng phụ trách lớp & Đội sản phẩm Preclass *(cần xác nhận)*. *Hoàn thành khi:* 1 buổi lớp đã chữa 3 ý lấy từ Sổ.
- **Cho `A2` (`W2`):** Bắt buộc mọi câu trả lời của Snoop kèm mốc bài giảng làm căn cứ (thiếu căn cứ thì nói rõ) và thêm nút **"Câu trả lời chưa đúng"** chuyển câu hỏi kèm ngữ cảnh (đã ẩn danh) cho trợ giảng trực với hạn phản hồi trong **1 ngày làm việc** (hoặc trước buổi lớp của bài đó). *Owner:* Trợ giảng trực & Đội sản phẩm Preclass *(cần xác nhận)*. *Hoàn thành khi:* 1 báo lỗi thử đi trọn tuyến và đóng lỗi đúng hạn.

## 4. Quyết định và căn cứ đo lường

Nhóm đề xuất **SỬA (chuẩn bị nền 30 ngày trước khi pilot 1 lớp, chưa mở rộng)** vì:
- Các chỉ số tin cậy và chất lượng (`M1`, `M3`, `M4`) hiện đều **`Chưa đo`**, chưa có trợ giảng trực xác nhận nhận tuyến báo lỗi, và `A1` mới có 1/3 ca phỏng vấn (`N1` lệch khỏi giả thuyết Desire). Theo luật ưu tiên của dashboard (`Lỗi nghiêm trọng → M1 & M3 → M4 → M2`), không được mở rộng chỉ dựa trên kỳ vọng tăng `M2`.
- **Điều kiện chuyển sang Tiếp tục pilot (mốc Ngày 30):** hoàn tất phỏng vấn để chốt `A1`, đo xong baseline `M1` (mẫu 50 câu), `M4` (mẫu 30 ý) và đo lại `M2` trên giao diện hiện tại (đối chiếu `25/113 = 22,1%`; nếu khác thì lấy số đo lại làm baseline), có trợ giảng trực xác nhận và 1 ca báo lỗi thử đi trọn tuyến.
- **Điều kiện chuyển sang Mở rộng (mốc Ngày 90):** `0` lỗi nghiêm trọng chưa xử lý, `M1 ≥ 85%`, `M3 ≥ 90%` *(nếu có mẫu)*, `M4` không giảm so với baseline, `M2 ≥ baseline + 10 điểm %` *(`≥ 32,1%` nếu giữ baseline Day 20, trên `≥ 30` học viên mở Sổ)*, và có owner vận hành chính thức.
- **Điều kiện chuyển sang Dừng:** có `≥ 1` lỗi nghiêm trọng, hoặc `≥ 3` lỗi cùng loại trong 7 ngày ở 1 phần bài *(đường lui: tắt ngay Snoop ở phần bài lỗi, chuyển sang hỏi trợ giảng trực và gửi câu đính chính cho người hỏi; chỉ mở lại sau khi kiểm mẫu đạt `M1 ≥ 85%` và `0` lỗi nghiêm trọng)*; hoặc đến Ngày 90 `M2` vẫn không đạt sau 1 vòng sửa *(dừng phần chữa ý ở lớp, gỡ lời mời viết mới, trở về Sổ hiện tại và lưu tổng kết nguyên nhân)*.

## 5. Việc tiếp theo

*(Quy ước: `Ngày 0` là ngày Preclass duyệt thử; thay bằng ngày dương lịch cụ thể khi chốt lịch triển khai.)*

| Việc cần làm | Người phụ trách | Thời hạn | Cách kiểm lại & điều kiện đổi quyết định |
|---|---|---|---|
| Xin duyệt phạm vi thử 1 lớp & xác nhận owner phía Preclass | Nhóm HHH đề xuất; Người phụ trách sản phẩm Preclass duyệt *(cần xác nhận)* | Trước Ngày 0 | Có xác nhận phạm vi pilot và danh sách owner; không duyệt thì dừng kế hoạch triển khai. |
| Hoàn tất ca phỏng vấn còn lại (`N3`; đã có `N1` Knowledge, `N2` Desire) & chốt bậc ADKAR (`Desire` vs `Knowledge`) cho `A1` | Nhóm HHH (Huy, Hoàng gửi ghi chú ẩn danh; Hiếu tổng hợp) | Ngày 0–10 | Bảng phỏng vấn đủ 3/3 ghi chú ẩn danh ở Mục 2 Dashboard; nếu `N3` cũng vướng chọn dạng ý như `N1` thì đổi can thiệp `W1` sang bậc Knowledge (thêm 1 ví dụ ngắn) trước khi dựng. |
| Chấm baseline `M1` (50 câu ngẫu nhiên), `M4` (30 ý mẫu) và đo lại baseline `M2` trên giao diện hiện tại | Trợ giảng trực & Nhóm HHH *(cần xác nhận)* | Ngày 10–25 | Phiếu chấm mẫu đủ mẫu số, công thức khớp Khối B (`M1`–`M4`); cập nhật baseline `M2` nếu khác `22,1%`. |
| Cử trợ giảng trực nhận lỗi & chạy thử 1 ca báo lỗi trọn tuyến (`W2`) | Đội sản phẩm Preclass & Trợ giảng trực *(cần xác nhận)* | Ngày 25–30 | Ca thử đi trọn từ người học đến trợ giảng và đóng đúng hạn (tách khỏi số liệu thật); thiếu người nhận lỗi thì chỉ pilot `W1`, chưa đổi `W2`. |

---

## Khai báo sử dụng AI

- **Dùng vào việc gì:** Rà đối chiếu yêu cầu trong `RUBRIC.md`/`RULES.md`, cấu trúc bảng Khối B (`M1`–`M4`) và luật quyết định, đồng bộ nhất quán nội dung giữa Mục 1–6, Mục 7 và Memo sau khi ghép 3 nhánh.
- **Đã giữ / sửa gì:** Giữ cấu trúc bảng đo lường 2 cấp và thứ tự ưu tiên rủi ro; cập nhật lại can thiệp `A1` từ *3 câu gợi mở (Ability)* sang *chữa 3 ý ẩn danh ở đầu buổi lớp (Desire)* khớp Mục 3–6; tự kiểm tra không đưa số đo hay dữ liệu phỏng vấn giả làm dữ liệu thật, giữ nguyên trạng thái `Chưa đo` cho `M1`, `M3`, `M4` và giữ đúng số tổng hợp `25/113 (22,1%)` từ Day 20 sau khi được giảng viên đồng ý.
- **Cách kiểm lại:** Tự đối chiếu từng tiêu chí `D1`–`D3`, `M1`–`M2` trong `RUBRIC.md`, kiểm tra khớp ngưỡng và phương án dừng giữa Mục 1–6, Mục 7 và Memo, và rà soát không lộ dữ liệu nhạy cảm hay mã học viên trước khi nộp.
