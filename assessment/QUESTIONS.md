# Assessment questions

Chấm 0–10 theo tính đúng, lập luận, trade-off và khả năng kiểm chứng phù hợp. Câu sau có thể thích ứng.

## Q01 — JavaScript Event Loop
Status: answered. Browser hiện đại.

```js
console.log('A');
setTimeout(() => console.log('B'), 0);
Promise.resolve().then(() => {
  console.log('C');
  setTimeout(() => console.log('D'), 0);
});
async function execute() {
  console.log('E');
  await Promise.resolve();
  console.log('F');
}
execute();
console.log('G');
```
1. Thứ tự output?
2. Giải thích tại sao?
3. Quan hệ call stack, microtask queue, task queue, event loop?
4. Tại sao setTimeout 0 không chạy ngay?

## Q02 — API concurrency & AI-assisted development
Status: pending. Middle+.

10 API React Native gọi đồng thời khi access token hết hạn, đều nhận HTTP 401. AI sinh Axios interceptor:

```ts
axiosInstance.interceptors.response.use(
  response => response,
  async error => {
    const originalRequest = error.config;
    if (error.response?.status === 401) {
      const newToken = await refreshToken();
      originalRequest.headers.Authorization = `Bearer ${newToken}`;
      return axiosInstance(originalRequest);
    }
    return Promise.reject(error);
  },
);
```
Giả sử refreshToken gọi API refresh và trả access token mới.
1. Đoạn code có vấn đề gì khi 10 API nhận 401 đồng thời?
2. Thiết kế giải pháp xử lý?
3. Viết prompt giao nhiệm vụ cho AI Coding Agent để sửa đúng vấn đề.
4. Kiểm tra gì trước Production?

Không cần code hoàn chỉnh. Chưa công bố đáp án.
