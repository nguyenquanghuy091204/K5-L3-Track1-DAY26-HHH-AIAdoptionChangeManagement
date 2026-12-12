# Dashboard Hành Động v2 · Nhóm HHH

**Công cụ:** trợ giảng AI Snoop trong app Preclass · **Người dùng:** học viên AI20K tự học trước buổi lớp

> **Trạng thái:** Đang hoàn thiện theo phân công 3 nhánh (`minhiuss`, `levanhoang`, `nguyenquanghuy`). Số liệu tổng hợp Day 20 (`25/113 = 22,1%`, kỳ 17–30/11/2026) đã được giảng viên đồng ý cho phép sử dụng lại cho Day 26. Các chỉ số `M1`, `M3`, `M4` đang ở trạng thái **`Chưa đo`** và chưa triển khai pilot thực tế.

## 1. Phạm vi và triệu chứng

Học viên AI20K dùng Snoop để tự kiểm tra cách hiểu bài trước khi đến lớp. Học viên quyết định giữ hay sửa ý của mình. Đội Preclass quản lý dữ liệu và duyệt thử nghiệm. Trợ giảng nhận ca cần người kiểm tra.

| Trường | W1 · Viết một ý trong Sổ hiểu bài | W2 · Hỏi Snoop khi xem video |
|---|---|---|
| Điểm bắt đầu | Học viên mở tab Sổ hiểu bài. | Học viên gửi câu hỏi tại một mốc video. |
| Đầu vào | Ý chính và câu hỏi gợi trong bài được giao, đoạn giảng và cách hiểu của học viên. | Câu hỏi của học viên, video được phép xem và vị trí đang học. |
| Các bước hiện tại | Chọn ý → nghe lại nếu cần → tự viết và lưu → có thể nhờ Snoop nhận xét → tự quyết định sửa. | Snoop trả lời → học viên nghe lại đoạn dẫn nếu có → đối chiếu với câu hỏi, hỏi lại nếu còn vướng. |
| Đầu ra và điểm kết thúc | Học viên có một ý đã lưu để ôn lại. Lưu được ý là xong bước viết, dù chưa nhờ AI nhận xét. Chất lượng diễn đạt được kiểm riêng. | Một lượt kết thúc khi học viên nhận phản hồi. Chỉ coi là giải đáp đạt yêu cầu khi đúng nội dung, có căn cứ và không lộ đáp án bài chưa nộp. |
| Ngoài phạm vi | Ôn thẻ cũ, AI viết hộ, chấm điểm chính thức. | Chat bạn học AI, yêu cầu làm hộ quiz, hỗ trợ tài khoản. |

**W1 · Từ mở Sổ đến lưu ý đầu tiên.** Trong kỳ 17–30/11/2026, **25/113 học viên mở Sổ đã lưu ít nhất một ý (22,1%)**. **88/113** không có ý được lưu trong kỳ. Dữ liệu không cho biết họ đã gõ rồi bỏ hay chưa bắt đầu.

**Cách đếm lại M2.** Theo bộ lọc chính Day 20, loại 79/2.115 tài khoản thuộc nhóm `dev`, `labcoach-k3` hoặc `(không ghi)`. Nhóm cuối là giả định lọc, có thể loại nhầm người học thật. Trong cùng kỳ theo giờ Việt Nam, lấy tập người có sự kiện `so_hieu_bai_opened` ở bảng 08, giao với tập người có ý tạo trong kỳ và nội dung không rỗng ở bảng 07 để lấy tử số. Mẫu số là toàn bộ tập mở Sổ. Mỗi người tính một lần dù mở hay viết nhiều lần.

**W2 · Khi nhận phản hồi.** Nhóm đọc tay bốn lượt hỏi về video trong bảng 05 Day 20 (ba lượt ngày 10/11 và một lượt ngày 18/11/2026), ghi nhận Snoop từ chối hoặc chuyển sang quiz khi người học hỏi khái niệm. Một ca là một cặp hỏi–đáp gốc, hỏi lại tính lượt mới. Chỉ xét kênh `video_question` do Snoop trả lời sau cùng bộ lọc tài khoản. Đây là các ca được chọn để xem xét, chưa có mẫu ngẫu nhiên để tính tỷ lệ lỗi.

## 2. Chẩn đoán năm vùng và nguyên nhân gốc

| Vùng | Nhãn | Tín hiệu quan sát được | Điều còn thiếu |
|---|---|---|---|
| Sẵn sàng | Chưa đủ dữ liệu | Có người dùng được cả Sổ và Snoop. | Chưa xác nhận quyền truy cập ở lớp thử và người trực nhận lỗi. |
| Workflow | Có tín hiệu | W1 mất 88/113 người giữa mở và lưu trong kỳ trên. | Chưa biết họ dừng ở chọn ý, viết hay lưu. |
| Con người | Chưa đủ dữ liệu | Trong 25 người đã viết cùng kỳ, 16 người có ít nhất một ý được nhờ nhận xét từ hai lần trở lên. | Hành vi của người đã viết không cho biết động lực của 88 người còn lại. |
| Tin cậy | Có tín hiệu | Bốn ca W2 nêu trên có phản hồi đáng kiểm tra. Phiếu đánh giá theo ngày không chỉ ra câu cụ thể. | Chưa biết tỷ lệ trả lời đạt chuẩn hoặc lỗi nào đã được xử lý qua kênh khác. |
| Đo lường | Có tín hiệu | Tính được M2 từ sự kiện mở và ý đã lưu. | M1, M3, M4 chưa đo. Không thể suy ra chất lượng từ số lượt dùng. |

### A1 · Người học có thể chưa thấy ích lợi của việc viết trước buổi lớp (W1)

Theo phần rà giao diện công khai của nhóm ngày 12/12/2026, Sổ đã có câu gợi và thông báo không tính điểm, nhưng chưa cho biết ý viết ra sẽ được dùng thế nào trong lớp. Nếu người học thấy việc viết không giúp chuẩn bị cho buổi học, họ có thể bỏ qua ngay cả khi biết cách viết. Tạm chọn **Desire**. Giao diện tháng 12 có thể khác kỳ đo tháng 11 và chưa chắc giống nhau ở mọi lớp.

**Cách phân biệt.** Người học cũng có thể muốn viết nhưng chưa biết một ý đạt yêu cầu trông thế nào. Nếu họ mô tả khó khăn này, thử cho xem một ví dụ ngắn. Nếu họ nêu việc không thấy ích lợi, thử mời họ cho phép trợ giảng chữa ý ẩn danh đầu giờ. Đo lại **M2** trên giao diện hiện tại và theo dõi **M4** để phát hiện viết đối phó. Nếu lời kể phân tán, giữ A1 ở mức giả thuyết và quan sát thêm trước khi chọn can thiệp.

**Phỏng vấn dự kiến ngày 0–10 · chưa có ghi chú thực tế.** Hiếu, Huy và Hoàng mỗi người hỏi một học viên đã mở Sổ nhưng chưa lưu ý. Xin phép trước khi ghi, chỉ tổng hợp vai trò, bối cảnh, bước dừng và lý do do người học tự nêu. Ba trường hợp giúp phân biệt giả thuyết, không dùng để ước lượng tỷ lệ.

1. Lần gần nhất mở Sổ, bạn đang học phần nào và định làm gì?
2. Bạn thấy gì trên màn hình lúc đó?
3. Bạn đã làm gì từ lúc mở đến lúc rời Sổ?
4. Điều gì khiến bạn chuyển sang việc tiếp theo vào lúc ấy?
5. Sau đó bạn đã xử lý phần kiến thức đó thế nào?

### A2 · Phản hồi sai có thể không đến được người sửa (W2)

Ngày 12/12/2026, nhóm thấy nút trả lời và biểu cảm ở từng tin, còn phiếu đánh giá áp dụng cho cả ngày học. Khi thiếu đường chuyển đúng câu và mốc video cho trợ giảng, một câu lệch có thể bị bỏ qua sau khi người học hỏi lại. Điều này giải thích nguy cơ **lỗi không được sửa**. Bốn ca trên chưa đủ xác định vì sao mô hình trả lời sai hoặc giải thích việc bỏ dở W1.

**Cách phân biệt.** Có thể lớp đã nhận lỗi qua kênh riêng mà giao diện công khai không thể hiện. Ngày 25–30, cùng trợ giảng lần theo một ca thử từ lúc báo đến lúc người học nhận đính chính. Nếu tuyến cũ truy được câu, người nhận và thời hạn, ưu tiên làm rõ cách dùng tuyến đó. Nếu thiếu, thử nút báo theo câu. Chấm độc lập 50 câu gốc chọn ngẫu nhiên cho **M1** và theo dõi báo lỗi đóng đúng hạn bằng **M3**. Tách ca thử khỏi số liệu thật, không có báo lỗi thì M3 không có mẫu.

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
