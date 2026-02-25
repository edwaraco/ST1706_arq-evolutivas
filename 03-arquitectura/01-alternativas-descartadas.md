### 3.4 Alternativas Arquitectónicas Descartadas

La selección de la arquitectura híbrida multi-patrón se realizó después de evaluar otras alternativas arquitectónicas. A continuación se documenta el análisis de trade-offs:

#### 3.4.1 ¿Por qué NO un Monolito Modular?

El **Monolito Modular** organiza el código en módulos bien definidos dentro de un único desplegable, combinando la simplicidad operativa del monolito con la separación de responsabilidades.

| Aspecto | Monolito Modular | Nuestra Arquitectura | Veredicto |
|---------|------------------|---------------------|-----------|
| **Escalabilidad** | Escala toda la aplicación uniformemente | Escala servicios específicos (ej: Transaction Service en picos de nómina) | 25M usuarios con picos de 30K tx requieren escalado granular |
| **Despliegue** | Un solo artefacto, despliegue atómico | Despliegue independiente por servicio | Cambio en Fraud Detection no debe requerir redesplegar Transactions |
| **Equipos** | Todos trabajan en el mismo código base | Equipos autónomos por dominio | Con 4+ equipos, el monolito genera conflictos de merge y coordinación |
| **Integraciones** | Módulos internos para cada integración | Plugins hot-swappable (Microkernel) | Terceros no pueden desarrollar sus propios plugins |
| **Tecnología** | Stack único para todo el sistema | Polyglot (Java para core, Python para ML/Fraud) | Detección de fraude con ML requiere ecosistema Python |
| **Resiliencia** | Fallo en un módulo puede afectar todo | Circuit breakers aíslan fallos | Fallo de ACH no debe tumbar transferencias entre filiales |

**Conclusión**: El monolito modular sería viable para una escala menor (< 1M usuarios) o un MVP, pero los requisitos de **escalabilidad selectiva**, **equipos distribuidos**, **integraciones de terceros**, y **aislamiento de fallos** lo descartan.

#### 3.4.2 ¿Por qué NO SOA (Service-Oriented Architecture)?

**SOA tradicional** utiliza un Enterprise Service Bus (ESB) central para orquestar servicios con contratos WSDL/SOAP.

| Aspecto | SOA con ESB | Nuestra Arquitectura | Veredicto |
|---------|-------------|---------------------|-----------|
| **Comunicación** | ESB central orquesta todo el tráfico | Comunicación directa + eventos Kafka | ESB se convierte en cuello de botella con 1000+ TPS |
| **Acoplamiento** | Servicios acoplados al ESB y sus transformaciones | Servicios autónomos con contratos OpenAPI | Cambio en ESB afecta múltiples servicios |
| **Escalabilidad** | ESB debe escalar con toda la carga | Kafka escala horizontalmente con particiones | ESB escala verticalmente (costoso) |
| **Latencia** | Overhead del ESB en cada llamada | Llamadas directas o async según necesidad | < 2s response time difícil con hop adicional |
| **Operaciones** | Producto ESB propietario (costos de licencia) | Stack open-source (Kafka, Kubernetes) | Costos de licencia ESB enterprise significativos |
| **Coreografía** | Orquestación centralizada (BPEL) | Coreografía con eventos + Sagas | SOA permite orquestación visual (ventaja menor) |

**Conclusión**: SOA con ESB introduce un **punto único de fallo**, **latencia adicional**, y **costos de licencia** que no se justifican. Los beneficios de orquestación visual se obtienen con herramientas modernas (Temporal, Camunda) sin el overhead del ESB.

#### 3.4.3 ¿Por qué NO Microservicios Puros sin CQRS/Event Sourcing?

Una arquitectura de **microservicios REST síncronos** sin CQRS ni Event Sourcing.

| Aspecto | Microservicios REST puros | Con CQRS + Event Sourcing | Veredicto |
|---------|--------------------------|--------------------------|-----------|
| **Auditoría** | Logs + tablas de auditoría separadas | Eventos inmutables = auditoría built-in | Regulación exige historial completo e inmutable |
| **Reconstrucción** | No es posible reconstruir estados pasados | Replay de eventos reconstruye cualquier punto | "¿Cuál era el saldo el 15 de marzo?" es requisito |
| **Consistencia** | 2PC o eventual consistency ad-hoc | Sagas con compensación bien definida | Transacciones distribuidas requieren patrón claro |
| **Lecturas vs Escrituras** | Mismo modelo para ambas | Modelos optimizados para cada caso | Reportes y consultas tienen patrones muy diferentes |
| **Complejidad** | Menor complejidad inicial | Mayor complejidad (event store, projections) | Microservicios puros son más simples |

**Conclusión**: La **regulación de la Superintendencia Financiera** exige trazabilidad completa y reportes históricos que solo Event Sourcing puede proveer de forma nativa. La complejidad adicional está justificada por los requisitos regulatorios.

#### 3.4.4 ¿Por qué NO Serverless-First (Full Serverless)?

Una arquitectura **100% serverless** con AWS Lambda para toda la lógica de negocio.

| Aspecto | Full Serverless | Nuestra Arquitectura Híbrida | Veredicto |
|---------|----------------|------------------------------|-----------|
| **Cold starts** | Latencia impredecible (100ms-3s) | Servicios always-on para paths críticos | < 2s P95 difícil de asegurar con cold starts |
| **Conexiones DB** | Cada Lambda abre conexión (pool exhaustion) | Connection pooling en servicios | 25M usuarios generarían miles de conexiones |
| **Ejecución larga** | Límite 15 min en Lambda | Sin límite en containers | Reconciliación puede tomar > 15 min |
| **State** | Stateless (state en DynamoDB/S3) | Stateful donde necesario (Redis, Event Store) | Event Sourcing requiere state management sofisticado |
| **Costo en carga sostenida** | Costoso con tráfico constante | Containers más eficientes 24/7 | 1000 TPS constante es más barato en EKS |
| **Vendor lock-in** | Alto (AWS-specific) | Kubernetes portable entre clouds | Serverless ata más al vendor |

**Conclusión**: Serverless es **ideal para batch y picos** (nómina, reportes, sincronización), pero **no para el core transaccional** que requiere latencia predecible, conexiones persistentes, y ejecución prolongada. Por eso se usa **híbrido**: Serverless para batch, containers para core.

#### 3.4.5 ¿Por qué NO una Arquitectura en Capas Tradicional (N-Tier)?

Arquitectura de **3 capas** (Presentación, Negocio, Datos) típica de aplicaciones enterprise.

| Aspecto | N-Tier Tradicional | Nuestra Arquitectura | Veredicto |
|---------|-------------------|---------------------|-----------|
| **Escalabilidad** | Escala por capa (costoso) | Escala por dominio/servicio | Escalar toda la capa de negocio por un pico en pagos |
| **Cambios** | Cambio atraviesa las 3 capas | Cambio contenido en un bounded context | Agregar nuevo tipo de pago toca todas las capas |
| **Base de datos** | Una BD compartida para todo | Base de datos por servicio | Contención en BD única con 25M usuarios |
| **Despliegue** | Capas desplegadas juntas | Servicios independientes | No permite CD independiente por equipo |
| **Tecnología** | Homogénea por capa | Heterogénea por necesidad | ML para fraude requiere Python, no cabe en capa Java |

**Conclusión**: N-Tier funciona para aplicaciones departamentales, no para una **plataforma financiera nacional** con múltiples dominios, equipos, y requisitos tecnológicos diversos.

#### Resumen de Trade-offs

```mermaid
quadrantChart
 title "Evaluación de Alternativas Arquitectónicas"
 x-axis Simplicidad Operativa --> Flexibilidad/Escalabilidad
 y-axis Bajo Costo Inicial --> "Capacidad de Evolución"
 quadrant-1 Ideal para Empresa X
 quadrant-2 "Sobre-ingeniería"
 quadrant-3 Insuficiente
 quadrant-4 Costoso de mantener
 "Monolito Modular": [0.25, 0.35]
 "SOA + ESB": [0.35, 0.45]
 "N-Tier": [0.20, 0.25]
 "Full Serverless": [0.60, 0.55]
 "Microservicios Puros": [0.65, 0.60]
 "Arquitectura Híbrida (Seleccionada)": [0.75, 0.85]
```

| Alternativa | Razón Principal de Descarte |
|-------------|----------------------------|
| Monolito Modular | No escala selectivamente; bloquea plugins de terceros |
| SOA + ESB | Cuello de botella central; latencia inaceptable |
| Microservicios sin ES | No cumple requisitos de auditoría regulatoria |
| Full Serverless | Cold starts incompatibles con SLA de 2s |
| N-Tier | Base de datos compartida no soporta 25M usuarios |
