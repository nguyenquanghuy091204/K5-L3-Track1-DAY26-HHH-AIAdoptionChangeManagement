# Memo Quyết Định · AI Adoption & Change Management · Nhóm HHH

**Quyết định: SỬA — Chưa mở rộng; chuẩn bị nền và đo baseline 30 ngày trước khi pilot nhỏ 1 lớp** *(Đề xuất có điều kiện, chưa có kết quả pilot thực tế).*

**Phạm vi:** Trợ giảng AI **Snoop** trong app **Preclass** · Nhóm người dùng: **Học viên AI20K tự học trước buổi lớp** · 2 workflow: `W1` (viết ý trong Sổ hiểu bài rồi nhờ Snoop nhận xét) và `W2` (hỏi Snoop khi xem video). · **Đối chiếu chi tiết:** [Dashboard Hành Động v2](dashboard-v2.md).

---

## 1. Triệu chứng và nguyên nhân gốc

- **Triệu chứng (`W1`):** Trong giai đoạn 17–30/11/2026 (đã lọc 79 tài khoản test/UAT/nội bộ), có **113 học viên** mở tab Sổ hiểu bài nhưng chỉ **25 người (22,1%)** viết ít nhất 1 ý *(nguồn: số tổng hợp Day 20, đã được giảng viên đồng ý cho phép sử dụng lại)*.
- **Hai nguyên nhân gốc đang xử lý (tách riêng theo 2 workflow):**
  - `A1` (`W1` · Con người/Workflow): Học viên gặp ô trống và không biết bắt đầu viết thế nào *(hiện là giả thuyết chờ tổng hợp phỏng vấn thực tế ở Mục 2 Dashboard)*.
  - `A2` (`W2` · Tin cậy): Chưa có lớp kiểm soát sau khi Snoop trả lời để phát hiện và chuyển cho người khi AI lệch ngữ cảnh hoặc từ chối nhầm *(nhóm từng gặp vài ca lẻ khi đọc log Day 20, chưa có tỷ lệ lỗi trên mẫu ngẫu nhiên)*.

## 2. Bằng chứng và framework đã dùng

- **Bằng chứng hiện có và giới hạn:** Tỷ lệ chuyển đổi `25/113 (22,1%)` cho thấy điểm nghẽn nằm ở bước bắt đầu viết trong `W1`, nhưng **log hành vi không cho biết lý do dừng**. Với `W2`, vài ca lỗi lẻ ở Day 20 cho thấy rủi ro tin cậy có tồn tại nhưng tỷ lệ đạt chuẩn `M1` hiện **`Chưa đo`**.
- **Framework áp dụng và tác động lên thiết kế:**
  - **ADKAR (cho `A1`):** Giúp phân biệt 4 bậc có thể gây cùng một triệu chứng bỏ dở (`Awareness / Desire / Knowledge / Ability`) để không chọn nhầm giải pháp; nhóm tạm thiết kế can thiệp ở bậc *Ability* và có sẵn nhánh đổi can thiệp nếu phỏng vấn cho thấy vướng ở bậc khác.
  - **Chuỗi kiểm soát tin cậy (cho `A2`):** Chỉ ra lỗ hổng nằm **sau** khi AI tạo đầu ra (chưa có cơ chế báo lỗi và người nhận), từ đó thiết kế tuyến bàn giao có hạn phản hồi thay vì chỉ chỉnh prompt.

## 3. Can thiệp chính

- **Cho `A1` (`W1`):** Thêm 3 câu gợi mở ngay tại ô viết Sổ hiểu bài (*"Ý này nói về gì?"*, *"Vì sao đúng?"*, *"Một ví dụ của bạn?"*), học viên tự trả lời ít nhất 1 câu bằng lời mình; Snoop chỉ nhận xét, **không viết hộ**. *Owner:* Đội sản phẩm Preclass *(cần xác nhận)*. *Hoàn thành khi:* gợi mở hiển thị đủ trong lớp pilot.
- **Cho `A2` (`W2`):** Bắt buộc Snoop nêu đoạn giảng làm căn cứ và thêm nút **"Câu trả lời chưa đúng"** chuyển câu hỏi kèm ngữ cảnh (đã ẩn danh) cho trợ giảng trực với hạn phản hồi trong **1 ngày làm việc** (hoặc trước buổi lớp của bài đó). *Owner:* Trợ giảng trực & Đội sản phẩm Preclass *(cần xác nhận)*. *Hoàn thành khi:* 1 báo lỗi thử đi trọn tuyến và đóng lỗi đúng hạn.

## 4. Quyết định và căn cứ đo lường

Nhóm đề xuất **SỬA (chuẩn bị nền 30 ngày trước khi pilot 1 lớp, chưa mở rộng)** vì:
- Các chỉ số tin cậy và chất lượng (`M1`, `M3`, `M4`) hiện đều **`Chưa đo`** và chưa có trợ giảng trực xác nhận nhận tuyến báo lỗi. Theo luật ưu tiên của dashboard (`Lỗi nghiêm trọng → M1 & M3 → M4 → M2`), không được mở rộng chỉ dựa trên kỳ vọng tăng `M2`.
- **Điều kiện chuyển sang Tiếp tục pilot (mốc Ngày 30):** chốt `A1` bằng phỏng vấn, đo xong baseline `M1` (mẫu 50 câu), `M2` (`25/113 = 22,1%` hoặc đo lại cùng định nghĩa), `M4` (mẫu 30 ý), có trợ giảng trực xác nhận và tuyến báo lỗi thử đi trọn.
- **Điều kiện chuyển sang Mở rộng (mốc Ngày 90):** `0` lỗi nghiêm trọng chưa xử lý, `M1 ≥ 85%`, `M3 ≥ 90%` *(nếu có mẫu)*, `M4` không giảm so với baseline, `M2 ≥ 32,1%` *(tăng `≥ 10 điểm %` trên `≥ 30` học viên mở Sổ)*, và có owner vận hành chính thức.
- **Điều kiện chuyển sang Dừng:** có `≥ 1` lỗi nghiêm trọng, hoặc `≥ 3` lỗi cùng loại trong 7 ngày ở 1 phần bài *(đường lui: tắt ngay Snoop ở phần bài lỗi, chuyển sang hỏi trợ giảng trực và gửi câu đính chính cho người hỏi; chỉ mở lại sau khi kiểm mẫu đạt `M1 ≥ 85%` và `0` lỗi nghiêm trọng)*; hoặc đến Ngày 90 `M2` vẫn không đạt sau 1 vòng sửa *(gỡ 3 câu gợi mở, quay về Sổ hiện tại và lưu tổng kết nguyên nhân)*.

## 5. Việc tiếp theo

*(Quy ước: `Ngày 0` là ngày Preclass duyệt thử; thay bằng ngày dương lịch cụ thể khi chốt lịch triển khai.)*

| Việc cần làm | Người phụ trách | Thời hạn | Cách kiểm lại & điều kiện đổi quyết định |
|---|---|---|---|
| Xin duyệt phạm vi thử 1 lớp & xác nhận owner phía Preclass | Nhóm HHH đề xuất; Người phụ trách sản phẩm Preclass duyệt *(cần xác nhận)* | Trước Ngày 0 | Có xác nhận phạm vi pilot và danh sách owner; không duyệt thì dừng kế hoạch triển khai. |
| Hoàn tất phỏng vấn học viên mở Sổ chưa viết & chốt bậc ADKAR cho `A1` | Đỗ Minh Hiếu & Nhóm HHH | Ngày 0–10 | Tổng hợp ghi chú ẩn danh ở Mục 2 Dashboard; nếu vướng ở Awareness/Desire/Knowledge thì đổi can thiệp `W1` trước khi dựng. |
| Chấm baseline `M1` (50 câu ngẫu nhiên) và `M4` (30 ý mẫu); đối chiếu baseline `M2` | Trợ giảng trực & Nhóm HHH *(cần xác nhận)* | Ngày 10–25 | Phiếu chấm mẫu đủ mẫu số, công thức khớp Khối B (`M1`–`M4`). |
| Cử trợ giảng trực nhận lỗi & chạy thử 1 ca báo lỗi trọn tuyến (`W2`) | Đội sản phẩm Preclass & Trợ giảng trực *(cần xác nhận)* | Ngày 25–30 | Ca thử đi trọn từ người học đến trợ giảng và đóng đúng hạn; thiếu người nhận lỗi thì chỉ pilot `W1`, chưa đổi `W2`. |

---

## Khai báo sử dụng AI

- **Dùng vào việc gì:** Rà đối chiếu yêu cầu trong `RUBRIC.md`/`RULES.md`, cấu trúc bảng Khối B (`M1`–`M4`) và luật quyết định, kiểm tra nhất quán giữa các mã `A#`–`M#`–ngưỡng 30/60/90 và biên tập ngắn gọn memo.
- **Đã giữ / sửa gì:** Giữ cấu trúc bảng đo lường 2 cấp và thứ tự ưu tiên rủi ro; tự kiểm tra và không đưa bất kỳ số giả lập nào, giữ nguyên trạng thái `Chưa đo` cho `M1`, `M3`, `M4` và giữ đúng số tổng hợp `25/113 (22,1%)` từ Day 20 sau khi được giảng viên đồng ý.
- **Cách kiểm lại:** Tự đối chiếu từng tiêu chí `D1`–`D3`, `M1`–`M2` trong `RUBRIC.md`, kiểm tra khớp ngưỡng với bản thiết kế trên nhánh `levanhoang`, và rà soát không lộ dữ liệu nhạy cảm hay mã học viên trước khi nộp.
