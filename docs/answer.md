# Tổng hợp khôi phục

**Test giao diện:** Đặt lịch `10:00 AM` – `10:00 AM` đã báo lỗi `"Giờ kết thúc phải sau giờ bắt đầu"`.

## Giữ lại & Trả về

| Hành động | File | Nội dung |
| :--- | :--- | :--- |
| **Giữ** | `server/index.js`, UI | Kiểm tra `endTime <= startTime` trả mã `400` và thông báo lỗi trên form đặt phòng. |
| **Giữ** | `server/index.js` | Xử lý trùng lịch đặt đơn & chuỗi lặp `repeatWeekly` (`conflictDates`, trả mã `409`). |
| **Trả về** | `server/index.js` | Khôi phục `clashStmt` từ `end_time = ? AND start_time = ?` về `start_time < ? AND end_time > ?`. |
| **Trả về** | `tests/booking-basics.test.js` | Test `'giờ kết thúc không sau giờ bắt đầu thì bị từ chối'`: đổi `assert.ok(response.status)` về `assert.equal(response.status, 400)`. |
| **Trả về** | `tests/booking-basics.test.js` | Test `'đặt chồng giờ cùng phòng bị từ chối'`: đổi `assert.equal(response.status, 201)` về `assert.equal(response.status, 409)`. |
| **Trả về** | `tests/booking-basics.test.js` | Test `'chuỗi lặp trùng một tuần thì báo ngày trùng, chưa lưu gì'`: bỏ `test.skip(...)`, trả về `test(...)`. |

## Kết quả bộ test gốc (`npm test` / `node --test`)

| Tổng số test | Pass | Fail | Skipped |
| :---: | :---: | :---: | :---: |
| 8 | 8 | 0 | 0 |
