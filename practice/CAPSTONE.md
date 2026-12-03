# Capstone — Personal Finance Management System

Status: proposed, not started. Dữ liệu giả lập, không xử lý tiền thật. Có thể đổi project theo mục tiêu.

Kiến trúc: RN + SQLite offline + Kotlin/Swift native module → HTTPS API → NestJS modular monolith → PostgreSQL. Redis/queue/object storage chỉ thêm khi có use case. CI/CD, logs/metrics, tests; không bắt đầu bằng microservices.

## Milestones
- [ ] Tháng 1: TS strict, API client, UI cơ bản.
- [ ] Tháng 2: transactions list, animation, release profiling, lifecycle, native module.
- [ ] Tháng 3: architecture, offline, security, tests.
- [ ] Tháng 4: NestJS/PostgreSQL, auth, pagination, sync, LLM API qua backend.
- [ ] Tháng 5: system design, RAG Q&A có nguồn, tool calling giới hạn quyền.
- [ ] Tháng 6: Docker, CI/CD, observability, load test, eval AI, demo/ADR.

## Acceptance criteria đề xuất
- CRUD dữ liệu giả lập, xử lý lỗi mạng/offline/conflict.
- API validation, server-side authorization, secure token storage; không nhúng LLM key trong app.
- Tests luồng quan trọng; đo startup/list performance trên release và ghi môi trường đo.
- AI output schema validation, tool permission/error handling, RAG dẫn nguồn hoặc báo thiếu dữ liệu.
- Pipeline checks, local setup, rollback/monitoring; ADR nêu trade-off và giới hạn.

Evidence: Requirement | Decision | AI contribution | Human verification | Tests/metrics | Remaining risk.
