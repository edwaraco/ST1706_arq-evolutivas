### 3.10 Arquitectura Serverless para Procesamiento Batch

El patrón **Serverless** se aplica a todas las operaciones batch y programadas del sistema, optimizando costos y escalabilidad.

#### Casos de Uso Serverless

| Proceso | Frecuencia | Volumen | Justificación Serverless |
|---------|------------|---------|-------------------------|
| Carga masiva de usuarios | Programado (bancos) | Miles de registros | Escala a cero cuando no hay cargas |
| Sincronización diaria | Diario (medianoche) | 25M usuarios | Solo se ejecuta 1 vez/día |
| Extractos trimestrales | Cada 3 meses | Miles de documentos | Pico de procesamiento puntual |
| Reportes Superintendencia | Cada 6 meses | Consolidado nacional | Ejecución esporádica |
| Pagos masivos nómina | Días 14-16 y 29-31 | 20-30K transacciones | Picos predecibles, cero entre picos |
| Generación de notificaciones | Event-driven | Variable | Escala con la demanda |

#### Diseño Serverless

```mermaid
graph TB
    subgraph "Triggers"
        SCHED[CloudWatch Events<br/>Scheduler]
        S3EVT[S3 Event<br/>File Upload]
        KAFKA[Kafka Consumer<br/>Events]
        API[API Gateway<br/>On-demand]
    end

    subgraph "AWS Lambda Functions"
        subgraph "Batch Processing"
            FN_BULK[fn-bulk-user-load<br/>Carga masiva usuarios]
            FN_SYNC[fn-daily-sync<br/>Sincronización diaria]
            FN_PAYROLL[fn-payroll-batch<br/>Pago nómina masivo]
        end

        subgraph "Report Generation"
            FN_EXTRACT[fn-quarterly-extract<br/>Extractos trimestrales]
            FN_SUPER[fn-superfinanciera-report<br/>Reportes regulatorios]
        end

        subgraph "Event Processing"
            FN_NOTIF[fn-notification-sender<br/>Envío notificaciones]
            FN_AUDIT[fn-audit-processor<br/>Procesamiento auditoría]
        end
    end

    subgraph "Data Sources"
        S3[S3 Bucket<br/>Archivos de carga]
        RDS[(RDS PostgreSQL)]
        DYNAMO[(DynamoDB<br/>Jobs Status)]
        SQS[SQS Queue<br/>Retry/DLQ]
    end

    subgraph "Outputs"
        S3OUT[S3 Bucket<br/>Reportes generados]
        SES[SES/SNS<br/>Notificaciones]
        BANK_API[Bank APIs<br/>Extractos]
    end

    SCHED --> FN_SYNC
    SCHED --> FN_EXTRACT
    SCHED --> FN_SUPER
    SCHED --> FN_PAYROLL

    S3EVT --> FN_BULK

    KAFKA --> FN_NOTIF
    KAFKA --> FN_AUDIT

    API --> FN_PAYROLL

    FN_BULK --> RDS
    FN_BULK --> DYNAMO
    FN_SYNC --> RDS
    FN_PAYROLL --> RDS
    FN_PAYROLL --> SQS

    FN_EXTRACT --> S3OUT
    FN_EXTRACT --> BANK_API
    FN_SUPER --> S3OUT

    FN_NOTIF --> SES

    style FN_BULK fill:#ff9900,stroke:#cc7a00,color:#fff
    style FN_SYNC fill:#ff9900,stroke:#cc7a00,color:#fff
    style FN_PAYROLL fill:#ff9900,stroke:#cc7a00,color:#fff
    style FN_EXTRACT fill:#ff9900,stroke:#cc7a00,color:#fff
    style FN_SUPER fill:#ff9900,stroke:#cc7a00,color:#fff
    style FN_NOTIF fill:#ff9900,stroke:#cc7a00,color:#fff
    style FN_AUDIT fill:#ff9900,stroke:#cc7a00,color:#fff
```

#### Flujo de Pago Masivo de Nómina (Serverless)

```mermaid
sequenceDiagram
    autonumber
    participant SCH as CloudWatch Scheduler
    participant ORCH as fn-payroll-orchestrator
    participant CHUNK as fn-payroll-chunker
    participant PROC as fn-payroll-processor
    participant SQS as SQS Queue
    participant DLQ as Dead Letter Queue
    participant DB as RDS PostgreSQL
    participant EMP_API as Employee API (Empresa)

    SCH->>ORCH: Trigger (día 15, 8:00 AM)
    ORCH->>DB: Get empresas con pago programado
    DB-->>ORCH: Lista empresas (15)

    loop Por cada empresa
        ORCH->>CHUNK: Invoke async (empresa_id)
        CHUNK->>EMP_API: Get empleados activos
        EMP_API-->>CHUNK: Lista empleados (2,500)
        CHUNK->>CHUNK: Dividir en chunks de 100

        loop Por cada chunk
            CHUNK->>SQS: Send message (chunk)
        end
    end

    loop SQS Consumer (concurrency: 50)
        SQS->>PROC: Process chunk (100 empleados)
        PROC->>DB: Ejecutar pagos

        alt Éxito
            PROC->>DB: Mark as completed
        else Error
            PROC->>SQS: Retry (max 3)
            SQS->>DLQ: Move to DLQ after retries
        end
    end

    Note over ORCH,DB: ~30,000 pagos procesados en ~15 minutos
```

#### Configuración de Funciones Lambda

| Función | Memoria | Timeout | Concurrency | Trigger |
|---------|---------|---------|-------------|---------|
| fn-bulk-user-load | 1024 MB | 15 min | 10 | S3 Event |
| fn-daily-sync | 512 MB | 10 min | 5 | CloudWatch (00:00) |
| fn-payroll-orchestrator | 256 MB | 5 min | 1 | CloudWatch / API |
| fn-payroll-chunker | 512 MB | 5 min | 15 | Lambda Invoke |
| fn-payroll-processor | 256 MB | 30 sec | 50 | SQS |
| fn-quarterly-extract | 1024 MB | 15 min | 4 | CloudWatch |
| fn-notification-sender | 128 MB | 10 sec | 100 | Kafka/SQS |

#### Beneficios de Serverless para Batch

| Beneficio | Impacto en Empresa X |
|-----------|---------------------|
| **Escala a cero** | Sin costo cuando no hay procesamiento (95% del tiempo) |
| **Auto-scaling** | Maneja picos de 30K transacciones automáticamente |
| **Pago por uso** | Solo se cobra por milisegundos de ejecución |
| **Sin gestión de infraestructura** | Equipo enfocado en lógica de negocio |
| **Retry automático** | SQS + DLQ garantizan procesamiento completo |
| **Paralelismo masivo** | 50+ funciones concurrentes para nómina |
