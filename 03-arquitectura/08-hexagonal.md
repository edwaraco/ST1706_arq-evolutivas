### 3.11 Arquitectura Hexagonal (Ports & Adapters)

La **Arquitectura Hexagonal**, también conocida como **Ports & Adapters** (propuesta por Alistair Cockburn), se aplica como patrón estructural fundamental para garantizar el aislamiento del dominio de negocio y la flexibilidad en las integraciones.

#### Problema que Resuelve

| Problema | Descripción | Solución Hexagonal |
|----------|-------------|-------------------|
| **Acoplamiento a infraestructura** | Lógica de negocio mezclada con detalles de BD, APIs, frameworks | Dominio puro, sin dependencias de infraestructura |
| **Dificultad para testear** | Tests requieren base de datos, servicios externos activos | Puertos permiten inyectar mocks/stubs |
| **Cambio de proveedores** | Migrar de un proveedor a otro requiere cambios en todo el código | Solo se reemplaza el adaptador |
| **Múltiples canales de entrada** | Web, móvil, CLI, batch requieren duplicación de lógica | Un puerto de entrada, múltiples adaptadores |
| **Heterogeneidad de integraciones** | Cada banco/PSP tiene API diferente | Adaptadores específicos, puerto común |

#### Estructura Hexagonal

```mermaid
graph TB
    subgraph "Adaptadores de Entrada (Driving)"
        REST[REST API<br/>Adapter]
        GRPC[gRPC<br/>Adapter]
        KAFKA_IN[Kafka Consumer<br/>Adapter]
        BATCH[Batch Job<br/>Adapter]
    end

    subgraph "Puertos de Entrada"
        PORT_TX[Port: TransactionUseCase]
        PORT_ACC[Port: AccountUseCase]
        PORT_PAY[Port: PaymentUseCase]
    end

    subgraph "Hexágono - Dominio"
        subgraph "Application Services"
            TX_SVC[TransactionService]
            ACC_SVC[AccountService]
            PAY_SVC[PaymentService]
        end

        subgraph "Domain Model"
            TX_ENT[Transaction<br/>Entity]
            ACC_ENT[Account<br/>Entity]
            WALLET[Wallet<br/>Entity]
        end

        subgraph "Domain Services"
            RULES[TransactionRules]
            FRAUD[FraudChecker]
        end
    end

    subgraph "Puertos de Salida"
        PORT_REPO[Port: TransactionRepository]
        PORT_BANK[Port: BankGateway]
        PORT_PSP[Port: PSPGateway]
        PORT_NOTIF[Port: NotificationSender]
    end

    subgraph "Adaptadores de Salida (Driven)"
        PG[PostgreSQL<br/>Adapter]
        MONGO[MongoDB<br/>Adapter]
        BANCOL[Bancolombia<br/>Adapter]
        DAVI[Davivienda<br/>Adapter]
        PSE[PSE<br/>Adapter]
        DRUO[DRUO<br/>Adapter]
        SNS[AWS SNS<br/>Adapter]
    end

    REST --> PORT_TX
    REST --> PORT_ACC
    GRPC --> PORT_TX
    KAFKA_IN --> PORT_PAY
    BATCH --> PORT_PAY

    PORT_TX --> TX_SVC
    PORT_ACC --> ACC_SVC
    PORT_PAY --> PAY_SVC

    TX_SVC --> TX_ENT
    TX_SVC --> RULES
    ACC_SVC --> ACC_ENT
    ACC_SVC --> WALLET
    PAY_SVC --> FRAUD

    TX_SVC --> PORT_REPO
    TX_SVC --> PORT_BANK
    PAY_SVC --> PORT_PSP
    PAY_SVC --> PORT_NOTIF

    PORT_REPO --> PG
    PORT_REPO --> MONGO
    PORT_BANK --> BANCOL
    PORT_BANK --> DAVI
    PORT_PSP --> PSE
    PORT_PSP --> DRUO
    PORT_NOTIF --> SNS

    style TX_SVC fill:#27ae60,stroke:#1e8449,color:#fff
    style ACC_SVC fill:#27ae60,stroke:#1e8449,color:#fff
    style PAY_SVC fill:#27ae60,stroke:#1e8449,color:#fff
    style TX_ENT fill:#2ecc71,stroke:#27ae60,color:#fff
    style ACC_ENT fill:#2ecc71,stroke:#27ae60,color:#fff
    style WALLET fill:#2ecc71,stroke:#27ae60,color:#fff
```

#### Puertos Definidos para Empresa X

**Puertos de Entrada (Driving Ports):**

| Puerto | Responsabilidad | Operaciones |
|--------|-----------------|-------------|
| `TransactionUseCase` | Casos de uso de transferencias | `initiateTransfer()`, `confirmTransfer()`, `cancelTransfer()` |
| `AccountUseCase` | Casos de uso de cuentas | `getBalance()`, `linkAccount()`, `getHistory()` |
| `PaymentUseCase` | Casos de uso de pagos | `processPayment()`, `refund()`, `schedulePayment()` |
| `PayrollUseCase` | Casos de uso de nómina | `scheduleBatch()`, `processPayroll()`, `getStatus()` |
| `WalletUseCase` | Casos de uso de billetera | `deposit()`, `withdraw()`, `transfer()` |

**Puertos de Salida (Driven Ports):**

| Puerto | Responsabilidad | Implementaciones (Adaptadores) |
|--------|-----------------|-------------------------------|
| `TransactionRepository` | Persistencia de transacciones | PostgresAdapter, EventStoreAdapter |
| `AccountRepository` | Persistencia de cuentas | PostgresAdapter |
| `BankGateway` | Conexión con bancos filiales | BancolombiaAdapter, DaviviendaAdapter, BBVAAdapter, BogotaAdapter |
| `ACHGateway` | Conexión con sistema ACH | ACHColombiaAdapter |
| `PSPGateway` | Pasarelas de pago | PSEAdapter, DRUOAdapter, ApplePayAdapter |
| `NotificationSender` | Envío de notificaciones | SNSAdapter, EmailAdapter, SMSAdapter |
| `FraudDetectionService` | Detección de fraude | MLFraudAdapter, RulesBasedFraudAdapter |
| `AuditLogger` | Registro de auditoría | KafkaAuditAdapter, CloudWatchAdapter |

#### Ejemplo de Implementación

```
// Puerto de salida (interfaz del dominio)
interface BankGateway {
    suspend fun getAccountBalance(accountId: String): Money
    suspend fun initiateDebit(accountId: String, amount: Money, reference: String): DebitResult
    suspend fun initiateCredit(accountId: String, amount: Money, reference: String): CreditResult
    suspend fun getAccountInfo(accountId: String): AccountInfo
}

// Adaptador para Bancolombia
class BancolombiaAdapter(
    private val httpClient: HttpClient,
    private val config: BancolombiaConfig
) : BankGateway {

    override suspend fun getAccountBalance(accountId: String): Money {
        val response = httpClient.get("${config.baseUrl}/accounts/$accountId/balance") {
            header("Authorization", "Bearer ${config.getToken()}")
            header("X-Api-Key", config.apiKey)
        }
        return response.body<BancolombiaBalanceResponse>().toMoney()
    }

    override suspend fun initiateDebit(accountId: String, amount: Money, reference: String): DebitResult {
        // Implementación específica de Bancolombia
    }
}

// Adaptador para Davivienda (API diferente, mismo puerto)
class DaviviendaAdapter(
    private val soapClient: SoapClient,
    private val config: DaviviendaConfig
) : BankGateway {

    override suspend fun getAccountBalance(accountId: String): Money {
        // Davivienda usa SOAP, no REST
        val envelope = buildSoapEnvelope("GetBalance", mapOf("accountNumber" to accountId))
        val response = soapClient.call(config.wsdlUrl, envelope)
        return parseSoapResponse(response).toMoney()
    }
}
```

#### Relación con Microkernel

La arquitectura Hexagonal complementa a Microkernel de manera sinérgica:

```mermaid
graph TB
    subgraph "Hexagonal Layer"
        PORT[Port: BankGateway]
    end

    subgraph "Microkernel Layer"
        CORE[Plugin Core]

        subgraph "Plugin Registry"
            P1[Plugin: Bancolombia]
            P2[Plugin: Davivienda]
            P3[Plugin: ACH]
            P4[Plugin: Third Party X]
        end
    end

    subgraph "Adapter Implementation"
        ADP[PluginBankAdapter]
    end

    PORT --> ADP
    ADP --> CORE
    CORE --> P1
    CORE --> P2
    CORE --> P3
    CORE --> P4

    style PORT fill:#3498db,stroke:#2980b9,color:#fff
    style CORE fill:#9b59b6,stroke:#8e44ad,color:#fff
```

| Patrón | Rol | Responsabilidad |
|--------|-----|-----------------|
| **Hexagonal** | Define contratos | Puertos = interfaces estables del dominio |
| **Microkernel** | Gestiona implementaciones | Plugins = adaptadores hot-swappable con ciclo de vida |
| **Combinación** | Flexibilidad total | Puerto define QUÉ; Plugin define CÓMO y QUIÉN lo desarrolla |

#### Flujo de una Transferencia con Hexagonal

```mermaid
sequenceDiagram
    participant REST as REST Adapter
    participant PORT_IN as Port: TransactionUseCase
    participant SVC as TransactionService
    participant DOM as Domain: Transaction
    participant PORT_OUT as Port: BankGateway
    participant ADP as PluginBankAdapter
    participant BANK as Bank Plugin

    REST->>PORT_IN: initiateTransfer(request)
    PORT_IN->>SVC: execute(command)

    SVC->>DOM: create Transaction
    DOM->>DOM: validate business rules

    SVC->>PORT_OUT: initiateDebit(sourceAccount, amount)
    PORT_OUT->>ADP: route to correct plugin
    ADP->>BANK: execute via plugin
    BANK-->>ADP: DebitResult
    ADP-->>PORT_OUT: DebitResult
    PORT_OUT-->>SVC: DebitResult

    SVC->>PORT_OUT: initiateCredit(targetAccount, amount)
    PORT_OUT-->>SVC: CreditResult

    SVC->>DOM: complete Transaction
    SVC-->>PORT_IN: TransactionResult
    PORT_IN-->>REST: HTTP 200 + response
```

#### Beneficios de Hexagonal para Integraciones

| Beneficio | Impacto en Empresa X |
|-----------|---------------------|
| **Independencia de proveedores** | Cambiar de Bancolombia a otro banco requiere solo nuevo adaptador |
| **Testabilidad** | Tests de dominio sin conectar a bancos reales (mocks de puertos) |
| **Múltiples implementaciones** | Mismo puerto puede tener adaptadores sync/async, REST/SOAP, mock/real |
| **Onboarding de bancos** | Nuevo banco = nuevo adaptador, sin tocar dominio |
| **Desarrollo paralelo** | Equipo de dominio y equipo de integraciones trabajan independientes |
| **Claridad de contratos** | Puertos documentan exactamente qué necesita el dominio |

---
