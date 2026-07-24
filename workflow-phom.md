# WORKFLOW TẠO GAME PHỎM / TÁ LẢ

## 1. Mục tiêu sản phẩm

Tạo game Phỏm offline cho iPhone:

- Một người thật là **Anh** đấu với ba máy **Tuấn, Hùng, Minh**.
- Một file duy nhất `phom.html`.
- Không thư viện, không CDN, không cần internet.
- Chơi được trọn ván, máy biết tính toán, luật được giải thích rõ.
- Sau khi bản offline chắc luật mới cân nhắc làm PWA/GitHub Pages.

## 2. Thứ tự triển khai bắt buộc

Không làm giao diện casino, nhạc hoặc hiệu ứng lớn trước khi hoàn thành chặng 8.

---

## Chặng 1 — Chốt bảng luật

### Việc phải chốt

- Bốn người, chiều đánh và cách chọn người chia.
- Người chia 10 lá, ba nhà còn lại 9 lá.
- Người có 10 lá đánh trước.
- Mỗi lượt: ăn lá vừa đánh hoặc bốc nọc, sau đó bắt buộc đánh một lá.
- Phỏm ngang: 3–4 lá cùng số.
- Phỏm dọc: từ 3 lá liên tiếp cùng chất.
- A chỉ đứng trước 2; không có Q-K-A và K-A-2 nếu Long không đổi luật.
- Số vòng đánh và thời điểm hạ bài.
- Cách gửi bài sau khi hạ.
- Điểm rác: A=1, J=11, Q=12, K=13.
- Ù, móm, ù khan, ù tròn.
- Ăn chốt, tái, đền ba cây, đền ù.
- Đồng điểm xử theo thứ tự hạ hay vị trí vòng chơi.

### Sản phẩm của chặng

Luật chính thức được lưu tại `LUAT-PHOM.md`. Khi tạo `phom.html`, các thông số
luật phải được ghi dưới dạng cấu hình và có bảng luật tiếng Việt để đối chiếu.

### Cửa kiểm tra

Long đọc bảng luật và xác nhận không còn câu nào mơ hồ.

---

## Chặng 2 — Bộ bài, xáo và chia

### Việc thực hiện

- Tạo đúng 52 lá.
- Xáo Fisher–Yates.
- Chia 10–9–9–9; phần còn lại là nọc.
- Xác định người đánh đầu.
- Hiển thị bài Anh, ba tay máy úp và số lá trong nọc.
- Dùng vị trí lá cố định để iPhone không nhảy bố cục.

### Cửa kiểm tra

- Chạy ít nhất 10.000 lần chia.
- Mỗi lần có đúng 52 mã lá duy nhất.
- Tổng bài bốn tay + nọc luôn bằng 52.

---

## Chặng 3 — Vòng lượt cơ bản

### Việc thực hiện

- Người có 10 lá đánh trước.
- Chuyển lượt đúng chiều.
- Người kế tiếp bốc nọc hoặc ăn.
- Sau khi bốc/ăn phải đánh đúng một lá.
- Khoá mọi nút khi chưa đến lượt.
- Chống bấm đôi và hẹn giờ cũ chạy sang ván mới.
- Ghi nhật ký từng hành động: ai bốc, ai ăn, ai đánh.

### Cửa kiểm tra

Bốn nhà đi hết một ván giả lập mà không mất lá, nhân đôi lá hoặc sai lượt.

---

## Chặng 4 — Máy nhận diện phỏm tối ưu

### Việc thực hiện

- Liệt kê mọi phỏm ngang có thể tạo.
- Liệt kê mọi phỏm dọc có thể tạo.
- Xử lý các phỏm chồng lấn dùng chung lá.
- Duyệt các tổ hợp phỏm hợp lệ.
- Chọn cách ghép theo thứ tự:
  1. Ù nếu có.
  2. Nhiều quân nằm trong phỏm nhất.
  3. Tổng điểm rác thấp nhất.
  4. Thế chờ còn lại tốt nhất.

### Các ca bắt buộc phải test

- Một lá có thể ghép phỏm ngang hoặc dọc.
- Bốn lá cùng số có thể dùng ba hoặc bốn lá.
- Dãy dài 4–6 lá.
- Hai dãy cùng chất chồng nhau.
- A-2-3 hợp lệ; Q-K-A không hợp lệ theo luật mặc định.
- Có nhiều cách ghép nhưng chỉ một cách cho điểm rác thấp nhất.

### Cửa kiểm tra

Mỗi bộ bài dựng sẵn phải trả đúng: danh sách phỏm, rác và tổng điểm nhỏ nhất.

---

## Chặng 5 — Thao tác của người chơi

### Việc thực hiện

- Chạm lá để chọn.
- Nút **Ăn**, **Bốc**, **Đánh** chỉ sáng khi hợp lệ.
- Chạm lại để bỏ chọn.
- Cho xem máy đang nhận diện phỏm và rác của Anh.
- Báo lý do khi không thể ăn hoặc đánh.
- Giữ nguyên chiều cao vùng bài trên iPhone.

### Cửa kiểm tra

Long tự chơi được nhiều vòng liên tục mà không chọn nhầm do giao diện dịch chuyển.

---

## Chặng 6 — Não ba đối thủ máy

### Mức nền chung

- Đánh lá rác khó ghép nhất.
- Ưu tiên giảm điểm cuối ván.
- Không phá phỏm đã chắc nếu không tạo lợi ích lớn hơn.
- Nhớ các lá đã đánh và đã bị ăn.
- Ước lượng lá nào đã chết cửa.
- Vòng cuối biết phòng ăn chốt.

### Hệ hồ sơ đối thủ

- Có 10 hồ sơ: 2 cao, 3 trung, 3 thấp và 2 khó đoán.
- Tuấn, Hùng, Minh giữ tên nhưng nhận hồ sơ theo phòng Long chọn.
- Phòng Cao: 2 hồ sơ cao + 1 hồ sơ trung.
- Phòng Trung: đủ 3 hồ sơ trung.
- Phòng Thấp: 3 thấp, hoặc trộn 1–2 thấp với 2–1 khó đoán.
- Phòng Ngẫu nhiên: rút 3 hồ sơ khác nhau trong cả 10.
- Máy không nhìn bài úp; cấp độ chỉ đổi trọng số tính toán, trí nhớ và sai số.

### Quyết định ăn

Máy chỉ ăn khi lợi ích tạo phỏm/thế chờ lớn hơn rủi ro lộ bài hoặc phải đánh ra
một lá nguy hiểm.

### Cửa kiểm tra

Cho ba bộ bài giống nhau vào não cũ và não mới; giải thích được vì sao não mới
ăn/bốc/đánh hợp lý hơn.

---

## Chặng 7 — Hạ phỏm và gửi bài

### Việc thực hiện

- Đến lượt cuối, hạ toàn bộ phỏm hợp lệ.
- Người hạ sau được gửi rác vào phỏm đã hạ trước.
- Tìm phương án gửi tối ưu nếu một lá gửi được nhiều nơi.
- Cập nhật lại phỏm nhận bài và rác còn lại.
- Hiển thị rõ lá nào được gửi cho nhà nào.

### Cửa kiểm tra

Không lá nào biến mất, xuất hiện hai nơi hoặc được gửi vào phỏm không hợp lệ.

---

## Chặng 8 — Ù, móm, tính điểm và luật phạt

### Việc thực hiện

- Nhận diện ù và kết thúc ván ngay.
- Nhận diện móm.
- Tính điểm rác sau khi gửi.
- Xếp hạng và xử lý đồng điểm.
- Áp dụng ăn chốt, tái, đền ba cây và đền ù theo bảng luật chặng 1.
- Bảng kết quả giải thích từng khoản cộng/trừ.
- Tổng tiền bốn nhà phải cân bằng sau mỗi ván.

### Cửa kiểm tra

Dựng riêng và chạy đạt từng ca: ù, ù khan, ù tròn, móm, đồng điểm, gửi, ăn chốt,
tái, đền ba cây và đền ù.

---

## Chặng 9 — Giao diện, âm thanh và giải đấu

### Việc thực hiện

- Bàn Phỏm Việt Nam hiện đại, rõ ràng trên iPhone.
- Lá bài vector sắc nét, vùng chạm lớn.
- Bài đánh, nọc, phỏm đã hạ và lượt hiện tại dễ nhìn.
- Không nhảy màn hình khi bài tăng từ 9 lên 10 lá rồi giảm lại.
- Nhạc nền nhẹ; âm thanh bốc, ăn, đánh, hạ, ù.
- Nút âm thanh dùng Web Audio và yêu cầu lần chạm đầu trên iOS.
- Bốn nhà bắt đầu cùng số tiền; lưu giải đấu trên thiết bị.
- Copyright: `Copyright - Nguyen Long LN162618@GMAIL.COM - 2026`.

### Cửa kiểm tra

Chơi bằng một tay trên iPhone, không bấm nhầm và không phải phóng to trang.

---

## Chặng 10 — Hồi quy và đóng bản

### Bộ kiểm tra cuối

- Chia hàng nghìn ván không trùng/thiếu lá.
- Bất kỳ thời điểm nào: tay bài + nọc + bài đã đánh + phỏm hạ = 52 lá duy nhất.
- Không ăn sai lá, không đánh khi sai lượt.
- Không một lá thuộc hai phỏm.
- Máy không bỏ qua nước ù.
- Tất cả ca luật góc ở chặng 8 đều đạt.
- Chạy nhiều ván tự động; tổng tiền bốn nhà luôn bảo toàn.
- Kiểm tra iPhone: không tràn ngang, không nhảy bố cục, âm thanh bật/tắt đúng.

### Đóng bản

1. Lưu bản offline `phom.html`.
2. Ghi phiên bản vào `TIEN-DO-2.md`.
3. Long chơi thử một thời gian.
4. Chỉ sau đó mới quyết định làm PWA/GitHub Pages hoặc App Store.

---

## 3. Trạng thái workflow

- [x] Chặng 1 — Chốt luật
- [x] Chặng 2 — Bộ bài và chia
- [x] Chặng 3 — Vòng lượt
- [x] Chặng 4 — Nhận diện phỏm tối ưu
- [x] Chặng 5 — Thao tác người chơi
- [x] Chặng 6 — Não máy
- [x] Chặng 7 — Hạ và gửi
- [x] Chặng 8 — Tính điểm và luật phạt
- [x] Chặng 9 — Giao diện và âm thanh
- [x] Chặng 10 — Kiểm thử, đóng bản

**Trạng thái đóng bản:** `phom.html` phiên bản 1 đã hoàn thành. Kiểm thử tự động
2.000 ván đạt: mọi ván kết thúc, đủ 52 lá duy nhất và tổng tiền luôn bảo toàn.
Việc tiếp theo là Long mở bản offline trên iPhone và chơi thử thực tế.

### Nâng cấp sau khi Long chơi thử

- Phiên bản 2: cho chọn lá và dịch trái/phải để tự ghép phỏm, cạ trên tay.
- Hiện mặt toàn bộ bài rác đã đánh ngay cạnh từng người để dễ tính bài.
- Cây chốt có màu nhấn, hiệu ứng “CHỐT!” toàn bàn và chuỗi âm thanh riêng.
- Phiên bản 3: phóng lớn ba ô đối thủ và tách nút xếp bài thành một hàng điều
  khiển riêng, không để lá bài che vùng bấm trên iPhone.
- Phiên bản 4: sửa ca ù 9 lá sau khi đánh, thêm bài kiểm tra hồi quy và màn báo
  ù toàn bàn kèm chuỗi âm thanh chiến thắng.
- Phiên bản 5: gom tên, vàng và số lá của đối thủ vào một hàng; dùng phần trống
  để tăng kích thước bài úp và bài rác trên iPhone.
- Phiên bản 6: kéo dài thật sự ba khung đối thủ, tăng mạnh kích thước bài; áp dụng
  nền casino, lưng bài dệt chéo và bốn chất SVG sắc nét từ phong cách Xập Xám.
- Phiên bản 7: thêm màn chọn phòng và 10 hồ sơ não máy; bốn cách ghép phòng theo
  độ khó, có sai số tự nhiên và nhật ký giải thích nước đánh.
- Phiên bản 8: lá máy ăn được lật ngửa trên dãy chín lá úp của chính máy đó,
  tách hoàn toàn khỏi hàng bài rác đã đánh.
- Phiên bản 9: bảng kết quả cuối ván dùng lá vector thật, tách từng cụm phỏm và
  hàng rác cho cả bốn người; bài gửi được ghép vào đúng phỏm nhận.
- Phiên bản 10: nhạc nền zen tạo bằng Web Audio; chốt, ù và thắng có chuỗi âm
  riêng cùng lớp hiệu ứng thị giác toàn bàn.
- Phiên bản 11: cây đã ăn luôn ngửa trong suốt ván; cây máy nằm trên dãy bài úp
  với nhãn ĐÃ ĂN, cây Long ăn có viền vàng và dấu ĂN ngay trên tay.
- Phiên bản 12: Tuấn, Hùng và Minh có bong bóng thoại đúng ngữ cảnh; máy biết do
  dự trước khi ăn/đánh/chốt, phản ứng vui khi ăn, tiếc khi bị ăn và reo khi ù.
- Phiên bản 13: kết ván giữ nguyên bàn bài ngửa và chờ nút TÍNH ĐIỂM; bong bóng
  ưu tiên emoji biểu cảm, còn lời thoại chữ xuất hiện với tỷ lệ vừa phải.
- Phiên bản 14: sau ba ván cho đổi người trên tay đúng một lần; cuối ván ba ô máy
  bày riêng từng phỏm và đánh dấu rõ mọi lá đã ăn.
- Phiên bản 15: lúc xem lại, mỗi phỏm xếp thành hàng riêng và các lá chỉ chồng
  mép 3–4px; khung máy tự cao lên để đọc rõ tối đa ba phỏm.
- Phiên bản 16: nhận diện tình huống 10 lá chỉ cần đánh một lá là Ù; báo ANH SẮP
  Ù và làm sáng đúng lá rác cần đánh trước khi kết ván.
