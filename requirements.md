# Automated Customer Support Platform with AI-Powered SQL Query Generation
## Requirements Document & System Architecture

**Version:** 2.0
**Date:** 2026-02-24
**Project Type:** Enterprise SaaS Platform (Multi-tenant)
**Technology Stack:** React + Vite | Java Microservices | Python/LLM | Kafka + Schema Registry | Kubernetes | MLOps | Debezium CDC | Outbox Pattern

---

## PART 1: EXECUTIVE SUMMARY

### Project Vision
An enterprise-grade customer support platform that empowers non-technical support teams and business analysts to:
1. **Handle customer inquiries** via an intelligent chatbot that understands context
2. **Generate SQL queries using natural language** without knowing SQL syntax
3. **Create custom dashboards** with advanced BI visualizations (charts, tables, pivots, KPIs, real-time data)
4. **Analyze customer data** to make informed support decisions
5. **Receive real-time notifications** via Kafka (ticket updates, escalations, alerts)
6. **Proactively monitor SLAs** with automated breach detection and warning systems
7. **Track customer sentiment in real-time** across all support channels with AI-driven analysis
8. **Orchestrate complex workflows** via event-driven saga orchestration for multi-step business processes
9. **Maintain full audit compliance** (SOC2, GDPR, HIPAA) with immutable event-sourced audit trails
10. **Meter and bill usage** in real-time with credit-based quota management

### Key Innovation
**Non-technical users can explore company databases** using natural language → AI converts to SQL queries → dashboards visualize results with no technical knowledge required.

---

## PART 2: FUNCTIONAL REQUIREMENTS

### 2.1 CUSTOMER SUPPORT MODULE

#### 2.1.1 Support Ticket Management
- Support team creates, assigns, and tracks customer tickets
- Tickets contain: customer info, issue category, description, priority, status, timeline
- Support agents can reassign tickets and add internal notes
- Ticket search and filtering by status, priority, date, agent

#### 2.1.2 Chatbot for Customer Inquiries
- Multi-channel chatbot: Web chat, Email, Slack integration
- Chatbot capabilities:
  - **Intent Recognition**: Understand what customer needs (billing, technical issue, feature request, etc.)
  - **Context Awareness**: Remember conversation history within a session
  - **Automatic Categorization**: Auto-categorize tickets based on chat content
  - **Resolution Suggestions**: Offer common solutions or escalation paths
  - **SQL-Powered Answers**: "Show me my last 5 orders" → chatbot queries database → shows results in chat
- Fallback to human support when chatbot confidence is low

#### 2.1.3 Intelligent Ticket Routing & Escalation
- AI analyzes incoming tickets:
  - Classify ticket type (billing, technical, feature request, complaint)
  - Detect urgency/sentiment
  - Route to appropriate department/agent
- Real-time escalation: If no response within SLA, auto-escalate to supervisor
- Kafka triggers notifications for escalations in real-time

#### 2.1.4 Knowledge Base Integration
- Companies can upload documents, FAQs, policies, procedures
- RAG (Retrieval-Augmented Generation) searches knowledge base for relevant articles
- Suggest articles to chatbot and support agents
- Learning: System learns from which articles actually resolved issues

---

### 2.2 SQL QUERY GENERATION MODULE (Core AI Feature)

#### 2.2.1 Natural Language Query Interface
**User Scenario:** A non-technical support manager wants to know "Which customers have open tickets and made purchases over $5000 in the last 30 days?"

**Step-by-step Flow:**
1. User types natural language query in a text input box
2. Frontend sends to Python/LLM service via Java microservice gateway
3. AI service (using RAG) understands:
   - Database schema (customers, tickets, orders tables)
   - Business context (what is a "purchase", "open ticket", "customer")
   - Generates SQL: `SELECT c.name, COUNT(t.id) as open_tickets, SUM(o.amount)
                    FROM customers c
                    LEFT JOIN tickets t ON c.id = t.customer_id AND t.status = 'open'
                    LEFT JOIN orders o ON c.id = o.customer_id AND o.created_at > NOW() - INTERVAL '30 days'
                    WHERE o.amount > 5000
                    GROUP BY c.id`
4. Java service validates query safety (prevents database manipulation/deletion)
5. Executes query against connected database
6. Results returned and visualized in dashboard

#### 2.2.2 Visual Query Builder (No-Code Alternative)
- Drag-and-drop interface for users who prefer visual approach:
  - Select table: "Customers"
  - Select columns: Name, Email, Phone
  - Add filter: Status = "Active"
  - Add join: Orders (show customer + their orders)
  - Add aggregation: Sum of order amounts
- Backend converts visual query to SQL
- Users can see the generated SQL and refine it
- AI can "explain" what the SQL does in plain English

#### 2.2.3 Query Validation & Safety
- **Security**: Prevent SQL injection, DROP/DELETE queries, unauthorized table access
- **Performance**: Warn if query might be too slow (scans >1M rows)
- **Permissions**: Each user can only query tables they have access to
- **Cost Control**: For cloud databases (Snowflake), estimate query cost before execution

#### 2.2.4 Query History & Favorites
- Save frequently used queries as "Favorites"
- Share queries across team (with permission controls)
- Query audit log: Who ran what query, when, how many results
- Template queries: Pre-built common queries (New customers this month, Churn risk, etc.)

---

### 2.3 ADVANCED DASHBOARD MODULE

#### 2.3.1 Dashboard Creation
- **Preset Dashboards**: Ready-to-use support dashboards
  - Support team efficiency: Tickets per agent, avg response time, resolution rate
  - Customer satisfaction: CSAT scores, NPS, ticket sentiment trends
  - Operations: Tickets by category, SLA compliance, peak hours analysis
  - Business: Customer lifetime value, revenue impact of issues, churn analysis

- **Custom Dashboards**: Users create from SQL queries
  - Drag-and-drop widgets
  - Add multiple queries to one dashboard
  - No coding required

#### 2.3.2 Visualization Types
- **Tables**: Sortable, filterable data tables with pagination
- **Charts**: Line (trends), Bar (comparisons), Pie (distribution), Area, Scatter
- **Advanced viz**:
  - Pivot tables (Group by multiple dimensions)
  - Heatmaps (Time patterns, support heat by hour)
  - KPI cards (Big numbers: "523 open tickets", "85% satisfaction")
  - Gauges (Goals: "Response time target")
  - Sankey diagrams (Ticket flow: Category → Department → Resolution)

#### 2.3.3 Real-Time Data Refresh
- Dashboards auto-refresh every X seconds (configurable: 5s, 30s, 1min, 5min, etc.)
- Kafka broadcasts data updates to connected users
- WebSocket connection maintains real-time sync
- Users see "Last updated: 2 seconds ago" timestamp

#### 2.3.4 Drill-Down & Exploration
- Click on dashboard element → drill deeper
  - Example: Click "Open Tickets" → see list of all open tickets → click one ticket → see full details
- Interactive filters: Select date range, category, agent name
- Export data: CSV, Excel, PDF reports

#### 2.3.5 Scheduled Reports
- Users can schedule dashboards to run at specific times
- Automated email delivery: Daily/Weekly/Monthly summaries
- Report format: PDF with embedded visualizations
- Kafka tracks report generation and delivery status

---

### 2.4 RAG EVALUATION & AI QUALITY METRICS

#### 2.4.1 Query Accuracy Assessment
**Metric: Did the AI generate the correct SQL query?**

- **Ground Truth Collection**:
  - Support team validates generated queries: "Correct", "Needs modification", or "Wrong"
  - Submit corrected version for future training

- **RAG Evaluation Metrics**:
  - **BLEU Score**: How similar is generated SQL vs. actual SQL? (0-100 scale)
  - **Execution Match**: Query runs without error? (Binary: Yes/No)
  - **Result Accuracy**: Does result match expected data? (Measured against human-verified results)
  - **Semantic Similarity**: Does query capture user intent correctly?

- **Learning Loop**:
  - Incorrect predictions → Add to RAG training data
  - User corrections → Fine-tune AI model
  - Monthly model retraining with new labeled data

#### 2.4.2 RAG Data Sources
1. **Database Schemas**: All tables, columns, data types, relationships
2. **Business Context**:
   - Data dictionary (what each column means)
   - Business rules (customers with status='A' are VIP, etc.)
   - Sample queries (examples of correct queries for common use cases)
3. **Historical Queries**: Successful queries from team (anonymized)
4. **Domain Knowledge**: Industry-specific metrics and formulas

#### 2.4.3 Performance Monitoring
- Track metric improvements over time:
  - Week 1: 65% query accuracy
  - Week 2: 72% (after 50 training samples)
  - Week 3: 78% (after 120 training samples)
- Dashboard for ML engineers showing accuracy trends

---

## PART 3: NON-FUNCTIONAL REQUIREMENTS

### 3.1 Performance
- **Response Time**:
  - Natural language query → SQL generation: < 2 seconds
  - Query execution: < 5 seconds (or show streaming results if longer)
  - Dashboard render: < 1 second
- **Scalability**: Handle 10,000+ concurrent dashboard users
- **Query Optimization**: Complex queries should return in < 30 seconds

### 3.2 Security & Compliance
- **Multi-tenancy**: Complete data isolation between customers
  - Customer A cannot see Customer B's data, queries, dashboards
- **Authentication**: OAuth2 / SAML for enterprise SSO
- **Authorization**:
  - Row-level security (agents see only tickets assigned to them)
  - Table-level access (some users can access only support tables, not financials)
- **Encryption**: SSL/TLS for data in transit, encryption at rest for sensitive data
- **Audit Logging**: All query executions logged (who, what, when, results count)
- **GDPR/CCPA**: Users can request data deletion, easy data export

### 3.3 Reliability & Availability
- **Uptime SLA**: 99.9% (4.3 hours downtime per month)
- **Disaster Recovery**: Automatic failover to backup region
- **Data Backup**: Daily backups, 30-day retention
- **RTO** (Recovery Time Objective): 1 hour
- **RPO** (Recovery Point Objective): 15 minutes
- **DR Testing**: Monthly full restore drill (first Friday of month)
- **Error Handling**: Graceful degradation with circuit breakers

### 3.4 Usability
- **No Technical Knowledge**: Support agents should not need SQL knowledge
- **Intuitive UI**: Clear labels, helpful tooltips, inline documentation
- **Mobile Responsive**: Dashboards work on tablets/mobile (at least read-only)
- **Accessibility**: WCAG 2.1 AA compliance

### 3.5 Maintainability
- **Clean Code**: Well-documented, modular architecture
- **Version Control**: All code in Git with clear commit messages
- **Testing**: Unit tests (80%+ coverage), Integration tests, E2E tests
- **API Documentation**: OpenAPI 3.0 specification, auto-generated from code

- **Contract Testing** (Consumer-Driven with Pact):
  - Every service-to-service API has Pact contract tests
  - Consumer defines expected API shape → Provider verifies contract
  - Contracts stored in Pact Broker (self-hosted or PactFlow)
  - CI pipeline blocks deploy if any contract is broken
  - Prevents silent API breakage between microservices
  ```
  Example Pact Contract:
    Consumer: Dashboard Service
    Provider: Query Service
    Interaction:
      - Request: POST /api/queries/execute { "sql": "...", "tenant_id": "..." }
      - Response: 200 OK { "rows": [...], "columns": [...], "row_count": int }
      - Verified: Query Service MUST return this shape
  ```

- **Chaos Engineering** (Resilience Testing):
  - Tool: **Litmus Chaos** (Kubernetes-native) or **Chaos Monkey** (Netflix)
  - Scheduled experiments:
    - Pod kill: Randomly terminate service pods during business hours
    - Network latency injection: Add 500ms delay between services
    - Kafka broker failure: Kill 1 of 3 brokers, verify no data loss
    - Database failover: Trigger Patroni failover, measure RTO
  - Steady-state hypothesis: System must maintain 99.9% availability during chaos
  - Blast radius: Start with staging, graduate to production with limited scope
  - Schedule: Bi-weekly chaos experiments in staging, monthly in production
  ```yaml
  # Litmus ChaosExperiment: Pod Kill
  apiVersion: litmuschaos.io/v1alpha1
  kind: ChaosExperiment
  metadata:
    name: pod-delete
    namespace: production
  spec:
    definition:
      scope: Namespaced
      permissions: []
      args:
        - -c
        - "./experiments -name pod-delete"
      env:
        - name: TOTAL_CHAOS_DURATION
          value: "30"  # seconds
        - name: CHAOS_INTERVAL
          value: "10"  # seconds between kills
        - name: TARGET_PODS
          value: "ticket-service"
  ```

- **Feature Flags** (Gradual Rollout):
  - Tool: **Unleash** (open-source) or **LaunchDarkly** (SaaS)
  - Use cases:
    - Roll out new AI model to 10% of tenants first
    - Enable new sentiment analysis feature per tenant
    - Kill switch for expensive features during incidents
  - Strategy types: Percentage rollout, User ID targeting, Tenant targeting
  - Integration: SDK in Java services + React frontend
  ```java
  // Java Feature Flag Usage
  @Service
  public class QueryService {
    @Autowired
    private Unleash unleash;
    
    public QueryResult executeQuery(String sql, String tenantId) {
      UnleashContext context = UnleashContext.builder()
        .addProperty("tenantId", tenantId)
        .build();
      
      if (unleash.isEnabled("use-new-ai-model", context)) {
        return aiServiceV2.generateAndExecute(sql);  // New model
      } else {
        return aiServiceV1.generateAndExecute(sql);  // Current model
      }
    }
  }
  ```

- **Database Migration Management** (Schema Versioning):
  - Tool: **Flyway** (preferred for Java) or **Liquibase**
  - Every microservice manages its own schema migrations
  - Migration files are versioned: `V1__create_tickets_table.sql`, `V2__add_priority_column.sql`
  - Migrations run automatically on service startup (before accepting traffic)
  - Rollback scripts: Every `V{N}` migration has a corresponding `U{N}` undo script
  - Blue/green database migrations for zero-downtime schema changes
  ```
  Migration Strategy per Service:
    ticket-service/
      src/main/resources/db/migration/
        V1__create_tickets_table.sql
        V2__add_sla_deadline_column.sql
        V3__create_outbox_events_table.sql
        U3__drop_outbox_events_table.sql  (undo)
  ```

### 3.6 ENHANCED CACHING STRATEGY

**Multi-tier Caching Architecture**:

1. **Level 1: CDN Layer** (CloudFront, CloudFlare)
   - Cache frontend assets (React bundles, CSS, images)
   - TTL: 1 week for versioned files, 1 hour for index.html
   - Cache invalidation: Automatic on new builds
   - Geographic distribution for low latency

2. **Level 2: API Response Caching** (Redis)
   - Cache expensive query results
   - TTL: 5 minutes (configurable per query type)
   - Invalidation: Event-driven (Kafka listeners)
   - Key structure: `cache:query:{tenant_id}:{user_id}:{query_hash}`
   - Example:
     ```
     GET /api/v1/queries/execute?query=...&cache=true
     Response has: "Cache-Control: max-age=300"
     Cache-Key: "cache:query:company_123:user_456:abc123def"
     ```

3. **Level 3: Database Query Caching** (Prepared statements + Query Plan Cache)
   - PostgreSQL: `shared_preload_libraries = 'pg_stat_statements'"
   - Monitor: `pg_stat_statements` to find slow queries
   - Cache plan: Reuse query execution plans
   - Invalidation: Table analysis triggers cache clear

**Cache Invalidation Patterns**:

a) **Event-Based** (Preferred for consistency)
   ```
   Kafka Event: support.ticket.updated
   → Notification Service consumer catches event
   → Publishes cache.invalidate event
   → Redis evicts: "cache:query:*:*:*" (all query caches for this tenant)
   ```

b) **TTL-Based** (Eventual consistency)
   ```
   Dashboard data: TTL = 5 minutes
   → After 5 min, cache expires automatically
   → Next request rebuilds from DB
   ```

c) **Manual** (Admin-triggered)
   ```
   POST /api/v1/admin/cache/invalidate
   Payload: {"cache_key": "cache:query:*:*:*"}
   ```

**Cache Warming**:
- Pre-populate dashboards before users request them
- Scheduled job: Daily at 6 AM UTC
- Warm: Top 10 queries per tenant
- Reduces cold start latency

---

### 3.7 RATE LIMITING & QUOTA MANAGEMENT

**Quota Tiers** (Per Tenant):

| Tier | Queries/Day | API Calls/Hour | Dashboards | Storage | Support |
|------|-------------|---|-----------|---------|----------|
| Starter | 100 | 1,000 | 5 | 10 GB | Email |
| Professional | 1,000 | 10,000 | 50 | 100 GB | Priority |
| Enterprise | Unlimited | Unlimited | Unlimited | 1 TB+ | 24/7 Phone |

**Rate Limiting Implementation** (Token Bucket Algorithm):

```yaml
RateLimiter:
  - Endpoint: POST /api/v1/queries/execute
    Limit: 1000 requests/hour per tenant
    Response: 429 Too Many Requests (when exceeded)
    Retry-After: 3600 seconds
  
  - Endpoint: POST /api/v1/generate-sql
    Limit: 100 requests/hour per user (AI inference is expensive)
    Cost: 5 credits per request
    Response: 402 Payment Required (out of credits)

  - Token Bucket:
    Refill Rate: 1000 tokens/hour
    Max Tokens: 1000
    Per: tenant_id + api_key
```

**Cost Tracking & Billing**:
```
Each operation has a cost:
  - Simple query (< 1s): 0.5 credits
  - Complex query (1-5s): 2 credits
  - Heavy query (> 5s): 5 credits
  - AI query generation: 10 credits
  - Dashboard refresh: 0.1 credits

Monthly:
  - Starter: 5,000 credits/month (₹500)
  - Professional: 50,000 credits/month (₹2,000)
  - Enterprise: Pay per usage (₹0.01 per credit)
```

**API Gateway Implementation**:
```java
// Spring Cloud Gateway filter
public class RateLimitFilter extends AbstractNameValueGatewayFilterFactory {
  @Override
  public GatewayFilter apply(NameValueConfig config) {
    return (exchange, chain) -> {
      String tenantId = exchange.getAttribute("tenant_id");
      long currentTokens = redisTemplate.opsForValue()
        .get("rate_limit:" + tenantId);
      
      if (currentTokens <= 0) {
        exchange.getResponse().setStatusCode(HttpStatus.TOO_MANY_REQUESTS);
        return exchange.getResponse().writeWith(...);
      }
      
      redisTemplate.opsForValue().decrement("rate_limit:" + tenantId);
      return chain.filter(exchange);
    };
  }
}
```

---

### 3.8 DATA CONSISTENCY & DISTRIBUTED TRANSACTIONS

**Problem**: Multiple services updating related data (e.g., ticket escalation triggers notification + dashboard update)

**Solution: Saga Pattern (Choreography)**

```
[1] User requests ticket escalation
    ↓
[2] Ticket Service:
    - Updates ticket.status = 'escalated'
    - Publishes: support.ticket.escalated event
    ↓
[3] Notification Service (Kafka consumer):
    - Receives event
    - Sends notifications (WebSocket, Slack, Email)
    - Publishes: notification.sent event
    ↓
[4] Dashboard Service (Kafka consumer):
    - Receives event
    - Updates escalation count in dashboard cache
    - Publishes: dashboard.updated event
    ↓
[5] If any step fails: Compensating transaction
    - Reverse changes (e.g., undo escalation)
    - Publish: escalation.rolled_back event
    - All services revert to previous state
```

**Compensation Logic**:
```java
public class TicketEscalationSaga {
  @KafkaListener(topics="support.ticket.escalation_failed")
  public void handleEscalationFailure(TicketEscalationEvent event) {
    // Revert ticket status
    ticketService.updateStatus(event.ticketId, "open");
    
    // Publish rollback event
    kafkaTemplate.send("escalation.rolled_back", 
      new RollbackEvent(event.ticketId, event.timestamp));
  }
}
```

**Idempotency**: Handle duplicate messages safely
```
Each event includes:
  - idempotency_key: UUID (unique per request)
  - correlation_id: UUID (spans the entire request flow across all services)
  - causation_id: UUID (ID of the event that directly caused this event)
  - Database: Track processed keys in idempotency table
  - If duplicate detected: Return cached response
```

**Event Tracing with Correlation & Causation IDs**:
```
Scenario: User creates a ticket → triggers classification → routes → notifies

[Event 1] ticket.created
  correlation_id: "corr-abc-123"   ← Original request ID
  causation_id:   null              ← No parent (origin event)
  idempotency_key: "idem-001"

[Event 2] ai.ticket.classified (caused by Event 1)
  correlation_id: "corr-abc-123"   ← Same correlation (same flow)
  causation_id:   "evt-001"        ← Points to Event 1
  idempotency_key: "idem-002"

[Event 3] ticket.assigned (caused by Event 2)
  correlation_id: "corr-abc-123"   ← Same correlation
  causation_id:   "evt-002"        ← Points to Event 2
  idempotency_key: "idem-003"

[Event 4] notification.sent (caused by Event 3)
  correlation_id: "corr-abc-123"
  causation_id:   "evt-003"        ← Points to Event 3
  idempotency_key: "idem-004"

Benefit: Given any correlation_id, reconstruct the entire event chain
         Given any causation_id, trace immediate parent-child relationships
```

**Transactional Outbox Pattern** (Reliable Event Publishing):

**Problem**: Service can crash between committing to DB and publishing to Kafka, causing data/event inconsistency.

**Solution**: Write the event to an `outbox_events` table in the **same database transaction** as the business data. A separate process (Debezium CDC or poller) reads the outbox and publishes to Kafka.

```sql
-- Outbox Events Table (added to every service database)
CREATE TABLE outbox_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    aggregate_type  VARCHAR(100) NOT NULL,  -- e.g., 'Ticket', 'Query'
    aggregate_id    VARCHAR(100) NOT NULL,  -- e.g., ticket ID
    event_type      VARCHAR(200) NOT NULL,  -- e.g., 'support.ticket.created'
    payload         JSONB NOT NULL,         -- Full event payload
    correlation_id  UUID NOT NULL,
    causation_id    UUID,
    created_at      TIMESTAMP DEFAULT NOW(),
    published       BOOLEAN DEFAULT FALSE,
    published_at    TIMESTAMP
);

CREATE INDEX idx_outbox_unpublished ON outbox_events (published, created_at)
    WHERE published = FALSE;
```

```java
// Java Outbox Pattern Implementation
@Service
@Transactional
public class TicketService {

  @Autowired
  private TicketRepository ticketRepository;
  @Autowired
  private OutboxRepository outboxRepository;

  public Ticket escalateTicket(String ticketId, String reason) {
    // Step 1: Update business data
    Ticket ticket = ticketRepository.findById(ticketId);
    ticket.setStatus("escalated");
    ticket.setEscalationReason(reason);
    ticketRepository.save(ticket);

    // Step 2: Write event to outbox (SAME transaction)
    OutboxEvent event = OutboxEvent.builder()
      .aggregateType("Ticket")
      .aggregateId(ticketId)
      .eventType("support.ticket.escalated")
      .payload(buildPayload(ticket))
      .correlationId(RequestContext.getCorrelationId())
      .causationId(RequestContext.getCausationId())
      .build();
    outboxRepository.save(event);

    // Both committed atomically — no data/event inconsistency possible
    return ticket;
  }
}
```

```yaml
# Debezium Outbox Connector (reads outbox table → publishes to Kafka)
apiVersion: kafka.strimzi.io/v1beta2
kind: KafkaConnector
metadata:
  name: ticket-outbox-connector
spec:
  class: io.debezium.connector.postgresql.PostgresConnector
  config:
    database.hostname: ticket-db
    database.port: "5432"
    database.dbname: tickets
    database.server.name: ticket-service
    table.include.list: public.outbox_events
    transforms: outbox
    transforms.outbox.type: io.debezium.transforms.outbox.EventRouter
    transforms.outbox.table.field.event.key: aggregate_id
    transforms.outbox.table.field.event.type: event_type
    transforms.outbox.table.field.event.payload: payload
    transforms.outbox.route.by.field: event_type
```

---

### 3.9 ENHANCED DATABASE SCALABILITY

**PostgreSQL High-Availability Architecture**:

```
┌─────────────────┐
│   Application   │ (Cloud LB routes to primary)
└────────┬────────┘
         │
    ┌────▼────────────────────────────────┐
    │   Primary PostgreSQL (WRITEs)        │ (Region 1)
    │   - Sync replication (RPO = 0)       │
    └────┬──────────────┬──────────────────┘
         │              │
    ┌────▼────┐     ┌────▼────┐
    │Secondary│     │Analysis │
    │ Replica  │     │ Replica  │ (Read-only)
    │ (Standby)│     │(OLAP)    │
    └──────────┘     └──────────┘
         │
    [Automated failover via Patroni]
    If primary goes down → Secondary becomes Primary
    RTO: < 30 seconds
```

**Configuration**:
```yaml
Primary:
  - max_wal_senders: 5
  - wal_level: replica
  - synchronous_commit: remote_apply  # Wait for standby ACK

Standby:
  - standby_mode: 'on'
  - primary_conninfo: 'host=primary user=replication'
  - recovery_target_timeline: 'latest'

Monitoring:
  - replication_lag: Alert if > 1 second
  - standby_status: Alert if disconnected
  - failover_checks: Monthly test
```

**Read Scaling**:
- Separate OLAP database (async replicas)
- Dashboard queries → Read replica
- Operational queries → Primary
- Connection pooling: PgBouncer (1,000+ connections)

---

### 3.10 QUERY TIMEOUT & RESOURCE GOVERNANCE

**Query Governor Rules** (Per Role):

```sql
-- Admin: No limits
ALTER ROLE admin SET statement_timeout = '0';

-- Analyst: 30 seconds
ALTER ROLE analyst SET statement_timeout = '30s';
ALTER ROLE analyst SET work_mem = '256MB';

-- Agent: 5 seconds
ALTER ROLE agent SET statement_timeout = '5s';
ALTER ROLE agent SET work_mem = '64MB';
```

**Cost Estimation** (For cloud databases like Snowflake):

```python
# Python AI Service
def estimate_query_cost(sql: str, warehouse: str) -> dict:
    """
    Estimate cost before executing on Snowflake
    Cost = Compute * Duration (in seconds) / 60
    """
    # Parse query for complexity
    joins = sql.count('JOIN')
    tables = sql.count('FROM') + joins
    
    if joins > 5 or tables > 10:
        estimated_duration = 120  # seconds
        compute_credits = 4  # Large warehouse
    elif joins > 2:
        estimated_duration = 30
        compute_credits = 2  # Medium warehouse
    else:
        estimated_duration = 5
        compute_credits = 1  # Small warehouse
    
    cost = (compute_credits * estimated_duration) / 60
    
    return {
        "estimated_cost_usd": cost,
        "warehouse_size": warehouse,
        "estimated_duration_seconds": estimated_duration,
        "warning": "Cost > $0.50" if cost > 0.50 else None
    }
```

**Runaway Query Prevention**:
```java
// Java Query Service
public class QueryExecutor {
  public QueryResult executeWithTimeout(String sql, int timeoutSeconds) {
    ExecutorService executor = Executors.newSingleThreadExecutor();
    Future<QueryResult> future = executor.submit(() -> {
      return database.execute(sql);
    });
    
    try {
      return future.get(timeoutSeconds, TimeUnit.SECONDS);
    } catch (TimeoutException e) {
      future.cancel(true);  // Kill the query
      throw new QueryTimeoutException("Query exceeded " + timeoutSeconds + "s");
    }
  }
}
```

---

### 3.11 EVENT SCHEMA MANAGEMENT & GOVERNANCE

**Purpose**: Ensure all Kafka events have well-defined, versioned schemas that evolve safely without breaking consumers.

**Schema Registry**: Confluent Schema Registry (deployed in Kubernetes alongside Kafka brokers)

**Schema Format**: Apache Avro (preferred for compact binary serialization + schema evolution)

**Schema Governance Rules**:

1. **All events MUST have a registered Avro schema** before any producer can publish
2. **Compatibility mode**: BACKWARD (default) — new consumers can always read old events
3. **Schema review**: All schema changes require PR review from the platform team
4. **Breaking changes forbidden**: Removing required fields, changing field types, renaming fields
5. **Allowed changes**: Adding optional fields (with defaults), adding new event types

**Base Event Schema** (All events extend this):
```avro
{
  "type": "record",
  "name": "BaseEvent",
  "namespace": "com.platform.events",
  "fields": [
    {"name": "event_id", "type": "string", "doc": "Unique event identifier (UUID)"},
    {"name": "event_type", "type": "string", "doc": "Fully qualified event type"},
    {"name": "event_version", "type": "int", "default": 1, "doc": "Schema version"},
    {"name": "timestamp", "type": "long", "logicalType": "timestamp-millis"},
    {"name": "tenant_id", "type": "string"},
    {"name": "correlation_id", "type": "string", "doc": "Request flow trace ID"},
    {"name": "causation_id", "type": ["null", "string"], "default": null, "doc": "ID of causing event"},
    {"name": "idempotency_key", "type": "string", "doc": "Deduplication key"},
    {"name": "source_service", "type": "string", "doc": "Service that produced this event"}
  ]
}
```

**Domain Event Schema Example** (Ticket Escalated v1):
```avro
{
  "type": "record",
  "name": "TicketEscalated",
  "namespace": "com.platform.events.support",
  "fields": [
    {"name": "base", "type": "com.platform.events.BaseEvent"},
    {"name": "ticket_id", "type": "string"},
    {"name": "escalated_to", "type": "string"},
    {"name": "reason", "type": {
      "type": "enum",
      "name": "EscalationReason",
      "symbols": ["SLA_BREACH", "CUSTOMER_REQUEST", "SEVERITY_CHANGE", "AGENT_REQUEST"]
    }},
    {"name": "escalation_level", "type": "int"},
    {"name": "previous_assignee", "type": ["null", "string"], "default": null},
    {"name": "customer_id", "type": "string"},
    {"name": "issue_category", "type": "string"},
    {"name": "time_in_queue_seconds", "type": "long"}
  ]
}
```

**Event Versioning Strategy**:

```
Version 1 (v1): Initial schema
  Fields: ticket_id, escalated_to, reason, escalation_level

Version 2 (v2): Add optional field (BACKWARD compatible)
  Added: "sla_policy_id" (optional, default: null)
  → Old consumers ignore the new field ✓
  → New consumers handle null for old events ✓

Version 3 (v3): Add enum value (BACKWARD compatible)
  Added: EscalationReason.AUTOMATED_DETECTION
  → Old consumers use default enum handling ✓

BREAKING CHANGE (FORBIDDEN):
  Removing "escalated_to" field   ← BLOCKED by Schema Registry
  Changing "escalation_level" from int to string  ← BLOCKED
```

**Producer Schema Validation** (Java):
```java
// Spring Kafka Producer with Schema Registry
@Configuration
public class KafkaProducerConfig {
  @Bean
  public ProducerFactory<String, GenericRecord> producerFactory() {
    Map<String, Object> config = new HashMap<>();
    config.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, kafkaBootstrapServers);
    config.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
    config.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG,
      io.confluent.kafka.serializers.KafkaAvroSerializer.class);
    config.put("schema.registry.url", schemaRegistryUrl);
    config.put("auto.register.schemas", false);  // Schemas must be pre-registered
    config.put("use.latest.version", true);
    return new DefaultKafkaProducerFactory<>(config);
  }
}
```

**Schema Registry Deployment**:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: schema-registry
  namespace: production
spec:
  replicas: 2
  selector:
    matchLabels:
      app: schema-registry
  template:
    metadata:
      labels:
        app: schema-registry
    spec:
      containers:
      - name: schema-registry
        image: confluentinc/cp-schema-registry:7.5.0
        ports:
        - containerPort: 8081
        env:
        - name: SCHEMA_REGISTRY_KAFKASTORE_BOOTSTRAP_SERVERS
          value: "kafka-0:9092,kafka-1:9092,kafka-2:9092"
        - name: SCHEMA_REGISTRY_LISTENERS
          value: "http://0.0.0.0:8081"
        - name: SCHEMA_REGISTRY_AVRO_COMPATIBILITY_LEVEL
          value: "BACKWARD"
        resources:
          requests:
            cpu: "500m"
            memory: "512Mi"
          limits:
            cpu: "1000m"
            memory: "1Gi"
---
apiVersion: v1
kind: Service
metadata:
  name: schema-registry
  namespace: production
spec:
  selector:
    app: schema-registry
  ports:
  - port: 8081
    targetPort: 8081
```

---

### 3.12 DEAD LETTER QUEUE (DLQ) STRATEGY

**Purpose**: Ensure no events are silently lost when consumers fail to process them. Unprocessable events are routed to DLQ topics for inspection, alerting, and replay.

**DLQ Architecture**:
```
Original Topic: support.ticket.escalated
  ↓ Consumer attempts processing
  ↓ FAILURE (deserialization error, business logic exception, timeout)
  ↓
Retry Topic: support.ticket.escalated.retry
  ↓ Automatic retry with exponential backoff
  ↓ Retry 1: after 1 minute
  ↓ Retry 2: after 5 minutes
  ↓ Retry 3: after 30 minutes
  ↓ All retries exhausted
  ↓
Dead Letter Topic: support.ticket.escalated.dlq
  ↓ Alert to ops team (PagerDuty / Slack)
  ↓ Manual inspection via DLQ Dashboard
  ↓ Fix → Replay from DLQ → Original Topic
```

**DLQ Naming Convention**: `{original_topic}.dlq`

**DLQ Topics** (one per original topic):

| Original Topic | DLQ Topic | Retry Topic |
|----------------|-----------|-------------|
| `support.ticket.created` | `support.ticket.created.dlq` | `support.ticket.created.retry` |
| `support.ticket.escalated` | `support.ticket.escalated.dlq` | `support.ticket.escalated.retry` |
| `chat.message_received` | `chat.message_received.dlq` | `chat.message_received.retry` |
| `query.executed` | `query.executed.dlq` | `query.executed.retry` |
| `sentiment.analyzed` | `sentiment.analyzed.dlq` | `sentiment.analyzed.retry` |
| `sla.breached` | `sla.breached.dlq` | `sla.breached.retry` |
| `billing.usage.updated` | `billing.usage.updated.dlq` | `billing.usage.updated.retry` |

**Java DLQ Implementation** (Spring Kafka):
```java
@Configuration
public class KafkaDlqConfig {

  @Bean
  public ConcurrentKafkaListenerContainerFactory<String, String>
      kafkaListenerContainerFactory() {

    ConcurrentKafkaListenerContainerFactory<String, String> factory =
        new ConcurrentKafkaListenerContainerFactory<>();
    factory.setConsumerFactory(consumerFactory());

    // Retry with exponential backoff
    factory.setCommonErrorHandler(new DefaultErrorHandler(
        new DeadLetterPublishingRecoverer(kafkaTemplate(),
            (record, ex) -> new TopicPartition(
                record.topic() + ".dlq",
                record.partition())),
        new ExponentialBackOffWithMaxRetries(3) {{
            setInitialInterval(60_000L);   // 1 minute
            setMultiplier(5.0);             // 1m → 5m → 25m
            setMaxInterval(1_800_000L);     // Max 30 minutes
        }}
    ));

    return factory;
  }
}

// DLQ Monitor Service — alerts on DLQ messages
@Service
public class DlqMonitorService {

  @KafkaListener(topicPattern = ".*\\.dlq", groupId = "dlq-monitor-group")
  public void onDlqMessage(ConsumerRecord<String, String> record) {
    DlqAlert alert = DlqAlert.builder()
        .originalTopic(record.topic().replace(".dlq", ""))
        .partition(record.partition())
        .offset(record.offset())
        .timestamp(Instant.ofEpochMilli(record.timestamp()))
        .payload(record.value())
        .build();

    // Store for dashboard
    dlqAlertRepository.save(alert);

    // Alert ops team
    slackNotifier.send("#alerts-dlq",
        "🚨 DLQ Alert: Event failed processing on topic " + record.topic()
        + " at " + alert.getTimestamp());

    // Increment Prometheus counter
    meterRegistry.counter("dlq.messages.total",
        "topic", record.topic()).increment();
  }
}
```

**DLQ Admin API** (Replay / Inspect / Purge):
```
GET  /api/admin/dlq/topics           → List all DLQ topics with message counts
GET  /api/admin/dlq/{topic}/messages → Browse DLQ messages (paginated)
POST /api/admin/dlq/{topic}/replay   → Replay selected messages to original topic
POST /api/admin/dlq/{topic}/purge    → Purge acknowledged messages
GET  /api/admin/dlq/metrics          → DLQ message rates, avg retry count
```

**DLQ Monitoring Dashboard** (Grafana):
- Total DLQ messages per topic (last 24h)
- DLQ message arrival rate (per minute)
- Average retries before DLQ
- Top failure reasons (deserialization, timeout, business logic)
- Replay success rate
- Alert: If any DLQ topic has > 100 unprocessed messages

---

## PART 4: SYSTEM ARCHITECTURE

### 4.1 HIGH-LEVEL ARCHITECTURE DIAGRAM

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                           Frontend Layer (React)                             │
├──────────────────────────────────────────────────────────────────────────────┤
│  • Support Dashboard (tickets, chatbot, agent interface)                     │
│  • SQL Query Generator (Natural Language + Visual Builder)                   │
│  • Dashboard Builder (Drag-drop widgets, visualizations)                     │
│  • Real-time Notifications (WebSocket connections)                          │
│  • SLA Monitoring Dashboard | Sentiment Analytics | Billing Dashboard       │
└────────────────────────────────────┬─────────────────────────────────────────┘
                                     │ REST API / GraphQL
              ┌──────────────────────┴──────────────────────┐
              │                                            │
┌─────────────▼──────────────────────┐  ┌──────────────────▼───────────────────┐
│  Java API Gateway / Gateway        │  │  WebSocket Server (Real-time)        │
│  (Microservices Mesh)              │  │  (Kafka Consumer)                    │
│  + API Versioning + Schema Registry│  │                                      │
└─────────────┬──────────────────────┘  └──────────────────┬───────────────────┘
              │                                            │
     ┌────────┴────────────────────────────────────────────┘
     │
╔═══════════════════════════════════════════════════════════════════════════════╗
║        KAFKA EVENT BUS (+ Schema Registry + DLQ + Outbox Pattern)            ║
╠═══════════════════════════════════════════════════════════════════════════════╣
║                                                                              ║
║    CORE SERVICES (Existing)                                                  ║
║  ┌─────────────────────┐  ┌──────────────────────┐                          ║
║  │  Ticket Service     │  │  Query Service       │                          ║
║  │  (CRUD tickets,     │  │  (Validates queries, │                          ║
║  │   assignments)      │  │   manages execution) │                          ║
║  └─────────────────────┘  └──────────────────────┘                          ║
║                                                                              ║
║  ┌─────────────────────┐  ┌──────────────────────┐                          ║
║  │  Chatbot Service    │  │  Dashboard Service   │                          ║
║  │  (Chat routing,     │  │  (Dashboard config,  │                          ║
║  │   intent analysis)  │  │   scheduling)        │                          ║
║  └─────────────────────┘  └──────────────────────┘                          ║
║                                                                              ║
║  ┌─────────────────────┐  ┌──────────────────────┐                          ║
║  │  User/Auth Service  │  │  Notification Srv    │                          ║
║  │  (Login, RBAC)      │  │  (Kafka consumer)    │                          ║
║  └─────────────────────┘  └──────────────────────┘                          ║
║                                                                              ║
║    EVENT-DRIVEN EXTENSION SERVICES (New)                                     ║
║  ┌─────────────────────┐  ┌──────────────────────┐                          ║
║  │  SLA Monitor        │  │  Sentiment Analysis  │                          ║
║  │  Service            │  │  Service             │                          ║
║  │  (Proactive SLA)    │  │  (Real-time NLP)     │                          ║
║  └─────────────────────┘  └──────────────────────┘                          ║
║                                                                              ║
║  ┌─────────────────────┐  ┌──────────────────────┐                          ║
║  │  Workflow Orchest.  │  │  Audit & Compliance  │                          ║
║  │  Service            │  │  Service             │                          ║
║  │  (Saga orchestrator)│  │  (Immutable log)     │                          ║
║  └─────────────────────┘  └──────────────────────┘                          ║
║                                                                              ║
║  ┌─────────────────────┐  ┌──────────────────────┐                          ║
║  │  Billing & Usage    │  │  CDC / Event Store   │                          ║
║  │  Metering Service   │  │  Service             │                          ║
║  │  (Credits & quotas) │  │  (Debezium CDC)      │                          ║
║  └─────────────────────┘  └──────────────────────┘                          ║
║                                                                              ║
╚═══════════════════════════════════════════════════════════════════════════════╝
     │                    │                   │
     │                    │                   │
┌────▼─────────┐  ┌───────▼──────┐  ┌─────────▼────────┐
│   Kafka      │  │   Python/LLM │  │   Databases       │
│  (Topics:    │  │   Service    │  │                   │
│ - tickets)   │  │ (MLOps-based)│  │ • PostgreSQL      │
│ - events     │  │              │  │ • MySQL           │
│ - queries)   │  │ • LLM API    │  │ • MongoDB         │
│ - sla        │  │   (OpenAI/   │  │                   │
│ - sentiment  │  │   Claude)    │  └───────────────────┘
│ - billing    │  │ • Vector DB  │
│ - workflow   │  │   (Chroma/   │
│ - audit      │  │   Pinecone)  │
│ - cdc        │  │ • RAG engine │
└──────┬───────┘  └────────┬─────┘
       │                   │
       └──────┬────────────┘
              │
┌─────────────▼───────────────────┐
│   Kubernetes Cluster            │
│  (AWS EKS / GKE)                │
│                                 │
│  ┌────────────────────────┐     │
│  │ Java Services (Pods)   │     │
│  │ + New Event Services   │     │
│  └────────────────────────┘     │
│                                 │
│  ┌────────────────────────┐     │
│  │ Python Services        │     │
│  │ (Ray Cluster)          │     │
│  └────────────────────────┘     │
│                                 │
│  ┌────────────────────────┐     │
│  │ Kafka Brokers          │     │
│  │ (3-5 replicas)         │     │
│  │ + Schema Registry (2)  │     │
│  │ + Debezium Connectors  │     │
│  └────────────────────────┘     │
│                                 │
└─────────────────────────────────┘
```

### 4.2 LAYERS & COMPONENTS

#### 4.2.1 FRONTEND LAYER (React + Vite)

**Responsibility**: User-facing interfaces for support teams and analysts

**Key Components**:

1. **Support Dashboard**
   - List of tickets with filters/search
   - Ticket detail view
   - Agent assignment interface
   - Ticket timeline (comments, status changes)
   - Knowledge base search

2. **Chatbot Interface**
   - Chat window (customer side + agent side)
   - Chat history
   - Escalation button
   - Quick suggestions

3. **SQL Query Generator**
   - Natural Language input box + "Generate SQL" button
   - Visual Query Builder (drag-drop interface)
   - Query preview + SQL syntax view
   - "Run Query" button
   - Results display (table format)
   - "Save as Favorite" / "Create Dashboard from Results"

4. **Dashboard Builder & Viewer**
   - Canvas with drag-drop widgets
   - Widget library (tables, charts, KPIs, gauges)
   - Query selector (choose saved queries)
   - Chart customization panel
   - Filter controls
   - Refresh settings
   - Export options

5. **Real-Time Notifications**
   - Toast notifications (top-right corner)
   - Bell icon with unread count
   - Notification history panel

**Technology**:
- React 18+ with Hooks
- Vite for fast dev/build
- State Management: Redux Toolkit or Zustand
- HTTP Client: Axios or React Query
- WebSocket: Socket.io or native WebSocket API
- Charts: Recharts, Chart.js, or Plotly.js
- Drag-Drop: React Beautiful DnD
- UI Library: Material-UI or Tailwind CSS

**Directory Structure**:
```
frontend/
├── src/
│   ├── components/
│   │   ├── SupportDashboard/
│   │   ├── ChatbotInterface/
│   │   ├── QueryGenerator/
│   │   ├── DashboardBuilder/
│   │   └── Shared/
│   ├── pages/
│   ├── services/ (API calls)
│   ├── store/ (Redux/Zustand)
│   ├── hooks/
│   ├── utils/
│   └── App.jsx
├── vite.config.js
├── package.json
└── Dockerfile
```

---

#### 4.2.2 SERVICE MESH LAYER (Istio - MANDATORY)

**Purpose**: Secure, observable service-to-service communication with circuit breakers, retry logic, and distributed tracing

**Core Features**:

1. **Circuit Breaker Pattern** (Prevent cascade failures)
   ```yaml
   apiVersion: networking.istio.io/v1alpha3
   kind: DestinationRule
   metadata:
     name: query-service-circuit-breaker
   spec:
     host: query-service
     trafficPolicy:
       outlierDetection:
         consecutive5xxErrors: 5          # Eject after 5 errors
         interval: 30s                   # Check every 30s
         baseEjectionTime: 30s           # Min eject time
         maxEjectionPercent: 50          # Max 50% instances ejected
   ```

2. **Distributed Tracing** (Jaeger)
   - All requests traced across services
   - Identify bottlenecks
   - P95/P99 latency tracking

3. **Mutual TLS (mTLS)**
   - All service-to-service traffic encrypted
   - Automatic certificate rotation
   - Identity verification

4. **Retry Logic with Backoff**
   ```yaml
   retries:
     attempts: 3
     perTryTimeout: 2s
     retryOn: "5xx,reset,connect-failure"
   ```

---

#### 4.2.3 API GATEWAY LAYER (Java)

**Responsibility**: Entry point for all backend requests, request routing, authentication

**Key Components**:

1. **API Gateway (Spring Cloud Gateway or Kong)**
   - Route requests to appropriate microservices
   - Rate limiting per user/tenant
   - Request/response logging
   - Authentication middleware (JWT validation)
   - CORS handling
   - Request body size limits
   - API versioning support (`/api/v1/`, `/api/v2/`, etc.)

**API Versioning Strategy** (Enterprise-Grade):

   **URL-Based Versioning** (Primary): `/api/v1/tickets`, `/api/v2/tickets`
   **Header-Based Versioning** (Alternative): `Accept: application/vnd.platform.v2+json`

   **Version Lifecycle**:
   ```
   ACTIVE → DEPRECATED → SUNSET → REMOVED
   
   Example Timeline:
     /api/v1/ : ACTIVE   (launched Jan 2026)
     /api/v1/ : DEPRECATED (when v2 launches, Jun 2026)
                → Response header: Deprecation: true
                → Response header: Sunset: Sun, 01 Jan 2027 00:00:00 GMT
                → Response header: Link: </api/v2/>; rel="successor-version"
     /api/v1/ : SUNSET    (Jan 2027 — 6 months after deprecation)
                → Returns 410 Gone with migration guide link
     /api/v1/ : REMOVED   (Mar 2027 — routes removed from gateway)
   ```

   **Deprecation Policy**:
   - Minimum **6-month deprecation window** before sunset
   - All deprecated endpoints return `Deprecation` and `Sunset` headers
   - Automated email notifications to API consumers 90/60/30/7 days before sunset
   - Migration guides published in developer portal
   - Dashboard: Track v1 vs v2 usage per tenant to identify who hasn't migrated

   **Gateway Versioning Configuration**:
   ```yaml
   # Spring Cloud Gateway route config
   spring:
     cloud:
       gateway:
         routes:
           # V1 routes (active)
           - id: ticket-service-v1
             uri: lb://ticket-service
             predicates:
               - Path=/api/v1/tickets/**
             filters:
               - AddResponseHeader=API-Version, v1

           # V2 routes (active)
           - id: ticket-service-v2
             uri: lb://ticket-service-v2
             predicates:
               - Path=/api/v2/tickets/**
             filters:
               - AddResponseHeader=API-Version, v2

           # Deprecated V1 routes (returns deprecation headers)
           - id: ticket-service-v1-deprecated
             uri: lb://ticket-service
             predicates:
               - Path=/api/v1/tickets/**
               - Header=Accept, application/vnd.platform.v1+json
             filters:
               - AddResponseHeader=Deprecation, true
               - AddResponseHeader=Sunset, "Sun, 01 Jan 2027 00:00:00 GMT"
               - AddResponseHeader=Link, "</api/v2/tickets>; rel=successor-version"
   ```

   **Breaking Change Definition** (What requires a new version):
   - Removing an API endpoint
   - Removing a response field
   - Changing a field's data type
   - Changing authentication scheme
   - Changing error response format

   **Non-Breaking Changes** (Same version):
   - Adding new optional request parameters
   - Adding new response fields
   - Adding new API endpoints
   - Adding new enum values (if consumers ignore unknown)

2. **Authentication Service**
   - OAuth2/SAML provider integration
   - JWT token generation & validation
   - Token refresh mechanism (every 1 hour)
   - User session management
   - SSO (Single Sign-On)
   - MFA (Multi-Factor Authentication) for sensitive operations

3. **Service Registry** (Consul or Eureka)
   - Microservices register themselves on startup
   - Health checks every 10 seconds
   - Dynamic service discovery
   - Load balancing (round-robin or weighted)

**Deployment**: 3-5 replicas for HA (auto-scaling based on CPU > 70%)

---

#### 4.2.4 MICROSERVICES LAYER (Java - Spring Boot)

**Deployed in Kubernetes as separate Deployments**

**Note**: Each service follows microservices principles:
- Own database (no shared databases)
- Independently scalable
- API communication (REST/gRPC)
- Pub-Sub via Kafka for events

**Service 1: Ticket Management Service**
- **Responsibilities**:
  - Create, read, update, delete tickets
  - Assign tickets to agents
  - Track ticket status workflow
  - Store ticket conversations
  - Tenant data isolation

- **API Endpoints**:
  - `POST /api/tickets` - Create ticket
  - `GET /api/tickets` - List tickets (with filters)
  - `GET /api/tickets/{id}` - Get ticket details
  - `PUT /api/tickets/{id}` - Update ticket
  - `POST /api/tickets/{id}/assign` - Assign to agent
  - `POST /api/tickets/{id}/comments` - Add internal comment

- **Database**: PostgreSQL or MySQL (one DB per tenant or row-level security)

- **Kafka Events Published**:
  - `ticket.created`
  - `ticket.assigned`
  - `ticket.status_changed`
  - `ticket.escalated`

---

**Service 2: Chatbot Service**
- **Responsibilities**:
  - Route incoming chats (email, web, Slack)
  - Intent classification using AI
  - Send chats to appropriate support agent
  - Escalation logic
  - Chat history storage

- **API Endpoints**:
  - `POST /api/chat/messages` - Send message
  - `GET /api/chat/history/{session_id}` - Get chat history
  - `POST /api/chat/escalate` - Escalate to human
  - `GET /api/chat/suggested_articles` - Get KB articles

- **External Integrations**:
  - Slack API
  - Email (IMAP/POP)
  - Custom web chat widget

- **Kafka Events**:
  - `chat.message_received`
  - `chat.escalated`
  - `chat.resolved`

---

**Service 3: Query Execution Service**
- **Responsibilities**:
  - Manage database connections (PostgreSQL, MySQL, MongoDB)
  - Execute validated SQL queries
  - Handle query timeouts
  - Return results in safe format
  - Log all query executions for audit
  - Manage query permissions per user

- **API Endpoints**:
  - `POST /api/queries/execute` - Execute a validated query
  - `POST /api/queries/validate` - Validate SQL (check for injection, etc.)
  - `GET /api/queries/history` - Get query execution history
  - `POST /api/queries/save` - Save query as favorite
  - `GET /api/queries/saved` - Get saved queries

- **Database Connections**:
  - Connection pooling (HikariCP)
  - Support multiple customer databases
  - Credentials stored securely (vault)

- **Kafka Events**:
  - `query.executed`
  - `query.failed`

---

**Service 4: Dashboard Service**
- **Responsibilities**:
  - Store dashboard configurations (widgets, layout, queries)
  - Handle dashboard CRUD operations
  - Schedule report generation
  - Dashboard sharing & permissions

- **API Endpoints**:
  - `POST /api/dashboards` - Create dashboard
  - `GET /api/dashboards` - List dashboards
  - `GET /api/dashboards/{id}` - Get dashboard config
  - `PUT /api/dashboards/{id}` - Update dashboard
  - `POST /api/dashboards/{id}/schedule` - Schedule report
  - `GET /api/dashboards/{id}/data` - Get dashboard data (calls Query Service)

- **Database**: PostgreSQL (store dashboard metadata)

- **Kafka Events**:
  - `dashboard.created`
  - `report.scheduled`
  - `report.generated`

---

**Service 5: User & Permissions Service**
- **Responsibilities**:
  - User management (CRUD)
  - Role-based access control (RBAC)
  - Tenant management
  - Permissions per feature/table/query
  - API key management

- **API Endpoints**:
  - `POST /api/users` - Create user
  - `GET /api/users` - List users
  - `PUT /api/users/{id}` - Update user
  - `GET /api/users/{id}/permissions` - Get user permissions
  - `POST /api/roles` - Create custom role

- **Database**: PostgreSQL (multi-tenant with row-level security)

---

**Service 6: Notification Service**
- **Responsibilities**:
  - Subscribe to Kafka topics
  - Route notifications to users (WebSocket, Email, Slack)
  - Track notification delivery status
  - Notification preferences per user

- **API Endpoints**:
  - `GET /api/notifications` - Get user notifications
  - `PUT /api/notifications/{id}/read` - Mark as read
  - `PUT /api/users/{id}/notification-preferences` - Set preferences

- **Kafka Consumer Topics**:
  - `ticket.*`
  - `query.*`
  - `dashboard.*`
  - `chat.*`

- **Notification Channels**:
  - WebSocket (real-time in-app)
  - Email (SMTP)
  - Slack integration

---

**Service 7: SLA Monitor Service** (NEW - Event-Driven)
- **Responsibilities**:
  - Real-time SLA tracking with proactive breach prevention
  - Start SLA clock when tickets are created
  - Track first-response SLA and resolution SLA per priority
  - Proactive warnings at 80% of SLA time elapsed
  - SLA policy management per tenant and priority level

- **Kafka Topics Consumed**:
  - `support.ticket.created` → Start SLA clock
  - `support.ticket.assigned` → Track first-response SLA
  - `support.ticket.status_changed` → Track resolution SLA

- **Kafka Topics Produced**:
  - `sla.warning` → 80% of SLA time elapsed (proactive alert)
  - `sla.breached` → SLA exceeded
  - `sla.metrics.updated` → Real-time SLA compliance stats

- **API Endpoints**:
  - `GET /api/sla/policies` - Get SLA policies for tenant
  - `POST /api/sla/policies` - Create SLA policy
  - `PUT /api/sla/policies/{id}` - Update SLA policy
  - `GET /api/sla/timers` - Get active SLA timers
  - `GET /api/sla/breaches` - Get SLA breach history
  - `GET /api/sla/compliance` - Get SLA compliance metrics

- **Database**: PostgreSQL (own schema: `sla_policies`, `sla_timers`, `sla_breaches`, `sla_metrics`)

- **Implementation**:
```java
@Service
public class SlaMonitorService {

  @KafkaListener(topics = "support.ticket.created", groupId = "sla-monitor-group")
  public void onTicketCreated(TicketCreatedEvent event) {
    SlaPolicy policy = slaPolicyRepository.findByTenantAndPriority(
        event.getTenantId(), event.getPriority());

    SlaTimer timer = SlaTimer.builder()
        .ticketId(event.getTicketId())
        .tenantId(event.getTenantId())
        .priority(event.getPriority())
        .responseDeadline(Instant.now().plus(policy.getResponseTime()))
        .resolutionDeadline(Instant.now().plus(policy.getResolutionTime()))
        .correlationId(event.getCorrelationId())
        .build();

    slaTimerRepository.save(timer);
  }

  @Scheduled(fixedRate = 30_000) // Check every 30 seconds
  public void checkSlaBreaches() {
    // Warning: 80% of SLA elapsed
    List<SlaTimer> nearBreachTimers = slaTimerRepository
        .findByResponseDeadlineBetween(Instant.now(), Instant.now().plusSeconds(300));

    nearBreachTimers.forEach(timer -> {
      kafkaTemplate.send("sla.warning", SlaWarningEvent.builder()
          .ticketId(timer.getTicketId())
          .tenantId(timer.getTenantId())
          .timeRemaining(Duration.between(Instant.now(), timer.getResponseDeadline()))
          .slaType("FIRST_RESPONSE")
          .correlationId(timer.getCorrelationId())
          .build());
    });

    // Breach: SLA exceeded
    List<SlaTimer> breachedTimers = slaTimerRepository
        .findByResponseDeadlineBefore(Instant.now())
        .stream().filter(t -> !t.isBreached()).toList();

    breachedTimers.forEach(timer -> {
      timer.setBreached(true);
      slaTimerRepository.save(timer);
      kafkaTemplate.send("sla.breached", SlaBreachedEvent.builder()
          .ticketId(timer.getTicketId())
          .tenantId(timer.getTenantId())
          .breachType("FIRST_RESPONSE")
          .exceededBy(Duration.between(timer.getResponseDeadline(), Instant.now()))
          .correlationId(timer.getCorrelationId())
          .build());
    });
  }
}
```

- **SLA Policy Configuration**:
```json
{
  "tenant_id": "company_123",
  "policies": [
    { "priority": "CRITICAL", "first_response": "15m", "resolution": "4h",
      "escalation_chain": ["supervisor", "manager", "director"], "business_hours_only": false },
    { "priority": "HIGH", "first_response": "1h", "resolution": "8h",
      "escalation_chain": ["supervisor", "manager"], "business_hours_only": true },
    { "priority": "MEDIUM", "first_response": "4h", "resolution": "24h",
      "escalation_chain": ["supervisor"], "business_hours_only": true },
    { "priority": "LOW", "first_response": "8h", "resolution": "72h",
      "escalation_chain": [], "business_hours_only": true }
  ]
}
```

---

**Service 8: Sentiment Analysis Service** (NEW - Event-Driven, Python)
- **Responsibilities**:
  - Real-time customer sentiment tracking across all support channels
  - NLP analysis of chat messages, ticket descriptions, and email content
  - Automatic escalation trigger for severe negative sentiment
  - Customer sentiment profile tracking over time

- **Kafka Topics Consumed**:
  - `chat.message_received` → Analyze customer message sentiment
  - `support.ticket.created` → Analyze ticket description sentiment
  - `ai.feedback_received` → Track satisfaction with AI responses

- **Kafka Topics Produced**:
  - `sentiment.analyzed` → Per-message sentiment score
  - `sentiment.alert.negative` → Escalation trigger for extreme negative sentiment
  - `sentiment.trend.updated` → Aggregated sentiment trends

- **API Endpoints**:
  - `GET /api/sentiment/customer/{customerId}` - Get customer sentiment profile
  - `GET /api/sentiment/trends` - Get sentiment trends (by tenant, time, category)
  - `GET /api/sentiment/agents/{agentId}` - Agent interaction sentiment scores
  - `GET /api/sentiment/alerts` - Get negative sentiment alerts

- **Database**: InfluxDB (time-series sentiment data) + PostgreSQL (customer sentiment profiles)

- **Implementation** (Python FastAPI + HuggingFace):
```python
from transformers import pipeline
from confluent_kafka import Consumer, Producer
import json, asyncio

class SentimentAnalysisService:
    def __init__(self):
        self.model = pipeline(
            "sentiment-analysis",
            model="distilbert-base-uncased-finetuned-sst-2-english",
            device=0  # GPU
        )
        self.producer = Producer({'bootstrap.servers': 'kafka:9092'})

    async def analyze_message(self, event: dict):
        result = self.model(event['message_text'])[0]

        sentiment_event = {
            'event_type': 'sentiment.analyzed',
            'message_id': event['message_id'],
            'customer_id': event['customer_id'],
            'tenant_id': event['tenant_id'],
            'sentiment': result['label'],       # POSITIVE / NEGATIVE
            'confidence': result['score'],       # 0.0 - 1.0
            'correlation_id': event['correlation_id'],
            'causation_id': event['event_id'],
            'source_service': 'sentiment-analysis-service'
        }
        self.producer.produce('sentiment.analyzed',
            key=event['customer_id'], value=json.dumps(sentiment_event))

        # Auto-escalate on extremely negative sentiment
        if result['label'] == 'NEGATIVE' and result['score'] > 0.95:
            alert_event = {
                'event_type': 'sentiment.alert.negative',
                'ticket_id': event.get('ticket_id'),
                'customer_id': event['customer_id'],
                'tenant_id': event['tenant_id'],
                'severity': 'CRITICAL',
                'sentiment_score': result['score'],
                'message_excerpt': event['message_text'][:200],
                'recommended_action': 'IMMEDIATE_ESCALATION',
                'correlation_id': event['correlation_id']
            }
            self.producer.produce('sentiment.alert.negative',
                key=event['customer_id'], value=json.dumps(alert_event))
        self.producer.flush()

# Kafka Consumer (background thread)
def consume_messages(service: SentimentAnalysisService):
    consumer = Consumer({
        'bootstrap.servers': 'kafka:9092',
        'group.id': 'sentiment-analysis-group',
        'auto.offset.reset': 'latest'
    })
    consumer.subscribe(['chat.message_received', 'support.ticket.created'])
    while True:
        msg = consumer.poll(1.0)
        if msg is None: continue
        event = json.loads(msg.value())
        asyncio.run(service.analyze_message(event))
```

---

**Service 9: Workflow Orchestration Service** (NEW - Event-Driven, Saga Orchestrator)
- **Responsibilities**:
  - Orchestrate complex multi-step business workflows using saga pattern
  - Replace pure choreography with hybrid orchestration for flows with 5+ steps
  - Track workflow state, progress, and compensations
  - Manage step execution, retry, and rollback across services

- **Kafka Topics Consumed**:
  - `workflow.step.completed` → Step completed successfully
  - `workflow.step.failed` → Step failed, trigger compensation

- **Kafka Topics Produced**:
  - `workflow.step.execute` → Command to target service
  - `workflow.completed` → Entire workflow finished successfully
  - `workflow.failed` → Workflow failed, all compensations executed
  - `workflow.compensation.execute` → Compensating action command

- **API Endpoints**:
  - `POST /api/workflows/start` - Start a new workflow
  - `GET /api/workflows` - List active workflows
  - `GET /api/workflows/{id}` - Get workflow status + step details
  - `GET /api/workflows/{id}/history` - Get workflow execution history
  - `POST /api/workflows/{id}/retry` - Retry failed workflow from failed step
  - `POST /api/workflows/{id}/cancel` - Cancel active workflow

- **Database**: PostgreSQL (`workflow_definitions`, `workflow_instances`, `workflow_steps`, `workflow_history`)

- **Workflow Types**:

  1. **Ticket Lifecycle**: CLASSIFY → ROUTE → NOTIFY → SLA_START → SENTIMENT → BILLING
  2. **Escalation**: ESCALATE → NOTIFY_SUPER → UPDATE_SLA → SENTIMENT → AUDIT_LOG
  3. **Report Generation**: VALIDATE_QUERY → EXECUTE_QUERY → GENERATE_PDF → SEND_EMAIL → AUDIT_LOG → BILLING

- **Orchestrator Implementation**:
```java
@Service
public class WorkflowOrchestrator {

  @KafkaListener(topics = "workflow.ticket.start", groupId = "workflow-orchestrator")
  public void startTicketWorkflow(StartWorkflowCommand cmd) {
    WorkflowInstance instance = WorkflowInstance.builder()
        .workflowId(UUID.randomUUID().toString())
        .workflowType("TICKET_LIFECYCLE")
        .tenantId(cmd.getTenantId())
        .correlationId(cmd.getCorrelationId())
        .state(WorkflowState.RUNNING)
        .steps(List.of(
            Step.of("CLASSIFY",   "ai-service",          StepState.PENDING),
            Step.of("ROUTE",      "ticket-service",      StepState.PENDING),
            Step.of("NOTIFY",     "notification-service", StepState.PENDING),
            Step.of("SLA_START",  "sla-monitor-service", StepState.PENDING),
            Step.of("SENTIMENT",  "sentiment-service",    StepState.PENDING),
            Step.of("BILLING",    "billing-service",      StepState.PENDING)
        ))
        .build();
    workflowRepository.save(instance);
    executeNextStep(instance);
  }

  @KafkaListener(topics = "workflow.step.completed")
  public void onStepCompleted(StepCompletedEvent event) {
    WorkflowInstance instance = workflowRepository.findByWorkflowId(event.getWorkflowId());
    instance.markStepCompleted(event.getStepName(), event.getResult());
    workflowRepository.save(instance);

    if (instance.hasMoreSteps()) {
      executeNextStep(instance);
    } else {
      instance.setState(WorkflowState.COMPLETED);
      workflowRepository.save(instance);
      kafkaTemplate.send("workflow.completed", new WorkflowCompletedEvent(instance));
    }
  }

  @KafkaListener(topics = "workflow.step.failed")
  public void onStepFailed(StepFailedEvent event) {
    WorkflowInstance instance = workflowRepository.findByWorkflowId(event.getWorkflowId());
    instance.setState(WorkflowState.COMPENSATING);
    workflowRepository.save(instance);
    // Execute compensations in reverse order
    instance.getCompletedStepsReversed().forEach(step -> {
      kafkaTemplate.send("workflow.compensation.execute",
          CompensationCommand.builder()
              .workflowId(instance.getWorkflowId())
              .stepName(step.getName() + "_COMPENSATE")
              .targetService(step.getTargetService())
              .correlationId(instance.getCorrelationId())
              .build());
    });
  }

  private void executeNextStep(WorkflowInstance instance) {
    Step next = instance.getNextPendingStep();
    next.setState(StepState.EXECUTING);
    workflowRepository.save(instance);
    kafkaTemplate.send("workflow.step.execute",
        StepExecuteCommand.builder()
            .workflowId(instance.getWorkflowId())
            .stepName(next.getName())
            .targetService(next.getTargetService())
            .payload(instance.getContext())
            .correlationId(instance.getCorrelationId())
            .build());
  }
}
```

---

**Service 10: Audit & Compliance Service** (NEW - Event-Driven)
- **Responsibilities**:
  - Immutable audit trail for regulatory compliance (SOC2, GDPR, HIPAA)
  - Universal event sink: consumes ALL Kafka topics
  - Append-only event storage with legal hold capabilities
  - GDPR data export and right-to-erasure tracking

- **Kafka Topics Consumed**: **All topics** (topic pattern `.*`, excluding DLQ/retry topics)

- **API Endpoints** (Read-only, admin/auditor access only):
  - `GET /api/audit/events` - Search audit events (tenant, user, action, time range)
  - `GET /api/audit/user/{userId}/activity` - User activity log
  - `GET /api/audit/compliance/gdpr-report/{tenantId}` - GDPR compliance report
  - `GET /api/audit/compliance/soc2-report/{tenantId}` - SOC2 evidence report
  - `POST /api/audit/legal-hold/{tenantId}` - Place legal hold on tenant data
  - `DELETE /api/audit/gdpr/erase/{userId}` - GDPR right to erasure (pseudonymize)

- **Database**: PostgreSQL (append-only, partitioned by month) + S3 cold storage for events >90 days

- **Schema**:
```sql
CREATE TABLE audit_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_id        VARCHAR(100) NOT NULL,
    topic           VARCHAR(200) NOT NULL,
    partition_num   INT NOT NULL,
    offset_num      BIGINT NOT NULL,
    timestamp       TIMESTAMP NOT NULL,
    tenant_id       VARCHAR(100) NOT NULL,
    user_id         VARCHAR(100),
    action          VARCHAR(200) NOT NULL,
    resource_type   VARCHAR(100) NOT NULL,
    resource_id     VARCHAR(100),
    payload_encrypted BYTEA NOT NULL,       -- AES-256 encrypted
    checksum_sha256 VARCHAR(64) NOT NULL,   -- Tamper detection
    correlation_id  VARCHAR(100),
    source_service  VARCHAR(100),
    created_at      TIMESTAMP DEFAULT NOW()
) PARTITION BY RANGE (timestamp);

CREATE INDEX idx_audit_tenant_time ON audit_events (tenant_id, timestamp);
CREATE INDEX idx_audit_user ON audit_events (user_id, timestamp);
CREATE INDEX idx_audit_correlation ON audit_events (correlation_id);

-- Prevent modifications (append-only)
REVOKE UPDATE, DELETE ON audit_events FROM ALL;
GRANT INSERT, SELECT ON audit_events TO audit_service;
```

- **Implementation**:
```java
@Service
public class AuditEventConsumer {

  @KafkaListener(topicPattern = "^(?!.*\\.(dlq|retry)).*$", groupId = "audit-compliance-group")
  public void auditAllEvents(ConsumerRecord<String, String> record) {
    AuditEvent event = AuditEvent.builder()
        .eventId(extractField(record.value(), "event_id"))
        .topic(record.topic())
        .partitionNum(record.partition())
        .offsetNum(record.offset())
        .timestamp(Instant.ofEpochMilli(record.timestamp()))
        .tenantId(extractField(record.value(), "tenant_id"))
        .userId(extractField(record.value(), "user_id"))
        .action(extractField(record.value(), "event_type"))
        .resourceType(extractResourceType(record.topic()))
        .payloadEncrypted(encryptionService.encrypt(record.value()))
        .checksumSha256(DigestUtils.sha256Hex(record.value()))
        .correlationId(extractField(record.value(), "correlation_id"))
        .build();

    auditRepository.insert(event); // Append-only
  }
}
```

- **Data Retention**: Hot (PostgreSQL, 90d) → Warm (S3 Standard, 1yr) → Cold (S3 Glacier, 7yr)

---

**Service 11: Billing & Usage Metering Service** (NEW - Event-Driven)
- **Responsibilities**:
  - Real-time usage tracking for credit-based billing system
  - Meter every billable operation (query, AI generation, reports)
  - Quota monitoring with proactive warnings and hard limits
  - Monthly invoice generation from usage data

- **Kafka Topics Consumed**:
  - `query.executed` → Meter query credits
  - `ai.feedback_received` → Meter AI generation credits
  - `dashboard.report_generated` → Meter report credits
  - `sentiment.analyzed` → Meter sentiment analysis usage
  - `workflow.completed` → Meter workflow execution

- **Kafka Topics Produced**:
  - `billing.usage.updated` → Real-time usage stats per tenant
  - `billing.quota.warning` → 80% of monthly quota consumed
  - `billing.quota.exceeded` → Hard limit (triggers API Gateway to block requests)

- **API Endpoints**:
  - `GET /api/billing/usage/{tenantId}` - Current usage for billing period
  - `GET /api/billing/invoices/{tenantId}` - Invoice history
  - `GET /api/billing/quota/{tenantId}` - Current quota status
  - `PUT /api/billing/quota/{tenantId}` - Update quota limits
  - `POST /api/billing/credits/purchase` - Purchase additional credits
  - `GET /api/billing/cost-breakdown/{tenantId}` - Detailed cost by operation

- **Database**: PostgreSQL (`usage_records`, `invoices`, `quotas`, `credit_purchases`)

- **Credit Cost Matrix**:

| Operation | Credits | Description |
|-----------|---------|-------------|
| Simple query (<1s) | 0.5 | Basic SELECT queries |
| Complex query (1-5s) | 2 | JOINs, aggregations |
| Heavy query (>5s) | 5 | Multi-table, large datasets |
| AI query generation | 10 | LLM inference cost |
| Sentiment analysis | 1 | Per-message analysis |
| Dashboard refresh | 0.1 | Per-widget refresh |
| Report generation (PDF) | 5 | Full PDF rendering |
| Workflow execution | 3 | Per-workflow overhead |

- **Implementation**:
```java
@Service
public class BillingMeteringService {

  @KafkaListener(topics = "query.executed", groupId = "billing-group")
  public void meterQueryExecution(QueryExecutedEvent event) {
    int credits = calculateQueryCredits(event.getExecutionTimeMs(), event.getRowCount());
    UsageRecord record = UsageRecord.builder()
        .tenantId(event.getTenantId())
        .userId(event.getUserId())
        .operation("QUERY_EXECUTION")
        .credits(credits)
        .timestamp(event.getTimestamp())
        .correlationId(event.getCorrelationId())
        .build();
    usageRepository.save(record);
    checkQuota(event.getTenantId());
  }

  private void checkQuota(String tenantId) {
    TenantQuota quota = quotaRepository.findByTenantId(tenantId);
    long totalUsed = usageRepository.sumCreditsByTenantAndMonth(tenantId, YearMonth.now());
    double usagePercentage = (double) totalUsed / quota.getMonthlyLimit();

    if (usagePercentage >= 1.0) {
      kafkaTemplate.send("billing.quota.exceeded",
          new QuotaExceededEvent(tenantId, totalUsed, quota.getMonthlyLimit()));
    } else if (usagePercentage >= 0.8 && !quota.isWarningNotified()) {
      quota.setWarningNotified(true);
      quotaRepository.save(quota);
      kafkaTemplate.send("billing.quota.warning",
          new QuotaWarningEvent(tenantId, totalUsed, quota.getMonthlyLimit(), usagePercentage));
    }
  }

  @Scheduled(cron = "0 0 0 1 * *") // First day of each month
  public void generateMonthlyInvoices() {
    List<String> tenantIds = tenantRepository.findAllActiveTenantIds();
    YearMonth lastMonth = YearMonth.now().minusMonths(1);
    for (String tenantId : tenantIds) {
      long totalCredits = usageRepository.sumCreditsByTenantAndMonth(tenantId, lastMonth);
      TenantQuota quota = quotaRepository.findByTenantId(tenantId);
      Invoice invoice = Invoice.builder()
          .tenantId(tenantId).billingPeriod(lastMonth.toString())
          .totalCredits(totalCredits)
          .totalAmount(calculateAmount(totalCredits, quota.getTier()))
          .lineItems(usageRepository.getBreakdownByOperation(tenantId, lastMonth))
          .status("GENERATED").build();
      invoiceRepository.save(invoice);
      kafkaTemplate.send("billing.invoice.generated",
          new InvoiceGeneratedEvent(tenantId, invoice.getId()));
    }
  }
}
```

---

**Service 12: CDC & Event Store Service** (NEW - Event-Driven)
- **Responsibilities**:
  - Change Data Capture (CDC) from all service databases using Debezium
  - Long-term event storage beyond Kafka retention period
  - Event replay capability for state reconstruction and debugging
  - Cross-service data synchronization via CDC events

- **Kafka Topics Consumed**: All CDC topics (`cdc.*`)

- **Kafka Topics Produced**:
  - `cdc.tickets.changes` → Ticket table changes
  - `cdc.users.changes` → User table changes
  - `cdc.queries.changes` → Query history changes

- **API Endpoints**:
  - `GET /api/events/store` - Search event store (by aggregate, type, time)
  - `POST /api/events/replay` - Replay events for a specific aggregate
  - `GET /api/events/snapshot/{aggregateId}` - Get current state snapshot
  - `GET /api/cdc/connectors` - List active CDC connectors
  - `POST /api/cdc/connectors` - Create new CDC connector

- **Database**: PostgreSQL (event store) + S3 (long-term archival)

- **Debezium CDC Connector**:
```yaml
apiVersion: kafka.strimzi.io/v1beta2
kind: KafkaConnector
metadata:
  name: ticket-db-cdc-connector
  labels:
    strimzi.io/cluster: kafka-connect
spec:
  class: io.debezium.connector.postgresql.PostgresConnector
  tasksMax: 1
  config:
    database.hostname: ticket-db
    database.port: "5432"
    database.dbname: tickets
    database.server.name: ticket-db
    table.include.list: public.tickets,public.ticket_comments,public.outbox_events
    slot.name: ticket_cdc_slot
    plugin.name: pgoutput
    transforms: outbox
    transforms.outbox.type: io.debezium.transforms.outbox.EventRouter
    transforms.outbox.table.field.event.key: aggregate_id
    transforms.outbox.table.field.event.type: event_type
    transforms.outbox.table.field.event.payload: payload
    transforms.outbox.route.by.field: event_type
```

- **Event Store Schema**:
```sql
CREATE TABLE event_store (
    id              BIGSERIAL PRIMARY KEY,
    aggregate_type  VARCHAR(100) NOT NULL,
    aggregate_id    VARCHAR(100) NOT NULL,
    event_type      VARCHAR(200) NOT NULL,
    event_version   INT NOT NULL DEFAULT 1,
    payload         JSONB NOT NULL,
    metadata        JSONB,
    sequence_number BIGINT NOT NULL,
    timestamp       TIMESTAMP NOT NULL,
    tenant_id       VARCHAR(100) NOT NULL,
    created_at      TIMESTAMP DEFAULT NOW()
);

CREATE UNIQUE INDEX idx_event_store_aggregate_seq
    ON event_store (aggregate_type, aggregate_id, sequence_number);
CREATE INDEX idx_event_store_tenant_time ON event_store (tenant_id, timestamp);

-- Snapshots for fast aggregate reconstruction
CREATE TABLE event_snapshots (
    aggregate_type  VARCHAR(100) NOT NULL,
    aggregate_id    VARCHAR(100) NOT NULL,
    snapshot_data   JSONB NOT NULL,
    last_sequence   BIGINT NOT NULL,
    tenant_id       VARCHAR(100) NOT NULL,
    PRIMARY KEY (aggregate_type, aggregate_id)
);
```

- **Event Replay Implementation**:
```java
@Service
public class EventReplayService {
  public <T> T replayAggregate(String aggregateType, String aggregateId,
      AggregateRebuilder<T> rebuilder) {
    Optional<EventSnapshot> snapshot = snapshotRepository
        .findByAggregateTypeAndId(aggregateType, aggregateId);
    T aggregate;
    long fromSequence;
    if (snapshot.isPresent()) {
      aggregate = rebuilder.fromSnapshot(snapshot.get().getSnapshotData());
      fromSequence = snapshot.get().getLastSequence() + 1;
    } else {
      aggregate = rebuilder.empty();
      fromSequence = 0;
    }
    List<StoredEvent> events = eventStoreRepository
        .findByAggregateFromSequence(aggregateType, aggregateId, fromSequence);
    for (StoredEvent event : events) {
      aggregate = rebuilder.apply(aggregate, event);
    }
    return aggregate;
  }

  public void replayToTopic(String aggregateType, String targetTopic,
      Instant from, Instant to) {
    List<StoredEvent> events = eventStoreRepository
        .findByTypeAndTimestampBetween(aggregateType, from, to);
    for (StoredEvent event : events) {
      kafkaTemplate.send(targetTopic, event.getAggregateId(), event.getPayload());
    }
  }
}
```

---

**Microservices Common Infrastructure**:

- **Configuration Management**: Spring Cloud Config or Consul
- **Logging**: ELK Stack (Elasticsearch, Logstash, Kibana) or CloudWatch
  - All services send logs to centralized logging
  - Search logs by service, tenant, user, operation

- **Monitoring & Metrics**: Prometheus + Grafana
  - Service health checks
  - Response times
  - Error rates
  - Database query performance

- **Distributed Tracing**: Jaeger or Zipkin
  - Trace request flow across microservices
  - Identify bottlenecks

- **Service Mesh** (Optional but Recommended): Istio
  - Traffic management
  - Security policies
  - Circuit breaking
  - Retry logic

---

#### 4.2.5 PYTHON/AI SERVICE LAYER (MLOps)

**Deployed in Kubernetes as Ray Cluster or separate pods**

**Core Responsibilities**:
1. Convert natural language queries to SQL
2. Evaluate query accuracy using RAG
3. Learn from user feedback
4. Provide query suggestions

**Components**:

**1. LLM Integration Service**
- **Purpose**: Bridge to language models
- **APIs Used**:
  - OpenAI (GPT-4, GPT-3.5-turbo)
  - Anthropic Claude
  - Open-source (Llama via HuggingFace)

- **Prompt Engineering**:
  - System prompt: "You are a SQL expert. Convert natural language to SQL."
  - Few-shot examples: Show 3-5 example NL→SQL conversions
  - Context injection: Database schema, business rules, data dictionary

- **Rate Limiting**: Manage API calls to avoid budget overruns

- **Caching**: Cache similar queries to reduce API calls

---

**2. SQL Query Generation Pipeline**

**Flow**:
```
User: "Show me top 10 customers by total orders"
  ↓
[1] Context Retrieval (RAG)
  - Retrieve schema: customers table, orders table, relationships
  - Retrieve sample queries: "SELECT TOP 10 ..."
  - Retrieve business rules: How "total orders" is calculated
  ↓
[2] Prompt Construction
  Build prompt with:
  - System prompt (role definition)
  - Database schema
  - Sample queries (in-context learning)
  - User query
  ↓
[3] LLM Call
  Call OpenAI/Claude API
  ↓
[4] SQL Parsing & Validation
  - Parse SQL syntax
  - Check for injection risks
  - Check for unsafe operations (DELETE, DROP)
  - Check permissions (user can't query financial tables if not allowed)
  ↓
[5] Return SQL & Confidence Score
  - SQL: SELECT ...
  - Confidence: 0.95 (95% confident this is correct)
  ↓
User approves → Execute or Modify
```

---

**3. RAG (Retrieval-Augmented Generation) Engine**

**Purpose**: Provide context to LLM so it generates accurate SQL

**Data Sources** (Vector Store: Chroma, Pinecone, or Weaviate):

a) **Database Schemas** (Tables, columns, types)
   ```
   customers:
     - id (INT, PRIMARY KEY)
     - name (VARCHAR)
     - email (VARCHAR)
     - status (VARCHAR: 'active', 'inactive', 'premium')
     - created_at (TIMESTAMP)

   orders:
     - id (INT, PRIMARY KEY)
     - customer_id (INT, FOREIGN KEY)
     - amount (DECIMAL)
     - created_at (TIMESTAMP)
     - status (VARCHAR: 'pending', 'completed', 'cancelled')

   tickets:
     - id (INT, PRIMARY KEY)
     - customer_id (INT, FOREIGN KEY)
     - subject (VARCHAR)
     - status (VARCHAR: 'open', 'in_progress', 'resolved')
     - created_at (TIMESTAMP)
   ```

b) **Business Context** (Data Dictionary)
   ```
   "status='premium'" → customers are our highest-spend segment
   "orders.amount > 1000" → considered high-value orders
   "tickets.status='open'" → customer issues not yet resolved
   "created_at filter" → queries often need dates in last 30 days
   ```

c) **Sample Queries** (Examples of correct SQL)
   ```
   Query: "Get top 10 customers by revenue"
   SQL: SELECT c.id, c.name, SUM(o.amount) as total_revenue
        FROM customers c
        JOIN orders o ON c.id = o.customer_id
        WHERE o.status = 'completed'
        GROUP BY c.id, c.name
        ORDER BY total_revenue DESC
        LIMIT 10

   Query: "Find customers with open support tickets"
   SQL: SELECT DISTINCT c.id, c.name, COUNT(t.id) as open_tickets
        FROM customers c
        JOIN tickets t ON c.id = t.customer_id
        WHERE t.status = 'open'
        GROUP BY c.id, c.name
   ```

d) **Company-Specific Rules**
   ```
   "SLA Response Time: < 4 hours for premium customers"
   "High Churn Risk: Customers with 5+ unresolved tickets in 30 days"
   "VIP Customers: Total orders > $50,000 in past year"
   ```

**RAG Workflow**:
1. User query arrives: "Show customers with open tickets"
2. Convert query to vector embedding
3. Search vector database for similar queries/schemas
4. Retrieve top 3 matches
5. Include in prompt sent to LLM
6. LLM generates better SQL using retrieved context

---

**4. Query Evaluation & Learning Service**

**Purpose**: Measure if generated SQL is correct, improve model over time

**Evaluation Metrics**:

a) **BLEU Score** (0-100)
   - Compares generated SQL syntax against human-written correct SQL
   - Example:
     - Generated: `SELECT * FROM customers WHERE status='active'`
     - Correct: `SELECT * FROM customers WHERE status = 'active'`
     - BLEU: 95 (very similar, formatting difference)

b) **Execution Success** (Binary)
   - Does the query run without error?
   - Yes/No

c) **Result Accuracy** (Percentage)
   - Do results match expected data?
   - Verified against ground truth (human-validated results)
   - Example: Query should return 127 customers, AI returned 127 ✓

d) **Semantic Similarity** (0-100)
   - Does the query capture the user's intent?
   - "Show me top 10 customers" should GROUP BY and ORDER BY DESC
   - Human reviewer rates: 1-5 (1=wrong intent, 5=perfect)

**Feedback Collection Loop**:
```
[1] AI generates SQL
    ↓
[2] User executes query in dashboard
    ↓
[3] User sees results, can rate: "Correct ✓", "Needs fix 🔧", "Wrong ✗"
    ↓
[4] If "Needs fix" or "Wrong", user corrects the query
    ↓
[5] Correction stored as training data
    ↓
[6] Monthly: Retrain model with accumulated corrections
    ↓
[7] New model deployed via MLOps pipeline
```

**Metrics Dashboard** (For ML Engineers):
```
Query Accuracy by Week:
Week 1: 65.3% | Week 2: 71.8% | Week 3: 78.5% | Week 4: 82.1%

Top Issues:
- Joins (30% of errors): Fix sample queries for common joins
- Date filtering (20%): Add more date range examples
- Aggregations (15%): Clarify GROUP BY rules
```

---

**5. RAG Evaluation Metrics Service**

**Purpose**: Evaluate how good the RAG system is at providing context

**Metrics**:
- **Retrieval Precision**: Of top 5 retrieved contexts, how many are relevant?
- **Ranking Quality**: Are the most relevant contexts ranked first?
- **Coverage**: For new query types, did we have relevant examples?

---

**Python Service APIs** (Called from Java Query Service):

```
POST /api/v1/generate-sql
Input: {
  "user_query": "Show me top 10 customers",
  "database_type": "PostgreSQL",
  "tenant_id": "company_123",
  "user_id": "agent_456"
}
Output: {
  "sql": "SELECT ... FROM customers ...",
  "confidence": 0.95,
  "explanation": "This query groups customers by order count",
  "estimated_rows": 10,
  "execution_time_est": "2s"
}

POST /api/v1/validate-query
Input: {
  "sql": "SELECT * FROM customers",
  "database_type": "PostgreSQL",
  "tenant_id": "company_123"
}
Output: {
  "is_valid": true,
  "is_safe": true,
  "warnings": [],
  "estimated_rows": 1500,
  "estimated_time": "300ms"
}

POST /api/v1/evaluate-query
Input: {
  "generated_sql": "SELECT ...",
  "correct_sql": "SELECT ...",
  "results": { "rows": 10, "fields": 3 }
}
Output: {
  "bleu_score": 92,
  "execution_success": true,
  "result_accuracy": 100,
  "semantic_similarity": 5,
  "overall_score": 0.95
}

POST /api/v1/feedback
Input: {
  "query_id": "q_789",
  "user_feedback": "correct|needs_fix|wrong",
  "corrected_sql": "SELECT ..."
}
Output: {
  "stored": true,
  "feedback_count": 1250
}

GET /api/v1/metrics
Output: {
  "total_queries_generated": 15450,
  "accuracy_rate": 0.82,
  "average_confidence": 0.88,
  "model_version": "v2.1",
  "last_retrain": "2026-02-15"
}
```

---

**Python Technology Stack**:

- **Framework**: FastAPI (async, fast, easy to deploy)
- **LLM Integration**: LangChain or LlamaIndex
- **Vector Database**: Chroma (local) or Pinecone (cloud)
- **RAG Library**: LangChain or LlamaIndex
- **ML Metrics**: scikit-learn (BLEU, similarity scores)
- **Async Tasks**: Celery + Redis (for background training jobs)
- **Monitoring**: Prometheus + custom metrics
- **Deployment**: Docker + Kubernetes + Ray Cluster

**Directory Structure**:
```
ai-service/
├── src/
│   ├── services/
│   │   ├── llm_service.py (OpenAI/Claude integration)
│   │   ├── query_generation.py (NL → SQL)
│   │   ├── rag_engine.py (Retrieval-Augmented Generation)
│   │   └── evaluation_service.py (Query accuracy metrics)
│   ├── models/
│   │   ├── prompt_templates.py
│   │   └── ml_models.py
│   ├── data/
│   │   ├── vector_store.py
│   │   └── feedback_store.py
│   ├── api/
│   │   ├── generate.py (FastAPI endpoints)
│   │   ├── validate.py
│   │   ├── evaluate.py
│   │   └── metrics.py
│   └── utils/
│       ├── sql_parser.py
│       └── safety_checks.py
├── requirements.txt
├── Dockerfile
├── mlflow.yml (MLOps tracking)
└── ray_cluster.yaml (Ray cluster config)
```

---

#### 4.2.6 KAFKA MESSAGING LAYER

**Purpose**: Asynchronous communication, real-time notifications, event sourcing

**Message Broker**: Kafka (3-5 broker cluster in Kubernetes)

**Topics** (Event Streams):

| Topic | Producer | Consumer | Purpose |
|-------|----------|----------|---------|
| `support.ticket.created` | Ticket Service | Chatbot, Notification, Analytics, SLA Monitor, Sentiment, Workflow, Audit | New ticket created |
| `support.ticket.assigned` | Ticket Service | Notification, Chatbot, SLA Monitor | Ticket assigned to agent |
| `support.ticket.status_changed` | Ticket Service | Notification, Dashboard, SLA Monitor, Audit | Status: open→in_progress→resolved |
| `support.ticket.escalated` | Ticket Service | Notification (urgent), Supervisor dashboards, SLA Monitor, Audit | Ticket escalated to supervisor |
| `chat.message_received` | Chatbot Service | Ticket Service, Notification, Sentiment Analysis | New chat message from customer |
| `chat.escalated` | Chatbot Service | Ticket Service (create ticket), Notification | Chat escalated to human |
| `query.executed` | Query Service | Analytics, Metrics, Audit, Billing | SQL query executed with results |
| `query.failed` | Query Service | Error tracking, Metrics, Audit | SQL query failed |
| `dashboard.report_scheduled` | Dashboard Service | Scheduler, Notification | Report scheduled for generation |
| `dashboard.report_generated` | Dashboard Service (async job) | Email Service, Notification, Billing | Report ready to send |
| `ai.model_trained` | Python AI Service | Version control, Metrics, Audit | New AI model trained |
| `ai.feedback_received` | Query Service | Python AI Service, Billing | User feedback on generated query |
| `sla.warning` | SLA Monitor Service | Notification, Dashboard | 80% of SLA time elapsed (proactive) |
| `sla.breached` | SLA Monitor Service | Notification, Workflow, Dashboard, Audit | SLA exceeded |
| `sla.metrics.updated` | SLA Monitor Service | Dashboard, Analytics | Real-time SLA compliance stats |
| `sentiment.analyzed` | Sentiment Analysis Service | Dashboard, Analytics, Billing | Per-message sentiment score |
| `sentiment.alert.negative` | Sentiment Analysis Service | Workflow, Notification, Audit | Auto-escalation for severe negativity |
| `sentiment.trend.updated` | Sentiment Analysis Service | Dashboard | Aggregated sentiment trends |
| `workflow.step.execute` | Workflow Orchestrator | Target services | Saga step command |
| `workflow.step.completed` | Target services | Workflow Orchestrator | Step completed |
| `workflow.step.failed` | Target services | Workflow Orchestrator | Step failed |
| `workflow.completed` | Workflow Orchestrator | Audit, Dashboard, Billing | Workflow finished successfully |
| `workflow.failed` | Workflow Orchestrator | Audit, Notification | Workflow failed with compensations |
| `workflow.compensation.execute` | Workflow Orchestrator | Target services | Compensating action command |
| `audit.event.stored` | Audit Service | Monitoring | Confirms audit persistence |
| `billing.usage.updated` | Billing Service | Dashboard | Real-time usage stats per tenant |
| `billing.quota.warning` | Billing Service | Notification | 80% quota consumed alert |
| `billing.quota.exceeded` | Billing Service | API Gateway (block requests), Notification | Hard limit reached |
| `billing.invoice.generated` | Billing Service | Notification, Email Service | Monthly invoice ready |
| `cdc.tickets.changes` | Debezium (CDC Service) | Event Store, Analytics | Ticket table DB changes |
| `cdc.users.changes` | Debezium (CDC Service) | Event Store | User table DB changes |
| `cdc.queries.changes` | Debezium (CDC Service) | Event Store, Analytics | Query history DB changes |

**Kafka Consumer Groups**:

- `notification-service-group`: Consumes all events, routes to users
- `analytics-group`: Consumes all events for analytics/dashboards
- `audit-compliance-group`: Consumes ALL events for immutable audit trail (Service 10)
- `ai-training-group`: Consumes feedback events for model retraining
- `sla-monitor-group`: Consumes ticket events for SLA tracking (Service 7)
- `sentiment-analysis-group`: Consumes chat/ticket events for NLP analysis (Service 8)
- `workflow-orchestrator-group`: Consumes workflow step events (Service 9)
- `billing-group`: Consumes billable operation events (Service 11)
- `dlq-monitor-group`: Consumes all DLQ topics for alerting
- `event-store-group`: Consumes CDC events for long-term storage (Service 12)

**Example Event** (JSON):
```json
{
  "event_id": "evt-a1b2c3d4",
  "event_type": "support.ticket.escalated",
  "event_version": 1,
  "timestamp": "2026-02-24T14:30:00Z",
  "tenant_id": "company_123",
  "correlation_id": "corr-xyz-789",
  "causation_id": "evt-prev-456",
  "idempotency_key": "idem-e5f6g7h8",
  "source_service": "ticket-service",
  "ticket_id": "t_456",
  "escalated_to": "supervisor_789",
  "reason": "SLA_BREACH",
  "escalation_level": 2,
  "metadata": {
    "customer_name": "John Doe",
    "customer_id": "c_111",
    "issue_category": "billing",
    "time_in_queue": 3600
  }
}
```

---

#### 4.2.7 DATABASES LAYER

**Multi-Database Support**:

**Customer's Databases** (Query targets):
- PostgreSQL
- MySQL
- MongoDB
- (Extensible to: SQL Server, Snowflake, BigQuery, etc.)

**Platform Databases**:

a) **PostgreSQL Cluster** (Primary platform data)
   - Tenant data (multi-tenancy with Row-Level Security)
   - User accounts & permissions
   - Saved queries & dashboards
   - Audit logs
   - Settings & configurations

   Tables:
   ```
   tenants (id, name, subscription_tier, created_at)
   users (id, tenant_id, name, email, role, permissions, created_at)
   tickets (id, tenant_id, customer_id, subject, status, assigned_to, created_at)
   ticket_comments (id, ticket_id, author, message, is_internal, created_at)
   dashboards (id, tenant_id, user_id, name, config_json, created_at, updated_at)
   saved_queries (id, tenant_id, user_id, query_name, sql, database_type, created_at)
   query_history (id, tenant_id, user_id, sql, database_type, execution_time, row_count, created_at)
   audit_logs (id, tenant_id, user_id, action, resource_type, resource_id, changes, timestamp)
   ```

b) **MongoDB** (Alternative for semi-structured data)
   - Chat conversation history
   - Customer feedback/surveys
   - Flexible schema for future expansion

c) **Vector Database** (Chroma / Pinecone)
   - Embeddings for RAG
   - Database schema vectors
   - Sample query vectors
   - Business context vectors
   - Retrieval for few-shot learning

d) **Redis** (Cache & Session)
   - Cache frequently executed queries
   - Cache generated SQLs (same user question = same SQL)
   - Session storage
   - Rate limiting counters
   - Real-time data for dashboards

e) **Time-Series Database** (InfluxDB or Prometheus)
   - Service metrics (response time, error rates)
   - Query execution times
   - AI model accuracy over time
   - Platform health metrics

---

### 4.3 DEPLOYMENT ARCHITECTURE

#### 4.3.1 CONTAINERIZATION (Docker)

Each service has its own Dockerfile:

```dockerfile
# Example: Java Microservice
FROM openjdk:17-slim
WORKDIR /app
COPY target/*.jar app.jar
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]

# Example: Python AI Service
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY src/ .
EXPOSE 5000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "5000"]
```

**Container Registry**: Docker Hub, AWS ECR, or private registry

---

#### 4.3.2 KUBERNETES ORCHESTRATION

**Cluster Setup**:
- **Cloud Provider**: AWS EKS, Google GKE, or Azure AKS
- **Node Groups**:
  - Java services: 3-5 nodes (2vCPU, 4GB RAM each)
  - Python services: 2-3 GPU nodes (8vCPU, 16GB RAM, 1x GPU for LLM inference)
  - Data services: 2-3 nodes (4vCPU, 8GB RAM)
- **Total**: 7-11 nodes depending on load

**Kubernetes Manifests**:

```yaml
# deployment-app-gateway.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-gateway
  namespace: production
spec:
  replicas: 3  # High availability
  selector:
    matchLabels:
      app: api-gateway
  template:
    metadata:
      labels:
        app: api-gateway
    spec:
      containers:
      - name: gateway
        image: myregistry.azurecr.io/api-gateway:latest
        ports:
        - containerPort: 8080
        resources:
          requests:
            cpu: "500m"
            memory: "512Mi"
          limits:
            cpu: "1000m"
            memory: "1Gi"
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: api-gateway-service
  namespace: production
spec:
  type: LoadBalancer
  selector:
    app: api-gateway
  ports:
  - protocol: TCP
    port: 80
    targetPort: 8080
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-gateway-hpa
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-gateway
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

**Other Services** (Similar manifests for each microservice):
- ticket-service (3 replicas)
- chatbot-service (2 replicas)
- query-service (3 replicas)
- dashboard-service (2 replicas)
- user-service (1 replica, stateless)
- notification-service (2 replicas)
- ai-service (Python, 1-2 GPU pods, Ray cluster)
- kafka-broker (3-5 replicas)
- postgresql (StatefulSet with persistent volume)
- redis (Deployment with persistent volume)

**Namespaces**:
```
production/     - Main environment
staging/        - Staging environment
monitoring/     - Prometheus, Grafana, ELK
ingress/        - Ingress controller
```

---

#### 4.3.3 MLOps FOR AI SERVICE DEPLOYMENT

**Tools & Platform**: MLflow, Kubernetes, GitHub Actions

**ML Workflow**:

```
┌─────────────────────────────────────────────────────────┐
│              Model Training Pipeline                    │
├─────────────────────────────────────────────────────────┤
│                                                         │
│ [1] Data Preparation                                   │
│     - Collect feedback from production                 │
│     - Format: {NL query, SQL query, user_feedback}    │
│     - Split: Train (80%), Validation (10%), Test (10%)│
│                                                         │
│ [2] Model Fine-tuning (if using open-source LLM)      │
│     - Base model: Llama-2 or Mistral                  │
│     - Fine-tune on company-specific queries           │
│     - Evaluate on validation set                       │
│     - Track with MLflow                               │
│                                                         │
│ [3] RAG Optimization                                   │
│     - Update vector store with new examples           │
│     - Re-embed sample queries                         │
│     - Test retrieval quality                          │
│                                                         │
│ [4] Evaluation                                         │
│     - BLEU score vs test set                          │
│     - Semantic similarity                             │
│     - Execution success rate                          │
│     - Results accuracy                                │
│                                                         │
│ [5] Model Registry                                     │
│     - Save model to MLflow Model Registry             │
│     - Version: v1.0, v1.1, v2.0, etc.                │
│     - Compare: Current production vs new model        │
│     - Approve for deployment                          │
│                                                         │
│ [6] Deployment                                         │
│     - Build Docker image with new model               │
│     - Push to registry                                │
│     - Update Kubernetes deployment                    │
│     - Gradual rollout (canary): 10% traffic → 100%    │
│     - Monitor performance                             │
│     - Rollback if accuracy drops                       │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**MLflow Components**:
- **Tracking**: Log experiments, parameters, metrics
- **Model Registry**: Store and manage model versions
- **Projects**: Reproducible ML code
- **Models**: Model packaging and serving

**Kube Deployment for AI**:
```yaml
# ai-service-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ai-service
  namespace: production
spec:
  replicas: 2
  selector:
    matchLabels:
      app: ai-service
  template:
    metadata:
      labels:
        app: ai-service
    spec:
      containers:
      - name: ai
        image: myregistry.azurecr.io/ai-service:v2.0
        ports:
        - containerPort: 5000
        resources:
          requests:
            cpu: "2000m"
            memory: "4Gi"
            nvidia.com/gpu: "1"  # GPU for LLM inference
          limits:
            cpu: "4000m"
            memory: "8Gi"
            nvidia.com/gpu: "1"
        env:
        - name: LLM_MODEL
          value: "gpt-4"  # or "llama-2"
        - name: VECTOR_DB_HOST
          value: "vector-db-service"
        volumeMounts:
        - name: model-volume
          mountPath: /models
      volumes:
      - name: model-volume
        emptyDir: {}  # or PVC for persistent model storage
---
apiVersion: v1
kind: Service
metadata:
  name: ai-service
  namespace: production
spec:
  selector:
    app: ai-service
  ports:
  - port: 5000
    targetPort: 5000
```

---

#### 4.3.4 CI/CD PIPELINE

**Platform**: GitHub Actions (or GitLab CI, Jenkins)

**Workflow Triggers**:
- Push to `main` → Deploy to production
- Push to `develop` → Deploy to staging
- PR creation → Run tests only

**Pipeline Stages**:

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  # Stage 1: Code Quality & Tests
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2

      - name: Run unit tests (Java)
        run: mvn test

      - name: Run unit tests (Python)
        run: pytest src/ --cov

      - name: Run integration tests
        run: docker-compose up -d && pytest tests/integration/

      - name: Code quality (SonarQube)
        run: sonar-scanner

      - name: Security scan (OWASP)
        run: snyk test

  # Stage 2: Build Docker Images
  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2

      - name: Build Java services
        run: |
          docker build -t myregistry/api-gateway:${{ github.sha }} ./backend/api-gateway
          docker build -t myregistry/ticket-service:${{ github.sha }} ./backend/ticket-service
          # ... build other services

      - name: Build Python AI service
        run: docker build -t myregistry/ai-service:${{ github.sha }} ./ai-service

      - name: Build React frontend
        run: |
          cd frontend
          npm install
          npm run build
          docker build -t myregistry/frontend:${{ github.sha }} .

      - name: Push to registry
        run: |
          echo ${{ secrets.REGISTRY_PASSWORD }} | docker login -u ${{ secrets.REGISTRY_USERNAME }} --password-stdin
          docker push myregistry/api-gateway:${{ github.sha }}
          docker push myregistry/ai-service:${{ github.sha }}
          docker push myregistry/frontend:${{ github.sha }}

  # Stage 3: Deploy to Staging
  deploy-staging:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/develop'
    steps:
      - name: Deploy to Kubernetes (Staging)
        run: |
          kubectl set image deployment/api-gateway \
            api-gateway=myregistry/api-gateway:${{ github.sha }} \
            -n staging
          kubectl set image deployment/ai-service \
            ai=myregistry/ai-service:${{ github.sha }} \
            -n staging
          kubectl set image deployment/frontend \
            frontend=myregistry/frontend:${{ github.sha }} \
            -n staging
          kubectl rollout status deployment/api-gateway -n staging

      - name: Run smoke tests
        run: |
          kubectl exec -n staging deployment/api-gateway -- \
            curl http://localhost:8080/health

  # Stage 4: Deploy to Production (Canary)
  deploy-production:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Canary deployment (10% traffic)
        run: |
          kubectl patch service api-gateway -p \
            '{"spec":{"selector":{"version":"v1-canary"}}}'
          kubectl set image deployment/api-gateway-canary \
            api-gateway=myregistry/api-gateway:${{ github.sha }} \
            -n production

      - name: Monitor canary (5 min)
        run: sleep 300

      - name: Check canary metrics (error rate < 1%)
        run: |
          ERROR_RATE=$(promtool query instant \
            'rate(http_requests_total{status=~"5.."}[5m])' \
            --server http://prometheus:9090)
          if (( ERROR_RATE > 0.01 )); then
            echo "Error rate too high, rolling back"
            exit 1
          fi

      - name: Full production deployment
        run: |
          kubectl set image deployment/api-gateway \
            api-gateway=myregistry/api-gateway:${{ github.sha }} \
            -n production
          kubectl rollout status deployment/api-gateway -n production

      - name: Post-deployment tests
        run: pytest tests/smoke/ -k production

  # Stage 5: AI Model Evaluation & Deployment
  ai-model-eval:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Pull feedback data from production
        run: |
          python scripts/fetch_feedback.py \
            --output data/feedback.jsonl

      - name: Train new model
        run: |
          python src/train.py \
            --data data/feedback.jsonl \
            --output models/v2.0

      - name: Evaluate model
        run: |
          python src/evaluate.py \
            --model models/v2.0 \
            --test-data data/test.jsonl

      - name: Compare with production model
        run: |
          ACCURACY_NEW=$(grep "accuracy" eval_report.json | jq .value)
          ACCURACY_PROD=$(mlflow models predict --model-uri models:/ai-model/production)
          if (( ACCURACY_NEW > ACCURACY_PROD )); then
            echo "New model is better, registering"
            mlflow register-model models/v2.0 ai-model
            mlflow transition-model-version-stage \
              --name ai-model --version 2 --stage "Production"
          else
            echo "Production model still better, skipping update"
          fi
```

**Key CI/CD Practices**:
- All code changes require Pull Request review
- Tests must pass before merge
- Code coverage minimum: 80%
- Security scanning on every push
- Automated deployment to staging on `develop`
- Manual approval for production deployment
- Canary deployments minimize production risk
- Automatic rollback if metrics degrade

---

### 4.4 DATA FLOW & INTEGRATION

#### 4.4.1 FLOW: User Creates SQL Query via Chat

```
[1] Customer in chat: "Show me my recent orders"
    ↓
[2] Frontend → Java API Gateway → Chatbot Service
    Intent: EXTRACT_DATA
    Confidence: 0.98
    ↓
[3] Chatbot Service → Query Service
    "Convert to SQL: Show me my recent orders"
    ↓
[4] Query Service → Python AI Service APIs
    POST /generate-sql
    { user_query: "...", database_type: "PostgreSQL", ... }
    ↓
[5] Python AI Service:
    - RAG: Retrieve customer orders table schema
    - Prompt: "User is asking for recent orders..."
    - LLM Call: Generate SQL
    - Returns:
      {
        "sql": "SELECT * FROM orders WHERE customer_id=? AND created_at > NOW()-30 DAYS ORDER BY created_at DESC",
        "confidence": 0.94
      }
    ↓
[6] Query Service validates SQL:
    - Check: No injection risks ✓
    - Check: Customer can access orders table ✓
    - Check: Query isn't too expensive ✓
    ↓
[7] Query Service executes against customer database
    Results: 15 rows (orders)
    ↓
[8] Format results as JSON
    ↓
[9] Send back to Chatbot Service
    ↓
[10] Chatbot presents results:
     "You have 15 orders. Here are your most recent:"
     [Table with order dates, amounts, statuses]
    ↓
[11] Frontend displays in chat window
    ↓
[12] User sees natural response with data
```

**Kafka Events Fired**:
- `query.executed` → Notification service (logs "Agent viewed customer orders")
- `query.executed` → Analytics (for metrics dashboard)
- `chat.message_received` → Audit log

---

#### 4.4.2 FLOW: Support Agent Creates Dashboard from Query

```
[1] Agent in SQL Query Generator types:
    "Show me top 10 customers by total spent in 2025"
    ↓
[2] Frontend → Query Service
    POST /queries/execute
    ↓
[3] Query Service → Python AI Service
    Generates SQL, validates, executes
    ↓
[4] Results returned: 10 customers with totals
    ↓
[5] Agent clicks "Create Dashboard from This"
    ↓
[6] Frontend opens Dashboard Builder
    - Query auto-selected
    - Suggests visualization: Table + Bar chart
    ↓
[7] Agent customizes:
    - Changes: Bar chart with customer names on X-axis, amounts on Y-axis
    - Adds filter: Only show customers with spend > $10,000
    - Clicks "Save Dashboard"
    ↓
[8] Frontend → Dashboard Service
    POST /dashboards
    {
      "name": "Top Customers 2025",
      "query_id": "q_999",
      "widgets": [
        {
          "type": "bar_chart",
          "title": "Top 10 Customers",
          "data_field_x": "customer_name",
          "data_field_y": "total_spent",
          "filters": [{"field": "total_spent", "op": ">", "value": 10000}]
        }
      ],
      "refresh_interval": "5m"
    }
    ↓
[9] Dashboard Service stores config to database
    ↓
[10] Returns dashboard URL
    ↓
[11] Agent shares URL with team
    ↓
[12] Other agents open dashboard:
     - Query auto-refreshes every 5 minutes
     - WebSocket keeps data in sync
     - They see real-time top customers
```

**Kafka Events**:
- `dashboard.created`
- `query.executed` (on each refresh)

---

#### 4.4.3 FLOW: Ticket Escalation with Real-Time Notification

```
[1] Support agent notes remain open for >4 hours (SLA breached)
    ↓
[2] Notification Service (Kafka consumer) detects escalation trigger
    Topic: support.ticket.status_changed
    ↓
[3] Publishes new event:
    support.ticket.escalated
    {
      "ticket_id": "t_123",
      "escalation_level": 1,
      "reason": "SLA_BREACH",
      "escalated_to_user": "supervisor_456"
    }
    ↓
[4] Notification Service consumes & routes:
    - WebSocket → Supervisor's browser (in-app notification)
    - Slack → Supervisor's Slack channel
    - Email → Supervisor's email
    ↓
[5] Supervisor sees:
    Via in-app notification:
      🚨 "Ticket #ABC from John Doe - Escalated (SLA Breach)"
      [View] [Snooze] [Resolve]

    Via Slack:
      ⚠️ Escalation Alert
      Ticket: Support Issue
      Customer: John Doe
      Time in queue: 4.5 hours
      [View in Queue]
    ↓
[6] Supervisor clicks "View" → sees ticket details
    Can reassign, add priority, add note
    ↓
[7] Escalation dashboard (real-time):
    - Shows all escalations in last 24h
    - Avg escalation resolution time
    - Most common escalation reasons
```

---

### 4.5 SCALABILITY & MONITORING

#### 4.5.1 Horizontal Scaling

**Auto-scaling based on metrics**:
- API Gateway: Scale if CPU > 70% or P95 response time > 500ms
- Query Service: Scale if queue length > 10 queries
- AI Service: Scale if inference queue > 5
- Chatbot: Scale if message queue grows

**Example HPA (Horizontal Pod Autoscaler)**:
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: ticket-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: ticket-service
  minReplicas: 2
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Pods
    pods:
      metric:
        name: kafka_queue_depth
      target:
        type: AverageValue
        averageValue: "50"  # Scale when queue avg > 50 messages
```

#### 4.5.2 Monitoring & Observability

**Metrics** (Prometheus + Grafana):
- Request latency (p50, p95, p99)
- Error rates (4xx, 5xx)
- Query execution times
- AI model accuracy
- Database connection pool usage
- Kafka lag per consumer group
- Kubernetes node resource usage
- Pod restart counts

**Logging** (ELK Stack):
- Centralized logging from all services
- Structured logs (JSON format)
- Search by: service, tenant, user, operation
- Alerts on error patterns

**Tracing** (Jaeger):
- Distributed tracing of requests across services
- Identify slow microservices
- Understand request flow

**Example Grafana Dashboards**:
1. **System Health**: CPU, memory, disk, network per service
2. **Business Metrics**: Queries generated, dashboards created, tickets resolved
3. **API Performance**: Request latency, error rates, throughput
4. **AI Service**: Model accuracy, inference latency, feedback count
5. **Real-time Operations**: Active users, ongoing queries, Kafka lag

---

## PART 5: SECURITY ARCHITECTURE

### 5.1 Authentication & Authorization

**Authentication Flow**:
```
User login → OAuth2/SAML provider → JWT token → Stored in secure cookie
Each API request includes JWT → Gateway validates → Passes to microservices
```

**Authorization** (Role-based):
- Admin: Full access
- Manager: Can view all tickets, create dashboards
- Agent: Can only see assigned tickets
- Analyst: Can see all data, create queries & dashboards (no analytics platform admin)

**Row-Level Security** (Database level):
- PostgreSQL policies: User only sees rows tagged with their tenant_id
- MongoDB: Query always includes `{tenant_id: current_tenant}`

### 5.2 Data Security

**Encryption at Rest**:
- Database: Column-level encryption for sensitive fields (passwords, API keys)
- Disk: AWS EBS encryption, GCP persistent disk encryption

**Encryption in Transit**:
- TLS 1.3 for all API calls
- Internal service-to-service: mTLS (mutual TLS)

**Secrets Management**:
- API keys, database passwords in HashiCorp Vault (not in code or env)
- Kubernetes Secrets for pod environment variables
- Separate secrets per environment (dev, staging, prod)

### 5.3 SQL Injection Prevention

**Input validation** (Java Query Service):
- Parse SQL syntax tree
- Whitelist allowed tables/columns per user
- Block: DROP, DELETE, INSERT, UPDATE, ALTER
- Parameterized queries (prepared statements)

**Example**:
```
User input: "Show me customers where id = 1 OR 1=1"
Danger: Could return all customers
Prevention: Parsed as literal string, not SQL condition
Safe SQL: SELECT * FROM customers WHERE id = '1 OR 1=1'
Result: No rows (id literally equals "1 OR 1=1", which doesn't exist)
```

---

## PART 6: PROJECT STRUCTURE (Directory Layout)

```
automated-customer-support-ai/
│
├── frontend/                           # React/Vite application
│   ├── src/
│   │   ├── components/
│   │   │   ├── SupportDashboard/
│   │   │   ├── ChatbotInterface/
│   │   │   ├── QueryGenerator/
│   │   │   ├── DashboardBuilder/
│   │   │   └── Shared/
│   │   ├── services/ (API client)
│   │   ├── store/ (Redux/Zustand)
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   ├── vite.config.js
│   └── Dockerfile
│
├── backend/                            # Java microservices
│   ├── api-gateway/                   # Spring Cloud Gateway
│   │   ├── src/main/java/
│   │   ├── pom.xml
│   │   └── Dockerfile
│   ├── ticket-service/
│   │   ├── src/main/java/
│   │   ├── pom.xml
│   │   └── Dockerfile
│   ├── chatbot-service/
│   │   ├── src/main/java/
│   │   ├── pom.xml
│   │   └── Dockerfile
│   ├── query-service/
│   │   ├── src/main/java/
│   │   ├── pom.xml
│   │   └── Dockerfile
│   ├── dashboard-service/
│   │   ├── src/main/java/
│   │   ├── pom.xml
│   │   └── Dockerfile
│   ├── user-service/
│   │   ├── src/main/java/
│   │   ├── pom.xml
│   │   └── Dockerfile
│   ├── notification-service/
│   │   ├── src/main/java/
│   │   ├── pom.xml
│   │   └── Dockerfile
│   └── shared/                        # Shared libraries
│       └── pom.xml
│
├── ai-service/                         # Python/LLM service
│   ├── src/
│   │   ├── services/
│   │   │   ├── llm_service.py
│   │   │   ├── query_generation.py
│   │   │   ├── rag_engine.py
│   │   │   ├── evaluation_service.py
│   │   │   └── feedback_store.py
│   │   ├── models/
│   │   │   ├── prompt_templates.py
│   │   │   └── ml_models.py
│   │   ├── api/
│   │   │   ├── generate.py
│   │   │   ├── validate.py
│   │   │   ├── evaluate.py
│   │   │   └── metrics.py
│   │   ├── data/
│   │   │   └── vector_store.py
│   │   ├── utils/
│   │   │   ├── sql_parser.py
│   │   │   ├── safety_checks.py
│   │   │   └── logger.py
│   │   └── main.py (FastAPI app)
│   ├── tests/
│   │   ├── test_query_generation.py
│   │   ├── test_rag_engine.py
│   │   └── test_evaluation.py
│   ├── data/
│   │   ├── schemas/          # Database schema examples
│   │   └── sample_queries/   # Few-shot learning examples
│   ├── models/               # Saved ML models
│   ├── requirements.txt
│   ├── Dockerfile
│   ├── mlflow.yml
│   ├── ray_cluster.yaml
│   └── train.py              # Model training script
│
├── infrastructure/
│   ├── kubernetes/
│   │   ├── base/
│   │   │   ├── api-gateway.yaml
│   │   │   ├── ticket-service.yaml
│   │   │   ├── chatbot-service.yaml
│   │   │   ├── query-service.yaml
│   │   │   ├── dashboard-service.yaml
│   │   │   ├── user-service.yaml
│   │   │   ├── notification-service.yaml
│   │   │   ├── sla-monitor-service.yaml
│   │   │   ├── sentiment-analysis-service.yaml
│   │   │   ├── workflow-orchestration-service.yaml
│   │   │   ├── audit-compliance-service.yaml
│   │   │   ├── billing-metering-service.yaml
│   │   │   ├── cdc-event-store-service.yaml
│   │   │   ├── ai-service.yaml
│   │   │   ├── kafka.yaml
│   │   │   ├── schema-registry.yaml
│   │   │   ├── kafka-connect.yaml
│   │   │   ├── postgresql.yaml
│   │   │   ├── redis.yaml
│   │   │   ├── influxdb.yaml
│   │   │   └── prometheus.yaml
│   │   ├── overlays/
│   │   │   ├── development/
│   │   │   ├── staging/
│   │   │   └── production/
│   │   └── kustomization.yaml
│   ├── docker-compose.yml    # Local development
│   ├── terraform/            # Infrastructure as Code (AWS/GCP)
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── eks.tf            # Kubernetes cluster
│   │   └── rds.tf            # Databases
│   └── monitoring/
│       ├── prometheus.yml
│       ├── grafana-dashboards/
│       └── alerts.yml
│
├── ci-cd/
│   ├── .github/
│   │   ├── workflows/
│   │   │   ├── ci-java.yml
│   │   │   ├── ci-python.yml
│   │   │   ├── ci-frontend.yml
│   │   │   ├── deploy-staging.yml
│   │   │   ├── deploy-production.yml
│   │   │   └── deploy-ai-model.yml
│   │   └── CODEOWNERS
│   └── scripts/
│       ├── build.sh
│       ├── test.sh
│       ├── deploy.sh
│       └── rollback.sh
│
├── docs/
│   ├── README.md
│   ├── ARCHITECTURE.md        # This document
│   ├── API_DOCUMENTATION.md
│   ├── DEPLOYMENT_GUIDE.md
│   └── USER_GUIDE.md
│
├── tests/
│   ├── integration/
│   │   ├── test_chat_to_query.py
│   │   ├── test_dashboard_creation.py
│   │   └── test_escalation_flow.py
│   ├── e2e/
│   │   ├── test_support_workflow.py
│   │   └── test_query_generation.py
│   └── performance/
│       └── load_test.py       # k6 or JMeter scripts
│
└── scripts/
    ├── setup-dev-env.sh       # Setup local development
    ├── setup-k8s-cluster.sh   # Setup Kubernetes
    ├── seed-sample-data.sql   # Sample database data
    └── monitor-production.sh  # Production monitoring
```

---

## PART 7: TECHNOLOGY DECISIONS & ALTERNATIVES

### Frontend
- **Chosen: React + Vite + Redux + Recharts**
- Alternative: Vue.js (simpler learning curve, harder to scale)
- Alternative: Angular (enterprise but heavier)
- Decision: React has larger ecosystem, more support for BI dashboards

### Backend
- **Chosen: Java Spring Boot microservices**
- Alternative: Node.js (faster dev but slower at scale with heavy compute)
- Alternative: Go (great performance but smaller ecosystem)
- Decision: Java has mature ecosystems, excellent Spring Cloud for microservices

### AI/LLM
- **Chosen: FastAPI + LangChain + OpenAI API with local RAG fallback**
- Alternative: Pure LlamaIndex (more focused for RAG)
- Alternative: Hugging Face Transformers (full control but ops complexity)
- Decision: FastAPI for speed, LangChain for flexibility

### Databases
- **Chosen: PostgreSQL primary + MongoDB for flexible data**
- Alternative: CockroachDB (distributed but more ops)
- Alternative: Pure MongoDB (no ACID, complex aggregations)
- Decision: PostgreSQL for critical data, MongoDB for logs/chats

### Kubernetes
- **Chosen: Managed K8s (AWS EKS or Google GKE)**
- Alternative: Self-managed (full control but high ops burden)
- Alternative: Docker Swarm (simpler but less feature-rich)
- Decision: Managed reduces operational burden, auto-scaling, auto-backups

### CI/CD
- **Chosen: GitHub Actions**
- Alternative: GitLab CI (tightly integrated with repo)
- Alternative: Jenkins (more control but self-hosted overhead)
- Decision: GitHub Actions free for public, good for private

---

## PART 8: SUCCESS METRICS & KPIs

### Business Metrics
- **Support Team Efficiency**: Response time < 2 hours (target)
- **Ticket Resolution**: 85% resolved same day
- **Customer Satisfaction** (CSAT): > 4.5 / 5.0
- **Query Generation Accuracy**: > 85% (AI generates correct SQL)
- **Dashboard Adoption**: 70% of support team uses dashboards
- **Time to Insight**: < 2 minutes (query → dashboard → decision)

### Technical Metrics
- **System Uptime**: 99.9%
- **API Response Time**: p95 < 500ms
- **Query Execution**: < 5 seconds for 95% of queries
- **AI Query Accuracy**: 85%+ (measured by BLEU score & user feedback)
- **Kafka Lag**: < 1 minute for all consumer groups
- **Database Query Performance**: 99% queries < 10 seconds

### Data Quality Metrics
- **Query Feedback**: >= 50% of generated queries labeled by users (ground truth)
- **Schema Coverage**: 100% of customer databases documented
- **Model Accuracy Trend**: Improving by > 2% monthly

### Event-Driven Metrics (New)
- **SLA Compliance Rate**: >95% of tickets resolved within SLA
- **Sentiment Accuracy**: >85% (NLP model accuracy on labeled data)
- **Workflow Success Rate**: >99% of workflows complete without compensation
- **Audit Event Capture**: 100% of events captured (no gaps)
- **Billing Accuracy**: <0.1% discrepancy between metered and actual usage
- **CDC Lag**: <5 seconds from DB write to event store capture
- **DLQ Rate**: <0.1% of events routed to DLQ
- **Schema Compatibility**: 100% backward-compatible schema changes

---

## PART 9: IMPLEMENTATION ROADMAP

### Phase 1: MVP (Weeks 1-8)
- API Gateway + basic auth
- Ticket Service (CRUD only)
- Chat integration (basic chatbot)
- Single database support (PostgreSQL)
- Simple Query Service (execute pre-written queries)
- Raw data table dashboards

### Phase 2: AI Core (Weeks 9-16)
- Natural Language → SQL generation (Python/LLM)
- RAG engine with sample queries
- Query validation & safety checks
- Query evaluation metrics
- Advanced visualizations

### Phase 3: Scale & Polish (Weeks 17-24)
- Multi-database support (MySQL, MongoDB)
- MLOps pipeline for model retraining
- Kubernetes deployment
- CI/CD full automation
- Performance optimization

### Phase 4: Enterprise Features (Weeks 25-32)
- SAML/SSO integration
- Compliance (GDPR, CCPA)
- Advanced ML: Fine-tuned LLMs
- Real-time dashboards
- Scheduled reports

### Phase 5: Event-Driven Extensions (Weeks 33-44) — NEW
- **Weeks 33-36**: Infrastructure foundations
  - Deploy Confluent Schema Registry
  - Implement Outbox Pattern in Ticket & Query services
  - Set up DLQ topics + retry mechanisms
  - Add correlation/causation IDs to all existing events
  - Deploy Pact contract testing framework
- **Weeks 37-38**: SLA Monitor Service (Service 7)
  - SLA policy management & timer engine
  - Proactive breach warning system
- **Weeks 37-38**: Audit & Compliance Service (Service 10)
  - Immutable event sink + partitioned audit table
  - GDPR compliance reporting
- **Weeks 39-40**: Sentiment Analysis Service (Service 8)
  - NLP model deployment (DistilBERT)
  - Auto-escalation on extreme negative sentiment
- **Weeks 39-40**: Billing & Usage Metering Service (Service 11)
  - Credit metering + quota enforcement
  - Monthly invoice generation
- **Weeks 41-42**: Workflow Orchestration Service (Service 9)
  - Saga orchestrator for ticket lifecycle
  - Compensation logic & workflow history tracking
- **Weeks 43-44**: CDC & Event Store Service (Service 12)
  - Debezium CDC connectors for all services
  - Event replay + snapshot capabilities
  - Chaos engineering setup (Chaos Monkey, Litmus)
  - Feature flag system (LaunchDarkly/Unleash)

---

## PART 10: RISK MITIGATION

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|-----------|
| AI generates incorrect SQL | High | High | Extensive testing, RAG optimization, user feedback loop |
| Database performance issues | Medium | High | Query optimization, caching, read replicas |
| Kubernetes learning curve | Medium | Medium | Managed K8s, good documentation, DevOps training |
| Multi-tenancy data leaks | Low | Critical | Row-level security, penetration testing, compliance audits |
| Kafka latency | Low | Medium | Monitoring, scaling, alternative: Redis Streams |
| Model training convergence | Medium | Medium | Feedback loop, diverse training data, fallback queries |
| Schema evolution breaks consumers | Medium | High | Schema Registry with backward compatibility mode, contract testing (Pact) |
| SLA timer precision drift | Low | Medium | NTP sync on all nodes, idempotent SLA checks, scheduled sweep |
| Sentiment NLP model bias | Medium | Medium | Regular bias audits, diverse training data, human-in-the-loop override |
| Audit data volume overwhelms storage | Medium | High | Time-partitioned tables, S3 tiering (hot/warm/cold), auto-archival |
| Workflow saga partial failures | Medium | High | Compensation logic tested via chaos engineering, idempotent consumers |
| Billing metering accuracy | Low | Critical | Idempotent event processing, reconciliation jobs, financial audits |

---

## PART 11: SUMMARY TABLE

| Aspect | Details |
|--------|---------|
| **Users** | Non-technical support teams, business analysts |
| **Core Features** | Support ticketing, AI chatbot, SQL query generation, BI dashboards, real-time notifications |
| **Event-Driven Extensions** | SLA monitoring, sentiment analysis, workflow orchestration, audit/compliance, billing/metering, CDC/event store |
| **Frontend** | React + Vite, intuitive UI, drag-drop dashboard builder, SLA/sentiment/billing dashboards |
| **Backend** | Java microservices (12 services), Spring Boot, REST APIs, Saga (orchestration + choreography) |
| **AI/NLP** | Python FastAPI, LLM (OpenAI/Claude), RAG engine, query evaluation, sentiment analysis (DistilBERT) |
| **Messaging** | Kafka (event streaming, Schema Registry, DLQ, Outbox Pattern, Debezium CDC) |
| **Databases** | PostgreSQL, MySQL, MongoDB, Redis, Vector DB, InfluxDB, Event Store |
| **DevOps** | Docker, Kubernetes, Managed K8s (EKS/GKE), Chaos Engineering (Litmus) |
| **MLOps** | MLflow, model versioning, automated retraining, CI/CD |
| **CI/CD** | GitHub Actions, automated testing, canary deployments, contract testing (Pact) |
| **Monitoring** | Prometheus + Grafana, ELK logging, Jaeger tracing, DLQ monitoring dashboards |
| **Scalability** | Horizontal scaling via HPA, multi-zone deployment |
| **Security** | OAuth2/SAML, JWT tokens, TLS encryption, row-level security |
| **Data Isolation** | Multi-tenant with complete data separation |
| **Compliance** | SOC2, GDPR, HIPAA — immutable audit trail, data retention policies |
| **Billing** | Credit-based usage metering, quota enforcement, monthly invoicing |
| **Time Zone** | Global support (UTC timestamps, timezone-aware dashboards) |

---

**END OF REQUIREMENTS & ARCHITECTURE DOCUMENT**

---

## Questions for Implementation Agreement

Before implementation begins, confirm:

1. **Technology Stack Approval**: React, Java, Python, Kafka, PostgreSQL, Kubernetes - all acceptable?
2. **LLM Provider**: Use OpenAI API (paid), Claude (paid), or open-source Llama (free but self-hosted)?
3. **Cloud Provider**: AWS EKS, Google GKE, or Azure AKS?
4. **Timeline Priority**: Which phase is most critical to deliver first?
5. **Budget**: Is using paid LLM APIs acceptable, or prefer open-source?
6. **Schema Registry**: Confluent Schema Registry (licensed) or Apicurio Registry (open-source)?
7. **Event-Driven Priority**: Which of the 6 new services should be prioritized first?
8. **Compliance Requirements**: Which certifications are needed (SOC2, GDPR, HIPAA)?
9. **Billing Model**: Credit-based billing as proposed, or alternative billing model?
10. **Chaos Engineering**: Preference for Chaos Monkey, Litmus, or Gremlin?
