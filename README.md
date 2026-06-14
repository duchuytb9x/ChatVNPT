# High Level Design - Internal Chat Platform

**Author:** Phan Duc Huy  
**Role:** Software Architect Candidate  
**Version:** 2.1 - merged HLD, production-grade reliability and security refinement  
**Project:** Hệ thống chat - Nền tảng giao tiếp nội bộ VNPT

## 1. Overview

### 1.1 Purpose

Tài liệu này mô tả thiết kế High Level Design cho hệ thống **Internal Chat Platform** nhằm đáp ứng BRD tuyển dụng vị trí Software Architecture.

Mục tiêu chính:

- Hỗ trợ chat realtime 1-1 và nhóm.
- Lưu trữ lịch sử chat và tìm kiếm theo từ khóa, thời gian, người gửi.
- Hỗ trợ notification qua push/email.
- Quản lý người dùng, nhóm, vai trò và phân quyền.
- Tích hợp ERP/CRM/SSO hiện có.
- Đảm bảo bảo mật, compliance và khả năng mở rộng.
- Triển khai theo hướng cloud-native bằng Docker, Kubernetes, Kafka và observability đầy đủ.

### 1.2 Scope

In scope:

- Chat 1-1 và group chat realtime.
- WebSocket/WSS cho realtime connection.
- File/media sharing.
- Message history và advanced search.
- Push/email notifications.
- RBAC và SSO integration.
- ERP/CRM integration qua API/event.
- Audit log, monitoring, tracing, alerting.
- Docker/Kubernetes deployment.

Out of scope:

- Voice call.
- Video call.
- AI assistant/chatbot.

## 2. Business Requirements Mapping

| BR | Requirement | Capability | Proposed Technology |
|---|---|---|---|
| BR-1 | Chat realtime 1-1 và nhóm | Chat Svc, ws-gateway | WebSocket/WSS, Redis presence, Kafka |
| BR-2 | Lưu trữ và tìm kiếm lịch sử | Chat Svc, Search Svc | PostgreSQL, Elasticsearch/OpenSearch |
| BR-3 | Push/email notification | Notify Svc, workers | Kafka consumers, FCM/APNs, SMTP |
| BR-4 | Role-based access control | Auth Svc, User Svc | OIDC/SAML SSO, JWT, RBAC policy |
| BR-5 | End-to-end encryption | Client crypto, key management | TLS/mTLS, app-level encryption, KMS/Vault |
| BR-6 | ERP/CRM/SSO integration | Integration workers/adapters | REST/gRPC, retry, circuit breaker |
| BR-7 | Security compliance | Security controls | ISO 27001, OWASP Top 10, audit log, scan |
| BR-8 | Scalability | Platform runtime | Docker, Kubernetes HPA, Kafka, Redis |

## 3. Architecture Principles

### 3.1 Modular Architecture

Hệ thống được thiết kế theo hướng modular, tách domain theo trách nhiệm:

- Authentication Module
- User Management Module
- Chat Module
- Realtime Gateway Module
- Notification Module
- Search Module
- File/Media Module
- Integration Module
- Audit Module

Lý do:

- Giảm coupling giữa các phần.
- Dễ scale độc lập.
- Dễ release độc lập.
- Dễ chuyển từ modular service sang microservices khi quy mô tăng.

### 3.2 Cloud-Native Architecture

Hệ thống cần chạy được trên cloud hoặc on-prem Kubernetes:

- Containerized bằng Docker.
- Orchestrated bằng Kubernetes.
- Horizontal scaling theo load thực tế.
- Config externalized qua ConfigMap/Secret.
- Health check, readiness/liveness/startup probes.
- Observability bằng metrics, logs, traces.
- CI/CD, image scanning, versioned deployment.

### 3.3 Sync Path vs Async Path

Một nguyên tắc quan trọng của hệ thống chat:

- **Sync path** phải ngắn để đạt latency ≤200ms.
- **Async path** xử lý các tác vụ phụ trợ qua Kafka.

Sync path:

```text
Client -> API Gateway/ws-gateway -> Auth/User check -> Chat Svc -> PostgreSQL -> ACK
```

Async path:

```text
Kafka -> Notify Worker / Search Indexer / Media Worker / ERP-CRM Integration Worker
```

### 3.4 Reliability Pattern: Transactional Outbox

Kafka events must not be published directly as a best-effort side effect after database commit. The system should use **Transactional Outbox Pattern**:

1. Chat Svc writes business data, for example `messages`, and `outbox_events` in the same PostgreSQL transaction.
2. Outbox Publisher reads unsent events from PostgreSQL.
3. Outbox Publisher publishes events to Kafka.
4. After Kafka ACK, the event is marked as published.

This prevents the failure case where message data is committed but notification/search never receives the corresponding event.

## 4. System Context

```mermaid
flowchart LR
    EndUser["End Users<br/>Web/Mobile"]
    Admin["IT / Security Admin"]
    Platform["Internal Chat Platform"]
    SSO["SSO / Active Directory"]
    ERP["ERP"]
    CRM["CRM"]
    Push["Push Gateway<br/>FCM/APNs"]
    Email["Email Gateway<br/>SMTP"]
    Observability["Monitoring / Logging / SIEM"]

    EndUser --> Platform
    Admin --> Platform
    Platform --> SSO
    Platform --> ERP
    Platform --> CRM
    Platform --> Push
    Platform --> Email
    Platform --> Observability
```

Stakeholders:

| Stakeholder | Role | Impact on Architecture |
|---|---|---|
| Người dùng cuối | Sử dụng chat, tìm kiếm, nhận thông báo | Cần UX realtime, latency thấp, đa nền tảng |
| Quản lý cấp cao | Quyết định mục tiêu, ngân sách, KPI | Cần availability, scalability, roadmap rõ |
| Bộ phận IT | Triển khai, vận hành, backup, incident | Cần Docker/K8s, monitoring, runbook |
| Bộ phận bảo mật | Kiểm soát compliance, audit, security | Cần RBAC, encryption, audit log, vulnerability scan |
| Đối tác ERP/CRM/SSO | Cung cấp API/SDK và dữ liệu tích hợp | Cần adapter, retry, fallback, circuit breaker |

## 5. High-Level Architecture

```mermaid
flowchart TB
    Client["Web/Mobile Client"]
    DNS["DNS / WAF"]
    LB["Load Balancer"]
    Ingress["Kubernetes Ingress"]
    APIGW["API Gateway"]

    Auth["Auth Svc"]
    UserSvc["User Svc"]
    Chat["Chat Svc"]
    WSGW["ws-gateway"]
    FileSvc["File Svc"]
    Search["Search Svc"]
    Notify["Notify Svc"]
    Integration["Integration Svc"]
    Outbox["Outbox Publisher"]

    Kafka["Kafka Event Backbone"]
    PG["PostgreSQL"]
    Redis["Redis Cluster"]
    ES["Elasticsearch"]
    Obj["Object Storage<br/>MinIO/S3"]

    Client -->|HTTPS/WSS| DNS --> LB --> Ingress --> APIGW
    APIGW --> Auth
    APIGW --> UserSvc
    APIGW --> Chat
    APIGW --> WSGW
    APIGW --> FileSvc
    APIGW --> Search

    Chat --> PG
    Chat --> Redis
    Chat --> Outbox
    Outbox --> PG
    Outbox --> Kafka
    WSGW --> Redis
    FileSvc --> PG
    FileSvc --> Obj
    Search --> ES
    Search --> PG
    Notify --> Kafka
    Integration --> Kafka
    Kafka --> Notify
    Kafka --> Search
    Kafka --> Integration
    FileSvc --> Obj
```

Layering:

1. **Access Layer:** DNS, WAF, Load Balancer, Ingress, API Gateway.
2. **Application Layer:** Auth, User, Chat, ws-gateway, File, Search, Notify, Integration, Outbox Publisher.
3. **Event Layer:** Kafka.
4. **Data Layer:** PostgreSQL, Redis, Elasticsearch, Object Storage.
5. **Operations Layer:** CI/CD, Docker, Kubernetes, monitoring, logging, tracing, alerting.

## 6. Service Responsibilities

### 6.1 API Gateway

Responsibilities:

- Route HTTP/WSS traffic.
- Validate access token.
- Rate limit.
- Request validation.
- Correlation ID injection.
- Route `/api/*` to REST services and `/ws` to ws-gateway.

Suggested technologies:

- Kong
- NGINX Ingress
- Apache APISIX
- Envoy Gateway

### 6.2 Auth Service

Responsibilities:

- SSO/OIDC/SAML integration.
- JWT issue/validate.
- Token refresh.
- Session policy.
- Device registration for E2EE public keys.

Integrations:

- Active Directory
- Enterprise SSO Provider
- KMS/Vault for secrets

### 6.3 User Service

Responsibilities:

- User profile.
- Department/organization structure.
- Role management.
- Group membership.
- User preferences: mute, notification, do-not-disturb.
- RBAC policy source.

Storage:

- PostgreSQL as source of truth.
- Redis cache for hot membership/presence lookups.

### 6.4 ws-gateway

Responsibilities:

- Maintain WebSocket connections.
- Heartbeat/ping-pong.
- Register presence in Redis.
- Deliver realtime events to connected clients.
- Drain connections during rolling update.

Important:

- `ws-gateway` should not own business state.
- Business validation remains in Chat/User services.
- Presence state can be temporary; Redis is not source of truth.

### 6.5 Chat Service

Responsibilities:

- Create conversation.
- Send message.
- Validate membership/RBAC.
- Persist message.
- Maintain message status and read receipt.
- Write domain events to `outbox_events`.

Storage:

- PostgreSQL for conversation/message/receipt.
- Redis for presence lookup.
- Transactional outbox for async event propagation.

### 6.6 Search Service

Responsibilities:

- Search message history by keyword/time/sender.
- Permission filter before returning result.
- Hydrate search result from PostgreSQL.

Storage:

- Elasticsearch/OpenSearch for index.
- PostgreSQL for canonical message data.

### 6.7 Notification Service

Responsibilities:

- Consume `message.created` events.
- Check user notification preferences.
- Send push/email notification.
- De-duplicate events.
- Retry provider failures.

Integrations:

- FCM/APNs
- SMTP/Email gateway

### 6.8 File Service

Responsibilities:

- Initialize attachment upload.
- Generate pre-signed upload/download URLs.
- Persist attachment metadata.
- Validate file size/type policy.
- Mark upload complete and create `attachment.uploaded` outbox event.

Storage:

- Object Storage: MinIO/S3 for file binary.
- PostgreSQL: attachment metadata.

### 6.9 Media Worker

Responsibilities:

- Scan uploaded file.
- Generate thumbnail/transcode if needed.
- Update attachment status.

Storage:

- Object Storage: MinIO/S3.
- PostgreSQL: attachment metadata.

### 6.10 Outbox Publisher

Responsibilities:

- Poll or stream unsent records from `outbox_events`.
- Publish domain events to Kafka.
- Mark published events after Kafka ACK.
- Retry with backoff and expose lag metrics.

Reliability:

- Events must contain `eventId` for idempotent consumers.
- Consumers must de-duplicate by `eventId`.

### 6.11 Integration Service

Responsibilities:

- Sync user/org/customer metadata with ERP/CRM.
- Consume Kafka events for integration.
- Retry with exponential backoff.
- Circuit breaker for unstable ERP/CRM APIs.

## 7. Core Workflows

### 7.1 Login And Open WebSocket

```mermaid
sequenceDiagram
    participant C as Client
    participant GW as API Gateway
    participant Auth as Auth Svc / SSO
    participant User as User Svc
    participant WS as ws-gateway
    participant Redis as Redis

    C->>GW: POST /auth/login or SSO redirect
    GW->>Auth: Validate credential / SSO callback
    Auth-->>GW: JWT / access token
    GW-->>C: access token + refresh token
    C->>GW: GET /me
    GW->>User: Load profile, roles, permissions
    User-->>C: user profile
    C->>GW: WSS /ws?token=...
    GW->>WS: Route WebSocket upgrade
    WS->>Auth: Verify token
    WS->>Redis: SET presence userId -> gateway/session TTL
    WS-->>C: WebSocket connected
```

### 7.2 Send 1-1 Message

```mermaid
sequenceDiagram
    participant A as Sender Client
    participant GW as API Gateway
    participant Chat as Chat Svc
    participant User as User Svc
    participant PG as PostgreSQL
    participant Redis as Redis Presence
    participant WS as ws-gateway
    participant Outbox as Outbox Publisher
    participant Kafka as Kafka
    participant Notify as Notify Worker
    participant B as Recipient Client

    A->>GW: POST /conversations/{id}/messages
    GW->>Chat: Forward message request
    Chat->>User: Check sender membership/RBAC
    User-->>Chat: Allowed
    Chat->>PG: INSERT message + initial receipt + outbox event
    PG-->>Chat: Committed
    Chat->>Redis: Lookup recipient online session
    alt Recipient online
        Chat->>WS: Deliver message to recipient gateway
        WS-->>B: message:new over WSS
    else Recipient offline
        Chat-->>Chat: no realtime delivery
    end
    Chat-->>A: ACK messageId, sentAt
    Outbox->>PG: Read unsent message.created
    Outbox->>Kafka: publish message.created
    Kafka->>Notify: consume message.created and notify offline users
```

Design decision:

- Message must be persisted to PostgreSQL before fan-out.
- Kafka event is published exactly once logically through Transactional Outbox.
- Notification and search must not block ACK to sender.
- Consumers must be idempotent by `eventId`.

### 7.3 Send Group Message

```mermaid
sequenceDiagram
    participant A as Sender Client
    participant Chat as Chat Svc
    participant User as User Svc
    participant PG as PostgreSQL
    participant Redis as Redis Presence
    participant Fanout as Fan-out Router
    participant WS as ws-gateway
    participant Outbox as Outbox Publisher
    participant Kafka as Kafka
    participant Notify as Notify Worker
    participant Members as Group Members

    A->>Chat: POST /conversations/{groupId}/messages
    Chat->>User: Validate sender is group member
    User-->>Chat: allowed + group policy
    Chat->>PG: INSERT group message + outbox event
    PG-->>Chat: committed
    Chat->>User: Get group members
    User-->>Chat: member list
    Chat->>Redis: Lookup online members
    Redis-->>Chat: online user -> gateway/session
    Chat->>Fanout: Fan-out message to online members
    Fanout->>WS: Send to target gateway sessions
    WS-->>Members: message:new over WSS
    Chat-->>A: ACK messageId, sentAt
    Outbox->>PG: Read unsent message.created
    Outbox->>Kafka: publish message.created
    Kafka->>Notify: Notify offline users according to policy
```

Group chat rules:

- Do not push notification to sender.
- Muted members still have message in history but do not receive push.
- For large groups, fan-out should batch by gateway/session.
- Membership source of truth is User/PostgreSQL, not Redis.

### 7.4 Read Receipt

```mermaid
sequenceDiagram
    participant B as Recipient Client
    participant WS as ws-gateway
    participant Chat as Chat Svc
    participant PG as PostgreSQL
    participant Outbox as Outbox Publisher
    participant Kafka as Kafka
    participant A as Sender Client

    WS-->>B: message:new
    B->>WS: message:delivered
    WS->>Chat: POST /messages/{id}/receipts delivered
    Chat->>PG: UPSERT receipt deliveredAt + outbox event
    Outbox->>PG: Read unsent receipt.updated
    Outbox->>Kafka: publish receipt.updated
    Kafka-->>A: sender ws update
    B->>WS: message:read
    WS->>Chat: POST /messages/{id}/receipts read
    Chat->>PG: UPSERT receipt readAt + outbox event
    Outbox->>PG: Read unsent receipt.updated
    Outbox->>Kafka: publish receipt.updated
```

Implementation notes:

- Receipt update must be idempotent.
- Group receipt uses `(messageId, userId)` uniqueness.
- Aggregate read count can be used for large groups.

### 7.5 File/Media Sharing

```mermaid
sequenceDiagram
    participant C as Client
    participant File as File Svc
    participant Obj as Object Storage
    participant PG as PostgreSQL
    participant Outbox as Outbox Publisher
    participant Kafka as Kafka
    participant Worker as Media/Virus Worker

    C->>File: POST /attachments/init {filename, size, mime}
    File->>PG: INSERT attachment status=pending
    File-->>C: pre-signed upload URL + attachmentId
    C->>Obj: PUT file via pre-signed URL
    C->>File: POST /attachments/{id}/complete
    File->>PG: UPDATE attachment status=uploaded + outbox event
    Outbox->>PG: Read unsent attachment.uploaded
    Outbox->>Kafka: publish attachment.uploaded
    Kafka->>Worker: scan/transcode/generate thumbnail
    Worker->>Obj: read object
    Worker->>PG: UPDATE attachment status=ready/blocked
    C->>Chat: POST message with attachmentId
```

Design decision:

- Large files should not pass through Chat Svc.
- File Svc owns upload URL and attachment metadata lifecycle.
- Chat Svc only references `attachmentId` after attachment is ready or accepted by policy.
- Object Storage stores binary.
- PostgreSQL stores metadata.
- Worker controls scan/transcode status.

### 7.6 Search History

```mermaid
sequenceDiagram
    participant C as Client
    participant Search as Search Svc
    participant User as User Svc
    participant ES as Elasticsearch
    participant PG as PostgreSQL
    participant Kafka as Kafka
    participant Indexer as Search Indexer

    Kafka->>Indexer: message.created
    Indexer->>ES: index message fields
    C->>Search: GET /search?q=...&conversationId=...
    Search->>User: Check user access to conversation
    User-->>Search: allowed conversations
    Search->>ES: query keyword/time/sender
    ES-->>Search: message ids + highlights
    Search->>PG: load canonical message data
    Search-->>C: search results
```

Important:

- Elasticsearch is an index, not source of truth.
- Search result must be permission-filtered.
- With full E2EE, server-side plaintext search becomes limited.

### 7.7 Notification

```mermaid
sequenceDiagram
    participant Kafka as Kafka
    participant Notify as Notify Svc
    participant User as User Svc
    participant Redis as Redis
    participant Push as FCM/APNs
    participant SMTP as Email/SMS Gateway

    Kafka->>Notify: consume message.created
    Notify->>User: Load recipient preferences
    Notify->>Redis: Check online/presence/mute state
    alt Push allowed
        Notify->>Push: Send push notification
    else Email fallback
        Notify->>SMTP: Send email
    else Muted/do-not-disturb
        Notify->>Notify: Skip or delay
    end
```

## 8. Data Model

### 8.1 Core Entities

| Entity | Purpose | Storage |
|---|---|---|
| User | User identity, SSO mapping, status | PostgreSQL |
| Department | Organization hierarchy | PostgreSQL |
| Role | RBAC role | PostgreSQL |
| Conversation | 1-1 or group chat room | PostgreSQL |
| ConversationMember | Member, role, mute/leave state | PostgreSQL, Redis cache |
| Message | Message metadata and content/ciphertext | PostgreSQL |
| MessageReceipt | Sent/delivered/read state per user | PostgreSQL |
| Attachment | File/media metadata and object key | PostgreSQL, Object Storage |
| AuditLog | Compliance evidence | PostgreSQL/log archive |
| OutboxEvent | Reliable event publication to Kafka | PostgreSQL, Kafka |

### 8.2 Suggested Tables

```text
users(
  id, username, email, department_id, role_id,
  sso_subject, status, created_at, updated_at
)

conversations(
  id, type, name, created_by, created_at, updated_at
)

conversation_members(
  conversation_id, user_id, role, mute_status,
  joined_at, left_at
)

messages(
  id, conversation_id, sender_id, client_message_id,
  message_type, content_ciphertext, metadata_json,
  status, created_at, updated_at
)

message_receipts(
  message_id, user_id, status, delivered_at, read_at, updated_at
)

attachments(
  id, message_id, uploader_id, object_key, file_name,
  mime_type, file_size, scan_status, created_at, updated_at
)

audit_logs(
  id, actor_id, action, resource_type, resource_id,
  metadata_json, created_at
)

outbox_events(
  id, aggregate_type, aggregate_id, event_type,
  event_payload_json, status, retry_count,
  created_at, published_at
)
```

### 8.3 Idempotency, Index And Partition Strategy

Idempotency:

- `messages` should have unique key `(sender_id, client_message_id)`.
- Kafka events must have globally unique `eventId`.
- Consumers must store processed `eventId` or use idempotent upsert.
- Receipt update should use unique key `(message_id, user_id)`.

Indexes:

- `messages(conversation_id, created_at desc)` for history pagination.
- `messages(sender_id, created_at desc)` for sender filter.
- `conversation_members(user_id, conversation_id)` for permission checks.
- `message_receipts(message_id, user_id)` for read/delivered status.
- `attachments(message_id)` for message attachment lookup.
- `outbox_events(status, created_at)` for publisher polling.

Partitioning:

- Partition large `messages` table by time, for example monthly, or by hash of `conversation_id` depending on workload.
- Keep hot partitions indexed and archive cold partitions according to retention policy.
- Elasticsearch index should be time-based or conversation-sharded for scalable reindexing.

### 8.4 Data Storage Decision

| Data Type | Source of Truth | Read Optimization |
|---|---|---|
| Message history | PostgreSQL | Elasticsearch |
| Presence | Redis TTL | None |
| Conversation membership | PostgreSQL | Redis cache |
| File binary | Object Storage | CDN/internal cache if allowed |
| Audit event | PostgreSQL/log archive | SIEM |
| Domain event | PostgreSQL outbox | Kafka |

## 9. Security Architecture

### 9.1 Authentication

- OAuth2/OpenID Connect.
- SSO/Active Directory integration.
- JWT access token.
- Refresh token rotation.
- Device/session management.

### 9.2 Authorization

- RBAC by role.
- Conversation membership check.
- Admin/security operations require elevated permission.
- Search API must filter by allowed conversation.

### 9.3 Transport Security

- Public traffic: HTTPS/WSS with TLS 1.3.
- Internal service-to-service traffic: mTLS where supported.
- Certificates managed by cert-manager or enterprise PKI.

### 9.4 Data Protection

- Encryption at rest for PostgreSQL, Object Storage, Elasticsearch.
- Secret management through Vault/KMS/Kubernetes Secret with rotation.
- Audit logging for admin/security-sensitive actions.
- Vulnerability scanning in CI/CD.

### 9.5 E2EE Consideration

BR-5 yêu cầu End-to-End Encryption, trong khi BR-2 yêu cầu full-text search. Hai yêu cầu này có tradeoff quan trọng.

```mermaid
flowchart LR
    Plain["Plaintext on server"] --> Search["Server-side full-text search possible"]
    E2EE["Full E2EE"] --> NoPlain["Server cannot read plaintext"]
    NoPlain --> LimitedSearch["Server-side plaintext search limited"]
```

Recommended approach:

The proposed architecture uses **hybrid conversation security mode**:

| Mode | Use Case | Message Storage | Search Capability |
|---|---|---|---|
| Standard Enterprise Mode | Normal internal chat requiring full-text search and compliance audit | Server-side encrypted at rest, plaintext available only inside trusted service boundary | Full server-side search |
| High-Sensitivity E2EE Mode | Confidential conversation requiring BR-5 strict E2EE | Client-side ciphertext, server stores ciphertext and minimal metadata | Metadata search only; plaintext search is client-side or unavailable |

Baseline controls for both modes:

- Always enforce TLS 1.3 in transit.
- Always encrypt data at rest.
- Always use RBAC, audit logging and secret rotation.
- For E2EE mode, client encrypts before send and server must not read plaintext.

SA decision:

- The platform supports BR-5 through **High-Sensitivity E2EE Mode**.
- Full-text server-side search is available only for Standard Enterprise Mode.
- Product/business owner must explicitly decide which conversations require strict E2EE because it limits server-side search, DLP and eDiscovery.

### 9.6 E2EE Dev Flow

```mermaid
sequenceDiagram
    participant A as Sender Client
    participant Key as Key/User Svc
    participant Chat as Chat Svc
    participant PG as PostgreSQL
    participant B as Recipient Client

    A->>Key: Get recipient public keys / group device keys
    Key-->>A: public keys
    A->>A: Encrypt plaintext -> ciphertext
    A->>Chat: POST message {ciphertext, encryptedKeys, metadata}
    Chat->>PG: Store ciphertext only
    Chat-->>B: message:new ciphertext
    B->>B: Unwrap key with private key
    B->>B: Decrypt locally
```

Server may know:

- conversationId
- senderId
- timestamp
- routing metadata
- attachment metadata
- delivery/read receipt
- audit trail

Server must not know in full E2EE mode:

- plaintext message
- private keys
- unwrapped conversation key
- raw file content if client-side encrypted

## 10. Deployment Architecture

### 10.1 Kubernetes Topology

```mermaid
flowchart TB
    subgraph IngressNS["ingress-system namespace"]
        Ingress["Ingress Controller"]
        Cert["cert-manager"]
    end

    subgraph AppNS["chat-platform namespace"]
        APIGW["api-gateway Deployment"]
        WSGW["ws-gateway Deployment"]
        FileSvc["file-api Deployment"]
        Chat["chat-api Deployment"]
        Auth["auth Deployment"]
        User["user Deployment"]
        Outbox["outbox-publisher Worker"]
        SearchWorker["search-indexer Worker"]
        NotifyWorker["notification Worker"]
        IntegrationWorker["integration Worker"]
    end

    subgraph Data["data / external managed services"]
        PG["PostgreSQL Cluster"]
        Redis["Redis Cluster"]
        Kafka["Kafka Cluster"]
        ES["Elasticsearch Cluster"]
        Obj["MinIO/S3"]
    end

    Ingress --> APIGW
    APIGW --> WSGW
    APIGW --> Chat
    APIGW --> Auth
    APIGW --> User
    APIGW --> FileSvc
    Chat --> PG
    Chat --> Redis
    FileSvc --> PG
    FileSvc --> Obj
    Outbox --> PG
    Outbox --> Kafka
    SearchWorker --> ES
    SearchWorker --> Kafka
    NotifyWorker --> Kafka
    IntegrationWorker --> Kafka
```

### 10.2 Kubernetes Objects

| Concern | Kubernetes Object |
|---|---|
| Service runtime | Deployment |
| Internal routing | Service |
| External routing | Ingress |
| Config | ConfigMap |
| Secrets | Secret / ExternalSecret |
| Scaling | HPA |
| Availability | PodDisruptionBudget |
| Isolation | Namespace, NetworkPolicy |
| Security identity | ServiceAccount, RBAC |

### 10.3 Docker And CI/CD

```mermaid
flowchart LR
    Code["Source Code"]
    CI["CI Pipeline"]
    Test["Unit/API/Security Tests"]
    Image["Docker Image"]
    Registry["Container Registry"]
    Helm["Helm/Kustomize"]
    K8s["Kubernetes Deploy"]

    Code --> CI --> Test --> Image --> Registry --> Helm --> K8s
```

CI/CD requirements:

- Build minimal Docker images.
- Run unit/API tests.
- Run SAST/dependency/image scan.
- Push versioned image to registry.
- Deploy with Helm/Kustomize.
- Support rollback/canary.

## 11. Scalability And Realtime Design

### 11.1 WebSocket Scaling

```mermaid
flowchart LR
    Client["Client Connections"]
    WSGW["ws-gateway Pods"]
    Redis["Redis Presence<br/>userId -> gateway/session"]
    Chat["Chat Svc"]
    Fanout["Fan-out Router"]
    Kafka["Kafka"]

    Client --> WSGW
    WSGW --> Redis
    Chat --> Fanout
    Fanout --> Redis
    Fanout --> WSGW
    Fanout --> Kafka
```

Scaling rules:

- Scale `ws-gateway` by active connections, CPU, memory and RPS.
- Scale API services by CPU/RPS/latency.
- Scale workers by Kafka lag.
- Redis presence maps user/session to gateway pod.
- Sticky session can optimize but must not be source of truth.

### 11.2 Latency Control

To achieve latency ≤200ms:

- Avoid ERP/CRM/Search in critical path.
- Commit message to PostgreSQL before ACK.
- Push notification and search indexing async via Kafka.
- Cache hot membership/presence in Redis.
- Use connection pooling for PostgreSQL.
- Keep payload small; upload file separately.

## 12. Non-Functional Requirements Mapping

| Requirement | Architecture Solution |
|---|---|
| Latency ≤200ms | WebSocket/WSS, short sync path, Redis presence, async Kafka |
| ≥10,000 concurrent users | Horizontal scale ws-gateway, HPA, Redis Cluster |
| Availability ≥99.9% | Multi-replica workloads, probes, PDB, HA database/broker |
| Security | TLS 1.3, mTLS, encryption at rest, RBAC, audit log |
| Compliance | ISO 27001 controls, OWASP Top 10, vulnerability scan, audit evidence |
| Scalability | Docker/Kubernetes, Kafka event backbone, worker scaling |
| Maintainability | Modular services, CI/CD, observability, versioned APIs |
| Search Performance | Elasticsearch/OpenSearch index with PostgreSQL source of truth |

## 13. Observability

### 13.1 Metrics

Key metrics:

- WebSocket active connections.
- Message send latency p95/p99.
- API RPS and error rate.
- PostgreSQL latency.
- Kafka consumer lag.
- Notification success/failure.
- Search indexing lag.
- Pod restart count.

Tools:

- Prometheus
- Grafana
- Alertmanager

### 13.2 Logs

Log fields:

- requestId / correlationId
- userId
- conversationId
- messageId
- service name
- error code
- latency

Tools:

- Loki
- ELK/OpenSearch Logs

### 13.3 Tracing

Use OpenTelemetry for:

```text
Ingress -> API Gateway -> Chat Svc -> PostgreSQL -> Kafka -> Worker
```

### 13.4 Alerts

Alert examples:

- Message latency p95 > threshold.
- Kafka lag increasing.
- PostgreSQL connection saturation.
- WebSocket reconnect spike.
- Notification provider failure.
- Error budget burn rate.

## 14. Reliability And Availability

Controls:

- HPA for services and workers.
- Readiness/liveness/startup probes.
- PodDisruptionBudget.
- Pod anti-affinity across nodes/zones.
- Graceful shutdown for WebSocket draining.
- Retry with backoff for external APIs.
- Circuit breaker for ERP/CRM.
- Backup and restore drill for PostgreSQL/Object Storage.
- Rolling update/canary deployment.

Important:

Kubernetes alone does not guarantee 99.9%. Availability depends on application health checks, HA data services, deployment strategy, monitoring and operational discipline.

## 15. Risks And Mitigation

| Risk | Description | Mitigation |
|---|---|---|
| R1 | Data security issue | Security audit, PenTest, encryption, audit log |
| R2 | High latency | Short sync path, Redis cache, WebSocket, Kafka async |
| R3 | Scaling issue | HPA, Kafka, Redis Cluster, stateless services |
| R4 | ERP/CRM/SSO API instability | Retry, fallback, circuit breaker, async integration |
| R5 | E2EE conflicts with search | Define encryption/search tradeoff clearly |
| R6 | WebSocket deployment disruption | Graceful shutdown, connection drain, rolling update |
| R7 | Notification duplication | Idempotency key and event de-dup |
| R8 | Search index stale | Monitor indexing lag, reindex job |

## 16. Architecture Decision Records

### ADR-01: Use WebSocket/WSS For Realtime Messaging

Decision:

- Use WebSocket over TLS for realtime messaging.

Rationale:

- Bidirectional communication is required for chat, delivery/read receipt and presence.
- Polling increases latency and server load.

Consequence:

- Need ws-gateway, heartbeat, connection draining and scaling by active connections.

### ADR-02: Use PostgreSQL As Message Source Of Truth

Decision:

- Persist conversation, message, receipt and attachment metadata in PostgreSQL.

Rationale:

- Strong consistency is required for message history and audit.
- Relational model fits membership, receipts and RBAC checks.

Consequence:

- Need partition/index strategy for large message tables.

### ADR-03: Use Kafka For Async Processing

Decision:

- Use Kafka as event backbone for notification, search indexing, media processing and integration.

Rationale:

- Keeps realtime path short.
- Provides buffering and retry for downstream systems.

Consequence:

- Need consumer idempotency, lag monitoring and outbox publisher.

### ADR-04: Use Transactional Outbox

Decision:

- Chat/File services write outbox events in PostgreSQL transaction; Outbox Publisher publishes to Kafka.

Rationale:

- Prevents committed message without corresponding Kafka event.

Consequence:

- Need `outbox_events` table, publisher worker and operational alert on outbox lag.

### ADR-05: Use Hybrid Encryption Mode

Decision:

- Support Standard Enterprise Mode for searchable chat and High-Sensitivity E2EE Mode for strict confidential conversations.

Rationale:

- Full E2EE conflicts with server-side full-text search, DLP and eDiscovery.

Consequence:

- Product policy must define which conversation type uses which security mode.

## 17. Capacity Estimate

Initial sizing assumption for 10,000 concurrent users:

| Component | Initial Estimate | Scaling Signal |
|---|---:|---|
| API Gateway | 2-3 replicas | RPS, p95 latency, CPU |
| ws-gateway | 4-6 replicas | active connections per pod, reconnect rate |
| Chat Svc | 3-5 replicas | send-message RPS, p95 latency |
| User/Auth Svc | 2-3 replicas each | login/profile RPS, CPU |
| Notify Worker | 2-4 replicas | Kafka lag, provider latency |
| Search Indexer | 2-4 replicas | Kafka lag, indexing delay |
| Outbox Publisher | 2 replicas | outbox lag, publish error rate |
| PostgreSQL | HA primary + replica | write latency, connection count, disk IOPS |
| Redis | 3-node cluster | memory, ops/sec, eviction |
| Kafka | 3 brokers | partition throughput, broker disk/network |
| Elasticsearch | 3 data nodes | query latency, indexing latency |

Kafka partition guidance:

- Start with 12-24 partitions for `message.created` depending on throughput.
- Partition by `conversationId` if ordering per conversation is required.
- Consumers must process idempotently because retry/rebalance can re-deliver events.

Database guidance:

- Use connection pooling.
- Partition `messages` by time or conversation hash.
- Archive cold message partitions according to retention policy.

## 18. Failure Scenarios

| Scenario | Expected Behavior | Mitigation |
|---|---|---|
| Kafka unavailable | Message still persists; outbox accumulates pending events | Alert outbox lag, retry publish, scale/restore Kafka |
| PostgreSQL primary failover | Writes pause briefly, reads may continue from replica where safe | HA PostgreSQL, connection retry, readiness checks |
| Redis unavailable | Presence/fan-out degraded; message history remains safe | Fallback to offline notification, Redis HA, TTL rebuild |
| SSO unavailable | Existing sessions continue; new login may fail | Token cache, graceful error, SSO circuit breaker |
| ERP/CRM unavailable | Chat continues; integration events retry async | Kafka retry topic, circuit breaker, dead-letter queue |
| Push provider unavailable | Message delivery remains unaffected; notification retries | Retry/backoff, fallback email if policy allows |
| Elasticsearch unavailable | Chat continues; search degraded/stale | Reindex from Kafka/outbox or PostgreSQL after recovery |
| ws-gateway pod restart | Clients reconnect; presence TTL refreshes | Graceful shutdown, connection drain, pod anti-affinity |

## 19. Threat Model

| Threat | Example | Control |
|---|---|---|
| Spoofing | Attacker sends message as another user | OIDC/JWT validation, mTLS internal, audit log |
| Token replay | Stolen token reused | Short-lived access token, refresh rotation, device/session revoke |
| Unauthorized conversation access | User searches/reads room they are not member of | Membership check in Chat/Search Svc, RBAC policy |
| Message tampering | Payload modified in transit | TLS/WSS, request signature where required, audit trail |
| Data leakage | Logs expose message content | Log redaction, no plaintext in logs, restricted log access |
| Privilege escalation | Normal user calls admin API | API Gateway policy, service RBAC, authorization tests |
| Secret exposure | DB/Kafka credentials leaked | Vault/KMS, secret rotation, least privilege ServiceAccount |
| DDoS / abuse | WebSocket connection flood | WAF, rate limit, connection quota, autoscaling |
| Malware upload | Attachment contains malicious file | File type policy, virus scan, quarantine status |

## 20. Implementation Checklist

| Module | Developer Tasks | Storage/Event |
|---|---|---|
| Auth Svc | SSO/OIDC login, JWT validation, token refresh | Redis session cache if needed |
| User Svc | Profile, role, group membership, preferences | PostgreSQL |
| ws-gateway | WebSocket connect, heartbeat, realtime delivery | Redis presence |
| Chat Svc | Send message, validate membership, persist message, receipt, write outbox event | PostgreSQL, Outbox |
| File Svc | Attachment init/complete, pre-signed URL, metadata lifecycle | PostgreSQL, Object Storage, Outbox |
| Search Svc | Search API, permission filter, result hydration | Elasticsearch, PostgreSQL |
| Notify Svc | Push/email policy, retry, de-dup | Kafka, provider APIs |
| Media Worker | Scan file, thumbnail/transcode, update status | Object Storage, PostgreSQL |
| Outbox Publisher | Publish pending domain events to Kafka with retry | PostgreSQL, Kafka |
| Integration Worker | ERP/CRM sync, retry, circuit breaker | Kafka, ERP/CRM APIs |

## 21. Example Payloads

### 21.1 Send Message Request

```json
{
  "conversationId": "conv_123",
  "clientMessageId": "tmp_abc",
  "type": "text",
  "ciphertext": "base64...",
  "attachments": [],
  "createdAtClient": "2026-06-13T15:15:00Z"
}
```

### 21.2 Send Message Response

```json
{
  "messageId": "msg_789",
  "conversationId": "conv_123",
  "status": "sent",
  "serverTimestamp": "2026-06-13T15:15:01Z"
}
```

### 21.3 Kafka Event: message.created

```json
{
  "eventId": "evt_001",
  "eventType": "message.created",
  "messageId": "msg_789",
  "conversationId": "conv_123",
  "senderId": "user_1",
  "recipientScope": "conversation",
  "createdAt": "2026-06-13T15:15:01Z"
}
```

## 22. Delivery Roadmap

### Phase 1 - Platform Foundation

- DNS/WAF/LB.
- Ingress Controller.
- TLS certificate automation.
- Namespace and NetworkPolicy.
- CI/CD pipeline.
- Container registry.
- Observability baseline.

### Phase 2 - Realtime MVP

- Auth/SSO integration.
- User profile and membership.
- ws-gateway.
- Chat API.
- PostgreSQL message storage.
- Redis presence.
- Basic notification.
- Basic search indexing.

### Phase 3 - Enterprise Hardening

- RBAC policy refinement.
- E2EE/key management decision.
- ERP/CRM adapters.
- Audit log.
- Security scan and PenTest.
- HA database/broker setup.
- SLO dashboard and alerting.

### Phase 4 - Optimization

- Load test for 10,000 concurrent users.
- Kafka lag tuning.
- PostgreSQL partitioning/index tuning.
- Search relevance tuning.
- Cost/performance optimization.

## 23. Conclusion

Giải pháp đề xuất sử dụng kiến trúc **Modular Cloud-Native** để đáp ứng yêu cầu của VNPT Internal Chat Platform:

- Chat realtime 1-1 và group.
- Latency mục tiêu ≤200ms.
- Hỗ trợ ≥10,000 concurrent users.
- Availability mục tiêu ≥99.9%.
- Bảo mật theo TLS, encryption at rest, RBAC, audit và E2EE consideration.
- Tích hợp ERP/CRM/SSO thông qua adapter và event-driven workflow.
- Dễ mở rộng, dễ bảo trì và phù hợp cả cloud/on-prem Kubernetes.

Điểm quan trọng nhất của thiết kế là tách rõ:

- **Realtime critical path** để trả nhanh cho người dùng.
- **Async processing path** để xử lý notification, search, media và integration.
- **Cloud-native runtime** để scale, deploy, monitor và vận hành ổn định.
