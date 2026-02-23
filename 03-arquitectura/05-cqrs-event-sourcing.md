### 3.8 CQRS + Event Sourcing

**CQRS** (Command Query Responsibility Segregation) y **Event Sourcing** se aplican al dominio de **Transacciones**, donde la auditoría completa y la reconstrucción de estado son requisitos regulatorios.

#### ¿Por qué CQRS + Event Sourcing para Transacciones?

| Requisito del Problema | Solución |
|-----------------------|----------|
| Auditoría completa de movimientos | Event Sourcing: historial inmutable |
| Reportes a Superintendencia | Read model optimizado para reportes |
| Extractos trimestrales a bancos | Proyecciones por banco/usuario |
| Alto volumen de lecturas vs escrituras | Separación de modelos read/write |
| Reconstrucción de saldos históricos | Replay de eventos |

#### Arquitectura CQRS

```mermaid
graph TB
    subgraph "Command Side (Write)"
        CMD[Command API]
        CMD_H[Command Handler]
        AGG[Transaction Aggregate]
        ES[(Event Store)]
    end

    subgraph "Event Bus"
        KAFKA[Kafka]
    end

    subgraph "Query Side (Read)"
        PROJ[Projections]
        subgraph "Read Models"
            RM_BAL[(Balance View)]
            RM_HIST[(History View)]
            RM_REPORT[(Report View)]
        end
        QRY[Query API]
    end

    CMD -->|"CreateTransfer"| CMD_H
    CMD_H -->|"Load/Save"| AGG
    AGG -->|"Append Events"| ES
    ES -->|"Publish"| KAFKA

    KAFKA -->|"Subscribe"| PROJ
    PROJ -->|"Update"| RM_BAL
    PROJ -->|"Update"| RM_HIST
    PROJ -->|"Update"| RM_REPORT

    QRY -->|"Query"| RM_BAL
    QRY -->|"Query"| RM_HIST
    QRY -->|"Query"| RM_REPORT

    style ES fill:#e74c3c,stroke:#c0392b,color:#fff
    style KAFKA fill:#e6522c,stroke:#b8421f,color:#fff
```

#### Flujo de una Transacción

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente
    participant CMD as Command API
    participant AGG as Transaction Aggregate
    participant ES as Event Store
    participant K as Kafka
    participant PROJ as Projection
    participant RM as Read Model
    participant Q as Query API

    C->>CMD: POST /commands/transfer
    CMD->>AGG: Handle(CreateTransferCommand)
    AGG->>AGG: Validate business rules
    AGG->>AGG: Generate events

    AGG->>ES: Append(TransactionCreated, FundsDebited, FundsCredited)
    ES-->>AGG: Events persisted

    ES->>K: Publish events

    AGG-->>CMD: Success
    CMD-->>C: 202 Accepted + TransactionId

    K->>PROJ: Consume events
    PROJ->>RM: Update balance view
    PROJ->>RM: Update history view

    C->>Q: GET /transactions/{id}
    Q->>RM: Query history view
    RM-->>Q: Transaction details
    Q-->>C: 200 OK + Transaction
```

#### Eventos del Aggregate Transaction

```java
// Eventos inmutables que representan hechos del dominio
public sealed interface TransactionEvent {
    String transactionId();
    Instant occurredAt();
}

public record TransactionCreated(
    String transactionId,
    String sourceAccountId,
    String targetAccountId,
    Money amount,
    TransactionType type,
    Instant occurredAt
) implements TransactionEvent {}

public record FundsDebited(
    String transactionId,
    String accountId,
    Money amount,
    Money balanceAfter,
    Instant occurredAt
) implements TransactionEvent {}

public record FundsCredited(
    String transactionId,
    String accountId,
    Money amount,
    Money balanceAfter,
    Instant occurredAt
) implements TransactionEvent {}

public record TransactionCompleted(
    String transactionId,
    Instant occurredAt
) implements TransactionEvent {}

public record TransactionFailed(
    String transactionId,
    String reason,
    Instant occurredAt
) implements TransactionEvent {}
```

#### Read Models (Proyecciones)

| Proyección | Propósito | Almacenamiento | Actualización |
|------------|-----------|----------------|---------------|
| **BalanceView** | Saldo actual por cuenta | Redis | Real-time |
| **TransactionHistoryView** | Historial de movimientos | PostgreSQL | Real-time |
| **AccountStatementView** | Extractos mensuales | PostgreSQL | Batch (noche) |
| **RegulatoryReportView** | Reportes Superintendencia | PostgreSQL | Batch (mensual) |
| **FraudAnalysisView** | Detección de patrones | Elasticsearch | Real-time |

#### Beneficios para Empresa X

| Beneficio | Impacto |
|-----------|---------|
| **Auditoría inmutable** | Cumplimiento regulatorio, eventos nunca se borran |
| **Reconstrucción temporal** | "¿Cuál era el saldo el 15 de enero a las 3pm?" |
| **Escalado independiente** | Reads y writes escalan por separado |
| **Múltiples vistas** | Un stream de eventos, múltiples proyecciones |
| **Debug y troubleshooting** | Replay de eventos para reproducir bugs |
