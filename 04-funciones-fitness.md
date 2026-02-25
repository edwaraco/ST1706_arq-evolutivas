## 4. Funciones fitness

Las funciones fitness son **mecanismos de validación** que verifican que el sistema respeta los contratos de arquitectura y los requisitos no funcionales definidos.

En otras palabras: son las pruebas automatizadas que responden a la pregunta *"¿estamos cumpliendo lo que prometimos?"*

**Características clave:**
- **Objetivas y medibles** — No son opiniones; son métricas concretas (latencia < 200ms, cobertura > 80%)
- **Automatizadas** — Se ejecutan en el pipeline de CI/CD, no al final del proyecto
- **Guardianes contra degradación** — Evitan que cambios incrementales erosionen las cualidades del sistema sin que nadie lo note

### 4.0 Clasificación de funciones fitness

Las funciones fitness se clasifican según tres dimensiones:

| Dimensión | Opciones | Descripción |
|-----------|----------|-------------|
| **Alcance** | **Atómica** | Prueba un único aspecto arquitectónico aislado |
| | **Holística** | Prueba múltiples aspectos o la interacción entre componentes |
| **Cadencia** | **Continua** | Se ejecuta constantemente o en intervalos regulares |
| | **Activada** | Se ejecuta en respuesta a un evento (deploy, PR, incidente) |
| **Automatización** | **Automatizada** | Se ejecuta sin intervención humana |
| | **Manual** | Requiere intervención humana para ejecutar o evaluar |

```mermaid
graph LR
    subgraph "Alcance"
        A1[Atómica]
        A2[Holística]
    end

    subgraph "Cadencia"
        C1[Continua]
        C2[Activada]
    end

    subgraph "Automatización"
        AU1[Automatizada]
        AU2[Manual]
    end

    A1 --> C1
    A1 --> C2
    A2 --> C1
    A2 --> C2
    C1 --> AU1
    C2 --> AU1
    C1 --> AU2
    C2 --> AU2
```

### 4.0.1 Dos categorías de fitness functions

Según "Building Evolutionary Architectures" (Ford, Parsons, Kua), las funciones fitness se dividen en dos categorías **complementarias**:

| Categoría | Qué protege | Pregunta que responde |
|-----------|-------------|----------------------|
| **RNF (4.1-4.14)** | Comportamiento del sistema | ¿Funciona bien para los usuarios? |
| **Arquitectónicas (4.15)** | Estructura del código | ¿Podrá evolucionar sin degradarse? |

**¿Por qué ambas son necesarias?**

- **Solo RNF:** El sistema funciona hoy, pero la arquitectura se degrada silenciosamente. Eventualmente, los cambios serán costosos y los RNF comenzarán a fallar.
- **Solo Arquitectónicas:** La estructura es correcta, pero el sistema podría ser lento, inseguro o inestable.

**Relación entre ellas:** Las FF arquitectónicas protegen la estructura que **habilita** los RNF a largo plazo. Por ejemplo, mantener plugins independientes (arquitectónica) permite agregar nuevos proveedores sin afectar rendimiento (RNF).

### 4.1 Disponibilidad

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-DISP-01** | Uptime Check | ≥ 99.95% mensual | Atómica | Continua | Automatizada |
| **FF-DISP-02** | Service Health | ≥ 90% instancias sanas | Holística | Continua | Automatizada |

**FF-DISP-01: Uptime Check** - Mide el porcentaje de tiempo que el sistema está operativo. Se calcula dividiendo los health checks exitosos entre el total de checks en un período (típicamente 30 días). El sistema debe mantener al menos 99.95% de disponibilidad.

**FF-DISP-02: Service Health** - Evalúa la proporción de instancias sanas en todos los servicios. Calcula el ratio de instancias healthy vs total por servicio y promedia. Al menos 90% de las instancias deben estar sanas en todo momento.

### 4.2 Rendimiento

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-PERF-01** | Response Time P95 | < 2000ms | Atómica | Continua | Automatizada |
| **FF-PERF-02** | Throughput | ≥ 500 TPS | Atómica | Continua | Automatizada |
| **FF-PERF-03** | Load Test Results | Sin degradación | Holística | Activada (pre-release) | Automatizada |

**FF-PERF-01: Response Time P95** - Mide el percentil 95 de latencias de API en los últimos 5 minutos. El 95% de las requests deben completarse en menos de 2 segundos.

**FF-PERF-02: Throughput** - Mide las transacciones procesadas por segundo. El sistema debe sostener al menos 500 TPS en operación normal.

**FF-PERF-03: Load Test Results** - Se ejecuta en el pipeline CI/CD antes de cada release. Simula carga de 1000 TPS durante 30 minutos y valida que la latencia P95 se mantenga < 2s y el error rate < 1%.

### 4.3 Escalabilidad

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-ESCL-01** | Auto-scaling Response | < 2 min | Atómica | Activada (scaling event) | Automatizada |
| **FF-ESCL-02** | Linear Scalability | ≥ 0.8 eficiencia | Holística | Activada (semanal) | Automatizada |

**FF-ESCL-01: Auto-scaling Response** - Mide el tiempo promedio que toma escalar instancias cuando se detecta necesidad. El auto-scaling debe completarse en menos de 2 minutos desde que se activa.

**FF-ESCL-02: Linear Scalability** - Se ejecuta semanalmente en staging. Compara el throughput actual vs el esperado (baseline × replicas). La eficiencia debe ser ≥ 80%, indicando que duplicar recursos duplica (aproximadamente) la capacidad.

### 4.4 Seguridad

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-SEC-01** | Vulnerability Scan (SAST) | 0 críticas | Atómica | Activada (PR/deploy) | Automatizada |
| **FF-SEC-02** | OWASP Compliance | 100% controles | Holística | Activada (semanal) | Automatizada |
| **FF-SEC-03** | Penetration Test | Sin brechas críticas | Holística | Activada (trimestral) | Manual |

**FF-SEC-01: Vulnerability Scan** - Se ejecuta en cada PR y deploy. Escanea el código en busca de vulnerabilidades. No debe haber vulnerabilidades críticas y menos de 5 altas para aprobar.

**FF-SEC-02: OWASP Compliance** - Se ejecuta semanalmente. Verifica que el 100% de los controles OWASP Top 10 estén implementados (inyección, autenticación rota, exposición de datos, etc.).

**FF-SEC-03: Penetration Test** - Ejecutado por equipo de seguridad externo cada trimestre. El resultado se documenta en reporte de auditoría y no debe tener brechas críticas.

### 4.5 Resiliencia

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-RES-01** | Circuit Breaker Effectiveness | ≥ 95% aislados | Atómica | Continua | Automatizada |
| **FF-RES-02** | Recovery Time (MTTR) | < 5 min | Atómica | Activada (incidente) | Automatizada |
| **FF-RES-03** | Chaos Engineering Results | Sistema estable | Holística | Activada (mensual) | Automatizada |

**FF-RES-01: Circuit Breaker Effectiveness** - Mide qué porcentaje de fallos downstream fueron aislados por circuit breakers. Al menos 95% de los fallos deben ser contenidos sin propagarse.

**FF-RES-02: Recovery Time (MTTR)** - Se calcula después de cada incidente. El tiempo promedio de recuperación (Mean Time To Recovery) debe ser menor a 5 minutos.

**FF-RES-03: Chaos Engineering Results** - Se ejecuta mensualmente con Chaos Monkey/Litmus. Introduce fallos controlados y verifica que el sistema se mantiene estable. Al menos 95% de los experimentos deben pasar.

### 4.6 Tolerancia a Fallos

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-TOL-01** | Saga Completion Rate | ≥ 99.9% | Holística | Continua | Automatizada |
| **FF-TOL-02** | DLQ Pending Messages | < 100 | Atómica | Continua | Automatizada |

**FF-TOL-01: Saga Completion Rate** - Mide el porcentaje de sagas que terminan exitosamente (COMPLETED) o se compensan correctamente (COMPENSATED). Debe ser ≥ 99.9% para fortalecer la consistencia eventual.

**FF-TOL-02: DLQ Pending Messages** - Monitorea mensajes pendientes en Dead Letter Queues. Menos de 100 mensajes indica que los errores se están procesando a tiempo.

### 4.7 Auditabilidad

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-AUD-01** | Event Coverage | 100% | Atómica | Continua | Automatizada |
| **FF-AUD-02** | Log Integrity | 100% sin alteraciones | Holística | Activada (diario) | Automatizada |
| **FF-AUD-03** | Audit Trail Review | Cumplimiento regulatorio | Holística | Activada (trimestral) | Manual |

**FF-AUD-01: Event Coverage** - Verifica que el 100% de las transacciones tienen trail de auditoría completo. Cada transacción debe tener todos los eventos registrados.

**FF-AUD-02: Log Integrity** - Se ejecuta diariamente. Verifica la integridad de las cadenas de logs de auditoría (sin alteraciones, sin gaps). Usa verificación de hash para detectar modificaciones.

**FF-AUD-03: Audit Trail Review** - Ejecutado por equipo de compliance cada trimestre. Verifica que los registros cumplen requisitos de la Superintendencia Financiera.

### 4.8 Usabilidad

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-USA-01** | Task Success Rate | ≥ 95% | Holística | Continua | Automatizada |
| **FF-USA-02** | UX Error Rate | < 0.5/sesión | Atómica | Continua | Automatizada |
| **FF-USA-03** | SUS Score | ≥ 80 | Holística | Activada (trimestral) | Manual |

**FF-USA-01: Task Success Rate** - Mide el porcentaje de tareas completadas vs intentadas por usuarios en los últimos 7 días. Al menos 95% de las tareas iniciadas deben completarse exitosamente.

**FF-USA-02: UX Error Rate** - Mide el promedio de errores de usuario por sesión. Debe ser menor a 0.5 errores por sesión, indicando una interfaz intuitiva.

**FF-USA-03: SUS Score** - System Usability Scale survey ejecutado trimestralmente con usuarios reales. El score debe ser ≥ 80 (considerado "bueno" en la escala SUS).

### 4.9 Integrabilidad

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-INT-01** | API Contract Compliance | 100% | Atómica | Activada (deploy) | Automatizada |
| **FF-INT-02** | Integration Health | ≥ 95% | Holística | Continua | Automatizada |
| **FF-INT-03** | Contract Test Pass Rate | 100% | Atómica | Activada (PR) | Automatizada |

**FF-INT-01: API Contract Compliance** - Se ejecuta en cada deploy. Valida que el 100% de las APIs cumplen con su especificación OpenAPI (endpoints, schemas, códigos de respuesta).

**FF-INT-02: Integration Health** - Monitorea continuamente la salud de integraciones externas (bancos, PSE, proveedores). Al menos 95% deben estar operativas.

**FF-INT-03: Contract Test Pass Rate** - Tests Pact ejecutados en cada PR. Verifican que los cambios no rompen contratos con consumidores. Debe ser 100% para aprobar merge.

### 4.10 Observabilidad

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-OBS-01** | Metric Coverage | 100% servicios | Atómica | Activada (deploy) | Automatizada |
| **FF-OBS-02** | Trace Completeness | ≥ 99% | Holística | Continua | Automatizada |
| **FF-OBS-03** | Alert Response Time | < 5 min | Atómica | Activada (alerta) | Automatizada |

**FF-OBS-01: Metric Coverage** - Se valida en cada deploy. El 100% de los servicios deben exponer las métricas requeridas (latencia, throughput, errores, saturación).

**FF-OBS-02: Trace Completeness** - Verifica que ≥ 99% de las requests tienen trace distribuido completo (span desde ingress hasta todos los servicios downstream).

**FF-OBS-03: Alert Response Time** - Mide el tiempo promedio desde que se dispara una alerta hasta que es acknowledged. Debe ser < 5 minutos para facilitar una respuesta rápida a incidentes.

### 4.11 Consistencia de Datos

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-CON-01** | Balance Reconciliation | 0 discrepancias | Holística | Activada (diario) | Automatizada |
| **FF-CON-02** | Event Ordering | 100% ordenados | Atómica | Continua | Automatizada |

**FF-CON-01: Balance Reconciliation** - Se ejecuta diariamente (típicamente 2:00 AM). Compara saldos calculados desde eventos vs saldos en BD. Cero discrepancias indica consistencia perfecta.

**FF-CON-02: Event Ordering** - Verifica que el 100% de los event streams mantienen orden correcto. Eventos de una misma entidad deben procesarse en secuencia.

### 4.12 Trazabilidad

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-TRZ-01** | Transaction Chain Completeness | 100% | Holística | Activada (diario) | Automatizada |
| **FF-TRZ-02** | Report Generation Success | 100% | Atómica | Activada (batch) | Automatizada |
| **FF-TRZ-03** | Regulatory Compliance Audit | Sin hallazgos críticos | Holística | Activada (semestral) | Manual |

**FF-TRZ-01: Transaction Chain Completeness** - Se ejecuta diariamente. Verifica que el 100% de las transacciones tienen cadena de eventos completa (Created → Validated → Debited → Credited → Completed, o Failed si aplica).

**FF-TRZ-02: Report Generation Success** - Se valida después de cada ejecución batch. El 100% de los reportes programados deben generarse exitosamente.

**FF-TRZ-03: Regulatory Compliance Audit** - Auditoría realizada por Superintendencia Financiera cada semestre. Verifica cumplimiento de requisitos de trazabilidad y reportes regulatorios.

### 4.13 Adaptabilidad

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-ADP-01** | Plugin Deployment Time | < 1 hora | Atómica | Activada (deploy plugin) | Automatizada |
| **FF-ADP-02** | Plugin Hot-Reload Success | 100% sin downtime | Atómica | Activada (actualización) | Automatizada |
| **FF-ADP-03** | Plugin Isolation | 0 fallos propagados | Holística | Continua | Automatizada |
| **FF-ADP-04** | Third-Party SDK Usability | < 2 semanas integración | Holística | Activada (nueva integración) | Manual |

**FF-ADP-01: Plugin Deployment Time** - Se mide en cada despliegue de plugin. El tiempo promedio de deploy debe ser menor a 1 hora (desde commit hasta producción).

**FF-ADP-02: Plugin Hot-Reload Success** - Se valida en cada actualización. El 100% de las actualizaciones de plugins deben completarse sin downtime y pasar health checks.

**FF-ADP-03: Plugin Isolation** - Monitorea continuamente que el fallo de un plugin no afecte a otros. Cero fallos deben propagarse entre plugins.

**FF-ADP-04: Third-Party SDK Usability** - Se mide cuando un tercero completa su primera integración. Incluye encuesta de satisfacción y tiempo real. El tiempo debe ser < 2 semanas.

### 4.14 Resumen de Clasificación

| RNF | Atómicas | Holísticas | Continuas | Activadas | Automatizadas | Manuales |
|-----|----------|------------|-----------|-----------|---------------|----------|
| Disponibilidad | 1 | 1 | 2 | 0 | 2 | 0 |
| Rendimiento | 2 | 1 | 2 | 1 | 3 | 0 |
| Escalabilidad | 1 | 1 | 0 | 2 | 2 | 0 |
| Seguridad | 1 | 2 | 0 | 3 | 2 | 1 |
| Resiliencia | 2 | 1 | 1 | 2 | 3 | 0 |
| Tolerancia a Fallos | 1 | 1 | 2 | 0 | 2 | 0 |
| Auditabilidad | 1 | 2 | 1 | 2 | 2 | 1 |
| Usabilidad | 1 | 2 | 2 | 1 | 2 | 1 |
| Integrabilidad | 2 | 1 | 1 | 2 | 3 | 0 |
| Observabilidad | 2 | 1 | 1 | 2 | 3 | 0 |
| Consistencia | 1 | 1 | 1 | 1 | 2 | 0 |
| Trazabilidad | 1 | 2 | 0 | 3 | 2 | 1 |
| Adaptabilidad | 2 | 2 | 1 | 3 | 3 | 1 |
| **Total** | **18** | **18** | **14** | **22** | **31** | **5** |

---

### 4.15 Fitness Functions Arquitectónicas

Las fitness functions de las secciones anteriores (4.1-4.14) miden **qué tan bien funciona** el sistema (rendimiento, disponibilidad, seguridad). Las fitness functions arquitectónicas validan que **la estructura del sistema se mantenga** conforme a los patrones seleccionados.

**¿Por qué son necesarias?** Sin estas validaciones, el sistema puede degradarse arquitectónicamente sin que nadie lo detecte. Un desarrollador puede:
- Hacer llamadas directas entre dominios (violando DOMA)
- Agregar lógica de negocio que depende de infraestructura (violando Hexagonal)
- Crear plugins que dependen de otros plugins (violando Microkernel)

Las fitness functions arquitectónicas **detectan estas violaciones automáticamente** antes de que lleguen a producción.

---

#### 4.15.1 DOMA (Domain-Oriented Microservice Architecture)

| ID | Función Fitness | Qué Valida | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|------------|--------|---------|----------|----------------|
| **FF-ARCH-DOMA-01** | Gateway Bypass Detection | Que las llamadas entre dominios siempre pasen por el Gateway del dominio destino, nunca directamente a servicios internos | 0 violaciones | Holística | Continua | Automatizada |
| **FF-ARCH-DOMA-02** | Domain Data Ownership | Que ningún servicio acceda a la base de datos de otro dominio | 0 accesos cruzados | Atómica | Activada (PR) | Automatizada |
| **FF-ARCH-DOMA-03** | Cross-Domain Async Communication | Que la comunicación entre dominios sea vía eventos Kafka, no llamadas HTTP síncronas | 100% vía eventos | Holística | Activada (PR) | Automatizada |

**FF-ARCH-DOMA-01: Gateway Bypass Detection**

- **Propósito:** El principio "No Bypass" de DOMA establece que servicios de un dominio no pueden llamar directamente a servicios internos de otro dominio. Deben pasar por el Gateway del dominio destino.
- **Qué detecta:** Llamadas HTTP/gRPC donde el servicio origen pertenece al dominio A y el servicio destino es interno del dominio B (no es el gateway).
- **Cómo se implementa:** Análisis de logs del service mesh (Istio/Linkerd). Cada request tiene headers que identifican servicio origen y destino.
- **Ejemplo de violación:** El servicio `dispersion-batch-processor` llama directamente a `payments-transaction-service` en lugar de `payments-gateway`.

**FF-ARCH-DOMA-02: Domain Data Ownership**

- **Propósito:** Cada dominio es dueño de sus datos. El dominio Payments no puede hacer queries directos a la base de datos de Accounts.
- **Qué detecta:** Conexiones a base de datos o referencias a repositorios de otro dominio en el código.
- **Cómo se implementa:** Tests de arquitectura (ArchUnit en Java, dep-check en otros lenguajes) que validan que clases del paquete `payments.*` no importan clases del paquete `accounts.repository.*`.
- **Ejemplo de violación:** `PaymentService` tiene un `@Autowired AccountRepository` para consultar saldos directamente.

**FF-ARCH-DOMA-03: Cross-Domain Async Communication**

- **Propósito:** Dominios críticos deben comunicarse mediante eventos, no llamadas síncronas, para desacoplamiento y resiliencia.
- **Qué detecta:** Inyección de clientes HTTP hacia otros dominios donde debería usarse publicación de eventos.
- **Cómo se implementa:** Tests de arquitectura que verifican que ciertos dominios (ej: Dispersión) no tienen dependencias de clientes REST hacia otros dominios (ej: Payments).
- **Ejemplo de violación:** `DispersionService` inyecta `PaymentClient` y hace `paymentClient.createPayment()` en lugar de publicar evento `PayrollPaymentRequested`.

---

#### 4.15.2 Microkernel (Plugin Architecture)

| ID | Función Fitness | Qué Valida | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|------------|--------|---------|----------|----------------|
| **FF-ARCH-MK-01** | Core Size Stability | Que el core se mantenga pequeño y no crezca al agregar plugins | < 15 MB, crecimiento ≤ 5% entre releases | Atómica | Activada (release) | Automatizada |
| **FF-ARCH-MK-02** | Plugin Independence | Que ningún plugin dependa de otro plugin | 0 dependencias inter-plugin | Atómica | Activada (PR) | Automatizada |
| **FF-ARCH-MK-03** | Contract Adherence | Que plugins implementen interfaces del core, no extiendan clases concretas | 100% vía interfaces | Atómica | Activada (PR) | Automatizada |
| **FF-ARCH-MK-04** | No Direct External Integration | Que el core no contenga integraciones externas (SDKs de bancos, clientes HTTP) | 0 integraciones en core | Atómica | Activada (PR) | Automatizada |
| **FF-ARCH-MK-05** | Plugin Registry Completeness | Que todos los plugins desplegados estén registrados con metadata completa | 100% registrados | Holística | Continua | Automatizada |

**FF-ARCH-MK-01: Core Size Stability**

- **Propósito:** El patrón Microkernel requiere un core mínimo que solo contenga: interfaces de plugin, registry, y lifecycle manager. La lógica específica debe estar en plugins.
- **Qué detecta:** Crecimiento anormal del artifact del core que indica que se está agregando lógica que debería estar en un plugin.
- **Cómo se implementa:** Tracking del tamaño del JAR/artifact del core en cada release. Alerta si crece más del 5%.
- **Ejemplo de violación:** Un desarrollador agrega la lógica de validación de transferencias ACH directamente en el core en lugar de crear un plugin `ach-validation-plugin`.

**FF-ARCH-MK-02: Plugin Independence**

- **Propósito:** Los plugins deben ser unidades independientes. El plugin de Bancolombia no puede depender del plugin de Davivienda.
- **Qué detecta:** Imports o dependencias entre paquetes de diferentes plugins.
- **Cómo se implementa:** Tests de arquitectura que verifican que clases en `plugins.bancolombia.*` no importan clases de `plugins.davivienda.*`.
- **Ejemplo de violación:** El plugin de Bancolombia reutiliza una clase utilitaria del plugin de Davivienda: `import com.empresax.plugins.davivienda.utils.AccountValidator`.

**FF-ARCH-MK-03: Contract Adherence**

- **Propósito:** Los plugins deben acoplarse al core mediante interfaces (contratos), no mediante herencia de clases concretas. Esto permite evolucionar el core sin romper plugins.
- **Qué detecta:** Plugins que extienden clases concretas del core en lugar de implementar interfaces.
- **Cómo se implementa:** Análisis de herencia de clases en plugins. Verificar que implementan `PluginContract`, `PaymentProvider`, etc., no que extienden `AbstractPlugin`.
- **Ejemplo de violación:** `class BancolombiaPlugin extends AbstractCorePlugin` en lugar de `class BancolombiaPlugin implements PluginContract`.

**FF-ARCH-MK-04: No Direct External Integration**

- **Propósito:** El core debe ser agnóstico de proveedores externos. Las integraciones con bancos, PSE, DRUO, etc., deben estar encapsuladas en plugins.
- **Qué detecta:** Presencia de clientes HTTP, SDKs de terceros, o configuraciones de endpoints externos en el módulo core.
- **Cómo se implementa:** Búsqueda de patrones prohibidos en el código del core: `HttpClient`, `RestTemplate`, `@FeignClient`, imports de SDKs de bancos.
- **Ejemplo de violación:** El core contiene `BancolombiaHttpClient` para hacer llamadas al API del banco.

**FF-ARCH-MK-05: Plugin Registry Completeness**

- **Propósito:** El Plugin Registry debe ser la fuente de verdad de todos los plugins activos, su versión, estado de salud, y metadata.
- **Qué detecta:** Plugins desplegados que no están registrados, o plugins registrados con metadata incompleta.
- **Cómo se implementa:** Comparación entre plugins running en Kubernetes y entries en el Registry. Validación de campos requeridos (versión, owner, health endpoint).
- **Ejemplo de violación:** Se desplegó `plugin-nequi-v2.0` pero el Registry solo conoce `plugin-nequi-v1.5`.

---

#### 4.15.3 Hexagonal (Ports & Adapters)

| ID | Función Fitness | Qué Valida | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|------------|--------|---------|----------|----------------|
| **FF-ARCH-HEX-01** | Domain Purity | Que el domain layer no tenga dependencias de infraestructura (frameworks, BD, messaging) | 0 dependencias prohibidas | Atómica | Activada (PR) | Automatizada |
| **FF-ARCH-HEX-02** | Port Implementation | Que cada puerto (interface) tenga al menos un adaptador que lo implemente | 100% ports implementados | Atómica | Activada (PR) | Automatizada |
| **FF-ARCH-HEX-03** | Adapter Interchangeability | Que el código de aplicación use puertos (interfaces), no adaptadores (implementaciones) directamente | 0 referencias directas a adapters | Atómica | Activada (PR) | Automatizada |

**FF-ARCH-HEX-01: Domain Purity**

- **Propósito:** El domain layer debe contener solo lógica de negocio pura. No debe saber si los datos vienen de PostgreSQL, MongoDB, o un archivo. No debe saber si se comunica vía REST, gRPC, o eventos.
- **Qué detecta:** Imports de frameworks (Spring, Hibernate), anotaciones de persistencia (@Entity, @Column), clientes de mensajería (KafkaTemplate).
- **Cómo se implementa:** Tests de arquitectura que validan que clases en `domain.*` solo importan de `domain.*`, `java.*`, y librerías de utilidad pura.
- **Ejemplo de violación:** La entidad `Transaction` en el domain tiene `@Entity` y `@Column` de JPA.

**FF-ARCH-HEX-02: Port Implementation**

- **Propósito:** Los puertos definen contratos que el dominio necesita. Cada puerto debe tener al menos un adaptador que lo implemente, o el sistema no funcionará.
- **Qué detecta:** Interfaces en el paquete `ports` que no tienen ninguna clase que las implemente.
- **Cómo se implementa:** Análisis de reflection o AST para encontrar todas las interfaces marcadas como puertos y verificar que tienen implementaciones.
- **Ejemplo de violación:** Se define `interface NotificationPort` pero nadie implementa `class EmailNotificationAdapter implements NotificationPort`.

**FF-ARCH-HEX-03: Adapter Interchangeability**

- **Propósito:** Si el código de aplicación (use cases) referencia adaptadores directamente, no se pueden intercambiar. El código debe depender solo de los puertos.
- **Qué detecta:** Clases en `application.*` que importan clases de `adapters.*` en lugar de interfaces de `ports.*`.
- **Cómo se implementa:** Tests de arquitectura que validan que el paquete `application` no tiene dependencias hacia el paquete `adapters`.
- **Ejemplo de violación:** `TransferUseCase` inyecta `PostgresAccountRepository` directamente en lugar de `AccountRepository` (el puerto).

---

#### 4.15.4 CQRS (Command Query Responsibility Segregation)

| ID | Función Fitness | Qué Valida | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|------------|--------|---------|----------|----------------|
| **FF-ARCH-CQRS-01** | Command-Query Separation | Que los commands no retornen datos de negocio, solo confirmación | 0 commands retornando DTOs | Atómica | Activada (PR) | Automatizada |
| **FF-ARCH-CQRS-02** | Projection from Events | Que las proyecciones (read models) se construyan procesando eventos, no escribiendo directamente | 100% projections desde eventos | Atómica | Activada (PR) | Automatizada |
| **FF-ARCH-CQRS-03** | Event Sourcing Completeness | Que el estado actual pueda reconstruirse 100% desde los eventos | 0 discrepancias | Holística | Activada (diario) | Automatizada |

**FF-ARCH-CQRS-01: Command-Query Separation**

- **Propósito:** En CQRS, los commands modifican estado pero no retornan datos. Las queries leen datos pero no modifican estado. Si un command retorna datos, se está violando el principio.
- **Qué detecta:** Command handlers cuyo tipo de retorno es un DTO de negocio (`TransactionDTO`, `AccountResponse`) en lugar de `void`, `CommandResult`, o solo el ID.
- **Cómo se implementa:** Análisis de firmas de métodos en clases anotadas con `@CommandHandler`. El tipo de retorno debe estar en una lista permitida.
- **Ejemplo de violación:** `CreateTransferCommand` retorna `TransferDTO` con todos los detalles de la transferencia. Debería retornar solo `TransferId` y el cliente hace una query separada si necesita los detalles.

**FF-ARCH-CQRS-02: Projection from Events**

- **Propósito:** Las proyecciones (read models optimizados para queries) deben construirse procesando eventos del event store, no mediante escrituras directas a la base de datos de lectura.
- **Qué detecta:** Métodos en clases de proyección que escriben a la BD sin recibir un evento como parámetro.
- **Cómo se implementa:** Análisis de métodos en clases `@Projection`. Cada método que modifica el read model debe recibir un parámetro de tipo `*Event`.
- **Ejemplo de violación:** `AccountBalanceProjection.updateBalance(accountId, newBalance)` escribe directamente. Debería ser `AccountBalanceProjection.on(TransactionCompletedEvent event)`.

**FF-ARCH-CQRS-03: Event Sourcing Completeness**

- **Propósito:** Si usamos Event Sourcing, el estado actual de cualquier agregado debe poder reconstruirse 100% reproduciendo sus eventos. Si no coincide, hay un bug.
- **Qué detecta:** Discrepancias entre el estado actual almacenado y el estado reconstruido desde eventos.
- **Cómo se implementa:** Job batch nocturno que toma una muestra de aggregates, reconstruye su estado desde eventos, y compara con el estado actual en BD.
- **Ejemplo de violación:** Una cuenta tiene saldo actual de $1,000,000 en BD, pero al reproducir sus eventos (depósitos - retiros) el saldo calculado es $950,000. Indica que hubo una modificación directa que no generó evento.

---

#### 4.15.5 Event-Driven Architecture

| ID | Función Fitness | Qué Valida | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|------------|--------|---------|----------|----------------|
| **FF-ARCH-EDA-01** | Schema Compatibility | Que los cambios de schema de eventos sean backward compatible | 100% compatible | Atómica | Activada (PR/deploy) | Automatizada |
| **FF-ARCH-EDA-02** | Event Immutability | Que los eventos publicados nunca se modifiquen | 0 eventos alterados | Atómica | Continua | Automatizada |
| **FF-ARCH-EDA-03** | Event Ordering Guarantee | Que eventos de una misma entidad se procesen en orden | 100% ordenados por partition key | Holística | Continua | Automatizada |

**FF-ARCH-EDA-01: Schema Compatibility**

- **Propósito:** Cuando evoluciona el schema de un evento, los consumidores existentes deben poder seguir procesándolo. Los cambios deben ser backward compatible.
- **Qué detecta:** Schemas nuevos que romperían consumidores existentes (campos requeridos nuevos, campos eliminados, cambios de tipo).
- **Cómo se implementa:** Integración con Schema Registry de Kafka. Antes de deploy, se valida que el nuevo schema sea compatible con el nivel configurado (BACKWARD, FORWARD, FULL).
- **Ejemplo de violación:** El evento `TransactionCompleted` agrega un campo `newRequiredField` como requerido. Consumidores que no conocen ese campo fallarán al deserializar.

**FF-ARCH-EDA-02: Event Immutability**

- **Propósito:** Los eventos representan hechos que ya ocurrieron. Un hecho no puede cambiar. Si se modifica un evento después de publicado, se rompe la integridad del sistema.
- **Qué detecta:** Eventos cuyo contenido ha cambiado después de ser publicados (hash diferente al original).
- **Cómo se implementa:** Al publicar cada evento, se calcula y almacena un hash de su contenido. Periódicamente se verifica que el hash actual coincida.
- **Ejemplo de violación:** Un proceso "corrigió" el monto de un evento `PaymentProcessed` de $100 a $110 directamente en Kafka. Esto es inaceptable; debería publicarse un evento de corrección.

**FF-ARCH-EDA-03: Event Ordering Guarantee**

- **Propósito:** Eventos de una misma entidad (ej: misma cuenta) deben procesarse en orden. Si se procesan fuera de orden, el estado puede corromperse.
- **Qué detecta:** Eventos con el mismo partition key procesados fuera de orden por los consumidores.
- **Cómo se implementa:** Métricas de Kafka consumer lag y detección de out-of-order processing. Los eventos incluyen sequence number para detectar gaps.
- **Ejemplo de violación:** Para la cuenta 12345, el evento `Credited(+100)` se procesó antes que `Debited(-50)` aunque `Debited` ocurrió primero. El saldo intermedio fue incorrecto.

---

#### 4.15.6 Serverless Architecture

| ID | Función Fitness | Qué Valida | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|------------|--------|---------|----------|----------------|
| **FF-ARCH-SRV-01** | Function Statelessness | Que las funciones Lambda no almacenen estado local persistente | 0 estado local | Atómica | Activada (PR) | Automatizada |
| **FF-ARCH-SRV-02** | Idempotency Implementation | Que funciones críticas (pagos) implementen idempotencia | 100% funciones críticas | Atómica | Activada (PR) | Automatizada |
| **FF-ARCH-SRV-03** | Cold Start Performance | Que el cold start no degrade la experiencia de usuario | P95 < 3 segundos | Atómica | Continua | Automatizada |

**FF-ARCH-SRV-01: Function Statelessness**

- **Propósito:** Las funciones Lambda pueden ser terminadas y recreadas en cualquier momento. Si almacenan estado local, ese estado se pierde.
- **Qué detecta:** Código que almacena estado en variables estáticas, archivos locales persistentes, o caches en memoria que sobreviven entre invocaciones.
- **Cómo se implementa:** Análisis estático del código buscando patrones problemáticos: `static Map`, `static List`, escritura a `/tmp` de archivos no temporales.
- **Ejemplo de violación:** Una Lambda mantiene un `static Map<String, UserSession> sessionCache` que se pierde cuando AWS recicla la instancia.

**FF-ARCH-SRV-02: Idempotency Implementation**

- **Propósito:** AWS Lambda reintenta automáticamente invocaciones fallidas. Si una Lambda procesa pagos y no es idempotente, un reintento puede causar pago duplicado.
- **Qué detecta:** Funciones Lambda taggeadas como críticas (payment, dispersion, financial) que no implementan mecanismo de idempotencia.
- **Cómo se implementa:** Verificar que funciones críticas usan `aws-lambda-powertools` con idempotency habilitado, o implementan deduplicación manual con DynamoDB.
- **Ejemplo de violación:** La Lambda `process-payroll-payment` procesa un pago de nómina, tiene timeout, AWS reintenta, y se ejecuta el pago dos veces porque no verifica si ya se procesó.

**FF-ARCH-SRV-03: Cold Start Performance**

- **Propósito:** Cuando una Lambda se invoca después de estar inactiva, tiene un "cold start" donde se inicializa el runtime. Si es muy largo, afecta la experiencia del usuario.
- **Qué detecta:** Funciones Lambda cuyo P95 de cold start excede el umbral aceptable.
- **Cómo se implementa:** Métricas de CloudWatch para `InitDuration`. Alerta si P95 > 3 segundos.
- **Ejemplo de violación:** La Lambda `validate-transaction` tiene cold start de 8 segundos porque carga demasiadas dependencias. El usuario espera 8 segundos la primera vez que valida una transacción.

---

#### 4.15.7 Tabla de Trazabilidad: Patrón → Fitness Function → Herramienta

| Patrón | ID | Característica Validada | Fase | Herramienta Sugerida |
|--------|-----|------------------------|------|---------------------|
| **DOMA** | FF-ARCH-DOMA-01 | Gateway único, no bypass | Runtime | Service Mesh logs + Prometheus |
| | FF-ARCH-DOMA-02 | Data ownership por dominio | Build | ArchUnit / deptry |
| | FF-ARCH-DOMA-03 | Comunicación async entre dominios | Build | ArchUnit / custom linter |
| **Microkernel** | FF-ARCH-MK-01 | Core mínimo y estable | Release | CI/CD artifact analysis |
| | FF-ARCH-MK-02 | Plugins independientes | Build | ArchUnit / dependency graph |
| | FF-ARCH-MK-03 | Contratos vía interfaces | Build | ArchUnit / reflection tests |
| | FF-ARCH-MK-04 | Sin integraciones en core | Build | grep / custom linter |
| | FF-ARCH-MK-05 | Registry completo | Runtime | Health checks + reconciliation |
| **Hexagonal** | FF-ARCH-HEX-01 | Domain sin infraestructura | Build | ArchUnit / import analysis |
| | FF-ARCH-HEX-02 | Todos los ports implementados | Build | Reflection analysis |
| | FF-ARCH-HEX-03 | App usa ports, no adapters | Build | ArchUnit / dependency rules |
| **CQRS** | FF-ARCH-CQRS-01 | Commands no retornan datos | Build | AST analysis / ArchUnit |
| | FF-ARCH-CQRS-02 | Projections desde eventos | Build | Code review rules / linter |
| | FF-ARCH-CQRS-03 | Estado = replay de eventos | Runtime | Batch reconciliation job |
| **Event-Driven** | FF-ARCH-EDA-01 | Schemas backward compatible | Deploy | Confluent Schema Registry |
| | FF-ARCH-EDA-02 | Eventos inmutables | Runtime | Hash verification job |
| | FF-ARCH-EDA-03 | Orden de eventos asegurado | Runtime | Kafka consumer metrics |
| **Serverless** | FF-ARCH-SRV-01 | Funciones stateless | Build | Static analysis / ESLint rules |
| | FF-ARCH-SRV-02 | Funciones idempotentes | Build | Dependency check / code review |
| | FF-ARCH-SRV-03 | Cold start aceptable | Runtime | CloudWatch metrics |

---

#### 4.15.8 Resumen de Fitness Functions Arquitectónicas

| Patrón | Total | Atómicas | Holísticas | Continuas | Activadas | Automatizadas |
|--------|-------|----------|------------|-----------|-----------|---------------|
| DOMA | 3 | 1 | 2 | 1 | 2 | 3 |
| Microkernel | 5 | 4 | 1 | 1 | 4 | 5 |
| Hexagonal | 3 | 3 | 0 | 0 | 3 | 3 |
| CQRS | 3 | 2 | 1 | 0 | 3 | 3 |
| Event-Driven | 3 | 2 | 1 | 2 | 1 | 3 |
| Serverless | 3 | 3 | 0 | 1 | 2 | 3 |
| **Total Arquitectónicas** | **20** | **15** | **5** | **5** | **15** | **20** |

---
