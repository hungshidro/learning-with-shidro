# Assessment lessons

## 2026-12-03 — Q01 Event Loop
Điểm: 5/10 (định tính). Nắm ý chính đồng bộ trước, microtask trước task tiếp theo; output chưa chính xác.
Đáp án: A E G C F B D.
- E chạy đồng bộ trước await.
- C đăng ký trước continuation F.
- B đăng ký timer trước D.
- Timer delay là ngưỡng chờ, không đảm bảo thời điểm chạy.
- Microtask checkpoint xử lý cả microtask phát sinh trước task tiếp theo.

Khoảng trống: async/await internals, microtask ordering, timer registration. Hành động: luyện nested Promise/await/timer, dự đoán trước khi chạy và kiểm chứng.
Xem [note chi tiết](../knowledge/javascript/event-loop.md).

## Q02
Chưa trả lời, chưa kết luận.
