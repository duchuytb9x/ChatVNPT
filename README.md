# Thiết kế cấp cao - Nền tảng trò chuyện nội bộ

**Tác giả:** Phan Đức Huy  
**Vai trò:** Ứng viên Software Architect  
**Phiên bản:** 2.2 - bản tiếng Việt, hợp nhất HLD, bổ sung độ tin cậy và bảo mật cấp production  
**Dự án:** Hệ thống chat - Nền tảng giao tiếp nội bộ VNPT

## 1. Tổng quan

### 1.1 Mục đích

Tài liệu này mô tả thiết kế High Level Design cho hệ thống **Internal Chat Platform** nhằm đáp ứng BRD tuyển dụng vị trí Software Architecture.

Mục tiêu chính:

- Hỗ trợ chat realtime 1-1 và nhóm.
- Lưu trữ lịch sử chat và tìm kiếm theo từ khóa, thời gian, người gửi.
- Hỗ trợ notification qua push/email.
- Quản lý người dùng, nhóm, vai trò và phân quyền.
- Tích hợp ERP/CRM/SSO hiện có.
- Đảm bảo bảo mật, compliance và khả năng mở rộng.
- Triển khai theo hướng cloud-native bằng Docker, Kubernetes, Kafka và observability đầy đủ.

### 1.2 Phạm vi

Trong phạm vi:

- Chat 1-1 và group chat realtime.
- WebSocket/WSS cho realtime connection.
- File/media sharing.
- Lịch sử tin nhắn và advanced search.
- Push/email notifications.
- RBAC và SSO integration.
- ERP/CRM integration qua API/event.
- Audit log, monitoring, tracing, alerting.
- Docker/Kubernetes deployment.

Ngoài phạm vi:

- Voice call.
- Video call.
- AI assistant/chatbot.

## 2. Ánh xạ yêu cầu nghiệp vụ

| BR | Yêu cầu | Năng lực hệ thống | Công nghệ đề xuất |
|---|---|---|---|
| BR-1 | Chat realtime 1-1 và nhóm | Chat Svc, ws-gateway | WebSocket/WSS, Redis presence, Kafka |
| BR-2 | Lưu trữ và tìm kiếm lịch sử | Chat Svc, Search Svc | PostgreSQL, Elasticsearch/OpenSearch |
| BR-3 | Push/email notification | Notify Svc, workers | Kafka consumers, FCM/APNs, SMTP |
| BR-4 | Role-based access control | Auth Svc, User Svc | OIDC/SAML SSO, JWT, RBAC policy |
| BR-5 | End-to-end encryption | Client crypto, key management | TLS/mTLS, app-level encryption, KMS/Vault |
| BR-6 | ERP/CRM/SSO integration | Integration workers/adapters | REST/gRPC, retry, circuit breaker |
| BR-7 | Security compliance | Security controls | ISO 27001, OWASP Top 10, audit log, scan |
| BR-8 | Scalability | Platform runtime | Docker, Kubernetes HPA, Kafka, Redis |

## 3. Nguyên tắc kiến trúc

### 3.1 Kiến trúc mô-đun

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

### 3.2 Kiến trúc cloud-native

Hệ thống cần chạy được trên cloud hoặc on-prem Kubernetes:

- Containerized bằng Docker.
- Orchestrated bằng Kubernetes.
- Horizontal scaling theo load thực tế.
- Config externalized qua ConfigMap/Secret.
- Health check, readiness/liveness/startup probes.
- Observability bằng metrics, logs, traces.
- CI/CD, image scanning, versioned deployment.

### 3.3 Luồng đồng bộ và luồng bất đồng bộ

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

### 3.4 Mẫu đảm bảo tin cậy: Transactional Outbox

Không nên publish Kafka event trực tiếp theo kiểu best-effort sau khi commit database. Hệ thống nên dùng **Transactional Outbox Pattern**:

1. Chat Svc ghi dữ liệu nghiệp vụ, ví dụ `messages`, và `outbox_events` trong cùng một transaction PostgreSQL.
2. Outbox Publisher đọc các event chưa gửi từ PostgreSQL.
3. Outbox Publisher publish event lên Kafka.
4. Sau khi Kafka ACK, event được đánh dấu đã publish.

Cách này tránh lỗi dữ liệu tin nhắn đã được commit nhưng Notification/Search không nhận được event tương ứng.

## 4. Bối cảnh hệ thống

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

Các bên liên quan:

| Bên liên quan | Vai trò | Tác động đến kiến trúc |
|---|---|---|
| Người dùng cuối | Sử dụng chat, tìm kiếm, nhận thông báo | Cần UX realtime, latency thấp, đa nền tảng |
| Quản lý cấp cao | Quyết định mục tiêu, ngân sách, KPI | Cần availability, scalability, roadmap rõ |
| Bộ phận IT | Triển khai, vận hành, backup, incident | Cần Docker/K8s, monitoring, runbook |
| Bộ phận bảo mật | Kiểm soát compliance, audit, security | Cần RBAC, encryption, audit log, vulnerability scan |
| Đối tác ERP/CRM/SSO | Cung cấp API/SDK và dữ liệu tích hợp | Cần adapter, retry, fallback, circuit breaker |

## 5. Kiến trúc tổng thể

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

Phân lớp kiến trúc:

1. **Lớp truy cập:** DNS, WAF, Load Balancer, Ingress, API Gateway.
2. **Lớp ứng dụng:** Auth, User, Chat, ws-gateway, File, Search, Notify, Integration, Outbox Publisher.
3. **Lớp sự kiện:** Kafka.
4. **Lớp dữ liệu:** PostgreSQL, Redis, Elasticsearch, Object Storage.
5. **Lớp vận hành:** CI/CD, Docker, Kubernetes, monitoring, logging, tracing, alerting.

## 6. Trách nhiệm các service

### 6.1 API Gateway

Trách nhiệm:

- Điều hướng traffic HTTP/WSS.
- Kiểm tra access token.
- Giới hạn tần suất truy cập.
- Kiểm tra tính hợp lệ của request.
- Gắn correlation ID để tracing/logging.
- Điều hướng `/api/*` đến REST services và `/ws` đến ws-gateway.

Công nghệ đề xuất:

- Kong
- NGINX Ingress
- Apache APISIX
- Envoy Gateway

### 6.2 Auth Service

Trách nhiệm:

- Tích hợp SSO/OIDC/SAML.
- Cấp và kiểm tra JWT.
- Làm mới token.
- Quản lý chính sách phiên đăng nhập.
- Đăng ký thiết bị và public key phục vụ E2EE.

Tích hợp:

- Active Directory
- Enterprise SSO Provider
- KMS/Vault quản lý secret

### 6.3 User Service

Trách nhiệm:

- Quản lý hồ sơ người dùng.
- Quản lý cơ cấu phòng ban/tổ chức.
- Quản lý vai trò.
- Quản lý thành viên nhóm.
- Quản lý tùy chọn người dùng: tắt thông báo, notification, không làm phiền.
- Là nguồn chính cho chính sách RBAC.

Lưu trữ:

- PostgreSQL là nguồn dữ liệu chuẩn.
- Redis cache cho các truy vấn nóng về thành viên/presence.

### 6.4 ws-gateway

Trách nhiệm:

- Duy trì kết nối WebSocket.
- Heartbeat/ping-pong để phát hiện kết nối lỗi.
- Ghi nhận trạng thái online/offline trong Redis.
- Đẩy event realtime đến client đang kết nối.
- Drain kết nối khi rolling update.

Lưu ý quan trọng:

- `ws-gateway` không nên sở hữu trạng thái nghiệp vụ.
- Kiểm tra nghiệp vụ vẫn thuộc Chat/User services.
- Presence là trạng thái tạm thời; Redis không phải nguồn dữ liệu chuẩn.

### 6.5 Chat Service

Trách nhiệm:

- Tạo cuộc trò chuyện.
- Gửi tin nhắn.
- Kiểm tra thành viên/RBAC.
- Lưu tin nhắn.
- Quản lý trạng thái tin nhắn và read receipt.
- Ghi domain event vào `outbox_events`.

Lưu trữ:

- PostgreSQL lưu conversation/message/receipt.
- Redis phục vụ tra cứu presence.
- Transactional outbox dùng để phát event bất đồng bộ an toàn.

### 6.6 Search Service

Trách nhiệm:

- Tìm kiếm lịch sử tin nhắn theo từ khóa/thời gian/người gửi.
- Lọc theo quyền trước khi trả kết quả.
- Lấy dữ liệu chuẩn từ PostgreSQL để trả kết quả.

Lưu trữ:

- Elasticsearch/OpenSearch dùng làm chỉ mục tìm kiếm.
- PostgreSQL lưu dữ liệu tin nhắn chuẩn.

### 6.7 Notification Service

Trách nhiệm:

- Tiêu thụ event `message.created`.
- Kiểm tra tùy chọn thông báo của người dùng.
- Gửi push/email notification.
- Loại bỏ event trùng lặp.
- Retry khi provider lỗi.

Tích hợp:

- FCM/APNs
- SMTP/Email gateway

### 6.8 File Service

Trách nhiệm:

- Khởi tạo upload file đính kèm.
- Tạo pre-signed URL để upload/download an toàn.
- Lưu metadata của file đính kèm.
- Kiểm tra chính sách kích thước/loại file.
- Đánh dấu upload hoàn tất và tạo outbox event `attachment.uploaded`.

Lưu trữ:

- Object Storage: MinIO/S3 lưu dữ liệu file binary.
- PostgreSQL lưu metadata file đính kèm.

### 6.9 Media Worker

Trách nhiệm:

- Quét file đã upload.
- Tạo thumbnail/chuyển mã nếu cần.
- Cập nhật trạng thái file đính kèm.

Lưu trữ:

- Object Storage: MinIO/S3.
- PostgreSQL lưu metadata file đính kèm.

### 6.10 Outbox Publisher

Trách nhiệm:

- Poll hoặc stream các bản ghi chưa gửi từ `outbox_events`.
- Publish domain event lên Kafka.
- Đánh dấu event đã publish sau khi Kafka ACK.
- Retry có backoff và expose chỉ số lag.

Độ tin cậy:

- Event phải có `eventId` để consumer xử lý idempotent.
- Consumer phải chống trùng lặp theo `eventId`.

### 6.11 Integration Service

Trách nhiệm:

- Đồng bộ metadata người dùng/tổ chức/khách hàng với ERP/CRM.
- Tiêu thụ Kafka event phục vụ tích hợp.
- Retry theo exponential backoff.
- Dùng circuit breaker cho API ERP/CRM không ổn định.

## 7. Workflow chính

### 7.1 Đăng nhập và mở kết nối WebSocket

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

### 7.2 Gửi tin nhắn 1-1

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

Quyết định thiết kế:

- Tin nhắn phải được lưu vào PostgreSQL trước khi fan-out.
- Kafka event được publish theo cơ chế exactly-once về mặt logic thông qua Transactional Outbox.
- Notification và search không được chặn ACK trả về cho người gửi.
- Consumer phải xử lý idempotent theo `eventId`.

### 7.3 Gửi tin nhắn nhóm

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

Quy tắc group chat:

- Không gửi push notification cho chính người gửi.
- Thành viên đã mute vẫn có tin nhắn trong lịch sử nhưng không nhận push.
- Với nhóm lớn, fan-out nên batch theo gateway/session.
- Nguồn dữ liệu chuẩn về thành viên là User/PostgreSQL, không phải Redis.

### 7.4 Xác nhận đã nhận/đã đọc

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

Ghi chú triển khai:

- Cập nhật receipt phải idempotent.
- Receipt nhóm dùng khóa duy nhất `(messageId, userId)`.
- Với nhóm lớn, có thể dùng số lượng đã đọc dạng aggregate.

### 7.5 Chia sẻ file/media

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

Quyết định thiết kế:

- File lớn không đi qua Chat Svc.
- File Svc quản lý upload URL và vòng đời metadata file.
- Chat Svc chỉ tham chiếu `attachmentId` sau khi file sẵn sàng hoặc được policy chấp nhận.
- Object Storage lưu dữ liệu binary.
- PostgreSQL lưu metadata.
- Worker quản lý trạng thái scan/transcode.

### 7.6 Tìm kiếm lịch sử chat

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

Lưu ý quan trọng:

- Elasticsearch là chỉ mục tìm kiếm, không phải nguồn dữ liệu chuẩn.
- Kết quả tìm kiếm phải được lọc theo quyền.
- Với E2EE đầy đủ, tìm kiếm plaintext phía server sẽ bị hạn chế.

### 7.7 Thông báo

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

## 8. Mô hình dữ liệu

### 8.1 Thực thể chính

| Thực thể | Mục đích | Lưu trữ |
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

### 8.2 Bảng dữ liệu đề xuất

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

### 8.3 Chiến lược idempotency, index và partition

Idempotency:

- `messages` should have unique key `(sender_id, client_message_id)`.
- Kafka events must have globally unique `eventId`.
- Consumers must store processed `eventId` or use idempotent upsert.
- Receipt update should use unique key `(message_id, user_id)`.

Index:

- `messages(conversation_id, created_at desc)` for history pagination.
- `messages(sender_id, created_at desc)` for sender filter.
- `conversation_members(user_id, conversation_id)` for permission checks.
- `message_receipts(message_id, user_id)` for read/delivered status.
- `attachments(message_id)` for message attachment lookup.
- `outbox_events(status, created_at)` for publisher polling.

Partition:

- Partition large `messages` table by time, for example monthly, or by hash of `conversation_id` depending on workload.
- Keep hot partitions indexed and archive cold partitions according to retention policy.
- Elasticsearch index should be time-based or conversation-sharded for scalable reindexing.

### 8.4 Quyết định lưu trữ dữ liệu

| Loại dữ liệu | Nguồn dữ liệu chuẩn | Tối ưu đọc |
|---|---|---|
| Lịch sử tin nhắn | PostgreSQL | Elasticsearch |
| Presence | Redis TTL | None |
| Thành viên cuộc trò chuyện | PostgreSQL | Redis cache |
| Dữ liệu file binary | Object Storage | CDN/internal cache if allowed |
| Audit event | PostgreSQL/log archive | SIEM |
| Domain event | PostgreSQL outbox | Kafka |

## 9. Kiến trúc bảo mật

### 9.1 Xác thực

- OAuth2/OpenID Connect.
- SSO/Active Directory integration.
- JWT access token.
- Refresh token rotation.
- Device/session management.

### 9.2 Phân quyền

- RBAC by role.
- Thành viên cuộc trò chuyện check.
- Admin/security operations require elevated permission.
- Search API phải lọc theo các cuộc trò chuyện mà người dùng được phép truy cập.

### 9.3 Bảo mật đường truyền

- Traffic từ bên ngoài: HTTPS/WSS với TLS 1.3.
- Traffic nội bộ giữa các service: dùng mTLS khi hạ tầng hỗ trợ.
- Chứng chỉ được quản lý bằng cert-manager hoặc PKI doanh nghiệp.

### 9.4 Bảo vệ dữ liệu

- Mã hóa dữ liệu khi lưu trữ cho PostgreSQL, Object Storage và Elasticsearch.
- Quản lý secret qua Vault/KMS/Kubernetes Secret và có cơ chế rotation.
- Ghi audit log cho các thao tác quản trị hoặc nhạy cảm về bảo mật.
- Quét lỗ hổng bảo mật trong pipeline CI/CD.

### 9.5 Cân nhắc về E2EE

BR-5 yêu cầu End-to-End Encryption, trong khi BR-2 yêu cầu full-text search. Hai yêu cầu này có tradeoff quan trọng.

```mermaid
flowchart LR
    Plain["Plaintext on server"] --> Search["Server-side full-text search possible"]
    E2EE["Full E2EE"] --> NoPlain["Server cannot read plaintext"]
    NoPlain --> LimitedSearch["Server-side plaintext search limited"]
```

Cách tiếp cận đề xuất:

Kiến trúc đề xuất sử dụng **mô hình bảo mật hội thoại kết hợp**:

| Chế độ | Trường hợp sử dụng | Lưu trữ tin nhắn | Khả năng tìm kiếm |
|---|---|---|---|
| Standard Enterprise Mode | Chat nội bộ thông thường, cần tìm kiếm toàn văn và audit tuân thủ | Dữ liệu được mã hóa khi lưu trữ; plaintext chỉ tồn tại trong biên dịch vụ tin cậy | Tìm kiếm toàn văn phía server |
| High-Sensitivity E2EE Mode | Hội thoại nhạy cảm, yêu cầu E2EE nghiêm ngặt theo BR-5 | Client mã hóa trước khi gửi; server chỉ lưu ciphertext và metadata tối thiểu | Chỉ tìm kiếm metadata; tìm kiếm plaintext thực hiện phía client hoặc không hỗ trợ |

Kiểm soát nền tảng cho cả hai chế độ:

- Luôn dùng TLS 1.3 cho dữ liệu truyền trên mạng.
- Luôn mã hóa dữ liệu khi lưu trữ.
- Luôn áp dụng RBAC, audit logging và secret rotation.
- Với chế độ E2EE, client mã hóa trước khi gửi và server không được đọc plaintext.

Quyết định kiến trúc:

- Nền tảng đáp ứng BR-5 thông qua **High-Sensitivity E2EE Mode**.
- Tìm kiếm toàn văn phía server chỉ áp dụng cho Standard Enterprise Mode.
- Product/business owner cần quyết định rõ loại hội thoại nào bắt buộc dùng E2EE nghiêm ngặt, vì chế độ này giới hạn tìm kiếm phía server, DLP và eDiscovery.

### 9.6 Luồng kỹ thuật E2EE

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

Server có thể biết:

- conversationId
- senderId
- timestamp
- routing metadata
- attachment metadata
- delivery/read receipt
- audit trail

Ở chế độ E2EE đầy đủ, server không được biết:

- nội dung tin nhắn dạng plaintext
- private key
- conversation key sau khi giải bọc
- nội dung file gốc nếu file được mã hóa phía client

## 10. Kiến trúc triển khai

### 10.1 Topology Kubernetes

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

### 10.2 Kubernetes objects

| Nhu cầu | Kubernetes object |
|---|---|
| Runtime của service | Deployment |
| Định tuyến nội bộ | Service |
| Định tuyến bên ngoài | Ingress |
| Cấu hình | ConfigMap |
| Secret | Secret / ExternalSecret |
| Mở rộng | HPA |
| Tính sẵn sàng | PodDisruptionBudget |
| Cô lập | Namespace, NetworkPolicy |
| Định danh bảo mật | ServiceAccount, RBAC |

### 10.3 Docker và CI/CD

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

Yêu cầu CI/CD:

- Build Docker image tối giản.
- Chạy unit test/API test.
- Chạy SAST, dependency scan và image scan.
- Push image có version lên container registry.
- Triển khai bằng Helm/Kustomize.
- Hỗ trợ rollback/canary deployment.

## 11. Thiết kế mở rộng và realtime

### 11.1 Mở rộng WebSocket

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

Quy tắc mở rộng:

- Scale `ws-gateway` theo số kết nối đang hoạt động, CPU, memory và RPS.
- Scale API service theo CPU/RPS/latency.
- Scale worker theo Kafka lag.
- Redis presence ánh xạ user/session đến gateway pod.
- Sticky session có thể tối ưu hiệu năng nhưng không được là nguồn dữ liệu chuẩn.

### 11.2 Kiểm soát độ trễ

Để đạt latency ≤200ms:

- Tránh gọi ERP/CRM/Search trong critical path.
- Commit tin nhắn vào PostgreSQL trước khi trả ACK.
- Push notification và search indexing xử lý bất đồng bộ qua Kafka.
- Cache membership/presence nóng trong Redis.
- Dùng connection pooling cho PostgreSQL.
- Giữ payload nhỏ; file upload theo luồng riêng.

## 12. Ánh xạ yêu cầu phi chức năng

| Yêu cầu | Giải pháp kiến trúc |
|---|---|
| Latency ≤200ms | WebSocket/WSS, sync path ngắn, Redis presence, Kafka async |
| ≥10.000 người dùng đồng thời | Scale ngang ws-gateway, HPA, Redis Cluster |
| Availability ≥99.9% | Workload nhiều replica, probes, PDB, database/broker HA |
| Bảo mật | TLS 1.3, mTLS, encryption at rest, RBAC, audit log |
| Tuân thủ | ISO 27001 controls, OWASP Top 10, vulnerability scan, audit evidence |
| Khả năng mở rộng | Docker/Kubernetes, Kafka event backbone, worker scaling |
| Khả năng bảo trì | Modular services, CI/CD, observability, versioned APIs |
| Hiệu năng tìm kiếm | Elasticsearch/OpenSearch làm index, PostgreSQL là nguồn dữ liệu chuẩn |

## 13. Observability

### 13.1 Metrics

Chỉ số chính:

- Số kết nối WebSocket đang hoạt động.
- Latency gửi tin nhắn p95/p99.
- API RPS và tỷ lệ lỗi.
- Latency PostgreSQL.
- Kafka consumer lag.
- Tỷ lệ notification thành công/thất bại.
- Độ trễ indexing tìm kiếm.
- Số lần pod restart.

Công cụ:

- Prometheus
- Grafana
- Alertmanager

### 13.2 Logs

Trường log:

- requestId / correlationId
- userId
- conversationId
- messageId
- tên service
- mã lỗi
- latency

Công cụ:

- Loki
- ELK/OpenSearch Logs

### 13.3 Tracing

Sử dụng OpenTelemetry cho:

```text
Ingress -> API Gateway -> Chat Svc -> PostgreSQL -> Kafka -> Worker
```

### 13.4 Alerts

Ví dụ cảnh báo:

- Latency tin nhắn p95 vượt ngưỡng.
- Kafka lag tăng liên tục.
- Kết nối PostgreSQL bị bão hòa.
- Số lượng WebSocket reconnect tăng đột biến.
- Provider notification lỗi.
- Error budget burn rate tăng cao.

## 14. Độ tin cậy và tính sẵn sàng

Biện pháp:

- HPA cho service và worker.
- Readiness/liveness/startup probes.
- PodDisruptionBudget.
- Pod anti-affinity trên nhiều node/zone.
- Graceful shutdown để drain kết nối WebSocket.
- Retry có backoff cho API bên ngoài.
- Circuit breaker cho ERP/CRM.
- Diễn tập backup/restore cho PostgreSQL/Object Storage.
- Rolling update/canary deployment.

Lưu ý quan trọng:

Chỉ riêng Kubernetes không đảm bảo 99.9%. Tính sẵn sàng phụ thuộc vào health check của ứng dụng, data service có HA, chiến lược deployment, monitoring và kỷ luật vận hành.

## 15. Rủi ro và phương án giảm thiểu

| Rủi ro | Mô tả | Giảm thiểu |
|---|---|---|
| R1 | Rủi ro bảo mật dữ liệu | Security audit, PenTest, mã hóa, audit log |
| R2 | Latency cao | Sync path ngắn, Redis cache, WebSocket, Kafka async |
| R3 | Khó mở rộng | HPA, Kafka, Redis Cluster, stateless services |
| R4 | API ERP/CRM/SSO không ổn định | Retry, fallback, circuit breaker, async integration |
| R5 | E2EE xung đột với tìm kiếm | Làm rõ trade-off giữa mã hóa và tìm kiếm |
| R6 | Gián đoạn WebSocket khi deploy | Graceful shutdown, connection drain, rolling update |
| R7 | Notification bị trùng | Idempotency key và event de-dup |
| R8 | Search index bị stale | Theo dõi indexing lag, có reindex job |

## 16. Architecture Decision Records

### ADR-01: Sử dụng WebSocket/WSS cho realtime messaging

Quyết định:

- Sử dụng WebSocket qua TLS cho realtime messaging.

Lý do:

- Chat, delivery/read receipt và presence cần giao tiếp hai chiều.
- Polling làm tăng latency và tải server.

Hệ quả:

- Cần ws-gateway, heartbeat, connection draining và scale theo số kết nối đang hoạt động.

### ADR-02: Sử dụng PostgreSQL làm nguồn dữ liệu chuẩn cho message

Quyết định:

- Lưu conversation, message, receipt và attachment metadata trong PostgreSQL.

Lý do:

- Lịch sử tin nhắn và audit cần tính nhất quán cao.
- Mô hình quan hệ phù hợp cho membership, receipt và kiểm tra RBAC.

Hệ quả:

- Cần chiến lược partition/index cho bảng message lớn.

### ADR-03: Sử dụng Kafka cho xử lý bất đồng bộ

Quyết định:

- Sử dụng Kafka làm event backbone cho notification, search indexing, media processing và integration.

Lý do:

- Giữ realtime path ngắn.
- Cung cấp buffering và retry cho các hệ thống downstream.

Hệ quả:

- Cần consumer idempotency, lag monitoring và outbox publisher.

### ADR-04: Sử dụng Transactional Outbox

Quyết định:

- Chat/File services ghi outbox event trong transaction PostgreSQL; Outbox Publisher publish lên Kafka.

Lý do:

- Tránh trường hợp message đã commit nhưng không có Kafka event tương ứng.

Hệ quả:

- Cần bảng `outbox_events`, publisher worker và alert vận hành cho outbox lag.

### ADR-05: Sử dụng mô hình mã hóa kết hợp

Quyết định:

- Hỗ trợ Standard Enterprise Mode cho chat cần tìm kiếm và High-Sensitivity E2EE Mode cho hội thoại bí mật nghiêm ngặt.

Lý do:

- Full E2EE xung đột với tìm kiếm toàn văn phía server, DLP và eDiscovery.

Hệ quả:

- Product policy phải xác định loại hội thoại nào dùng chế độ bảo mật nào.

## 17. Ước lượng năng lực hệ thống

Giả định sizing ban đầu cho 10.000 người dùng đồng thời:

| Thành phần | Ước lượng ban đầu | Tín hiệu scale |
|---|---:|---|
| API Gateway | 2-3 replicas | RPS, latency p95, CPU |
| ws-gateway | 4-6 replicas | Số kết nối active mỗi pod, tỷ lệ reconnect |
| Chat Svc | 3-5 replicas | RPS gửi tin nhắn, latency p95 |
| User/Auth Svc | 2-3 replicas mỗi service | RPS login/profile, CPU |
| Notify Worker | 2-4 replicas | Kafka lag, latency provider |
| Search Indexer | 2-4 replicas | Kafka lag, độ trễ indexing |
| Outbox Publisher | 2 replicas | Outbox lag, tỷ lệ lỗi publish |
| PostgreSQL | HA primary + replica | Latency ghi, số kết nối, disk IOPS |
| Redis | Cluster 3 node | Memory, ops/sec, eviction |
| Kafka | 3 brokers | Throughput partition, disk/network của broker |
| Elasticsearch | 3 data nodes | Latency truy vấn, latency indexing |

Gợi ý partition Kafka:

- Bắt đầu với 12-24 partitions cho `message.created`, tùy throughput.
- Partition theo `conversationId` nếu cần đảm bảo thứ tự trong từng hội thoại.
- Consumer phải xử lý idempotent vì retry/rebalance có thể phát lại event.

Gợi ý database:

- Dùng connection pooling.
- Partition bảng `messages` theo thời gian hoặc hash của conversation.
- Archive các partition message lạnh theo retention policy.

## 18. Kịch bản lỗi

| Kịch bản | Hành vi mong đợi | Giảm thiểu |
|---|---|---|
| Kafka unavailable | Tin nhắn vẫn được lưu; outbox tích lũy event chờ publish | Cảnh báo outbox lag, retry publish, scale/restore Kafka |
| PostgreSQL primary failover | Ghi dữ liệu tạm dừng ngắn; đọc có thể tiếp tục từ replica nếu an toàn | HA PostgreSQL, connection retry, readiness checks |
| Redis unavailable | Presence/fan-out suy giảm; lịch sử tin nhắn vẫn an toàn | Fallback sang offline notification, Redis HA, rebuild TTL |
| SSO unavailable | Session hiện tại vẫn tiếp tục; đăng nhập mới có thể lỗi | Token cache, graceful error, SSO circuit breaker |
| ERP/CRM unavailable | Chat vẫn hoạt động; integration event retry bất đồng bộ | Kafka retry topic, circuit breaker, dead-letter queue |
| Push provider unavailable | Gửi tin nhắn không bị ảnh hưởng; notification sẽ retry | Retry/backoff, fallback email nếu policy cho phép |
| Elasticsearch unavailable | Chat vẫn hoạt động; tìm kiếm bị suy giảm hoặc stale | Reindex từ Kafka/outbox hoặc PostgreSQL sau khi phục hồi |
| ws-gateway pod restart | Client reconnect; presence TTL được refresh | Graceful shutdown, connection drain, pod anti-affinity |

## 19. Mô hình đe dọa

| Mối đe dọa | Ví dụ | Kiểm soát |
|---|---|---|
| Giả mạo danh tính | Kẻ tấn công gửi tin nhắn dưới danh nghĩa người dùng khác | Kiểm tra OIDC/JWT, mTLS nội bộ, audit log |
| Replay token | Token bị đánh cắp được tái sử dụng | Access token ngắn hạn, refresh token rotation, thu hồi device/session |
| Truy cập hội thoại trái phép | Người dùng tìm kiếm/đọc phòng chat không thuộc quyền | Kiểm tra membership ở Chat/Search Svc, RBAC policy |
| Sửa đổi tin nhắn | Payload bị sửa trong quá trình truyền | TLS/WSS, request signature khi cần, audit trail |
| Rò rỉ dữ liệu | Log làm lộ nội dung tin nhắn | Log redaction, không ghi plaintext vào log, hạn chế quyền truy cập log |
| Leo thang đặc quyền | User thường gọi API quản trị | API Gateway policy, service RBAC, authorization tests |
| Lộ secret | Credential DB/Kafka bị lộ | Vault/KMS, secret rotation, ServiceAccount theo least privilege |
| DDoS / abuse | Flood kết nối WebSocket | WAF, rate limit, quota kết nối, autoscaling |
| Upload mã độc | File đính kèm chứa mã độc | Chính sách loại file, virus scan, quarantine status |

## 20. Checklist triển khai

| Module | Việc cần làm của developer | Storage/Event |
|---|---|---|
| Auth Svc | Đăng nhập SSO/OIDC, kiểm tra JWT, refresh token | Redis session cache nếu cần |
| User Svc | Profile, vai trò, thành viên nhóm, tùy chọn người dùng | PostgreSQL |
| ws-gateway | Kết nối WebSocket, heartbeat, realtime delivery | Redis presence |
| Chat Svc | Gửi tin nhắn, kiểm tra membership, lưu message/receipt, ghi outbox event | PostgreSQL, Outbox |
| File Svc | Khởi tạo/hoàn tất attachment, pre-signed URL, vòng đời metadata | PostgreSQL, Object Storage, Outbox |
| Search Svc | Search API, lọc theo quyền, hydrate kết quả | Elasticsearch, PostgreSQL |
| Notify Svc | Chính sách push/email, retry, de-dup | Kafka, provider APIs |
| Media Worker | Scan file, tạo thumbnail/transcode, cập nhật trạng thái | Object Storage, PostgreSQL |
| Outbox Publisher | Publish domain event đang chờ lên Kafka kèm retry | PostgreSQL, Kafka |
| Integration Worker | Đồng bộ ERP/CRM, retry, circuit breaker | Kafka, ERP/CRM APIs |

## 21. Payload mẫu

### 21.1 Request gửi tin nhắn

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

### 21.2 Response gửi tin nhắn

```json
{
  "messageId": "msg_789",
  "conversationId": "conv_123",
  "status": "sent",
  "serverTimestamp": "2026-06-13T15:15:01Z"
}
```

### 21.3 Kafka event: message.created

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

## 22. Lộ trình triển khai

### Phase 1 - Nền tảng hệ thống

- DNS/WAF/LB.
- Ingress Controller.
- Tự động hóa chứng chỉ TLS.
- Namespace và NetworkPolicy.
- CI/CD pipeline.
- Container registry.
- Nền tảng observability ban đầu.

### Phase 2 - MVP realtime

- Tích hợp Auth/SSO.
- Profile người dùng và membership.
- ws-gateway.
- Chat API.
- Lưu trữ message bằng PostgreSQL.
- Redis presence.
- Notification cơ bản.
- Search indexing cơ bản.

### Phase 3 - Gia cố cho môi trường doanh nghiệp

- Hoàn thiện RBAC policy.
- Chốt phương án E2EE/key management.
- Adapter ERP/CRM.
- Audit log.
- Security scan và PenTest.
- Thiết lập database/broker HA.
- Dashboard SLO và alerting.

### Phase 4 - Tối ưu hóa

- Load test cho 10.000 người dùng đồng thời.
- Tuning Kafka lag.
- Tuning partition/index PostgreSQL.
- Tuning độ liên quan của kết quả tìm kiếm.
- Tối ưu chi phí/hiệu năng.

## 23. Kết luận

Giải pháp đề xuất sử dụng kiến trúc **Modular Cloud-Native** để đáp ứng yêu cầu của VNPT Internal Chat Platform:

- Chat realtime 1-1 và nhóm.
- Latency mục tiêu ≤200ms.
- Hỗ trợ ≥10.000 người dùng đồng thời.
- Mục tiêu availability ≥99.9%.
- Bảo mật theo TLS, encryption at rest, RBAC, audit và cân nhắc E2EE.
- Tích hợp ERP/CRM/SSO thông qua adapter và workflow event-driven.
- Dễ mở rộng, dễ bảo trì và phù hợp cả cloud/on-prem Kubernetes.

Điểm quan trọng nhất của thiết kế là tách rõ:

- **Realtime critical path** để phản hồi nhanh cho người dùng.
- **Async processing path** để xử lý notification, search, media và integration.
- **Cloud-native runtime** để scale, deploy, monitor và vận hành ổn định.
