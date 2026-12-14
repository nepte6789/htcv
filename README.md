# HTCV — VIP Preview Studio

Ứng dụng web tiếng Việt để **thiết kế bản mô phỏng** dựa trên bốn ảnh tham khảo, bố cục hai cột: **bảng nhập liệu bên trái**, **bản xem trước khổ dọc 9:16 bên phải**.

## Tính năng

- 4 mẫu: Phiếu chuyển đổi, Thông báo không đạt điều kiện, Tiến trình 5 bước, Tiến độ phần trăm.
- Nhập tên tài khoản, trang cũ/mới, cấp VIP, ngày, ghi chú, trạng thái, tiến độ và 5 bước.
- Xem trước trực tiếp khi sửa giá trị.
- Bấm **In / Lưu PDF** để xuất qua chức năng in của trình duyệt.
- Responsive và chạy từ một tệp `index.html`, không cần cài Node.js hay backend.

## Chạy

Mở `index.html` bằng trình duyệt hoặc chạy local server:

```powershell
py -3.10 -m http.server 8080
```

Truy cập http://localhost:8080.

## Đưa lên GitHub Pages

Vào **Settings → Pages → Build and deployment → Deploy from a branch**. Chọn branch `main`, folder `/(root)` rồi Save. Trang sẽ ở địa chỉ `https://nepte6789.github.io/htcv/` sau khi GitHub Pages triển khai thành công.

## Lưu ý

**Chỉ dùng cho thiết kế, thử nghiệm, minh họa.** Nội dung xuất ra được gắn nhãn **BẢN MẪU · DEMO**, không phải giấy xác nhận hoặc thông báo chính thức. Ứng dụng không kết nối hay xác thực tài khoản QQ88/V79, không ghi nhận giao dịch, không xử lý phê duyệt và không thu tiền. Dữ liệu chỉ xử lý trong trình duyệt, không gửi về máy chủ.
