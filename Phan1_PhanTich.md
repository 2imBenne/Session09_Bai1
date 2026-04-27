# Phần 1 - Phân tích logic: Căn bệnh "Mất trí nhớ" của Giỏ hàng

## 1. Giải thích luồng chạy (Trace code)
Khi khách hàng bấm "Thêm vào giỏ":
1. Trình duyệt gửi một HTTP Request (POST) đến endpoint `/add-to-cart`.
2. Hệ thống (trong phương thức `addToCart`) tạo mới một danh sách giỏ hàng (nếu chưa có), thêm `productId` vào giỏ.
3. Sau đó, giỏ hàng được lưu vào request hiện tại thông qua lệnh: `request.setAttribute("myCart", cart);`.
4. Phương thức trả về `"redirect:/checkout"`. Lúc này, server không trả về giao diện trực tiếp mà gửi một phản hồi (HTTP Status 302) yêu cầu trình duyệt tự động chuyển hướng sang URL `/checkout`.
5. Trình duyệt nhận được phản hồi và **tạo ra một HTTP Request hoàn toàn mới (GET)** gửi đến endpoint `/checkout`.
6. Tại phương thức `viewCheckout`, hệ thống cố gắng lấy giỏ hàng ra: `request.getAttribute("myCart");`. Do đây là một request mới tinh, các attribute được set ở request trước đó đã biến mất, dẫn đến việc lấy ra kết quả `null` hoặc danh sách rỗng (size = 0).

## 2. Nguyên nhân cốt lõi gây ra lỗi
Lỗi "mất trí nhớ" này xảy ra do **sự kết hợp giữa cơ chế của `HttpServletRequest` và lệnh `redirect`**, cụ thể:
- **Cơ chế của `HttpServletRequest`**: Dữ liệu lưu trong request (bằng `setAttribute`) có phạm vi (scope) rất ngắn, **chỉ tồn tại và có giá trị trong một lần request duy nhất**. Khi request đó kết thúc (server đã trả về response), toàn bộ dữ liệu trong request sẽ bị xóa bỏ để giải phóng bộ nhớ.
- **Lệnh `redirect`**: Khác với `forward` (tiếp tục xử lý trong cùng một request nội bộ của server), `redirect` yêu cầu client (trình duyệt) gửi đi một request hoàn toàn mới. 

Vì giỏ hàng cần tồn tại xuyên suốt quá trình khách hàng lướt web (nhiều request liên tiếp), việc lưu trữ giỏ hàng trong `HttpServletRequest` là sai mục đích và phạm vi sử dụng. Để giải quyết, ta cần lưu giỏ hàng vào một phạm vi sống lâu hơn: **Session (phiên làm việc)**.
