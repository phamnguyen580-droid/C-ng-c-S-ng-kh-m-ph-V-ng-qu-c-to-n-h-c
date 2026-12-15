# Vương Quốc Toán Học – Toán 2 tập 1 (Kết nối tri thức với cuộc sống)

Website học Toán lớp 2, học kì 1, bám theo sách *Toán 2 tập 1 – Kết nối tri thức với cuộc sống*.

## Cách chạy

1. Giải nén file zip.
2. Mở `index.html` bằng trình duyệt (Chrome, Edge, Safari hoặc Firefox).

Không cần cài đặt, không cần mạng. Tiến độ học được lưu trong trình duyệt (localStorage) của chính thiết bị đó.

Giọng đọc tiếng Việt phụ thuộc vào thiết bị có giọng `vi-VN`. Nếu không có, website vẫn hoạt động, chỉ không đọc được thành tiếng.

## Cấu trúc

```
index.html        Trang chính
css/style.css     Giao diện
js/data.js        Nội dung: bài học, ngân hàng câu hỏi, trò chơi, bài kiểm tra
js/app.js         Logic: điều hướng, bài tập, chấm điểm, lưu tiến độ, âm thanh
README.md         Tài liệu này
```

Website không dùng thư viện bên ngoài và không cần bước build.

## Nội dung

- 7 chủ đề, 36 bài, bám theo mục lục sách (trang sách được ghi cho từng bài).
- Mỗi bài có 25 câu luyện tập chia 3 mức (dễ, vừa, khó).
- Bài kiểm tra từng bài: 10 câu.
- Bài kiểm tra từng chủ đề: 15 câu.
- Bài kiểm tra cuối kì: 30 câu.
- 15 trò chơi: 7 trò chơi chính và 8 trò chơi đặt theo tên hoạt động trong sách.
- Huy hiệu và thành tích.
- Góc phụ huynh: xem tiến độ và kết quả.

Các dạng câu hỏi: nhập số, chọn đáp án, sắp xếp, chọn nhiều đáp án, đồng hồ, lịch, thước đo, hình vẽ, dãy hình, tháp số, và điền nhiều ô.

## Giới hạn đã biết

- Không có kéo kim đồng hồ hay vẽ đoạn thẳng bằng thước. Học sinh chọn đáp án bằng cách chạm.
- 8 trò chơi đặt theo tên hoạt động trong sách là trò đố theo chủ đề, không tái hiện cơ chế gốc của sách.
- Chưa được kiểm tra trên thiết bị học sinh thật. Đã kiểm tra trên Google Chrome ở kích thước điện thoại và máy tính.
- Nội dung chưa có giáo viên duyệt. Nên duyệt trước khi dùng trong lớp.

## Xóa tiến độ

Tiến độ lưu trong localStorage với khóa `vuongquoc_toan_hoc_v1`. Để xóa, xóa dữ liệu của trang trong cài đặt trình duyệt, hoặc chạy `localStorage.removeItem('vuongquoc_toan_hoc_v1')` trong console.

## Tác giả

Sản phẩm của cô Nguyễn Thị Sương – Trường Tiểu học Dỗ Thúc Tịnh – Xã Hoà Tiến – Thành phố Đà Nẵng.
