# DisputeIQ Platform (`disputeiq-io`)

An AI-native, multi-tenant dispute and chargeback resolution platform for card issuers and acquirers.

## Architecture Highlights

- **Zero-Trust Mesh**: Kubernetes + Istio ambient mode (`ztunnel` strict mTLS + L7 waypoint `AuthorizationPolicy` by SPIFFE ID).
- **Concurrency & Reliability**: Java 21+ Virtual Threads (`ScopedValue` carrier-safe tenancy, zero `ThreadLocal`), transactional outbox/inbox on Apache Kafka (KRaft + Apicurio), layered idempotency (`Idempotency-Key` + Postgres unique constraint + inbox dedupe).
- **GenAI & RAG**: Hybrid retrieval (`pgvector` HNSW + Postgres FTS + Reciprocal Rank Fusion), LangGraph4j 6-node triage & drafting state graph, Luhn PAN/PII redaction before every LLM call, golden CI evaluation gates, and SSE Case Copilot.
- **Responsive Analyst Console**: React 19 + TypeScript UI (`diq-web`) supporting Laptop, Full HD, 2K (`2560×1440` / `2560×1600`), and 4K UHD viewports with Playwright + k6 end-to-end verification (`diq-e2e`).
- **GitOps Delivery**: Argo CD `ApplicationSets` + shared Helm library chart (`diq-helm-library`) + Kargo promotion.

## Repository Index

| Category | Repositories |
|---|---|
| **Standards & Governance** | `diq-standards`, `.github`, `diq-architecture` |
| **Templates & Shared Libs** | `diq-template-java`, `diq-template-web`, `diq-platform-libs`, `diq-event-schemas`, `diq-helm-library` |
| **Core Services** | `diq-gateway`, `diq-tenant-service`, `diq-dispute-service`, `diq-document-service`, `diq-knowledge-service`, `diq-agent-service`, `diq-notification-service`, `diq-network-simulator` |
| **Frontend, Delivery & E2E** | `diq-web`, `diq-gitops`, `diq-infra`, `diq-e2e` |

See [`diq-architecture`](https://github.com/disputeiq-io/diq-architecture) for C4 diagrams and Architecture Decision Records (ADRs).
