### 3.9 Arquitectura Microkernel para Integraciones

El patrón **Microkernel (Plugin Architecture)** se aplica específicamente al subsistema de integraciones con terceros, permitiendo flexibilidad en quién desarrolla y mantiene cada adaptador.

#### Problema que Resuelve

| Escenario | Desafío |
|-----------|---------|
| Tercero A | Empresa X desarrolla el adaptador internamente |
| Tercero B | El tercero desarrolla su propio plugin y lo entrega |
| Tercero C | Desarrollo conjunto con contrato de interfaz |
| Pasarela de Pago Nueva | Debe integrarse sin afectar el core del sistema |

#### Diseño del Microkernel

```mermaid
graph TB
    subgraph "Core System (Kernel)"
        CORE[Integration Core Engine]
        REG[Plugin Registry]
        LOADER[Plugin Loader]
        SANDBOX[Plugin Sandbox]
        CONTRACTS[Contract Validator]
    end

    subgraph "Plugin Interface (API)"
        ITP[IThirdPartyPlugin]
        IPG[IPaymentGatewayPlugin]
        IBK[IBankPlugin]
    end

    subgraph "Plugins - Desarrollados por Empresa X"
        P_PSE[Plugin PSE<br/>Interno]
        P_BANK1[Plugin Banco A<br/>Interno]
        P_ACH[Plugin ACH<br/>Interno]
    end

    subgraph "Plugins - Desarrollados por Terceros"
        P_APPLE[Plugin Apple Pay<br/>Externo - Apple]
        P_DRUO[Plugin DRUO<br/>Externo - DRUO]
        P_UTIL[Plugin Servicios Públicos<br/>Externo - EPM]
    end

    CORE --> REG
    REG --> LOADER
    LOADER --> SANDBOX
    SANDBOX --> CONTRACTS

    CONTRACTS --> ITP
    CONTRACTS --> IPG
    CONTRACTS --> IBK

    ITP --> P_UTIL
    IPG --> P_PSE
    IPG --> P_APPLE
    IPG --> P_DRUO
    IBK --> P_BANK1
    IBK --> P_ACH

    style CORE fill:#1168bd,stroke:#0b4884,color:#fff
    style P_PSE fill:#2ecc71,stroke:#27ae60,color:#fff
    style P_BANK1 fill:#2ecc71,stroke:#27ae60,color:#fff
    style P_ACH fill:#2ecc71,stroke:#27ae60,color:#fff
    style P_APPLE fill:#e74c3c,stroke:#c0392b,color:#fff
    style P_DRUO fill:#e74c3c,stroke:#c0392b,color:#fff
    style P_UTIL fill:#e74c3c,stroke:#c0392b,color:#fff
```

#### Componentes del Microkernel

| Componente | Responsabilidad |
|------------|-----------------|
| **Integration Core Engine** | Lógica mínima de orquestación, enrutamiento de requests a plugins |
| **Plugin Registry** | Catálogo de plugins disponibles, versiones, estado de salud |
| **Plugin Loader** | Carga dinámica de plugins, hot-reload sin downtime |
| **Plugin Sandbox** | Aislamiento de ejecución, límites de recursos, timeouts |
| **Contract Validator** | Validación de que plugins cumplen interfaces requeridas |

#### Interfaces de Plugin (Contratos)

```java
// Contrato base para todos los plugins
public interface IPlugin {
    String getId();
    String getVersion();
    HealthStatus healthCheck();
    void initialize(PluginContext context);
    void shutdown();
}

// Contrato específico para pasarelas de pago
public interface IPaymentGatewayPlugin extends IPlugin {
    PaymentResult processPayment(PaymentRequest request);
    PaymentStatus getPaymentStatus(String transactionId);
    RefundResult processRefund(RefundRequest request);
    List<PaymentMethod> getSupportedMethods();
}

// Contrato específico para terceros (servicios públicos, facturas)
public interface IThirdPartyPlugin extends IPlugin {
    ServiceInfo getServiceInfo();
    BillQueryResult queryBill(BillQueryRequest request);
    PaymentResult payBill(BillPaymentRequest request);
    List<ServiceType> getSupportedServices();
}
```

#### Ciclo de Vida de un Plugin

```mermaid
stateDiagram-v2
    [*] --> Registered: Plugin entregado
    Registered --> Validated: Contract validation
    Validated --> Staging: Deploy to sandbox
    Staging --> Testing: Integration tests
    Testing --> Active: Approved
    Testing --> Rejected: Failed tests
    Rejected --> Registered: Fix & retry
    Active --> Deprecated: New version available
    Deprecated --> Retired: Migration complete
    Active --> Suspended: Health check failed
    Suspended --> Active: Issue resolved
    Retired --> [*]
```

#### Beneficios del Microkernel

| Beneficio | Descripción |
|-----------|-------------|
| **Independencia de desarrollo** | Terceros pueden desarrollar plugins sin acceso al código core |
| **Hot-swappable** | Actualizar o reemplazar plugins sin downtime del sistema |
| **Aislamiento de fallos** | Un plugin fallido no afecta otros plugins ni el core |
| **Time-to-market** | Nuevas integraciones en días, no meses |
| **Control de calidad** | Validación de contratos antes de activar plugins |

---

### 3.10 Consideraciones de Integración Bancaria en Colombia

A diferencia de mercados con APIs bancarias estandarizadas (como Open Banking en Europa o PIX en Brasil), el ecosistema financiero colombiano presenta características particulares que impactan significativamente la estrategia de integración.

#### Realidad del Ecosistema Bancario Colombiano

| Característica | Realidad | Implicación Arquitectónica |
|----------------|----------|---------------------------|
| **APIs estandarizadas** | No existen. Cada banco tiene APIs propietarias con diferentes niveles de madurez | Cada plugin requiere desarrollo específico, sin reutilización de código entre bancos |
| **Protocolos de comunicación** | Heterogéneos: REST, SOAP, ISO 8583, archivos batch (SFTP) | Adaptadores deben soportar múltiples protocolos y patrones de integración |
| **Proceso de certificación** | 3-6 meses por banco (incluye negociación comercial + certificación técnica) | Planificar integraciones con anticipación, roadmap realista |
| **Contratos bilaterales** | Obligatorios, negociados individualmente banco por banco | Proceso comercial en paralelo al técnico, posibles diferencias en SLAs |
| **Ambientes de prueba** | Limitados, acceso restringido, algunos bancos no tienen sandbox público | Sandbox propio para desarrollo inicial, mocks basados en especificación |
| **Costos de integración** | Algunos bancos cobran por uso de sandbox y proceso de certificación ($5,000-15,000 USD) | Presupuestar certificaciones en el plan financiero |

#### Estrategia de Integración por Fases

```mermaid
gantt
    title Roadmap de Integraciones Bancarias - Realista
    dateFormat YYYY-MM
    section Negociación Comercial
    Bancolombia (contrato)     :2026-01, 3M
    Davivienda (contrato)      :2026-02, 3M
    BBVA (contrato)            :2026-04, 3M
    section Desarrollo Técnico
    Plugin Bancolombia         :2026-04, 2M
    Plugin Davivienda          :2026-05, 2M
    Plugin BBVA                :2026-07, 2M
    section Certificación
    Cert. Bancolombia          :2026-06, 2M
    Cert. Davivienda           :2026-07, 2M
    Cert. BBVA                 :2026-09, 2M
    section Producción
    Go-live Bancolombia        :2026-08, 1M
    Go-live Davivienda         :2026-09, 1M
    Go-live BBVA               :2026-11, 1M
```

**Observaciones clave del roadmap:**
- **Procesos en paralelo**: Negociación del banco N+1 inicia mientras se desarrolla plugin del banco N
- **Buffers de tiempo**: Se incluyen 2 semanas de buffer entre certificación y go-live
- **Priorización**: Bancolombia y Davivienda cubren ~60% del mercado colombiano

#### Tipos de Integración por Banco

| Banco | Tipo de API | Protocolo | Autenticación | Observaciones Técnicas |
|-------|-------------|-----------|---------------|------------------------|
| **Bancolombia** | REST (madura) | HTTPS + SFTP | OAuth 2.0 + Certificados mTLS | API documentada en Swagger, sandbox disponible, rate limit 100 req/s |
| **Davivienda** | SOAP + REST (híbrido) | HTTPS | WS-Security + API Key | Migración gradual a REST, algunos endpoints aún SOAP |
| **BBVA** | REST | HTTPS | OAuth 2.0 | Estándar Open Banking España adaptado, buena documentación |
| **Banco de Bogotá** | ISO 8583 + Batch | Socket + SFTP | Certificados mutuos | Sistema legacy, requiere adaptador especializado, ventanas batch nocturnas |
| **CENIT (ACH)** | Archivos batch + API | SFTP + REST (nuevo) | Certificados + API Key | Ventanas de compensación definidas, códigos estandarizados |

#### Patrón de Adaptador por Banco

Cada plugin de banco implementa la interfaz `BankGatewayPort` pero internamente maneja la complejidad específica del banco:

##### Plugin Bancolombia (REST moderno)

```mermaid
graph TB
    subgraph "Plugin Bancolombia"
        PORT[BankGatewayPort Interface<br/>- transfer<br/>- getBalance<br/>- getTransactionStatus<br/>- validateAccount]

        subgraph "Adaptador Interno"
            OAUTH[OAuth2 Token Manager<br/>renovación automática c/50m]
            MAPPER[DTO Mapper<br/>transformación bidireccional]
            RETRY[Retry Policy<br/>3 intentos, backoff exponencial]
            CB[Circuit Breaker<br/>umbral 50%, timeout 30s]
            RL[Rate Limiter<br/>95 req/s]
        end

        HTTP[Cliente HTTP REST<br/>api.bancolombia.com/v2/*]

        PORT --> OAUTH
        PORT --> MAPPER
        PORT --> RETRY
        PORT --> CB
        PORT --> RL

        OAUTH --> HTTP
        MAPPER --> HTTP
        RETRY --> HTTP
        CB --> HTTP
        RL --> HTTP
    end

    CORE[Core System] --> PORT
    HTTP --> BANCO[Bancolombia API]

    style PORT fill:#1168bd,stroke:#0b4884,color:#fff
    style HTTP fill:#2ecc71,stroke:#27ae60,color:#fff
    style BANCO fill:#e74c3c,stroke:#c0392b,color:#fff
```

##### Plugin Banco de Bogotá (Legacy ISO 8583)

```mermaid
graph TB
    subgraph "Plugin Banco de Bogotá"
        PORT2[BankGatewayPort Interface<br/>misma interfaz estándar]

        subgraph "Adaptador Interno Legacy"
            ISO[ISO 8583 Message Builder<br/>construcción de mensajes]
            POOL[Socket Connection Pool<br/>conexiones persistentes]
            BATCH[Batch File Generator<br/>generación SFTP nocturna]
            PARSER[Response Parser<br/>parseo respuestas legacy]
        end

        CLIENT[Cliente Socket + SFTP]

        PORT2 --> ISO
        PORT2 --> POOL
        PORT2 --> BATCH
        PORT2 --> PARSER

        ISO --> CLIENT
        POOL --> CLIENT
        BATCH --> CLIENT
        PARSER --> CLIENT
    end

    CORE2[Core System] --> PORT2
    CLIENT --> BANCOBOG[Banco de Bogotá<br/>Sistema Legacy]

    style PORT2 fill:#1168bd,stroke:#0b4884,color:#fff
    style CLIENT fill:#f39c12,stroke:#e67e22,color:#fff
    style BANCOBOG fill:#e74c3c,stroke:#c0392b,color:#fff
```

**Principio clave**: El core del sistema NO conoce los detalles de implementación de cada banco. Todos los plugins cumplen el mismo contrato (Ports & Adapters), pero internamente cada uno resuelve la complejidad específica de su banco.

#### Riesgos y Mitigaciones

| Riesgo | Probabilidad | Impacto | Mitigación |
|--------|--------------|---------|------------|
| **Demoras en firma de contrato** | Alta | Alto | Iniciar negociaciones 6 meses antes del go-live objetivo, tener plan B con menos bancos |
| **Cambios en API del banco sin aviso previo** | Media | Alto | Versionamiento de plugins, monitoreo de health checks, contract testing continuo |
| **Ambiente de pruebas no disponible o limitado** | Alta | Medio | Mocks basados en especificación documentada, VCR (Video Cassette Recorder) para tests |
| **Ventanas de mantenimiento del banco** | Alta | Bajo | Circuit breaker por banco, cola de reintentos, degradación elegante (mostrar última info en caché) |
| **Límites de rate en APIs bancarias** | Media | Medio | Throttling interno configurable, caché de consultas de saldo (TTL 30s), backpressure |
| **Certificación más larga de lo esperado** | Media | Alto | Buffer de 1 mes en roadmap, desarrollo de siguiente banco en paralelo |
| **Costos ocultos (uso de sandbox, certificación)** | Media | Medio | Validar costos en fase de negociación, presupuestar $10K-15K USD por banco |

#### Recomendaciones Prácticas Basadas en el Ecosistema Colombiano

1. **Iniciar negociaciones en paralelo al MVP**: Mientras se desarrolla el core del sistema, el equipo comercial debe avanzar con los contratos bancarios. La certificación es el cuello de botella crítico.

2. **Priorizar bancos por volumen y facilidad técnica**:
   - **Fase 1 (MVP)**: Bancolombia (API madura) + Davivienda → cubre ~60% del mercado
   - **Fase 2**: BBVA + Banco de Bogotá → cubre ~75% del mercado
   - **Fase 3**: Bancos medianos y pequeños

3. **Diseñar para degradación elegante**: El sistema debe operar con bancos parcialmente disponibles:
   - Circuit breaker individual por banco
   - Caché de última información conocida (saldos, estados de cuenta)
   - UI que muestra claramente qué bancos están temporalmente no disponibles

4. **Documentar contratos técnicos exhaustivamente**: Cada plugin debe tener:
   - Documentación de la API del banco (Swagger/WSDL si existe, o docs propias)
   - Matriz de responsabilidades (qué resuelve el banco vs qué resuelve Empresa X)
   - Proceso de certificación (checklist, contactos, tiempos estimados)
   - SLAs acordados (uptime, latencia, rate limits)
   - Costos asociados (setup, transaccional, mantenimiento)

5. **Crear sandbox interno robusto**:
   - Simuladores de APIs bancarias basados en especificaciones reales
   - Inyección de fallos (timeouts, errores HTTP, respuestas malformadas)
   - Datos sintéticos realistas para pruebas
   - Feature flags para activar/desactivar bancos en ambientes

6. **Presupuestar certificaciones y contingencias**:
   - Costo promedio: $5,000 - 15,000 USD por banco
   - Tiempo promedio: 3-6 meses (comercial + técnico)
   - Recurso humano: 1 desarrollador dedicado por integración
   - Presupuesto de contingencia: 20% adicional para retrasos

7. **Monitoreo diferenciado por banco**:
   - Dashboard con estado de salud por banco (disponibilidad, latencia, error rate)
   - Alertas específicas por banco (ej: "Davivienda tiene 30% error rate últimos 5 min")
   - SLI/SLO por banco basados en contratos comerciales

#### Consideraciones Específicas para CENIT (ACH Colombia)

CENIT es el Sistema de Compensación Electrónica Nacional Interbancaria operado por el Banco de la República:

| Aspecto | Detalle |
|---------|---------|
| **Participantes** | Todos los bancos colombianos + SEDPE + otros operadores financieros |
| **Códigos de compensación** | Cada banco tiene código único (ej: Bancolombia 1007, Davivienda 1051) |
| **Ventanas de procesamiento** | Definidas por Banco de la República, generalmente cada hora en horario laboral |
| **Formato de mensajes** | Archivos batch (histórico) + APIs REST (nuevo, 2024+) |
| **Proceso de certificación** | Certificación directa con Banco de la República (3-4 meses) |
| **Costos** | Tarifa por transacción procesada, volumen negociable |

**Implicación arquitectónica**: El adaptador CENIT es crítico porque habilita transferencias interbancarias de bajo costo. Debe ser uno de los primeros en certificarse.

#### Checklist de Integración Bancaria

Usar este checklist por cada banco:

- [ ] Contrato comercial firmado
- [ ] SLA definido (uptime, latencia, volumen)
- [ ] Documentación de API recibida y revisada
- [ ] Credenciales de sandbox obtenidas
- [ ] Plugin desarrollado y testeado en sandbox propio
- [ ] Pruebas en ambiente del banco (si disponible)
- [ ] Contract testing implementado
- [ ] Certificación iniciada con equipo técnico del banco
- [ ] Circuit breaker y retry policy configurados
- [ ] Monitoreo y dashboards específicos creados
- [ ] Runbook de incidentes documentado
- [ ] Certificación aprobada por el banco
- [ ] Go-live en producción con canary deployment (5% tráfico inicial)
- [ ] Escalado gradual a 100% tráfico
- [ ] Postmortem y lecciones aprendidas documentadas

---
