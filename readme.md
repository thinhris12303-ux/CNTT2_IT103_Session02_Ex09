# BÀI LÀM IT103 – SESSION 02 – EX09

* **Tên bảng FigJam:** `[Tên Lớp]_IT103_Session02_Ex09`
* **Quyền chia sẻ:** Mở quyền xem (`Can view`) cho bất kỳ ai có link.
* **Cấu trúc bảng:** Chia làm 2 khu vực (`Section`) rõ ràng: **Design** (khung màn hình, lưới 4 cột, các thẻ loại xe, nút Đặt xe, khung ứng dụng thực tế và ghi chú thông số `px`) và **Report** (phép tính số đo, kiểm phân cấp thị giác, F-Pattern và 2 dòng áp dụng thực tế).

---

# KHU VỰC REPORT

## Bước 1: Tính số đo (Grid 4 cột trên khung 375 × 812px)

Quy ước lưới: khung rộng `375px`, cao `812px`, lề trái/phải `16px`, rãnh giữa các cột `16px`, mọi kích thước/khoảng cách cố định là bội số của `8` (trừ số đo chia đều theo lưới).

* **Vùng nội dung:**
  $$375 - 16 \times 2 = 343\text{px}$$

* **Bề rộng một cột:**
  $$\frac{343 - 16 \times 3}{4} = \frac{343 - 48}{4} = \frac{295}{4} = 73,75\text{px}$$

* **Bề rộng ô tên xe (2 cột + 1 rãnh):**
  $$73,75 \times 2 + 16 = 163,5\text{px}$$

* **Bề rộng nút Đặt xe (4 cột + 3 rãnh):**
  $$73,75 \times 4 + 16 \times 3 = 343\text{px}$$

* **Tổng chiều cao 3 hàng (mỗi hàng `56px`, cách nhau `8px`):**
  $$56 \times 3 + 8 \times 2 = 168 + 16 = 184\text{px}$$

---

## Bước 3: Kiểm phân cấp thị giác & Trật tự quét F-Pattern

* **Kích thước:** Nút **Đặt xe** chiếm toàn chiều ngang vùng nội dung (`343 × 48px`) để tạo trọng tâm hành động rõ rệt; **Tên xe** và **Giá cước** dùng cùng cỡ `16px` để so sánh trực diện, lớn hơn **Thời gian chờ** (`12px`).
* **Độ tương phản:** Chỉ nút **Đặt xe** dùng màu điểm nhấn `#10B981` đi cùng chữ `#0F172A` đậm rõ; hàng **Car 4 chỗ** đang chọn dùng viền đậm `2px` (`#10B981`), nền nổi nhẹ và thêm ký hiệu dấu tích (`✓`) / chữ `"Đã chọn"` để nhận diện ngay kể cả khi không dựa vào màu sắc.
* **Khoảng trắng:** Giữ lề hai bên `16px`, rãnh cột `16px` và khoảng hở giữa các hàng `8px` giúp 3 hàng loại xe tách rời sạch sẽ, dễ bấm đúng hàng khi di chuyển hoặc trời mưa.
* **Vị trí:** Gom 3 loại xe thành một khối gọn không cần cuộn, căn thẳng cột giá bên phải trên cùng một trục dọc để dò giá nhanh, và đặt nút **Đặt xe** cố định ở đáy màn hình (`bottom: 16px` hoặc `24px`).
* **Trật tự quét F-Pattern:** Mắt quét ngang qua hàng đầu tiên (**Bike** – `3 phút` – `18.000đ`) $\rightarrow$ trượt dọc theo mép trái qua các hàng tiếp theo (**Car 4 chỗ**, **Car 7 chỗ**) $\rightarrow$ dò dọc thẳng xuống cột giá bên phải để so sánh (`18.000đ`, `25.200đ`, `31.200đ`) $\rightarrow$ kết thúc tại nút **Đặt xe** ở phía dưới.

---

## Bước 4: Mình đã áp dụng ở đâu

* **Mình đã áp dụng ở đâu:** Mình áp dụng cho màn hình chọn suất chiếu / định dạng vé xem phim (danh sách 3 lựa chọn: `2D Phụ đề`, `2D Lồng tiếng`, `IMAX 2D` kèm giờ chiếu và giá vé) trên ứng dụng đặt vé xem phim.
* **Mình đã áp dụng ở đâu:** Mình dựng 3 hàng cao `56px` cách nhau `8px` (tổng chiều cao `184px`) trên lưới 4 cột (`lề 16px`, `rãnh 16px`), làm nổi hàng đang chọn bằng viền đậm + dấu chọn (`✓`) và đặt nút chốt ở đáy dùng `#10B981` với chữ `#0F172A`.

---

# KHU VỰC DESIGN (HƯỚNG DẪN DỰNG & GHI CHÚ TRÊN FIGJAM)

## 1. Khung màn hình & Lưới 4 cột
* **Khung màn hình:** Hình chữ nhật `375 × 812px`, nền sáng `#FFFFFF`.
* **Lưới 4 cột (4 dải hình chữ nhật mờ):**
  * Lề trái: `16px` | Lề phải: `16px`
  * 4 cột × `73,75px` | 3 rãnh × `16px`
  * Ghi chú bên cạnh: `Frame 375x812px`, `Margin 16px`, `Gutter 16px`, `Col 73.75px`.

## 2. Danh sách 3 loại xe & Nút Đặt xe (Cuốc 4 km, trời mưa x1.2)
* **Hàng 1 – Bike (Mặc định):** Cao `56px`, rộng `343px`, bo góc `8px`, viền `1px #E2E8F0`, nền `#FFFFFF`.
  * Ô tên xe (`163,5px`, căn trái): `Bike` — *Font: Inter, 16px, SemiBold, lh 22px, #0F172A*.
  * Ô thời gian (`73,75px`): `3 phút` — *Font: Inter, 12px, Regular, lh 18px, #64748B*.
  * Ô giá (`73,75px`, căn phải): `18.000đ` — *Font: Inter, 16px, Bold, lh 22px, #0F172A*.
* **Khoảng cách giữa các hàng:** `8px`.
* **Hàng 2 – Car 4 chỗ (Trạng thái Selected):** Cao `56px`, rộng `343px`, bo góc `8px`, viền đậm `2px #10B981`, nền `#ECFDF5`.
  * Ô tên xe (`163,5px`, căn trái): `✓ Car 4 chỗ` (kèm nhãn nhỏ `Đã chọn`) — *Font: Inter, 16px, SemiBold, lh 22px, #0F172A*.
  * Ô thời gian (`73,75px`): `5 phút` — *Font: Inter, 12px, Regular, lh 18px, #475569*.
  * Ô giá (`73,75px`, căn phải): `25.200đ` — *Font: Inter, 16px, Bold, lh 22px, #0F172A*.
* **Hàng 3 – Car 7 chỗ (Mặc định):** Cao `56px`, rộng `343px`, bo góc `8px`, viền `1px #E2E8F0`, nền `#FFFFFF`.
  * Ô tên xe (`163,5px`, căn trái): `Car 7 chỗ` — *Font: Inter, 16px, SemiBold, lh 22px, #0F172A*.
  * Ô thời gian (`73,75px`): `7 phút` — *Font: Inter, 12px, Regular, lh 18px, #64748B*.
  * Ô giá (`73,75px`, căn phải): `31.200đ` — *Font: Inter, 16px, Bold, lh 22px, #0F172A*.
* **Tổng chiều cao 3 hàng:** Ghi chú `184px` (`56x3 + 8x2`).
* **Nút Đặt xe (Đáy màn hình):** Rộng `343px` (4 cột), cao `48px`, bo góc `8px`, nền `#10B981`, chữ `Đặt xe` màu `#0F172A` (*Inter, 16px, Bold, lh 22px*).

## 3. Khung ứng dụng thực tế (Bước 4 – Không dùng logo/ảnh bản quyền)
* Dựng thêm 1 khung `375 × 812px` với cùng lưới 4 cột (`lề 16px`, `rãnh 16px`), 3 hàng cao `56px` cách nhau `8px` (`tổng cao 184px`):
  * Hàng 1: `2D Phụ đề` | `19:30` | `85.000đ`
  * Hàng 2 (Selected, viền `2px #10B981` + `✓`): `✓ 2D Lồng tiếng` | `20:15` | `95.000đ`
  * Hàng 3: `IMAX 2D` | `21:00` | `160.000đ`
* Nút đáy: `343 × 48px`, nền `#10B981`, chữ `Tiếp tục` màu `#0F172A`, kèm ghi chú đầy đủ thông số `px` và font/màu sắc.