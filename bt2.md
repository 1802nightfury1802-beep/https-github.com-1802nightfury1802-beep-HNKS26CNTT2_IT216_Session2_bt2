# 📝 Báo Cáo Thiết Kế Hệ Thống Chữ — Màn Hình Hóa Đơn Chuyến Đi

> **Môn học:** IT103 — Session 02 (Exercise 08)  
> **Họ font chính:** `Plus Jakarta Sans` (hỗ trợ tiếng Việt đầy đủ, rõ nét ở kích thước nhỏ `12px`)  
> **Họ font định danh:** `JetBrains Mono` (Monospace cho biển số xe và mã chuyến)

---

## 📌 Bước 1: Gán 5 Tầng Chữ & Tính Line-Height

**Quy tắc áp dụng:**
* Tầng **H1 – H3** (trên `16px`): Nhân hệ số từ `1.2` đến `1.35`
* Tầng **Body & Caption**: Nhân hệ số từ `1.4` đến `1.6` *(làm tròn thành số nguyên `px`)*

| STT | Nội dung bắt buộc | Giá trị hiển thị | Tầng chữ (Size) | Họ Font | Phép tính & Line-height |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **Tổng thanh toán** | `68.400đ` | **H1** (`32px`) | Plus Jakarta Sans (Bold) | $32 \times 1.25 = \mathbf{40\text{px}}$ |
| 2 | **Tên tài xế** | `Lê Quang Minh` | **H2** (`24px`) | Plus Jakarta Sans (SemiBold) | $24 \times 1.25 = \mathbf{30\text{px}}$ |
| 3 | **Dòng cước** | `Cước 12 km` / `57.000đ` | **H3** (`20px`) | Plus Jakarta Sans (Medium) | $20 \times 1.3 = \mathbf{26\text{px}}$ |
| 4 | **Dòng phụ phí** | `Phụ phí giờ cao điểm x1.2` / `+11.400đ` | **Body** (`16px`) | Plus Jakarta Sans (Regular) | $16 \times 1.5 = \mathbf{24\text{px}}$ |
| 5 | **Lộ trình** | `85 Hàng Nón đến Sân bay Nội Bài` | **Body** (`16px`) | Plus Jakarta Sans (Regular) | $16 \times 1.5 = \mathbf{24\text{px}}$ |
| 6 | **Biển số xe** | `30K-108.01` | **H3** (`20px`) | `JetBrains Mono` (SemiBold) | $20 \times 1.25 = \mathbf{25\text{px}}$ |
| 7 | **Mã chuyến** | `GR-20108K` | **Body** (`16px`) | `JetBrains Mono` (Medium) | $16 \times 1.5 = \mathbf{24\text{px}}$ |
| 8 | **Ghi chú** | `Hóa đơn điện tử đã gửi về email của bạn` | **Caption** (`12px`) | Plus Jakarta Sans (Regular) | $12 \times 1.5 = \mathbf{18\text{px}}$ |

---

## 🔍 Bước 3: Kiểm Tra Mã Định Danh (Font Monospace)

* **Đánh giá hiển thị:** Khi phóng to mã chuyến `GR-20108K` bằng font **JetBrains Mono**, các nét móc, nét ngang và chiều rộng từng ký tự đều bằng nhau, giúp phân biệt rạch ròi giữa chữ cái và chữ số so với font chữ thông thường.
* **Thống kê ký tự dễ nhầm (`0`, `O`, `1`, `I`) trong chuỗi `GR-20108K`:**
  * Tổng cộng có **3 ký tự dễ nhầm**:
    * **2 chữ số `0`**: nằm ở vị trí thứ **4** và vị trí thứ **7**.
    * **1 chữ số `1`**: nằm ở vị trí thứ **6**.
  * Không có ký tự chữ hoa `O` hay `I` trong mã.

---

## 📱 Bước 4: Áp Dụng Trên Ứng Dụng Thực Tế

### Bảng phân cấp chữ — Màn hình Chi tiết đơn hàng (Shopee / Tiki)

| Nội dung thực tế | Giá trị mẫu | Tầng chữ (Size) | Họ Font | Line-height |
| :--- | :--- | :--- | :--- | :--- |
| **Tổng thanh toán** | `429.000đ` | **H1** (`32px`) | Plus Jakarta Sans Bold | $32 \times 1.25 = \mathbf{40\text{px}}$ |
| **Tên gian hàng** | `Phụ kiện công nghệ chính hãng` | **H2** (`24px`) | Plus Jakarta Sans SemiBold | $24 \times 1.25 = \mathbf{30\text{px}}$ |
| **Phí vận chuyển** | `19.000đ` | **H3** (`20px`) | Plus Jakarta Sans Medium | $20 \times 1.3 = \mathbf{26\text{px}}$ |
| **Mã đơn hàng** | `DH-801921` | **Body** (`16px`) | `JetBrains Mono` Medium | $16 \times 1.5 = \mathbf{24\text{px}}$ |

### Mình đã áp dụng ở đâu:
* Mình áp dụng hệ thống 5 tầng chữ cho màn hình **Chi tiết đơn hàng** của ứng dụng mua sắm trực tuyến, tách biệt rõ ràng tổng tiền cuối cùng với các dòng chi phí và mã đơn.
* Nhờ sử dụng **JetBrains Mono** cho mã đơn hàng và quy ước rõ `line-height` cho từng cấp chữ, người mua có thể kiểm tra nhanh số tiền thanh toán và mã đối chiếu mà không bị rối mắt.