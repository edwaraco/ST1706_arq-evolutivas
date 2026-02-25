### 3.7 Event-Driven Architecture (EDA)

La **Event-Driven Architecture** se utiliza para la comunicación asíncrona entre dominios, facilitando el desacoplamiento temporal y la resiliencia.

#### Tipos de Eventos en el Sistema

| Tipo | Propósito | Ejemplo | Retención |
|------|-----------|---------|-----------|
| **Domain Events** | Notificar cambios de estado del dominio | `TransactionCompleted`, `AccountDebited` | 7 días |
| **Integration Events** | Comunicar entre bounded contexts | `PayrollProcessed`, `BankSyncCompleted` | 30 días |
| **Notification Events** | Trigger para notificaciones al usuario | `TransferSuccessful`, `PaymentFailed` | 24 horas |
| **Audit Events** | Registro inmutable para auditoría | Todos los eventos | 7 años |

#### Topología de Eventos

```mermaid
graph TB
    subgraph "Productores"
        TX[Transaction Service]
        ACC[Account Service]
        PAY[Payment Service]
        CORP[Corporate Service]
    end

    subgraph "Apache Kafka"
        subgraph "Topics por Dominio"
            T_TX[transactions.events]
            T_ACC[accounts.events]
            T_PAY[payments.events]
            T_CORP[corporate.events]
        end

        subgraph "Topics Compartidos"
            T_NOTIF[notifications.commands]
            T_AUDIT[audit.events]
        end
    end

    subgraph "Consumidores"
        NOTIF[Notification Service]
        AUDIT[Audit Service]
        FRAUD[Fraud Detection]
        REPORT[Reporting Service]
        SYNC[Sync Service]
    end

    TX -->|"publish"| T_TX
    ACC -->|"publish"| T_ACC
    PAY -->|"publish"| T_PAY
    CORP -->|"publish"| T_CORP

    TX -->|"publish"| T_AUDIT
    ACC -->|"publish"| T_AUDIT
    PAY -->|"publish"| T_AUDIT
    CORP -->|"publish"| T_AUDIT

    T_TX -->|"consume"| FRAUD
    T_TX -->|"consume"| REPORT
    T_ACC -->|"consume"| SYNC
    T_PAY -->|"consume"| REPORT

    T_NOTIF -->|"consume"| NOTIF
    T_AUDIT -->|"consume"| AUDIT

    style T_AUDIT fill:#e74c3c,stroke:#c0392b,color:#fff
```

#### Esquema de Eventos (CloudEvents)

```json
{
  "specversion": "1.0",
  "type": "com.empresax.transaction.completed",
  "source": "/transaction-service",
  "id": "A234-1234-1234",
  "time": "2026-02-21T10:30:00Z",
  "datacontenttype": "application/json",
  "data": {
    "transactionId": "TX-123456",
    "sourceAccountId": "ACC-001",
    "targetAccountId": "ACC-002",
    "amount": 150000,
    "currency": "COP",
    "type": "TRANSFER",
    "status": "COMPLETED"
  },
  "metadata": {
    "correlationId": "CORR-789",
    "causationId": "CMD-456",
    "userId": "USR-001",
    "tenantId": "BANK-001"
  }
}
```

#### Patrones de Mensajería Aplicados

| Patrón | Uso | Implementación |
|--------|-----|----------------|
| **Publish-Subscribe** | Eventos de dominio a múltiples consumidores | Kafka topics con consumer groups |
| **Event Sourcing** | Historial completo de transacciones | Event Store dedicado |
| **Saga (Choreography)** | Transacciones distribuidas simples | Eventos de compensación |
| **Saga (Orchestration)** | Transacciones distribuidas complejas | Saga Orchestrator service |
| **Dead Letter Queue** | Manejo de eventos fallidos | SQS DLQ + alertas |
| **Outbox Pattern** | Consistencia entre DB y eventos | Debezium CDC |

#### Garantías de Entrega

```mermaid
graph LR
    subgraph "Productor"
        SVC[Service]
        DB[(Database)]
        OUTBOX[(Outbox Table)]
    end

    subgraph "CDC"
        DEB[Debezium]
    end

    subgraph "Kafka"
        direction TB
        TOPIC[Topic]
        TCOMMENT[" "]
        TOPIC ~~~|"At-least-once delivery<br/>Idempotent consumers"| TCOMMENT
    end

    SVC -->|"1. Transaction"| DB
    SVC -->|"1. Insert Event"| OUTBOX
    DEB -->|"2. Capture Change"| OUTBOX
    DEB -->|"3. Publish"| TOPIC


    classDef invisible fill:none,stroke:none
    class TCOMMENT invisible
    

```
