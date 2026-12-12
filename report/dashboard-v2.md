# Dashboard Hành Động v2 · Nhóm HHH

**Công cụ:** trợ giảng AI Snoop trong app Preclass · **Người dùng:** học viên AI20K tự học trước buổi lớp

> **Trạng thái:** Đang hoàn thiện theo phân công 3 nhánh (`minhiuss`, `levanhoang`, `nguyenquanghuy`). Số liệu tổng hợp Day 20 (`25/113 = 22,1%`, kỳ 17–30/11/2026) đã được giảng viên đồng ý cho phép sử dụng lại cho Day 26. Các chỉ số `M1`, `M3`, `M4` đang ở trạng thái **`Chưa đo`** và chưa triển khai pilot thực tế.

## 1. Phạm vi và triệu chứng

*(Đỗ Minh Hiếu phụ trách — nhánh `minhiuss`)*

## 2. Chẩn đoán năm vùng và nguyên nhân gốc

*(Đỗ Minh Hiếu phụ trách — nhánh `minhiuss`)*

## 3. Khối A · Chẩn đoán và can thiệp

*(Lê Văn Hoàng phụ trách — đã có bản nháp trên nhánh `levanhoang`, sẽ merge vào `main`)*

## 4. Workflow trước và sau

*(Lê Văn Hoàng phụ trách — đã có bản nháp trên nhánh `levanhoang`, sẽ merge vào `main`)*

## 5. Kiểm soát và bàn giao

*(Lê Văn Hoàng phụ trách — đã có bản nháp trên nhánh `levanhoang`, sẽ merge vào `main`)*

## 6. Lộ trình 30–60–90 ngày

*(Lê Văn Hoàng phụ trách — đã có bản nháp trên nhánh `levanhoang`, sẽ merge vào `main`)*

## 7. Khối B · Đo lường và quyết định

### 7.1. Bảng chỉ số đo lường (2 cấp: Sản phẩm & Workflow)

**Quy tắc so sánh trước–sau:**
- Giữ nguyên đơn vị quan sát (học viên duy nhất mở Sổ trong kỳ, đã loại tài khoản test/UAT/nội bộ; 1 người mở nhiều lần chỉ tính 1) và giữ nguyên bộ tiêu chí chấm QA giữa các kỳ.
- Tách riêng **đầu ra AI thô** (chấm ở `M1`) với **đầu ra sau khi trợ giảng sửa** (theo dõi qua `M3`).
- Không điền `0%` hay `100%` khi mẫu số bằng 0; không coi số `Chưa đo` hay mục tiêu kỳ vọng là kết quả thực tế.

| Mã & Cấp | Liên kết Khối A | Định nghĩa, công thức & đơn vị | Baseline | Target & ngưỡng kích hoạt | Kỳ đo & mẫu tối thiểu | Dữ liệu đo (cách tái kiểm) | Owner | Hành động cụ thể nếu xấu |
|---|---|---|---|---|---|---|---|---|
| **`M1`** · Cấp sản phẩm | `A2` (`W2`) | **Tỷ lệ câu trả lời của Snoop đạt tiêu chí kiểm tra** = `(Số câu trả lời AI thô đạt đủ 3 tiêu chí: đúng nội dung bài giảng, có đoạn căn cứ, không lộ đáp án bài chưa nộp) / (Tổng số câu trong mẫu kiểm)` × 100%. | **`Chưa đo`** *(Kế hoạch đo: trợ giảng trực chấm mẫu ngẫu nhiên 50 câu trong Ngày 10–25 tính từ Ngày 0 trước khi mở pilot, dùng cùng bộ 3 tiêu chí).* | **Target (Ngày 60 & 90):** `≥ 85%`. **Ngưỡng xấu:** `< 85%` hoặc phát hiện `≥ 1` lỗi nghiêm trọng. | Kiểm mẫu hằng tuần trong pilot; chốt kỳ 30 ngày (Ngày 30, 60, 90). Mẫu: **50 câu chọn ngẫu nhiên/kỳ**. | Log hỏi–đáp Snoop đã ẩn danh trong `05_tutor_chat.csv` (`ma_tin`, `ngay_hoc`, `video`, `vi_tri_trong_video_giay`, `cau_hoc_vien_viet`, `cau_ai_tra_loi`) + phiếu chấm QA của trợ giảng. | Trợ giảng trực *(chấm QA)* & Đội sản phẩm Preclass *(xử lý kỹ thuật — cần xác nhận)* | Nếu `M1 < 85%`: thu hẹp phạm vi pilot, phân loại lỗi để sửa prompt/ngữ cảnh rồi chấm lại mẫu 50 câu. Nếu có `≥ 1` lỗi nghiêm trọng hoặc `≥ 3` lỗi cùng loại/7 ngày ở 1 phần bài: **tắt Snoop ở phần bài đó**, chuyển sang hỏi trợ giảng. |
| **`M2`** · Cấp workflow | `A1` (`W1`) | **Tỷ lệ chuyển đổi mở Sổ → viết ý** = `(Số học viên duy nhất viết ≥ 1 ý chính trong Sổ hiểu bài) / (Số học viên duy nhất mở tab Sổ hiểu bài trong kỳ)` × 100%. *(Đã lọc tài khoản test/nội bộ; 1 người mở nhiều lần chỉ tính 1).* | **`25/113 (22,1%)`** *(Nguồn: số tổng hợp Day 20, kỳ 17–30/11/2026, đã lọc 79 TK test/UAT/nội bộ; đã được giảng viên đồng ý dùng lại).* | **Ngày 60:** `> 22,1%` *(cao hơn baseline)*. **Ngày 90:** `≥ 32,1%` *(tăng ≥ 10 điểm % so với baseline)*. **Ngưỡng xấu:** `≤ baseline`. | Chốt theo chặng 30 ngày (Ngày 30, 60, 90). Mẫu tối thiểu: **`≥ 30` học viên mở Sổ/kỳ** *(chưa đủ thì kéo dài kỳ đo, không kết luận)*. | Bảng sự kiện `08_notebook_events.csv` (`su_kien = so_hieu_bai_opened`) và bảng lưu ý `07_notebook_entries.csv` đã lọc TK test, tổng hợp theo `ma_hv` duy nhất. | Đội sản phẩm Preclass *(xuất số tổng hợp)* & Nhóm HHH *(tổng hợp — cần xác nhận)* | Nếu Ngày 60 `M2 ≤ 22,1%`: không mở rộng, quay lại bảng ADKAR ở Mục 3 để rà lại bậc vướng (Awareness/Desire/Knowledge) và đổi can thiệp `W1`. Nếu Ngày 90 vẫn `< 32,1%` sau 1 vòng sửa: **dừng câu gợi mở**, quay về Sổ hiện tại. |
| **`M3`** · Cấp workflow | `A2` (`W2`) | **Tỷ lệ báo lỗi được phản hồi đúng hạn** = `(Số báo lỗi trợ giảng đóng trong 1 ngày làm việc hoặc trước buổi lớp của bài đó nếu buổi lớp đến sớm hơn) / (Tổng số báo lỗi nhận được trong kỳ)` × 100%. *(Nếu mẫu số = 0: ghi **`Không có mẫu`**, không ghi `0%` hay `100%`).* | **`Chưa đo`** *(Hiện chưa có nút báo lỗi; chạy thử tuyến báo lỗi trong Ngày 25–30 tính từ Ngày 0 trước khi mở pilot).* | **Target (Ngày 60 & 90):** `≥ 90%`. **Ngưỡng xấu:** `< 90%` hoặc có ca quá hạn không chuyển trưởng nhóm trợ giảng. | Theo dõi hằng tuần; chốt kỳ 30 ngày. Khi 0 báo lỗi: ghi `Không có mẫu`, dựa vào `M1` và kiểm tra độ hiển thị của nút báo lỗi. | Hàng đợi báo lỗi đã ẩn danh *(đề xuất thiết kế trường log mới cho TO-BE vì data 30/11 chưa có sự kiện báo lỗi: thời điểm báo, thời điểm đóng, `ngay_hoc`/`video`, loại lỗi, trạng thái chuyển quá hạn — không lưu tên/liên hệ cá nhân)*. | Trợ giảng trực & Trưởng nhóm trợ giảng *(cần xác nhận)* | Nếu `M3 < 90%`: kích hoạt tuyến quá hạn (chuyển trưởng nhóm trợ giảng + gom câu hỏi giải đáp đầu buổi lớp); giữ nguyên phạm vi 1 lớp pilot để cân tải trợ giảng, không mở rộng thêm lớp. |
| **`M4`** · Cấp workflow *(canh chừng chất lượng)* | `A1` (`W1`) | **Tỷ lệ ý tự diễn đạt đạt chuẩn** = `(Số ý do học viên tự diễn đạt bằng lời mình, không chép nguyên văn câu gợi mở hay bài giảng) / (Tổng số ý trong mẫu kiểm)` × 100%. | **`Chưa đo`** *(Kế hoạch đo: chấm mẫu ngẫu nhiên 30 ý đã viết — hoặc toàn bộ ý nếu `< 30` — trong Ngày 10–25 tính từ Ngày 0 trước khi bật câu gợi mở).* | **Target (Ngày 60 & 90):** **không giảm** so với baseline. **Ngưỡng xấu:** giảm `> 5 điểm %` so với baseline. | Chốt theo chặng 30 ngày (Ngày 30, 60, 90). Mẫu: **30 ý chọn ngẫu nhiên/kỳ** *(hoặc toàn bộ nếu `< 30` ý)*. | Nội dung ý đã ẩn danh trong `07_notebook_entries.csv` (`hoc_vien_viet`, `module`, `y_chinh`) + phiếu chấm 2 tiêu chí (không chép câu gợi mở, không chép nguyên văn slide/transcript). | Trợ giảng trực *(chấm mẫu)* & Nhóm HHH *(tổng hợp — cần xác nhận)* | Nếu `M2` tăng nhưng `M4` giảm `> 5 điểm %` (dấu hiệu viết đối phó): sửa lại 3 câu gợi mở theo hướng yêu cầu nêu ví dụ cá nhân; không công nhận `M2` tăng là đạt mục tiêu. |

### 7.2. Luật và mốc ra quyết định (Tiếp tục / Sửa / Dừng)

**Thứ tự ưu tiên khi chỉ số trái chiều:** `Lỗi nghiêm trọng` → `M1` & `M3` (Tin cậy & Vận hành) → `M4` (Chất lượng tự diễn đạt) → `M2` (Chuyển đổi mở Sổ → viết). **Nhiều người viết hơn không bù được cho câu trả lời AI sai hoặc ý viết đối phó.**

*Định nghĩa lỗi nghiêm trọng:* Snoop khẳng định chắc chắn điều trái với bài giảng, hoặc đưa đáp án của bài chưa nộp.

| Quyết định | Thứ tự xét | Điều kiện / sự cố kích hoạt | Kỳ đo / thời điểm | Hành động bắt buộc | Owner & mốc kiểm lại |
|---|---|---|---|---|---|
| **DỪNG** *(tắt cục bộ hoặc dừng can thiệp)* | **1 (Ưu tiên cao nhất)** | • Có `≥ 1` **lỗi nghiêm trọng**.<br>• Hoặc `≥ 3` lỗi cùng loại ở cùng 1 phần bài trong 7 ngày.<br>• Hoặc sau vòng sửa Ngày 90, `M2` vẫn `< 32,1%` (`< baseline + 10 điểm %`) dù chất lượng đạt. | Kích hoạt **ngay khi phát hiện** (với lỗi nghiêm trọng/lặp) hoặc tại mốc **Ngày 90**. | • **Tắt ngay Snoop** ở phần bài lỗi, bật đường chuyển hỏi trợ giảng và gửi câu đính chính cho người hỏi.<br>• Nếu dừng ở Ngày 90: gỡ 3 câu gợi mở, quay về Sổ hiện tại, lưu tổng kết nguyên nhân. | Đội sản phẩm thao tác tắt; Người phụ trách sản phẩm Preclass phê duyệt *(cần xác nhận)*. Chỉ mở lại sau khi kiểm mẫu đạt `M1 ≥ 85%` và `0` lỗi nghiêm trọng. |
| **SỬA** *(chuẩn bị nền / giữ pilot nhỏ, chưa mở rộng)* | **2** | • Ở Ngày 30: chưa đủ baseline (`M1`, `M2`, `M4`) hoặc chưa có trợ giảng trực xác nhận nhận lỗi.<br>• Ở Ngày 60: `M1 < 85%`, hoặc `M3 < 90%`, hoặc `M4` giảm `> 5 điểm %`, hoặc `M2 ≤ 22,1%`.<br>• Ở Ngày 90: chưa có owner vận hành chính thức, hoặc `M1`/`M3`/`M4` còn tụt ngưỡng (chưa tới mức dừng toàn bộ).<br>• Mẫu `M2 < 30` học viên mở Sổ trong kỳ. | Tại mốc **Ngày 30**, **Ngày 60**, **Ngày 90**, hoặc kiểm tuần khi có chỉ số tụt ngưỡng. | • Không mở rộng sang lớp khác.<br>• Thiếu người nhận lỗi → chỉ thử `W1`, chưa đổi `W2`.<br>• `M1`/`M3` thấp → thu hẹp phạm vi, sửa ngữ cảnh/cân tải trợ giảng (hoặc tắt cục bộ phần lỗi).<br>• `M2` không tăng hoặc `M4` giảm → rà lại bảng ADKAR và chỉnh câu gợi mở.<br>• Thiếu owner vận hành ở Ngày 90 → giữ nguyên phạm vi kiểm soát, không mở rộng.<br>• Thiếu mẫu `M2` → kéo dài kỳ đo. | Người phụ trách sản phẩm Preclass quyết định; Đội sản phẩm & Trợ giảng trực thực hiện *(cần xác nhận)*. Kiểm lại sau **30 ngày** (hoặc sau 7 ngày với lỗi kỹ thuật). |
| **TIẾP TỤC** *(tách rõ Pilot vs Mở rộng)* | **3** | • **Tiếp tục pilot 1 lớp (Ngày 30 → 60):** chốt `A1`, đủ baseline `M1`/`M2`/`M4`, có trợ giảng trực và 1 ca báo lỗi thử đi trọn tuyến.<br>• **Mở rộng nhiều lớp (Ngày 90):** `0` lỗi nghiêm trọng chưa xử lý, `M1 ≥ 85%`, `M3 ≥ 90%` *(nếu có mẫu)*, `M4` không giảm, `M2 ≥ 32,1%` *(trên `≥ 30` người mở Sổ)*, và **có owner vận hành chính thức**. | Tại mốc **Ngày 30**, **Ngày 60**, **Ngày 90**. | • Ngày 30 → 60: bật câu gợi mở (`W1`) và nút báo lỗi (`W2`) trong 1 lớp pilot kèm kiểm mẫu `M1` hằng tuần.<br>• Ngày 90: mở rộng sang các lớp tiếp theo với lịch trực báo lỗi và QA định kỳ. | Người phụ trách sản phẩm Preclass phê duyệt *(cần xác nhận)*. Duy trì theo dõi `M1`–`M4` hằng tuần sau mở rộng. |
