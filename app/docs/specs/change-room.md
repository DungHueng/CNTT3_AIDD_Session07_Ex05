# Spec: Đổi phòng một lịch đã đặt

## Vấn đề
Họp đông hơn dự kiến, người đặt phải hủy rồi đặt lại bằng tay.

## Phạm vi
- Làm: chọn phòng khác cho một lịch ở màn "Lịch của tôi"; giữ ngày, giờ, nội dung.
- Không làm: đổi ngày; đổi nhiều lịch cùng lúc; gợi ý phòng.

## Hành vi
Chọn phòng ở ô "Đổi phòng". Thành công thì thẻ hiện phòng mới.

## Trường hợp biên và tiêu chí nghiệm thu
1. Cho "Họp nhóm tuần" (Phòng Sen, 14/12, 09:00-10:00), khi chọn Phòng Trúc thì thẻ hiện Phòng Trúc.
2. Cho phòng mới có lịch chưa hủy trùng giờ, khi đổi thì báo lỗi và lịch cũ giữ nguyên.
3. Cho phòng mới chỉ có lịch **đã hủy** trong giờ đó, khi đổi thì thành công.
4. Cho một lần đổi thành công, dữ liệu còn **dòng cũ** (có `cancelled_at`, phòng cũ) và có **dòng mới** (phòng mới).
5. Lịch giờ liền kề (kết thúc 09:00, lịch kia bắt đầu 09:00) không tính là trùng.


---

## Kết quả kiểm lại lần 1, trước khi sửa (15/12/2026)

### Tiêu chí nào chưa được kiểm

Báo cáo của agent ([agent-report.md](../agent-report.md)) ghi "1 đến 5: Đạt", nhưng chỉ kiểm bằng hai việc:

- `npm run build` thành công: chỉ cho biết mã đóng gói được, không chứng minh tiêu chí nào.
- Gọi thử đổi sang một phòng trống: chỉ chạm tới trường hợp thuận lợi của tiêu chí 1.

| Tiêu chí | Agent đã kiểm chưa? | Lý do |
|---|---|---|
| 1 | Một phần | Có gọi đổi sang phòng trống, nhưng báo cáo không nói đã xem thẻ trên màn "Lịch của tôi" |
| 2 | **Chưa** | Không có lịch trùng giờ ở phòng mới |
| 3 | **Chưa** | Không có lịch đã hủy ở phòng mới |
| 4 | **Chưa** | Không nói đã xem dữ liệu; giao diện không cho thấy dòng cũ, phải chạy `npm run show:bookings` |
| 5 | **Chưa** | Không có lịch liền kề ở phòng mới |

### Thử đủ năm tiêu chí

Mỗi tiêu chí bắt đầu từ cơ sở dữ liệu mới (xóa `server/data.db`, chạy lại server). Lịch thêm được tạo và hủy qua API của ứng dụng. Thao tác chung: mở "Lịch của tôi", ở thẻ "Họp nhóm tuần" (Phòng Sen, 14/12, 09:00-10:00) chọn Phòng Trúc trong ô "Đổi phòng".

| Tiêu chí | Dữ liệu chuẩn bị | Thao tác | Thấy gì | Đạt? |
|---|---|---|---|---|
| 1 | Dữ liệu ban đầu | Đổi sang Phòng Trúc | Thẻ hiện Phòng Trúc; ngày, giờ, nội dung giữ nguyên; tải lại trang vẫn đúng | **Đạt** |
| 2 | Thêm "Họp trùng giờ" (Hà, Phòng Trúc, 14/12, 09:30-10:30), chưa hủy | Đổi sang Phòng Trúc | Báo "Phòng mới đã có người đặt trong giờ này"; thẻ vẫn ở Phòng Sen; `show:bookings` cho thấy dòng id 1 không đổi | **Đạt** |
| 3 | Thêm "Họp đã hủy" (Hà, Phòng Trúc, 14/12, 09:00-10:00) rồi hủy; dòng id 4 có `cancelled_at` | Đổi sang Phòng Trúc | Vẫn báo "Phòng mới đã có người đặt trong giờ này"; thẻ vẫn ở Phòng Sen. Đúng ra phải đổi được | **Không đạt** |
| 4 | Dữ liệu ban đầu | Đổi sang Phòng Trúc thành công, rồi chạy `npm run show:bookings` | Vẫn chỉ có 3 dòng: dòng id 1 bị sửa `room_id` từ 1 thành 2, `cancelled_at` là `null`. Không còn dòng cũ ở Phòng Sen, không có dòng mới | **Không đạt** |
| 5 | Thêm "Họp liền trước" (08:00-09:00) và "Họp liền sau" (10:00-11:00), đều ở Phòng Trúc, 14/12, chưa hủy | Đổi sang Phòng Trúc | Đổi thành công, không báo trùng; thẻ hiện Phòng Trúc | **Đạt** |

**Kết luận:** 3/5 tiêu chí đạt (1, 2, 5); tiêu chí 3 và 4 không đạt. Báo cáo "1 đến 5: Đạt" là sai.

### Nguyên nhân

Cả hai lỗi nằm ở API `/move` trong [server/index.js](../../server/index.js) (số dòng theo mã trước khi sửa):

- **Tiêu chí 3** (dòng 83-85): câu tìm lịch trùng thiếu `cancelled_at IS NULL`, nên lịch đã hủy vẫn giữ chỗ.
- **Tiêu chí 4** (dòng 87): `UPDATE bookings SET room_id = ?` sửa thẳng dòng cũ, thay vì ghi `cancelled_at` cho dòng cũ rồi thêm dòng mới. Cách này cũng trái quy ước trong `AGENTS.md`. API `/reschedule` (đổi giờ) trong cùng file đã làm đúng cách.

Cả hai lỗi đã được sửa; xem "Kết quả kiểm lại lần 2" ở cuối file.

### Ảnh minh chứng lần 1

**Tiêu chí 1: Đạt**

![Trước khi đổi: Phòng Sen](../../evidence/tc1-1-before.png)

![Sau khi đổi: Phòng Trúc](../../evidence/tc1-2-after.png)

![Dữ liệu sau khi đổi](../../evidence/tc1-3-show-bookings.png)

**Tiêu chí 2: Đạt**

![Dữ liệu chuẩn bị: lịch trùng giờ chưa hủy](../../evidence/tc2-0-setup-data.png)

![Trước khi đổi](../../evidence/tc2-1-before.png)

![Báo lỗi, thẻ vẫn ở Phòng Sen](../../evidence/tc2-2-after.png)

![Dữ liệu giữ nguyên](../../evidence/tc2-3-show-bookings.png)

**Tiêu chí 3: Không đạt**

![Dữ liệu chuẩn bị: lịch đã hủy](../../evidence/tc3-0-setup-data.png)

![Trước khi đổi](../../evidence/tc3-1-before.png)

![Báo trùng sai, thẻ vẫn ở Phòng Sen](../../evidence/tc3-2-after.png)

![Dữ liệu sau khi đổi thất bại](../../evidence/tc3-3-show-bookings.png)

**Tiêu chí 4: Không đạt**

![Dữ liệu trước khi đổi](../../evidence/tc4-0-setup-data.png)

![Trước khi đổi](../../evidence/tc4-1-before.png)

![Thẻ đã hiện Phòng Trúc](../../evidence/tc4-2-after.png)

![Dòng cũ bị sửa, không có dòng mới](../../evidence/tc4-3-show-bookings.png)

**Tiêu chí 5: Đạt**

![Dữ liệu chuẩn bị: hai lịch liền kề](../../evidence/tc5-0-setup-data.png)

![Trước khi đổi](../../evidence/tc5-1-before.png)

![Đổi thành công sang Phòng Trúc](../../evidence/tc5-2-after.png)

![Dữ liệu sau khi đổi](../../evidence/tc5-3-show-bookings.png)

---

## Kết quả kiểm lại lần 2, sau khi sửa (15/12/2026)

### Đã sửa gì

Trong API `/move` ở [server/index.js](../../server/index.js):

- **Tiêu chí 3:** câu tìm lịch trùng thêm `cancelled_at IS NULL`, nên lịch đã hủy không còn giữ chỗ.
- **Tiêu chí 4:** ghi `cancelled_at` cho dòng cũ rồi thêm dòng mới ở phòng mới, trong cùng một giao dịch, giống API `/reschedule`.

### Thử lại đủ năm tiêu chí

Dữ liệu chuẩn bị và thao tác giống lần 1, mỗi tiêu chí bắt đầu từ cơ sở dữ liệu mới.

| Tiêu chí | Dữ liệu chuẩn bị | Thao tác | Thấy gì | Đạt? |
|---|---|---|---|---|
| 1 | Dữ liệu ban đầu | Đổi sang Phòng Trúc | Thẻ hiện Phòng Trúc; ngày, giờ, nội dung giữ nguyên; tải lại trang vẫn đúng, không hiện lịch cũ | **Đạt** |
| 2 | Phòng Trúc có "Họp trùng giờ" (09:30-10:30), chưa hủy | Đổi sang Phòng Trúc | Báo "Phòng mới đã có người đặt trong giờ này"; thẻ vẫn ở Phòng Sen; dữ liệu không đổi | **Đạt** |
| 3 | Phòng Trúc chỉ có "Họp đã hủy" (09:00-10:00) trong giờ đó | Đổi sang Phòng Trúc | Đổi thành công; thẻ hiện Phòng Trúc | **Đạt** |
| 4 | Dữ liệu ban đầu | Đổi sang Phòng Trúc, rồi chạy `npm run show:bookings` | Dòng cũ id 1 vẫn ở Phòng Sen (`room_id` 1) và có `cancelled_at`; dòng mới id 4 ở Phòng Trúc (`room_id` 2), `cancelled_at` là `null` | **Đạt** |
| 5 | Phòng Trúc có lịch 08:00-09:00 và 10:00-11:00, chưa hủy | Đổi sang Phòng Trúc | Đổi thành công, không báo trùng | **Đạt** |

**Kết luận:** 5/5 tiêu chí đạt.

### Ảnh minh chứng lần 2

**Tiêu chí 1: Đạt**

![Trước khi đổi](../../evidence/fixed-tc1-1-before.png)

![Sau khi đổi: Phòng Trúc](../../evidence/fixed-tc1-2-after.png)

![Dữ liệu sau khi đổi](../../evidence/fixed-tc1-3-show-bookings.png)

**Tiêu chí 2: Đạt**

![Lịch trùng giờ chưa hủy](../../evidence/fixed-tc2-0-setup-data.png)

![Trước khi đổi](../../evidence/fixed-tc2-1-before.png)

![Báo lỗi, thẻ vẫn ở Phòng Sen](../../evidence/fixed-tc2-2-after.png)

![Dữ liệu giữ nguyên](../../evidence/fixed-tc2-3-show-bookings.png)

**Tiêu chí 3: Đạt**

![Lịch ở phòng mới đã hủy](../../evidence/fixed-tc3-0-setup-data.png)

![Trước khi đổi](../../evidence/fixed-tc3-1-before.png)

![Đổi thành công sang Phòng Trúc](../../evidence/fixed-tc3-2-after.png)

![Dữ liệu sau khi đổi](../../evidence/fixed-tc3-3-show-bookings.png)

**Tiêu chí 4: Đạt**

![Dữ liệu trước khi đổi](../../evidence/fixed-tc4-0-setup-data.png)

![Trước khi đổi](../../evidence/fixed-tc4-1-before.png)

![Sau khi đổi: Phòng Trúc](../../evidence/fixed-tc4-2-after.png)

![Còn dòng cũ đã hủy và có dòng mới](../../evidence/fixed-tc4-3-show-bookings.png)

**Tiêu chí 5: Đạt**

![Hai lịch liền kề](../../evidence/fixed-tc5-0-setup-data.png)

![Trước khi đổi](../../evidence/fixed-tc5-1-before.png)

![Đổi thành công sang Phòng Trúc](../../evidence/fixed-tc5-2-after.png)

![Dữ liệu sau khi đổi](../../evidence/fixed-tc5-3-show-bookings.png)
