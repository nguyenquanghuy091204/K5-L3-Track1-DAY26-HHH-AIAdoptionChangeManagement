# TEAM — Danh sách thành viên nhóm

**Bắt buộc:** giữ tệp `TEAM.md` ở thư mục gốc của fork nộp bài. Liệt kê đầy đủ mọi thành viên, **bao gồm nhóm trưởng**. Thêm hoặc bớt dòng cho đúng số người thực tế; không để dòng điền mẫu trong bản nộp.

- **Tên nhóm:** HHH
- **Nhóm trưởng:** Nguyễn Quang Huy

## Thành viên

| STT | Họ và tên | MSSV | Vai trò | Phân công |
|---:|---|---|---|---|
| 1 | Nguyễn Quang Huy | 2A202603768 | Nhóm trưởng (Điều phối, Đo lường & Quyết định) | Setup repo & khung file, điều phối chốt phạm vi, thiết kế Khối B (`M1`–`M4`) & luật quyết định, viết `report/decision-memo.md`, tổng hợp `TEAM.md`/`README.md`, merge và nộp bài |
| 2 | Đỗ Minh Hiếu | 2A202603402 | Thành viên (Phạm vi, Chẩn đoán & QA bằng chứng) | Khóa phạm vi (`W1`, `W2`), mô tả triệu chứng, quét 5 vùng, chốt nguyên nhân gốc `A1`–`A2`, soạn câu hỏi phỏng vấn, QA số liệu/ẩn danh và phản biện chéo |
| 3 | Lê Văn Hoàng | 2A202603357 | Thành viên (Workflow & Thiết kế can thiệp) | Chọn framework (ADKAR, Chuỗi kiểm soát tin cậy), Khối A, dựng AS-IS/TO-BE (`W1`, `W2`), ranh giới người–AI, kiểm soát 3 thời điểm, bàn giao và lộ trình 30–60–90 ngày |

## INDIVIDUAL — Đóng góp của từng thành viên

### NguyenQuangHuy-2A202603768

- **Công việc đã làm:** Xác nhận quyền sử dụng lại số tổng hợp Day 20 với giảng viên, mời collaborator, khởi tạo `report/dashboard-v2.md` và `report/decision-memo.md`; thiết kế Khối B (`M1`–`M4` đủ 2 cấp sản phẩm & workflow kèm công thức, baseline/kế hoạch đo, ngưỡng, dữ liệu đo, owner, hành động khi xấu) và luật quyết định Tiếp tục/Sửa/Dừng; đồng bộ lại Khối B và viết `report/decision-memo.md` đủ 5 ý kèm khai báo AI khớp với Mục 1–6 sau khi ghép bài của 3 thành viên; cập nhật `TEAM.md` và thêm liên kết bài nộp vào `README.md`.
- **Minh chứng:** `report/dashboard-v2.md` (Mục 7), `report/decision-memo.md`, `TEAM.md`, `README.md`.
- **Điều đã học:** Biết cách gắn từng nguyên nhân gốc (`A#`) với chỉ số cấp sản phẩm và cấp workflow (`M#`) có công thức tái kiểm được, ưu tiên ngưỡng rủi ro/chất lượng cao hơn mức sử dụng khi ra quyết định, và tách rõ đề xuất có điều kiện khi chưa có dữ liệu pilot.

### DoMinhHieu-2A202603402

- **Công việc đã làm** — Dùng Codex hỗ trợ soạn phạm vi W1–W2, quét năm vùng, lập hai giả thuyết và năm câu hỏi phỏng vấn. Kiểm lại số tổng hợp từ các bảng Day 20 và đối chiếu Khối A với Khối B và memo. Phỏng vấn một học viên (ghi chú `N1`, ẩn danh) và đối chiếu với bảng ADKAR của `A1`; tổng hợp `N2` của Huy vào mục 2.
- **Minh chứng** — [Dashboard mục 1–2](report/dashboard-v2.md), nhánh `minhiuss`, issue #2. Ghi chú phỏng vấn `N1`, `N2` ở mục 2. Khi rà A1 → M2/M4 → memo, phát hiện Khối B và memo còn đề xuất thêm câu gợi trong khi mục 3–6 đã chuyển sang chữa ý ở lớp; báo nhóm và Huy đã đồng bộ lại (commit `a691ed9`).
- **Điều đã học** — 88 người không lưu ý giúp khoanh vùng bước cần kiểm tra. Muốn phân biệt thiếu động lực với khó bắt đầu viết, cần hỏi về lần mở Sổ cụ thể. Bốn lượt hỏi video có kỳ quan sát khác nên không thể dùng để giải thích 88 trường hợp này. `N1` (Knowledge) và `N2` (Desire) chỉ về hai bậc khác nhau, nên chưa đủ để đổi can thiệp: cần thêm ca thứ ba thay vì chọn theo một ca.

### LeVanHoang-2A202603357

- **Công việc đã làm:** phụ trách phần thiết kế can thiệp: chọn ADKAR và Chuỗi kiểm soát tin cậy, dựng AS-IS/TO-BE cho `W1` và `W2`, ranh giới người–AI, kiểm soát ba thời điểm, tuyến bàn giao và lộ trình 30–60–90. Có dùng Claude Code để soạn và rà bản nháp theo rubric.
- **Minh chứng:** `report/dashboard-v2.md` mục 3–6; commit `0f145b4` và các commit sau trên nhánh `levanhoang`; lượt dùng thử Preclass ở Day 20 (ảnh `work/img/snoop-1.png` trong repo Day 20) làm căn cứ dựng AS-IS `W2`.
- **Điều đã học:** cùng một triệu chứng có thể đến từ nhiều nguyên nhân, nên cần xác định bậc đang vướng trước khi chọn can thiệp; đường báo lỗi chỉ có tác dụng khi có người nhận và hạn phản hồi.
