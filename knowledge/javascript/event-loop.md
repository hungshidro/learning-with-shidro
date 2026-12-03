# JavaScript Event Loop

Status: needs review. Phạm vi browser hiện đại; không mặc định host scheduling giống Node.js hay React Native.

Call stack chứa frame đang chạy. Host quản lý timer và task queues. Promise reactions và continuation sau await sử dụng microtasks. Sau task, browser thực hiện microtask checkpoint, drain cả microtasks mới phát sinh trước task tiếp theo; có thể render giữa các task. Timer 0 chỉ là ngưỡng chờ theo cơ chế timer. Browser có nhiều task queues/sources, không phải global FIFO tuyệt đối.

Ví dụ [Q01](../../assessment/QUESTIONS.md#q01--javascript-event-loop):

| Giai đoạn | Output mới | Microtasks còn chờ | Timer đã đăng ký/chưa chạy |
|---|---|---|---|
| Script đồng bộ | A E G | C, F | B |
| Microtask C | C | F | B, D |
| Microtask F | F | — | B, D |
| Timer B | B | — | D |
| Timer D | D | — | — |

Bảng timer là mô hình giản lược, không có nghĩa callback vào task queue ngay lúc đăng ký.

## Pitfalls
- async không biến cả function thành bất đồng bộ; code trước await vẫn chạy đồng bộ.
- await đã resolved vẫn tạm dừng continuation.
- Không drain toàn bộ task queue rồi mới chạy microtasks.
- Microtask tạo liên tục có thể trì hoãn task/render.
- Không dùng timer để đảm bảo ordering nghiệp vụ hoặc thời gian chính xác.

## Thực hành chưa làm
Dự đoán output nested then/await/timer trước khi chạy, đổi thứ tự đăng ký và giải thích. Viết queue giới hạn concurrency, có test rejection. Sau khi tự làm, yêu cầu AI tạo edge cases và kiểm chứng.

## Tham khảo
- https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Execution_model
- https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/await
- https://developer.mozilla.org/en-US/docs/Web/API/HTML_DOM_API/Microtask_guide
