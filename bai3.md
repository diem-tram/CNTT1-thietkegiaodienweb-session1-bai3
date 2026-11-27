# ĐẶT LẠI ĐƠN CŨ – SHOPEEFOOD

## 1. Tính tiền
- **Tiền món (bỏ Trà đá hết hàng):** $2 \times 48.000đ + 20.000đ = \mathbf{116.000đ}$ (Cơm gà cũ 45.000đ → mới 48.000đ; Nước cam 20.000đ).
- **Ưu đãi ship:** Tiền món 116.000đ $\ge 100.000đ$ → giảm **15.000đ** trên phí giao hàng **22.000đ** (14:00, không phụ phí).
- **Tổng thanh toán:** $116.000đ + 22.000đ - 15.000đ = \mathbf{123.000đ}$.
![alt text](image.png)
## BƯỚC 3: WIREFRAME MÀN HÌNH XEM LẠI GIỎ (ĐEN - TRẮNG - XÁM)

| Khu vực / Thành phần | Nội dung hiển thị trên màn hình | Ghi chú thiết kế & Heuristic |
| :--- | :--- | :--- |
| **Thanh tiêu đề (Top Bar)** | `[<-]` **Xem lại giỏ** `[?]` | Nút quay lại bên trái; biểu tượng trợ giúp `[?]` bên phải (**Nguyên tắc #10: Trợ giúp & tài liệu**). |
| **Banner thông báo đầu trang** | `[!]` **Trà đá đã hết hàng & gỡ khỏi giỏ.** | Thông báo rõ món hết hàng đã tự động loại bỏ (**Nguyên tắc #1: Hiển thị trạng thái hệ thống**). |
| **Món 1: Cơm gà (x2)** | **Cơm gà (x2)** — **96.000đ**<br>*Cũ: 45.000đ -> Mới: 48.000đ/phần* | Minh bạch giá cũ và giá mới ($2 \times 48.000đ = 96.000đ$). |
| **Món 2: Nước cam (x1)** | **Nước cam (x1)** — **20.000đ** | Giá giữ nguyên 20.000đ/ly. |
| **Chi tiết tiền** | • **Tiền món:** 116.000đ<br>• **Phí giao hàng:** 22.000đ<br>• **Giảm phí giao hàng:** -15.000đ<br>• **Tổng thanh toán:** **123.000đ** | Tiền món $\ge 100.000đ$ nên được giảm 15.000đ ship (14:00, không phụ phí cao điểm). |
| **Nút CTA đáy màn hình** | **[ Đặt đơn • 123.000đ ]** | Nút đặt ở đáy màn hình, kích thước tối thiểu **48 × 48 dp**, ghi đúng tổng thanh toán **123.000đ**. |