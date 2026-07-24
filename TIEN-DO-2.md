# TIẾN ĐỘ 2 — DỰ ÁN GAME PHỎM

> Nhật ký mới, gọn, bắt đầu từ dự án Phỏm.
> Hồ sơ Phỏm nằm riêng trong thư mục `PHOM GAME`.
> `TIEN-DO.md` cũ đã đóng và không được tự động đọc lại.

---

## ⚠️ ĐỌC CHO LONG NGAY ĐẦU BUỔI TỚI

> “Game **Phỏm/Tá lả phiên bản 16** đã hoàn thành đủ 10 chặng trong thư mục
> `PHOM GAME`. Luật nhà Nguyen Long đã được đưa vào game. Bản tự kiểm tra 10.000
> lượt chia đạt; 2.000 ván máy tự chơi đều kết thúc, bảo toàn 52 lá và tổng tiền.
> Bản 10 có nhạc nền zen rất nhẹ khi chơi. Cây chốt, ù và thắng ván có hiệu ứng
> hình ảnh toàn bàn cùng chuỗi âm thanh riêng. Nút loa tắt hoặc bật đồng thời cả
> nhạc nền lẫn hiệu ứng. Cây đã ăn luôn ngửa trong lúc chơi: cây máy ăn nằm trên
> dãy bài úp có nhãn ĐÃ ĂN, cây Long ăn có viền vàng và dấu ĂN trên tay. Tuấn,
> Hùng và Minh có bong bóng thoại theo đúng tình huống, ưu tiên emoji và chỉ thỉnh
> thoảng nói bằng chữ. Cuối ván không tự mở kết quả: bài ngửa trên bàn để Long xem
> lại, chỉ bấm TÍNH ĐIỂM mới chuyển sang bảng tổng kết. Sau ba ván đã tính điểm,
> Long được đổi người đang ngồi trên tay với một người khác trong bàn đúng một
> lần. Cuối ván từng phỏm xếp thành một hàng riêng; các lá chỉ chồng mép nhẹ nên
> đọc được đầy đủ số và chất, lá đã ăn vẫn có dấu riêng. Khi Long có 10 lá và chỉ
> cần đánh một lá rác để Ù, game báo ANH SẮP Ù và làm sáng đúng lá phải đánh.”

Sau đoạn tóm tắt trên:

1. Mở và đọc toàn bộ `PHOM GAME/workflow-phom.md`.
2. Đọc `PHOM GAME/LUAT-PHOM.md` trước khi viết hoặc sửa luật game.
3. Xem mục **Trạng thái hiện tại** trong file này.
4. Tiếp tục đúng chặng đang làm; không nhảy sang giao diện đẹp trước khi lõi luật đạt.

---

## TRẠNG THÁI HIỆN TẠI

- Dự án: **Phỏm/Tá lả offline — người chơi đấu với Tuấn, Hùng, Minh**.
- Thư mục dự án: `PHOM GAME`.
- Sản phẩm đầu tiên: một file duy nhất `PHOM GAME/phom.html`, HTML/CSS/JavaScript thuần.
- Thiết bị chính: iPhone; phải dễ chạm, không nhảy bố cục.
- Workflow chính: `PHOM GAME/workflow-phom.md`.
- Luật chính thức: `PHOM GAME/LUAT-PHOM.md`.
- Phiên bản hiện tại: **Phỏm offline phiên bản 16**.
- Trạng thái: **Đã hoàn thành đủ 10 chặng và đóng bản chơi thử**.
- Kiểm thử: 10.000 lượt chia trong game và 2.000 ván tự động đều đạt.
- Việc làm tiếp theo: **Long chơi thử `PHOM GAME/phom.html` trên máy và iPhone**.

---

## NGUYÊN TẮC RIÊNG CHO GAME PHỎM

- Luật và bộ máy kiểm tra đi trước giao diện.
- Mỗi chặng phải tạo ra một phần có thể chạy hoặc kiểm chứng.
- Bộ bài luôn phải bảo toàn đủ 52 lá, không trùng, không mất.
- Một quân bài không được thuộc hai phỏm cùng lúc.
- Máy phải tìm cách ghép phỏm tối ưu, không lấy cách tìm thấy đầu tiên.
- Tất cả luật góc như ăn chốt, tái, gửi, đền và ù phải có bài test dựng sẵn.
- Chưa đưa lên web/app cho tới khi bản `phom.html` offline chơi trọn ván ổn định.

---

## NHẬT KÝ

### Khởi tạo dự án Phỏm

- Long chọn Phỏm làm game tiếp theo thay vì đi theo thứ tự trong lộ trình cũ.
- Đã tách `TIEN-DO-2.md` để không bơm dữ liệu lịch sử Xập Xám vào chat mới.
- Đã tạo `workflow-phom.md` gồm 10 chặng triển khai và cửa kiểm tra của từng chặng.
- Đã cập nhật cả `CLAUDE.md` và `AGENTS.md` để chat mới đọc nhật ký này.

### 24/07/2026 — Hoàn thành Chặng 1 và tách thư mục dự án

- Long đã duyệt bảng **Luật nhà Nguyen Long**.
- Đã chốt cách chia, phỏm hợp lệ, hạ/gửi, ù gửi, ù khan, ù tròn, cách tính tiền,
  ăn chốt, tái, chuyển đền, đền ù, đền ba cây và luật “móm đầu ăn đầu”.
- Đã lưu luật chính thức tại `PHOM GAME/LUAT-PHOM.md`.
- Đã chuyển workflow và nhật ký Phỏm vào thư mục riêng `PHOM GAME`.
- Chưa tạo hoặc viết code `phom.html`.
- Chặng tiếp theo: **Chặng 2 — bộ bài, xáo và chia**.

### 24/07/2026 — Hoàn thành Phỏm phiên bản 1

- Đã tạo file duy nhất `PHOM GAME/phom.html`, chạy offline hoàn toàn.
- Đã hoàn thành bộ bài, chia bài, vòng lượt, ăn/bốc/đánh, cây chốt và tái.
- Bộ tìm phỏm duyệt các phương án không chồng lá, giữ bắt buộc các lá đã ăn và
  chọn phương án có nhiều lá trong phỏm, ít điểm rác.
- Ba máy có lối đánh khác nhau: Tuấn an toàn, Hùng nuôi cạ, Minh cân bằng.
- Đã làm hạ/gửi, ù gửi, ù thường, ù tròn, ù khan, móm đầu ăn đầu, xếp hạng,
  tiền cược theo giá trị một cây, chuyển đền và đền ba cây.
- Có giao diện chạm trên iPhone, bài không đổi chiều cao, nhật ký ván, bảng luật,
  âm thanh và lưu tiền giải đấu trên thiết bị.
- Tự kiểm tra 10.000 lượt chia được chạy mỗi lần mở game.
- Đã chạy riêng 2.000 ván máy tự chơi: tất cả đều kết thúc, 52 lá luôn bảo toàn,
  tổng tiền bốn nhà luôn cân bằng.
- Trình duyệt kiểm thử trong ứng dụng không được phép mở đường dẫn file offline;
  phần kiểm tra trực quan cuối cùng cần Long mở file bằng Safari/Chrome.

### 24/07/2026 — Phỏm phiên bản 2 theo góp ý chơi thử

- Long muốn tự sắp tay bài để ghép phỏm và cạ, thay vì bài luôn bị xếp cứng.
- Đã thêm thao tác: chạm chọn một lá rồi dùng nút `◀` hoặc `▶` để dịch lá.
- Sau khi Anh bốc hoặc ăn, game không tự xếp lại tay bài, nên cách sắp của Anh
  được giữ nguyên.
- Đã hiện mặt các lá rác đã đánh ngay cạnh tay của Anh, Tuấn, Hùng và Minh.
- Lá bị ăn được lấy khỏi dãy bài rác, nên thông tin trên bàn luôn đúng hiện trạng.
- Cây chốt được tô vàng, phát sáng, hiện chữ “CHỐT!” lớn trên bàn và phát chuỗi
  ba tiếng riêng; khoản tiền và luật đền chốt không thay đổi.
- Cú pháp JavaScript đã kiểm tra đạt sau khi nâng cấp.

### 24/07/2026 — Phỏm phiên bản 3, ưu tiên khả năng nhìn và chạm

- Long phản hồi ba ô đối thủ còn nhỏ khi chơi trên iPhone.
- Đã tăng chiều cao, khoảng đệm, cỡ tên, tiền, bài úp và bài rác của Tuấn, Hùng,
  Minh; tăng khoảng cách giữa ba ô.
- Hai nút dịch bài không còn nằm sát mép bộ bài.
- Đã tạo hàng **XẾP LÁ ĐANG CHỌN** riêng bên dưới bộ bài, đưa hai nút `◀` và `▶`
  xuống giữa hàng, tăng kích thước và khoảng cách vùng chạm.
- Hàng nút có lớp nền riêng và luôn nằm trên lá bài về thứ tự hiển thị, tránh bị
  quân bài che hoặc nhận nhầm cú chạm.

### 24/07/2026 — Phỏm phiên bản 4, sửa lỗi ù 9 lá

- Long gửi ảnh một ván Anh có ba phỏm `2-2-2`, `9-9-9`, `10-10-10`, tổng điểm
  rác bằng 0 nhưng game vẫn yêu cầu bốc tiếp và không báo thắng.
- Nguyên nhân: game chỉ kiểm tra ù ngay sau khi bốc hoặc ăn, chưa kiểm tra lại sau
  khi người chơi đánh xuống còn 9 lá.
- Đã bổ sung kiểm tra ngay sau mỗi lần đánh: nếu 9 lá còn lại đều thuộc phỏm thì
  kết thúc ván và báo ù ngay.
- Đã kiểm tra cả trường hợp bài vừa chia đã đủ điều kiện ù.
- Đã thêm ca hồi quy dựng sẵn gồm ba phỏm đủ 9 lá; mở game sẽ tự kiểm tra ca này.
- Khi ù, game hiện lớp hiệu ứng toàn bàn với tên người thắng và loại ù, phát bốn
  nốt chiến thắng rồi mới hiện bảng kết quả và tiền thắng thua.
- Luật chính thức đã bổ sung câu “ù 9 lá sau khi đánh”.

### 24/07/2026 — Phỏm phiên bản 5, tối ưu ba ô đối thủ

- Long muốn dùng chiều cao ba ô hiệu quả hơn để bài dễ nhìn trên iPhone.
- Đã gộp tên, số vàng và số quân bài vào một hàng duy nhất trên đầu mỗi ô.
- Số vàng dùng dạng gọn như `88v`; số bài hiện rõ dạng `9 lá`.
- Đã phóng lớn lá bài úp trên tay đối thủ.
- Đã phóng lớn cả ô, số và chất của bài rác đã đánh.
- Bố cục màn hình thấp vẫn có kích thước riêng để không đẩy vùng bài của Anh ra
  khỏi màn hình.

### 24/07/2026 — Phỏm phiên bản 6, giao diện casino và bài vector

- Long chỉ ra bản 5 vẫn co chiều cao khung nên lá bài chưa lớn như mong muốn.
- Đã kéo khu vực ba đối thủ từ 132px lên 172px; bản dành cho màn hình thấp cũng
  tăng từ 112px lên 148px.
- Bài úp của đối thủ tăng chiều cao lên 62px; bài rác tăng thành thẻ 31×36px.
- Các lá vẫn xếp chồng ngang để đủ chín lá trong chiều rộng một phần ba iPhone,
  nhưng toàn bộ chiều cao và hoa văn lưng bài được nhìn rõ.
- Đã đọc cách dựng lá trong `xap-xam.html` và áp dụng cùng nguyên tắc:
  nền mặt bài trắng ngà, viền và bóng kiểu casino, lưng xanh dệt ca-rô chéo.
- Bích, cơ, rô, chuồn không còn phụ thuộc ký tự font trên mặt bài: cả bốn chất
  được vẽ bằng đường SVG, phóng lớn vẫn sắc nét.
- Bài rác cạnh từng đối thủ cũng dùng SVG, giữ đỏ cho cơ/rô và đen cho bích/chuồn.
- Bàn chuyển sang sắc xanh casino đậm gần phong cách Xập Xám.
- Cú pháp JavaScript chứa bộ SVG đã kiểm tra đạt.

### 24/07/2026 — Phỏm phiên bản 7, 10 hồ sơ và chọn phòng

- Long muốn máy đủ thông minh để vui nhưng không mạnh đến mức người thật hết cơ
  hội thắng.
- Đã tạo 10 hồ sơ: 2 cao, 3 trung, 3 thấp và 2 khó đoán.
- Phòng Cao ghép 2 cao + 1 trung; phòng Trung dùng đủ 3 trung.
- Phòng Thấp chọn 3 thấp hoặc trộn 1–2 thấp với 2–1 khó đoán.
- Phòng Ngẫu nhiên rút 3 hồ sơ khác nhau trong cả 10.
- Khi mở game, Long phải chọn phòng trước; nút **Phòng** cho phép đổi lại.
- Tuấn, Hùng, Minh giữ tên, nhưng hồ sơ được xáo và gán lại khi đổi phòng.
- Hồ sơ khác nhau ở mức giữ cạ, giảm điểm, phòng lá nguy hiểm, ngưỡng quyết định
  ăn và xác suất chọn phương án tốt thứ hai/thứ ba.
- Hai hồ sơ khó đoán thay đổi giữa nhịp tỉnh và nhịp liều, không cố định một mức.
- Máy chỉ dùng bài của mình và thông tin công khai: bài rác, lá đã bị ăn, lượt,
  nọc, cây chốt và nguy cơ đền; không đọc bài úp của Long.
- Vòng chốt và nguy cơ cho ăn cây thứ ba được phạt mạnh hơn trong phép chấm điểm.
- Nhật ký ván ghi hồ sơ từng máy và lý do ngắn cho quân máy đánh.
- Đã chạy 500 ván cho mỗi loại phòng, tổng 2.000 ván: tất cả kết thúc; mỗi phòng
  dùng ba hồ sơ khác nhau; đủ 52 lá và tổng tiền luôn bảo toàn.

### 24/07/2026 — Phỏm phiên bản 8, đặt lá ăn trên tay người ăn

- Long yêu cầu lá máy đã ăn không nằm trong khu vực bài rác.
- Dãy chín lá úp của Tuấn, Hùng và Minh được giữ làm nền ổn định.
- Khi một máy ăn, lá ăn được vẽ ngửa, viền vàng và chồng ngay trên dãy lá úp của
  chính máy đó.
- Nếu máy ăn nhiều cây, các lá ngửa xếp cạnh và chồng nhẹ để vẫn vừa ô trên iPhone.
- Lá chốt bị ăn có nền vàng đậm hơn để phân biệt.
- Lá ăn vẫn được lấy khỏi hàng rác của người đánh ra, nên một lá không xuất hiện
  đồng thời ở hai vị trí.
- Không thay đổi luật, lượt hoặc bộ máy tính bài; cú pháp sau nâng cấp đã đạt.

### 24/07/2026 — Phỏm phiên bản 9, bảng kết quả phỏm và rác

- Long phản hồi kết quả cuối ván chỉ hiện tên quân và điểm nên khó đọc, khó biết
  từng người có phỏm gì và còn rác gì.
- Đã thay mỗi dòng kết quả bằng một khung riêng cho Anh, Tuấn, Hùng và Minh.
- Trong mỗi khung, từng phỏm được đóng thành một cụm nền xanh, không trộn các
  phỏm với nhau.
- Bài không thuộc phỏm nằm riêng ở hàng **RÁC** nền đỏ nhạt.
- Trường hợp không có phỏm ghi rõ **Không có phỏm**; hết rác ghi **Hết rác**.
- Xếp hạng, tổng điểm rác và số vàng thắng/thua nằm ngay đầu khung.
- Tất cả lá trong kết quả dùng mặt bài vector sắc nét giống bàn casino.
- Khi có gửi bài, lá gửi được thêm vào đúng cụm phỏm của người nhận trước khi
  hiển thị kết quả.
- Cú pháp và các chốt hiển thị PHỎM/RÁC đã kiểm tra đạt.

### 24/07/2026 — Phỏm phiên bản 10, nhạc zen và hiệu ứng sự kiện

- Long muốn nhịp chơi nhẹ nhàng nhưng các thời điểm quan trọng phải có cảm giác.
- Đã tạo nhạc zen bằng Web Audio với năm nốt ngũ cung chậm, âm sine/triangle nhỏ,
  không dùng file nhạc hoặc internet.
- Nhạc bắt đầu sau lần chạm chọn phòng đầu tiên để đúng giới hạn âm thanh iPhone.
- Nút loa tắt/bật cả nhạc nền và toàn bộ hiệu ứng; khi tắt, nhạc hạ âm từ từ thay
  vì bị cắt đột ngột.
- Cây chốt giữ hiệu ứng chữ **CHỐT!** toàn bàn và chuỗi ba tiếng cao dần.
- Ù giữ màn sáng toàn bàn, tên người ù và loại ù, kèm bốn nốt chiến thắng.
- Thắng ván thường giờ cũng hiện tên người thắng cùng chữ **THẮNG!**, phát hợp âm
  bốn nốt rồi mới mở bảng kết quả.
- Âm bốc, ăn và đánh vẫn ngắn, nhỏ để không phá không khí zen.
- Cú pháp nhạc nền, nút tắt/bật và ba hiệu ứng chính đã kiểm tra đạt.

### 24/07/2026 — Phỏm phiên bản 11, luôn ngửa cây đã ăn

- Long nhắc cây đã ăn phải ngửa trong suốt quá trình chơi, không chờ đến lúc kết
  bàn mới hiện.
- Cây Tuấn, Hùng hoặc Minh ăn luôn nằm nổi phía trước chín lá úp của người đó.
- Dải cây ăn có nhãn **ĐÃ ĂN**, căn về một phía để không còn lẫn với nền bài úp.
- Cây Long ăn vẫn nằm trên tay để tự xếp phỏm, đồng thời có viền vàng và dấu
  **ĂN**; luật không cho đánh lại cây đã ăn vẫn giữ nguyên.
- Khi kết bàn, bảng PHỎM/RÁC vẫn trình bày riêng như phiên bản 9.

### 24/07/2026 — Phỏm phiên bản 12, hành vi và lời thoại người chơi

- Tuấn, Hùng và Minh có bong bóng thoại xuất hiện ngay trong khung của mình.
- Lời thoại được chia theo ngữ cảnh: cân nhắc ăn, chọn cây đánh, chuẩn bị cây
  chốt, ăn được, bị ăn, bị cho ăn nhiều lần và ù.
- Máy ngập ngừng với dấu ba chấm trước quyết định; thời gian suy nghĩ thay đổi
  nhẹ giữa các lượt để không có nhịp máy móc.
- Sau khi bốc hoặc ăn, máy dừng lại cân nhắc rồi mới đánh, không còn thực hiện
  hai hành động sát nhau.
- Người ăn có phản ứng vui; người vừa bị ăn có phản ứng tiếc nuối. Câu than đổi
  mạnh hơn khi một người đã cho ăn nhiều lần trong cùng ván.
- Mỗi nhóm có nhiều câu để giảm lặp, nhưng câu chỉ xuất hiện trong đúng sự kiện.

### 24/07/2026 — Phỏm phiên bản 13, xem lại bàn trước khi tính điểm

- Hết ván không còn tự động mở bảng tổng kết sau hiệu ứng thắng hoặc ù.
- Ba tay máy được ngửa thành các mặt bài vector ngay trên bàn để Long nhìn lại
  toàn ván; bài Long vẫn giữ nguyên ở phía dưới.
- Nút **TÍNH ĐIỂM** xuất hiện giữa bàn. Chỉ khi Long bấm nút này, tiền cuối ván
  mới được cộng trừ và bảng tổng kết PHỎM/RÁC mới mở.
- Nút Ván mới tạm khóa cho tới khi đã tính điểm, tránh bỏ sót tiền của ván.
- Bong bóng hành vi ưu tiên emoji: suy nghĩ, bế tắc, căng thẳng cây chốt, vui khi
  ăn, tiếc khi bị ăn và mừng khi ù.
- Emoji chiếm khoảng 70–82% tùy ngữ cảnh; lời thoại chữ vẫn xuất hiện vừa phải
  và tiếp tục gắn đúng sự kiện, không dùng để tiết lộ quân máy đang tính.

### 24/07/2026 — Phỏm phiên bản 14, đổi người trên tay và bày phỏm cuối ván

- Sau khi hoàn thành và tính điểm ba ván, nút **Đổi người trên tay** xuất hiện
  trong bảng tổng kết.
- Game nêu rõ người hiện đang ngồi trên tay Anh và chỉ cho chọn một trong hai
  người còn lại trong chính bàn chơi để đổi chỗ.
- Mỗi hồ sơ chơi chỉ được đổi đúng một lần; tên, số vàng và tính cách máy đi cùng
  người sang vị trí mới, kể cả sau khi tải lại trang.
- Sau khi chọn đổi, game đóng bảng cũ và bắt đầu ván mới với chỗ ngồi mới.
- Ở thời điểm xem lại bàn, ba ô máy không còn ép cả chín lá vào một hàng nhỏ.
  Thay vào đó, từng phỏm được đóng thành nhóm xanh và phóng đủ lớn để đọc.
- Lá đã ăn trong phỏm có nền vàng, viền đậm và dấu **ĂN**. Người không có phỏm
  được ghi rõ **KHÔNG CÓ PHỎM**.

### 24/07/2026 — Phỏm phiên bản 15, mở rộng phỏm khi xem lại

- Ảnh chơi thử cho thấy các lá trong phỏm phiên bản 14 chồng quá sâu, chỉ đọc rõ
  lá cuối cùng.
- Mỗi phỏm giờ nằm trên một hàng riêng; nhiều phỏm xếp dọc thay vì ép ngang.
- Khoảng chồng trong một phỏm giảm từ 17px xuống còn 3–4px, đủ thấy gần trọn mặt,
  số và chất của mọi lá.
- Khi kết ván, ba khung máy tự tăng chiều cao để chứa tối đa ba phỏm mà không cắt
  mất hàng dưới.
- Trên màn hình thấp, kích thước được giảm nhẹ nhưng vẫn giữ nguyên nguyên tắc
  chỉ chồng mép bài; dấu **ĂN** tiếp tục hiện rõ trên lá đã ăn.

### 24/07/2026 — Phỏm phiên bản 16, báo lá đánh để Ù

- Ảnh chơi thật cho thấy Long có ba phỏm K, 10 và 6 nhưng còn A♠ là một điểm rác
  sau khi vừa ăn; luật yêu cầu đánh A♠ rồi mới chính thức Ù.
- Game trước đó chỉ ghi “chọn lá rác rồi bấm Đánh”, đúng luật nhưng quá khó nhận
  ra nên tạo cảm giác máy bỏ sót Ù.
- Game giờ thử riêng từng lá hợp lệ có thể đánh. Nếu bỏ lá đó tạo thành tay 9 lá
  hết rác, giữa bàn báo rõ **ANH SẮP Ù!**
- Lá phải đánh có viền xanh phát sáng, nhãn **ĐÁNH → Ù** và được nêu đúng tên
  trong hướng dẫn.
- Game vẫn chờ Long tự chọn và đánh lá, không tự động bỏ bài thay người chơi.
