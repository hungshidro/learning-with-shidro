# AI-assisted software engineering

Status: planned. AI tăng throughput; engineer chịu trách nhiệm về thiết kế, chất lượng và rủi ro.

## Workflow
1. Human xác định requirement, constraints, acceptance criteria và risk.
2. Agent đọc context liên quan, đề xuất thiết kế nếu phức tạp.
3. Chia task theo dependency; song song khi phạm vi độc lập, tránh ghi cùng file.
4. Agent triển khai thay đổi tối thiểu, test và sửa lỗi trong phạm vi.
5. Verify qua tests, static analysis, diff và measurement; human review phần rủi ro cao (auth, tiền, dữ liệu, migration, quyền, concurrency).
6. Deploy khi được phép, có rollback và monitoring. Không review lặp lại nếu không có căn cứ.

## Prompt template
```text
Goal: ...
Relevant context / files: ...
Constraints / non-goals: ...
Acceptance criteria: ...
Verification: run relevant checks; report actual results.
Do not refactor unrelated code or repeat review without a new finding.
Return changed files, results, remaining risks/blockers.
```

## Model/tool selection
Model nhẹ cho tác vụ cơ học, reasoning mạnh cho thiết kế/debug phức tạp; đo quality/latency/cost thực tế. Cấp least privilege; không gửi secrets, dữ liệu thật. Multi-agent khi contract rõ; worktree/branch riêng, test tích hợp.

## Kiến thức cần học
- LLM, tokenization, context window, hallucination, prompt caching.
- Structured output (schema validation), tool calling (authorization, timeout, idempotency).
- Embedding, vector search, RAG (retrieval, citations, eval).
- MCP (client/server, tools/resources/prompts, trust boundary).
- Agent state, retries, budgets, termination, human approval.
- Prompt injection, data exfiltration, unsafe tool calls.
- Evaluation: correctness, task completion, regression, latency, cost; compare baseline.
- Fine-tuning khi có use case và data; chưa ưu tiên training model.

## Practice
Tạo spec bug giả lập, giao AI sửa và test; tự kiểm tra diff/edge cases. So sánh manual và AI-assisted bằng elapsed time, rework, defects, token cost. AI product: test output sai schema, tool failure, input độc hại và fallback.
