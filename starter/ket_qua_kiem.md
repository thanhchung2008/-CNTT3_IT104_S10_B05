# Phiếu kết quả kiểm

Họ tên: Đỗ Thành Chung
Lớp: CNTT03
Trình duyệt và phiên bản (chrome://version hoặc edge://version): ...

| Việc kiểm | Kết quả bạn thấy |
|---|---|
| `python kiem_tra.py 5` (số mục đạt) | 81/81 mục đạt |
| Trình kiểm W3C, tệp `index.html` (số lỗi, số cảnh báo) ||
| Trình kiểm CSS của W3C, tệp `css/style.css` (số lỗi) ||
| 390 px: số thẻ sản phẩm mỗi dòng; số cột chân trang mỗi dòng; có phải cuộn ngang không | 1 thẻ sản phẩm mỗi dòng; 2 cột chân trang mỗi dòng ; không cuộn ngang |
| 390 px: bề rộng một cột chân trang (ngăn Computed, mục width) | 159px |
| Độ ưu tiên (a): `.footer-col h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Trắng. Bộ chọn .footer-col h2 vì có nhiều lớp hơn ,footer-col h2 có 1 lớp, 1 thẻ; h1, h2, h3 (phần h2) có 0 lớp, 1 thẻ.|
| Độ ưu tiên (b): thay bằng `h2` viết ở đầu tệp thì tiêu đề cột màu gì, vì sao | Xanh mưa. h2 và h1, h2, h3 đều có 0 id, 0 lớp, 1 thẻ;có cùng độ ưu tiên. Khi h1, h2, h3 viết sau trong tệp, quy tắc đó thắng theo thứ tự sau |
