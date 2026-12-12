# Dashboard Hành Động v2 · Nhóm HHH

**Công cụ:** trợ giảng AI Snoop trong app Preclass · **Người dùng:** học viên AI20K tự học trước buổi lớp

> **Trạng thái:** Bản đồng bộ đủ 7 mục của nhóm HHH. Số liệu tổng hợp Day 20 (`25/113 = 22,1%`, kỳ 17–30/11/2026) đã được giảng viên đồng ý cho phép sử dụng lại cho Day 26. Các chỉ số `M1`, `M3`, `M4` đang ở trạng thái **`Chưa đo`** và chưa triển khai pilot thực tế.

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

**Phỏng vấn · 2/3 ghi chú.** Hiếu, Huy và Hoàng mỗi người hỏi một học viên đã mở Sổ nhưng chưa lưu ý. Xin phép trước khi ghi, chỉ tổng hợp vai trò, bối cảnh, bước dừng và lý do do người học tự nêu. Ba trường hợp giúp phân biệt giả thuyết, không dùng để ước lượng tỷ lệ.

| Ghi chú | Bối cảnh | Bước dừng | Lý do người học tự nêu | Bậc ADKAR gợi ý |
|---|---|---|---|---|
| **N1** · Hiếu hỏi, 12/12/2026 | Học viên AI20K, vừa xem đoạn về đánh giá câu trả lời của AI, mở Sổ để ghi chỗ mình hay lẫn (câu nghe hợp lý với câu có căn cứ). Thấy câu hỏi gợi, ô "Theo mình thì…" và dòng "1–3 câu là đủ". | Đã chọn ý, nghe lại đoạn giảng, gõ được nửa câu rồi xóa vì thấy chung chung; chuyển sang quiz. | Phân vân nên giải thích lại khái niệm hay lấy một câu AI trả lời sai rồi chỉ ra chỗ sai; còn khoảng 10 phút. Định tối quay lại nhưng quên mở Sổ, chỉ ghi một dòng vào điện thoại. | **Knowledge** (chưa biết một ý đạt yêu cầu trông thế nào). Có muốn viết, nên không khớp Desire. |
| **N2** · Huy | Học viên AI20K, vừa xem xong video bài chuẩn bị trước giờ lớp, mở tab Sổ hiểu bài để xem có cần làm không. Thấy câu hỏi gợi và dòng "Không tính vào điểm hay mức nắm vững". | Đọc lướt 1 ý chính, chưa bấm vào ô viết, đóng tab chuyển sang làm quiz của bài. | Thấy ghi không tính điểm và không biết viết xong có ai đọc hay dùng lại trên lớp không; thời gian chuẩn bị trước giờ lớp ít nên ưu tiên làm quiz trước. | **Desire** (chưa thấy ích lợi của việc viết trước buổi lớp). |
| **N3** · Hoàng | *Chưa có — đến hạn nộp chưa nhận được ghi chú (chưa phản hồi tin nhắn nhóm). Bổ sung ở Ngày 0–10.* | | | |

**N1 nói gì về A1.** Ca này đi ngược giả thuyết Desire: người học có lý do để viết, nhưng dừng ở chỗ chọn dạng ý, đúng dòng Knowledge ("Không thấy ví dụ một ý đạt yêu cầu"). Thời gian ngắn và không có lời nhắc quay lại cũng góp phần. Một ca chưa đủ để đổi can thiệp.

**N2 nói gì về A1.** N2 dừng trước khi bấm viết vì không thấy ý viết ra được ai đọc hay dùng lại ở lớp, khớp giả thuyết Desire. N1 và N2 chỉ về hai bậc khác nhau, nên giữ can thiệp Desire (chữa ý ở lớp) và giữ nhánh Knowledge làm dự phòng. N3 sẽ phân xử: nếu N3 dừng ở chọn dạng ý, thêm một ví dụ ngắn trước khi pilot; nếu N3 nêu không thấy ích lợi, giữ Desire.

1. Lần gần nhất mở Sổ, bạn đang học phần nào và định làm gì?
2. Bạn thấy gì trên màn hình lúc đó?
3. Bạn đã làm gì từ lúc mở đến lúc rời Sổ?
4. Điều gì khiến bạn chuyển sang việc tiếp theo vào lúc ấy?
5. Sau đó bạn đã xử lý phần kiến thức đó thế nào?

### A2 · Phản hồi sai có thể không đến được người sửa (W2)

Ngày 12/12/2026, nhóm thấy nút trả lời và biểu cảm ở từng tin, còn phiếu đánh giá áp dụng cho cả ngày học. Khi thiếu đường chuyển đúng câu và mốc video cho trợ giảng, một câu lệch có thể bị bỏ qua sau khi người học hỏi lại. Điều này giải thích nguy cơ **lỗi không được sửa**. Bốn ca trên chưa đủ xác định vì sao mô hình trả lời sai hoặc giải thích việc bỏ dở W1.

**Cách phân biệt.** Có thể lớp đã nhận lỗi qua kênh riêng mà giao diện công khai không thể hiện. Ngày 25–30, cùng trợ giảng lần theo một ca thử từ lúc báo đến lúc người học nhận đính chính. Nếu tuyến cũ truy được câu, người nhận và thời hạn, ưu tiên làm rõ cách dùng tuyến đó. Nếu thiếu, thử nút báo theo câu. Chấm độc lập 50 câu gốc chọn ngẫu nhiên cho **M1** và theo dõi báo lỗi đóng đúng hạn bằng **M3**. Tách ca thử khỏi số liệu thật, không có báo lỗi thì M3 không có mẫu.

## 3. Khối A · Chẩn đoán và can thiệp

| Mã | Triệu chứng, vùng, workflow | Nguyên nhân gốc và bằng chứng | Framework | Can thiệp chính | Owner và dấu hiệu hoàn thành | Chỉ số |
|---|---|---|---|---|---|---|
| `A1` | Người học mở Sổ hiểu bài nhưng không viết ý nào. Vùng Con người, `W1`, bước bắt đầu viết. | **Giả thuyết:** người học chưa thấy lý do để viết, vì ý viết ra không được dùng vào việc gì sau đó. **Căn cứ:** (1) Day 20, 17–30/11/2026, đã lọc tài khoản test: 88/113 người mở Sổ không viết ý nào, nhưng 16/25 người đã viết nhờ Snoop nhận xét từ 2 lần trở lên; (2) giao diện ngày 12/12/2026 đã có câu hỏi gợi và lời mời viết, đồng thời ghi "Không tính vào điểm hay mức nắm vững". **Hạn chế:** log không cho biết lý do dừng; giao diện có thể đã đổi sau kỳ đo. *Chờ phỏng vấn.* | ADKAR, tạm đặt ở bậc Desire | Dùng ý trong Sổ để mở đầu buổi lớp: trợ giảng chọn 3 ý ẩn danh, chữa trong 5 phút. Lời mời viết trong app nói rõ điều này. | Trợ giảng phụ trách lớp và đội sản phẩm *(cần xác nhận)*. Xong khi một buổi lớp đã chữa 3 ý lấy từ Sổ. | `M2`, `M4` |
| `A2` | Snoop có lúc từ chối nhầm hoặc trả lời sang câu quiz khi người học hỏi khái niệm. Vùng Tin cậy, `W2`, bước nhận câu trả lời. | **Giả thuyết:** người học không có cách báo sai cho từng câu trả lời, nên lỗi không tới được người có thể sửa. **Căn cứ** (Day 20): khi đọc tay, nhóm gặp 4 ca từ chối nhầm hoặc lệch sang quiz; giao diện ngày 12/12/2026 chỉ cho trả lời lại hoặc thả icon ở từng câu; phiếu chấm Trợ giảng AI là theo ngày học, không gắn với câu nào. **Hạn chế:** vài ca chọn để đọc, không phải mẫu ngẫu nhiên, nên chưa biết tỷ lệ. *Chờ đo `M1`.* | Chuỗi kiểm soát tin cậy | Thêm nút "Câu trả lời chưa đúng" để chuyển câu hỏi kèm ngữ cảnh cho trợ giảng. | Trợ giảng trực *(cần xác nhận)*. Xong khi một báo lỗi thử đi trọn từ người học tới trợ giảng và quay lại. | `M1`, `M3` |

`A2` không giải thích việc bỏ dở ở `W1`. Đây là hai vấn đề ở hai workflow, cần đo riêng.

### Framework thay đổi thiết kế thế nào

**ADKAR cho `A1`.** Bản nháp đầu đặt điểm vướng ở Ability và định thêm câu gợi mở. Khi đối chiếu từng bậc với giao diện hiện tại, nhóm thấy app đã hỗ trợ bậc đó, nên đổi can thiệp. Nhóm chưa chấm điểm 1–5 vì chưa có phỏng vấn.

| Bậc | App hiện đã có gì | Còn thiếu gì | Can thiệp nếu phỏng vấn cho thấy vướng ở đây |
|---|---|---|---|
| Awareness | Lời mời viết sau đoạn giảng, cuối phần, sau quiz | Chưa rõ người học có để ý không | Giảm còn một lời mời, đặt ở cuối phần |
| **Desire** | Nói rõ không tính điểm | **Không thấy chỗ nào cho biết ý viết ra sẽ được dùng làm gì** | **Dùng ý trong Sổ để mở đầu buổi lớp** *(đang chọn)* |
| Knowledge | Câu hỏi gợi cho từng ý; "1–3 câu là đủ" | Không thấy ví dụ một ý đạt yêu cầu | Thêm một ví dụ ngắn |
| Ability | Nghe lại đoạn giảng; ô viết mở sẵn "Theo mình thì…" | Chưa rõ | Cho bắt đầu bằng một câu điền tiếp |
| Reinforcement | Snoop nhận xét; nhắc ôn lại | Không có phản hồi từ người thật | Trợ giảng phản hồi ý được chọn ở lớp |

Nhóm chọn Desire vì đây là bậc đứng trước nhất còn thấy thiếu rõ. Nếu phỏng vấn chỉ ra bậc khác, đổi can thiệp theo bảng trước khi pilot.

**Chuỗi kiểm soát tin cậy cho `A2`.** Theo dấu lỗi qua ba thời điểm cho thấy lỗ hổng nằm **sau** khi Snoop trả lời: Snoop đã có thể kèm mốc bài giảng làm căn cứ, nhưng người học không báo sai được cho từng câu. Phiếu chấm theo ngày cho biết mức hài lòng chung, không chỉ ra câu nào cần sửa. Vì vậy can thiệp chính là đường báo lỗi có người nhận, thay vì chỉ sửa prompt.

## 4. Workflow trước và sau

AS-IS dựa trên hai nguồn:
- **Day 20:** lượt dùng thử của nhóm, có ảnh chụp một lượt hỏi Snoop do Lê Văn Hoàng thực hiện.
- **12/12/2026:** đọc chữ hiển thị và nút bấm dành cho người học trong mã giao diện công khai của Preclass, không đăng nhập. Cách này cho biết app có gì, không cho biết người học dùng ra sao; một số phần có thể chưa bật cho mọi lớp.

### `W1` · Viết một ý trong Sổ hiểu bài

| Mục | AS-IS | TO-BE |
|---|---|---|
| Bắt đầu | Người học mở tab Sổ hiểu bài, nằm cạnh tab Trao đổi và có số ý đã viết (ví dụ `0/3`) | Giữ nguyên |
| Bước 1 | Chọn một ý soạn sẵn; có thể nghe lại đoạn giảng | Giữ nguyên; lời mời viết ghi rõ: "Trợ giảng sẽ chữa 3 ý ở đầu buổi lớp, không nêu tên" |
| Bước 2 | Đọc câu hỏi gợi, viết 1–3 câu bằng lời của mình. **Điểm nghẽn:** 88/113 người mở Sổ không qua bước này (kỳ 17–30/11) | Giữ nguyên cách viết; **người học chọn có cho dùng ý ở lớp hay không** |
| Bước 3 | Bấm nhờ Snoop nhận xét (từ 15 ký tự, có giới hạn lượt mỗi ngày) | Giữ nguyên |
| Bước 4 | Tự quyết có sửa lại không | Giữ nguyên; thêm nút báo nhận xét chưa đúng |
| Sau khi viết | Không thấy việc nào dùng lại ý đã viết ở lớp | **Trước buổi lớp, trợ giảng đọc các ý được phép dùng, chọn 3 ý và chữa trong 5 phút đầu giờ** |
| Kết thúc | Có ít nhất một ý do người học viết được lưu | Giữ nguyên để so trước–sau |
| Bàn giao | Không thấy bước chuyển cho trợ giảng | App gửi các ý được phép dùng cho trợ giảng trước buổi lớp 1 ngày. Không đủ 3 ý thì chữa số ý có được |
| Đường lui | Hết lượt nhận xét thì bài viết vẫn được lưu | Snoop lỗi: ý vẫn được lưu, trợ giảng vẫn chọn được để chữa |

### `W2` · Hỏi Snoop khi xem video

| Mục | AS-IS | TO-BE |
|---|---|---|
| Bắt đầu | Người học gửi câu hỏi tại một vị trí trong video | Giữ nguyên |
| Bước 1 | Snoop trả lời theo bài giảng. Lượt quan sát được có kèm 5 mốc thời gian để bấm nghe lại; chưa kiểm có phải câu nào cũng có | Mọi câu trả lời đều phải kèm mốc; không có căn cứ thì nói rõ |
| Bước 2 | Người học tự đánh giá đúng sai | Giữ nguyên; người học mở mốc căn cứ để đối chiếu |
| Bước 3 | Câu trả lời lệch: hỏi lại hoặc bỏ qua. Không có nút báo sai cho từng câu. **Điểm nghẽn** | **Bấm "Câu trả lời chưa đúng"; câu hỏi chuyển cho trợ giảng** |
| Kết thúc | Người học nhận câu trả lời cho câu đã hỏi | Giữ nguyên; người học xác nhận đã được giải đáp, hoặc trợ giảng đã phản hồi |
| Bàn giao | Phần giới thiệu Snoop ghi câu vượt phạm vi bài được đánh dấu để giảng viên xem lại; không thấy hạn hay phản hồi cho người hỏi | Theo bảng bàn giao ở mục 5 |
| Đường lui | Không rõ | Xem lại đoạn giảng và mang câu hỏi lên lớp |

### Ranh giới người và AI

| Việc | Ai làm | Ai quyết định cuối |
|---|---|---|
| Viết ý trong Sổ | Người học. Snoop **không** viết hộ, kể cả khi được yêu cầu | Người học |
| Chọn và chữa 3 ý ở lớp | Trợ giảng. Snoop **không** tự chọn | Trợ giảng |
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
| **Chuẩn:** người học mở Sổ sau khi xem video | Người học viết 1–3 câu → Snoop nhận xét → người học sửa và cho phép dùng → trợ giảng chọn chữa ở lớp | Người học với ý viết; trợ giảng với phần chữa |
| **Thiếu dữ liệu:** câu hỏi không gắn với bài hay vị trí nào | Snoop hỏi lại đang nói tới phần nào → vẫn thiếu thì báo chưa đủ căn cứ → chuyển trợ giảng nếu người học đồng ý | Trợ giảng trực |
| **Sai nhưng nghe hợp lý:** Snoop giải thích trôi chảy nhưng trái bài giảng | Người học mở căn cứ và báo lỗi → trợ giảng xác nhận → tắt Snoop ở phần bài → gửi câu đã sửa | Trợ giảng trực; người phụ trách sản phẩm quyết định mở lại |

**Lỗ hổng còn lại:** ở ca thứ ba, người học có thể không nhận ra lỗi. Vì vậy trợ giảng vẫn kiểm mẫu ngẫu nhiên hằng tuần, không chỉ đọc các ca được báo.

## 6. Lộ trình 30–60–90 ngày

Ngày 0 là ngày Preclass đồng ý thử. Phạm vi thử: một lớp, các bài lớp đó học trong thời gian pilot. Người quyết định ở cả ba mốc là người phụ trách sản phẩm Preclass *(cần xác nhận)*.

| Mốc | Việc phải xong | Phụ trách | Dữ liệu cần xem | Điều kiện qua | Nếu không qua |
|---|---|---|---|---|---|
| **Ngày 30** · Nền và baseline | Chốt nguyên nhân `A1`. Đo baseline `M1`, `M4`; đo lại `M2` trên giao diện hiện tại, đối chiếu 25/113 = 22,1%. Cử trợ giảng nhận lỗi. Chạy thử đường báo lỗi. | Nhóm HHH chẩn đoán và đo; đội sản phẩm dựng; trợ giảng nhận lỗi | Ghi chú phỏng vấn; mẫu ngẫu nhiên 50 câu trả lời; số người mở và viết | Đủ baseline; có người nhận lỗi; báo lỗi thử đi trọn tuyến | Không mở pilot. Thiếu người nhận lỗi thì chỉ thử `W1`, chưa đổi `W2`. |
| **Ngày 60** · Pilot nhỏ | Trợ giảng chữa 3 ý đầu mỗi buổi lớp. Bật lời mời viết mới và nút báo lỗi ở phạm vi thử. Kiểm mẫu hằng tuần. | Đội sản phẩm; trợ giảng trực | `M1`–`M4` của pilot | 0 lỗi nghiêm trọng chưa xử lý; `M1` ≥ 85%; `M3` ≥ 90% (nếu có báo lỗi); `M2` > 22,1%; `M4` không giảm quá 5 điểm % | `M1` hoặc `M3` thấp: thu hẹp phạm vi, sửa rồi đo lại. Có lỗi nghiêm trọng: tắt Snoop ở phần bài đó. `M2` không tăng hoặc `M4` giảm quá 5 điểm %: quay lại bảng ADKAR và đổi can thiệp `W1`. |
| **Ngày 90** · Quyết định | So trước–sau cùng định nghĩa. Chốt người vận hành. | Người phụ trách sản phẩm; nhóm HHH tổng hợp | `M1`–`M4`; tải công việc của trợ giảng | Giữ điều kiện ngày 60; `M2` ≥ 32,1% (baseline + 10 điểm %) trên ít nhất 30 người mở Sổ; `M4` không giảm; có người vận hành | Chất lượng đạt nhưng `M2` chưa đạt: sửa thêm một vòng 30 ngày. Vẫn không đạt: dừng phần chữa ý ở lớp, trở về Sổ hiện tại. Không có người vận hành: không mở rộng. `M1`, `M3` hoặc `M4` tụt ngưỡng: không mở rộng, giữ một lớp để sửa rồi kiểm lại sau 30 ngày. Có lỗi nghiêm trọng: tắt Snoop ở phần bài đó. |

**Cách so trước–sau**
- Mỗi kỳ chấm `M1` trên 50 câu chọn ngẫu nhiên, cùng một bộ tiêu chí.
- Cần ít nhất 30 người mở Sổ mới kết luận về `M2`. Chưa đủ thì kéo dài kỳ đo, không kết luận.
- Con số 22,1% đo ở kỳ 17–30/11, khi giao diện có thể khác. Nếu `M2` đo lại ở Ngày 30 khác 22,1%, dùng số đo lại làm baseline; mốc Ngày 60 là cao hơn baseline đó và Ngày 90 là cộng 10 điểm %.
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
| **`M1`** · Cấp sản phẩm | `A2` (`W2`) | **Tỷ lệ câu trả lời của Snoop đạt tiêu chí kiểm tra** = `(Số câu trả lời AI thô đạt đủ 3 tiêu chí: đúng nội dung bài giảng, có đoạn căn cứ, không lộ đáp án bài chưa nộp) / (Tổng số câu trong mẫu kiểm)` × 100%. | **`Chưa đo`** *(Kế hoạch đo: trợ giảng trực chấm mẫu ngẫu nhiên 50 câu trong Ngày 10–25 tính từ Ngày 0 trước khi mở pilot, dùng cùng bộ 3 tiêu chí).* | **Target (Ngày 60 & 90):** `≥ 85%`. **Ngưỡng xấu:** `< 85%` hoặc phát hiện `≥ 1` lỗi nghiêm trọng. | Kiểm mẫu hằng tuần trong pilot; chốt kỳ 30 ngày (Ngày 30, 60, 90). Mẫu: **50 câu chọn ngẫu nhiên/kỳ**. | Log hỏi–đáp Snoop đã ẩn danh trong `05_tutor_chat.csv` (`ma_tin`, `ngay_hoc`, `video`, `vi_tri_trong_video_giay`, `cau_hoc_vien_viet`, `cau_ai_tra_loi`) + phiếu chấm QA của trợ giảng. | Trợ giảng trực *(chấm QA)* & Đội sản phẩm Preclass *(xử lý kỹ thuật — cần xác nhận)* | Nếu `M1 < 85%`: thu hẹp phạm vi pilot, phân loại lỗi để sửa prompt/ngữ cảnh rồi chấm lại mẫu 50 câu. Nếu có `≥ 1` lỗi nghiêm trọng hoặc `≥ 3` lỗi cùng loại/7 ngày ở 1 phần bài: **tắt Snoop ở phần bài đó**, chuyển sang hỏi trợ giảng. |
| **`M2`** · Cấp workflow | `A1` (`W1`) | **Tỷ lệ chuyển đổi mở Sổ → viết ý** = `(Số học viên duy nhất viết ≥ 1 ý chính trong Sổ hiểu bài) / (Số học viên duy nhất mở tab Sổ hiểu bài trong kỳ)` × 100%. *(Đã lọc tài khoản test/nội bộ; 1 người mở nhiều lần chỉ tính 1).* | **`25/113 (22,1%)`** *(Nguồn: số tổng hợp Day 20, kỳ 17–30/11/2026, đã lọc 79 TK test/UAT/nội bộ; đã được giảng viên đồng ý dùng lại. Đo lại ở Ngày 30 trên giao diện hiện tại để làm baseline nếu khác 22,1%).* | **Ngày 60:** `> 22,1%` *(hoặc `> baseline` đo lại ở Ngày 30)*. **Ngày 90:** `≥ 32,1%` *(tăng `≥ 10 điểm %` so với baseline đang dùng)*. **Ngưỡng xấu:** `≤ baseline`. | Chốt theo chặng 30 ngày (Ngày 30, 60, 90). Mẫu tối thiểu: **`≥ 30` học viên mở Sổ/kỳ** *(chưa đủ thì kéo dài kỳ đo, không kết luận)*. | Bảng sự kiện `08_notebook_events.csv` (`su_kien = so_hieu_bai_opened`) giao với bảng lưu ý `07_notebook_entries.csv` (ý tạo trong kỳ, nội dung không rỗng) đã lọc TK test, tổng hợp theo `ma_hv` duy nhất *(khớp quy tắc đếm ở Mục 1)*. | Đội sản phẩm Preclass *(xuất số tổng hợp)* & Nhóm HHH *(tổng hợp — cần xác nhận)* | Nếu Ngày 60 `M2 ≤ baseline`: không mở rộng, quay lại bảng ADKAR ở Mục 3 để rà lại bậc vướng (Awareness/Desire/Knowledge) và đổi can thiệp `W1`. Nếu Ngày 90 vẫn `< baseline + 10 điểm %` sau 1 vòng sửa: **dừng phần chữa ý ở lớp**, trở về Sổ hiện tại. |
| **`M3`** · Cấp workflow | `A2` (`W2`) | **Tỷ lệ báo lỗi được phản hồi đúng hạn** = `(Số báo lỗi trợ giảng đóng trong 1 ngày làm việc hoặc trước buổi lớp của bài đó nếu buổi lớp đến sớm hơn) / (Tổng số báo lỗi nhận được trong kỳ)` × 100%. *(Nếu mẫu số = 0: ghi **`Không có mẫu`**, không ghi `0%` hay `100%`).* | **`Chưa đo`** *(Hiện chưa có nút báo lỗi; chạy thử tuyến báo lỗi trong Ngày 25–30 tính từ Ngày 0 trước khi mở pilot).* | **Target (Ngày 60 & 90):** `≥ 90%`. **Ngưỡng xấu:** `< 90%` hoặc có ca quá hạn không chuyển trưởng nhóm trợ giảng. | Theo dõi hằng tuần; chốt kỳ 30 ngày. Khi 0 báo lỗi: ghi `Không có mẫu`, dựa vào `M1` và kiểm tra độ hiển thị của nút báo lỗi. | Hàng đợi báo lỗi đã ẩn danh *(đề xuất thiết kế trường log mới cho TO-BE vì data 30/11 chưa có sự kiện báo lỗi: thời điểm báo, thời điểm đóng, `ngay_hoc`/`video`, loại lỗi, trạng thái chuyển quá hạn — không lưu tên/liên hệ cá nhân)*. | Trợ giảng trực & Trưởng nhóm trợ giảng *(cần xác nhận)* | Nếu `M3 < 90%`: kích hoạt tuyến quá hạn (chuyển trưởng nhóm trợ giảng + gom câu hỏi giải đáp đầu buổi lớp); giữ nguyên phạm vi 1 lớp pilot để cân tải trợ giảng, không mở rộng thêm lớp. |
| **`M4`** · Cấp workflow *(canh chừng chất lượng)* | `A1` (`W1`) | **Tỷ lệ ý tự diễn đạt đạt chuẩn** = `(Số ý do học viên tự diễn đạt bằng lời mình, không chép nguyên văn câu gợi mở hay bài giảng) / (Tổng số ý trong mẫu kiểm)` × 100%. | **`Chưa đo`** *(Kế hoạch đo: chấm mẫu ngẫu nhiên 30 ý đã viết — hoặc toàn bộ ý nếu `< 30` — trong Ngày 10–25 tính từ Ngày 0 trước khi bật phần chữa ý ở lớp và lời mời viết mới).* | **Ngày 60:** không giảm `> 5 điểm %` so với baseline. **Ngày 90:** **không giảm** so với baseline. **Ngưỡng xấu:** giảm `> 5 điểm %` so với baseline. | Chốt theo chặng 30 ngày (Ngày 30, 60, 90). Mẫu: **30 ý chọn ngẫu nhiên/kỳ** *(hoặc toàn bộ nếu `< 30` ý)*. | Nội dung ý đã ẩn danh trong `07_notebook_entries.csv` (`hoc_vien_viet`, `module`, `y_chinh`) + phiếu chấm 2 tiêu chí (không chép câu gợi mở, không chép nguyên văn slide/transcript). | Trợ giảng trực *(chấm mẫu)* & Nhóm HHH *(tổng hợp — cần xác nhận)* | Nếu `M2` tăng nhưng `M4` giảm `> 5 điểm %` (dấu hiệu viết đối phó): quay lại bảng ADKAR ở Mục 3, chỉnh lời mời viết và tiêu chí chọn 3 ý chữa ở lớp (ưu tiên ý tự diễn đạt bằng lời mình); không công nhận `M2` tăng là đạt mục tiêu. |

### 7.2. Luật và mốc ra quyết định (Tiếp tục / Sửa / Dừng)

**Thứ tự ưu tiên khi chỉ số trái chiều:** `Lỗi nghiêm trọng` → `M1` & `M3` (Tin cậy & Vận hành) → `M4` (Chất lượng tự diễn đạt) → `M2` (Chuyển đổi mở Sổ → viết). **Nhiều người viết hơn không bù được cho câu trả lời AI sai hoặc ý viết đối phó.**

*Định nghĩa lỗi nghiêm trọng:* Snoop khẳng định chắc chắn điều trái với bài giảng, hoặc đưa đáp án của bài chưa nộp.

| Quyết định | Thứ tự xét | Điều kiện / sự cố kích hoạt | Kỳ đo / thời điểm | Hành động bắt buộc | Owner & mốc kiểm lại |
|---|---|---|---|---|---|
| **DỪNG** *(tắt cục bộ hoặc dừng can thiệp)* | **1 (Ưu tiên cao nhất)** | • Có `≥ 1` **lỗi nghiêm trọng**.<br>• Hoặc `≥ 3` lỗi cùng loại ở cùng 1 phần bài trong 7 ngày.<br>• Hoặc sau vòng sửa Ngày 90, `M2` vẫn `< baseline + 10 điểm %` (`< 32,1%` nếu giữ baseline Day 20) dù chất lượng đạt. | Kích hoạt **ngay khi phát hiện** (với lỗi nghiêm trọng/lặp) hoặc tại mốc **Ngày 90**. | • **Tắt ngay Snoop** ở phần bài lỗi, bật đường chuyển hỏi trợ giảng và gửi câu đính chính cho người hỏi.<br>• Nếu dừng ở Ngày 90: dừng phần chữa ý ở lớp, gỡ lời mời viết mới, trở về Sổ hiện tại và lưu tổng kết nguyên nhân. | Đội sản phẩm thao tác tắt; Người phụ trách sản phẩm Preclass phê duyệt *(cần xác nhận)*. Chỉ mở lại sau khi kiểm mẫu đạt `M1 ≥ 85%` và `0` lỗi nghiêm trọng. |
| **SỬA** *(chuẩn bị nền / giữ pilot nhỏ, chưa mở rộng)* | **2** | • Ở Ngày 30: chưa đủ baseline (`M1`, `M4` và đo lại `M2` trên giao diện hiện tại) hoặc chưa có trợ giảng trực xác nhận nhận lỗi.<br>• Ở Ngày 60: `M1 < 85%`, hoặc `M3 < 90%`, hoặc `M4` giảm `> 5 điểm %`, hoặc `M2 ≤ baseline` (`≤ 22,1%` nếu giữ baseline Day 20).<br>• Ở Ngày 90: chưa có owner vận hành chính thức, hoặc `M1`/`M3`/`M4` còn tụt ngưỡng (chưa tới mức dừng toàn bộ).<br>• Mẫu `M2 < 30` học viên mở Sổ trong kỳ. | Tại mốc **Ngày 30**, **Ngày 60**, **Ngày 90**, hoặc kiểm tuần khi có chỉ số tụt ngưỡng. | • Không mở rộng sang lớp khác.<br>• Thiếu người nhận lỗi → chỉ thử `W1`, chưa đổi `W2`.<br>• `M1`/`M3` thấp → thu hẹp phạm vi, sửa ngữ cảnh/cân tải trợ giảng (hoặc tắt cục bộ phần lỗi).<br>• `M2` không tăng hoặc `M4` giảm `> 5 điểm %` → quay lại bảng ADKAR và đổi can thiệp `W1` (hoặc chỉnh lời mời viết/tiêu chí chọn ý chữa ở lớp).<br>• Thiếu owner vận hành ở Ngày 90 → giữ nguyên phạm vi kiểm soát, không mở rộng.<br>• Thiếu mẫu `M2` → kéo dài kỳ đo. | Người phụ trách sản phẩm Preclass quyết định; Đội sản phẩm & Trợ giảng trực thực hiện *(cần xác nhận)*. Kiểm lại sau **30 ngày** (hoặc sau 7 ngày với lỗi kỹ thuật). |
| **TIẾP TỤC** *(tách rõ Pilot vs Mở rộng)* | **3** | • **Tiếp tục pilot 1 lớp (Ngày 30 → 60):** chốt `A1`, đủ baseline `M1`/`M2`/`M4`, có trợ giảng trực và 1 ca báo lỗi thử đi trọn tuyến.<br>• **Mở rộng nhiều lớp (Ngày 90):** `0` lỗi nghiêm trọng chưa xử lý, `M1 ≥ 85%`, `M3 ≥ 90%` *(nếu có mẫu)*, `M4` không giảm, `M2 ≥ baseline + 10 điểm %` *(`≥ 32,1%` nếu giữ baseline Day 20, trên `≥ 30` người mở Sổ)*, và **có owner vận hành chính thức**. | Tại mốc **Ngày 30**, **Ngày 60**, **Ngày 90**. | • Ngày 30 → 60: trợ giảng chữa 3 ý ẩn danh đầu mỗi buổi lớp, bật lời mời viết mới (`W1`) và nút báo lỗi (`W2`) trong 1 lớp pilot kèm kiểm mẫu `M1` hằng tuần.<br>• Ngày 90: mở rộng sang các lớp tiếp theo với lịch trực báo lỗi và QA định kỳ. | Người phụ trách sản phẩm Preclass phê duyệt *(cần xác nhận)*. Duy trì theo dõi `M1`–`M4` hằng tuần sau mở rộng. |
