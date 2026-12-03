# Roadmap v2 — AI-augmented Software Engineer

Khởi tạo 2026-12-03. Dự kiến 24 tuần, 10–12 giờ/tuần. Điều chỉnh sau assessment.

## Phân bổ chủ đề
- 25% JS/TS/React/RN advanced
- 25% AI engineering workflow/coding agents
- 20% architecture/system design
- 15% backend/database/native
- 10% AI product integration
- 5% computer science/algorithm

AI được áp dụng xuyên suốt, không thay thế kiến thức nền.

| Tuần | Kỹ thuật | Thực hành kết hợp AI |
|---|---|---|
| 1 | JS execution context, scope, closure, prototype, GC | Tự giải, AI tạo bài tập kiểm chứng |
| 2 | Event loop, Promise, async/await, race condition | Debug async, queue giới hạn concurrency và test |
| 3 | TS strict, generics, conditional/mapped types, unions, infer | Typed API client, kiểm tra type safety |
| 4 | React render/commit, reconciliation, Fiber, batching, hooks, Suspense | Profiling, review stale closure |
| 5 | RN core, Yoga, navigation, AppState, Metro, Expo/bare | Phân tích lifecycle, build |
| 6 | JSI, Fabric, TurboModules, Codegen, Hermes, Legacy Bridge | Agent khảo sát source, note có căn cứ |
| 7 | JS/UI threads, FPS, lists, memory, startup | Benchmark release FlatList/FlashList |
| 8 | Kotlin/Swift, lifecycle, coroutines/concurrency, native module, background, deep link, Reanimated | Module nhỏ, hiểu giới hạn OS |
| 9 | SOLID, cohesion/coupling, DI, KISS/YAGNI | Spec-driven task, acceptance criteria |
| 10 | Feature-based, MVVM, Clean/Hexagonal, repository/adapter/strategy | ADR, đánh giá overengineering |
| 11 | Redux/Zustand/TanStack Query, server/client state, caching, offline | Test sync conflict, agent theo contract |
| 12 | Unit/integration/E2E, secure storage, authentication, OWASP MAS | AI test generation và security review |
| 13 | HTTP/TLS/DNS/TCP, REST, WebSocket, Node | Backend skeleton, API contract |
| 14 | NestJS modules/controllers/services/guards, validation | Endpoint, integration test |
| 15 | PostgreSQL, JOIN/index/EXPLAIN, ACID, isolation | Schema, benchmark query |
| 16 | Redis, queues, RBAC, OAuth/JWT, idempotency, LLM API | Structured output, tool calling, validation |
| 17 | Scalability, latency, throughput, availability | Capacity estimate, system design |
| 18 | Modular monolith/microservices, replication, sharding, CAP, events | Trade-off, failure modes |
| 19 | Embedding, vector search, RAG | Q&A có dẫn nguồn, retrieval eval |
| 20 | MCP, agent architecture, permissions, state/retry | Tool giới hạn quyền, prompt injection test |
| 21 | Linux, Docker, Compose, environment, CI | Container hóa, pipeline |
| 22 | CD, rollback, logs/metrics/traces, load test | Phân tích log giả lập, runbook |
| 23 | Multi-agent, context/token/cost optimization, AI evaluation | So sánh workflow bằng số liệu |
| 24 | Production readiness, system design, portfolio | Demo, tổng kết gaps và roadmap tiếp |

## Học song song
CS: Big O, array/hash map/stack/queue/tree/graph, BFS/DFS, OS process/thread/memory, mutex/semaphore/deadlock, networking, encryption/hashing, compiler/runtime.
Ngôn ngữ: TS, SQL, Kotlin/Swift; Node/NestJS để học backend nhanh. Sau đó chọn Java/Spring Boot (enterprise), Python (AI/automation) hoặc Go (cloud/backend), không học cả ba cùng lúc.

## Lịch mẫu 12h/tuần
T2–T5 mỗi ngày 1.5h, T6 nghỉ, T7/CN mỗi ngày 3h. Phân bổ theo hoạt động: 3h lý thuyết, 6h thực hành, 1.5h CS, 1.5h ôn tập; CS có thể tích hợp vào thực hành để phù hợp tỷ trọng chủ đề.

## Chuẩn đầu ra
Level 1 biết, 2 giải thích, 3 áp dụng, 4 debug/tối ưu, 5 thiết kế và bảo vệ trade-off. Mục tiêu RN/React/TS 4–5; backend/native/architecture 3–4 tùy phạm vi. Evidence: code, test, benchmark, ADR, demo.

Điều chỉnh ban đầu: tăng luyện async/await, Promise và event loop từ Q01. Q02 chưa trả lời. Toàn bộ kế hoạch còn mang tính đề xuất.
