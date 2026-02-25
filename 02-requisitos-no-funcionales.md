## 2. Requisitos no funcionales

Los requisitos no funcionales se especifican usando **escenarios de atributos de calidad (QAS)** con el formato:
- **Fuente**: Origen del estímulo
- **Estímulo**: Evento o condición que llega al sistema
- **Artefacto**: Componente del sistema afectado
- **Entorno**: Condiciones bajo las cuales ocurre
- **Respuesta**: Comportamiento esperado del sistema
- **Medida**: Métrica cuantificable de la respuesta

### 2.1 Disponibilidad

#### Escenario QAS-DISP-01: Disponibilidad en operación normal

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Usuario (persona natural o empresa) |
| **Estímulo** | Solicitud de transferencia, consulta de saldo o pago |
| **Artefacto** | Sistema de transacciones (API Gateway, servicios core) |
| **Entorno** | Operación normal, 24/7 |
| **Respuesta** | El sistema procesa la solicitud exitosamente |
| **Medida** | Uptime ≥ 99.95% mensual (máximo 22 min downtime/mes) |

#### Escenario QAS-DISP-02: Disponibilidad ante fallo de zona

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Infraestructura cloud (AWS) |
| **Estímulo** | Fallo completo de una zona de disponibilidad |
| **Artefacto** | Cluster de servicios en la zona afectada |
| **Entorno** | Producción, hora pico |
| **Respuesta** | Failover automático a zona secundaria sin intervención manual |
| **Medida** | Tiempo de failover < 30 segundos, 0 transacciones perdidas |

**Tácticas arquitectónicas:**
- Despliegue multi-AZ con réplicas activas
- Health checks cada 10 segundos con auto-healing
- Circuit breakers para aislamiento de fallos
- Load balancer con health-aware routing

### 2.2 Rendimiento

#### Escenario QAS-PERF-01: Latencia en transacciones

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Usuario desde aplicación móvil/web |
| **Estímulo** | Solicitud de transferencia entre cuentas de bancos filiales |
| **Artefacto** | Transaction Service, Account Service |
| **Entorno** | Carga normal (1,000 TPS), red 4G/WiFi |
| **Respuesta** | Transacción completada y confirmada al usuario |
| **Medida** | P95 latencia < 2 segundos end-to-end |

#### Escenario QAS-PERF-02: Rendimiento en picos de nómina

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Sistema de nómina empresarial (batch) |
| **Estímulo** | Procesamiento de 30,000 pagos de nómina simultáneos |
| **Artefacto** | Payroll Service, funciones Lambda |
| **Entorno** | Pico de carga (días 15 y 30 de cada mes) |
| **Respuesta** | Todos los pagos procesados sin timeout ni errores |
| **Medida** | Throughput ≥ 500 TPS sostenido, completado en < 15 minutos |

**Tácticas arquitectónicas:**
- Caché distribuido (Redis) para consultas de saldo
- Connection pooling y prepared statements
- Procesamiento asíncrono para operaciones batch
- CDN para assets estáticos

### 2.3 Escalabilidad

#### Escenario QAS-ESCL-01: Escalado horizontal por demanda

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Monitoreo de infraestructura (Prometheus) |
| **Estímulo** | CPU > 70% o latencia P95 > 1.5s en Transaction Service |
| **Artefacto** | Pods de Transaction Service en Kubernetes |
| **Entorno** | Producción, incremento gradual de carga |
| **Respuesta** | Auto-scaling agrega instancias automáticamente |
| **Medida** | Nuevas instancias operativas en < 2 minutos |

#### Escenario QAS-ESCL-02: Crecimiento de base de usuarios

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Negocio (nuevos bancos filiales) |
| **Estímulo** | Incorporación de 10 millones de usuarios adicionales |
| **Artefacto** | Base de datos, servicios core, infraestructura |
| **Entorno** | Crecimiento planificado (trimestral) |
| **Respuesta** | Sistema absorbe carga sin degradación de rendimiento |
| **Medida** | Soporte de 25M → 35M usuarios sin cambios arquitectónicos |

**Tácticas arquitectónicas:**
- Horizontal Pod Autoscaler basado en métricas custom
- Particionamiento de datos por banco (tenant)
- Kafka con particiones escalables dinámicamente
- Base de datos con read replicas y sharding

### 2.4 Seguridad

#### Escenario QAS-SEG-01: Autenticación de usuario

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Usuario no autenticado |
| **Estímulo** | Intento de acceso a operación financiera |
| **Artefacto** | API Gateway, Auth Service |
| **Entorno** | Cualquier momento, cualquier canal |
| **Respuesta** | Sistema requiere autenticación MFA antes de proceder |
| **Medida** | 100% de operaciones financieras requieren MFA |

#### Escenario QAS-SEG-02: Ataque de inyección

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Actor malicioso externo |
| **Estímulo** | Intento de SQL injection o XSS en formularios |
| **Artefacto** | WAF, API Gateway, servicios backend |
| **Entorno** | Producción, ataque activo |
| **Respuesta** | Ataque bloqueado, request rechazado, incidente registrado |
| **Medida** | 0 vulnerabilidades OWASP Top 10 explotables |

#### Escenario QAS-SEG-03: Cifrado de datos sensibles

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Regulador (Superintendencia Financiera) |
| **Estímulo** | Auditoría de seguridad de datos |
| **Artefacto** | Bases de datos, comunicaciones, almacenamiento |
| **Entorno** | Datos en reposo y en tránsito |
| **Respuesta** | Todos los datos sensibles están cifrados |
| **Medida** | 100% cifrado TLS 1.3 en tránsito, AES-256 en reposo |

**Tácticas arquitectónicas:**
- OAuth 2.0 + OIDC con Keycloak
- WAF con reglas OWASP
- Tokenización de datos de tarjetas (PCI-DSS)
- Vault para gestión de secretos

### 2.5 Resiliencia

#### Escenario QAS-RES-01: Fallo de servicio externo

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Banco filial (sistema externo) |
| **Estímulo** | API del banco no responde (timeout) |
| **Artefacto** | Integration Service, Plugin de banco |
| **Entorno** | Producción, banco temporalmente no disponible |
| **Respuesta** | Circuit breaker se abre, transacciones se encolan |
| **Medida** | MTTR < 5 minutos, 0 transacciones perdidas |

#### Escenario QAS-RES-02: Recuperación ante crash

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Infraestructura (pod crash) |
| **Estímulo** | Transaction Service pod termina inesperadamente |
| **Artefacto** | Kubernetes, Transaction Service |
| **Entorno** | Producción, transacciones en vuelo |
| **Respuesta** | Kubernetes reinicia pod, transacciones se reintentan |
| **Medida** | Recuperación automática en < 30 segundos |

**Tácticas arquitectónicas:**
- Circuit Breaker con Resilience4j (umbral 50% fallos)
- Retry con backoff exponencial (máx 3 intentos)
- Bulkhead pattern para aislamiento de recursos
- Chaos Engineering mensual

### 2.6 Tolerancia a Fallos

#### Escenario QAS-TOL-01: Fallo parcial del sistema

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Fallo de componente (Fraud Detection Service) |
| **Estímulo** | Servicio de detección de fraude no disponible |
| **Artefacto** | Transaction Service, flujo de transferencias |
| **Entorno** | Producción, servicio no crítico caído |
| **Respuesta** | Sistema continúa operando con validación básica |
| **Medida** | 80% funcionalidad disponible, transacciones < $1M procesadas |

#### Escenario QAS-TOL-02: Fallo en transacción distribuida

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Error durante saga de transferencia |
| **Estímulo** | Fallo al acreditar cuenta destino después de debitar origen |
| **Artefacto** | Saga Orchestrator, Account Service |
| **Entorno** | Producción, transacción parcialmente completada |
| **Respuesta** | Saga ejecuta compensación automática |
| **Medida** | 100% de transacciones completadas o compensadas en < 1 minuto |

**Tácticas arquitectónicas:**
- Saga pattern con compensación automática
- Dead Letter Queue con alertas
- Idempotencia en todas las operaciones (idempotency key)
- Graceful degradation para servicios no críticos

### 2.7 Auditabilidad

#### Escenario QAS-AUD-01: Registro de operaciones

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Cualquier operación en el sistema |
| **Estímulo** | Transacción, cambio de configuración, acceso a datos |
| **Artefacto** | Audit Service, Event Store |
| **Entorno** | Todas las operaciones, todos los entornos |
| **Respuesta** | Evento de auditoría registrado con contexto completo |
| **Medida** | 100% de operaciones auditadas, latencia de registro < 100ms |

#### Escenario QAS-AUD-02: Consulta forense

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Auditor interno o externo |
| **Estímulo** | Solicitud de historial de transacciones de un usuario |
| **Artefacto** | Audit Service, Event Store |
| **Entorno** | Investigación de incidente |
| **Respuesta** | Sistema retorna historial completo con todos los detalles |
| **Medida** | Retención de 7 años, consulta en < 5 segundos |

**Tácticas arquitectónicas:**
- Event Sourcing para historial inmutable
- Timestamps con precisión de microsegundos (NTP sincronizado)
- Firma digital de eventos críticos
- Almacenamiento inmutable (WORM)

### 2.8 Usabilidad

#### Escenario QAS-USA-01: Completar transferencia

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Usuario nuevo (persona natural) |
| **Estímulo** | Intento de realizar primera transferencia |
| **Artefacto** | Aplicación móvil, flujo de transferencias |
| **Entorno** | Primera vez usando la app, sin entrenamiento |
| **Respuesta** | Usuario completa transferencia sin ayuda externa |
| **Medida** | Task Success Rate ≥ 95%, tiempo < 2 minutos |

#### Escenario QAS-USA-02: Accesibilidad

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Usuario con discapacidad visual |
| **Estímulo** | Navegación con screen reader |
| **Artefacto** | Aplicación web y móvil |
| **Entorno** | Uso de tecnología asistiva |
| **Respuesta** | Todas las funciones accesibles via screen reader |
| **Medida** | Conformidad WCAG 2.1 AA, 0 barreras críticas |

**Tácticas arquitectónicas:**
- Design System con componentes accesibles
- Responsive design (breakpoints: mobile, tablet, desktop)
- Feedback inmediato (loading states, confirmaciones)
- Onboarding contextual

### 2.9 Integrabilidad

#### Escenario QAS-INT-01: Integración de nuevo banco

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Equipo de desarrollo de Empresa X |
| **Estímulo** | Requerimiento de integrar nuevo banco filial |
| **Artefacto** | Plugin Engine, Bank Adapter |
| **Entorno** | Desarrollo, nuevo banco con API REST |
| **Respuesta** | Nuevo plugin desarrollado, probado y desplegado |
| **Medida** | Tiempo de integración < 2 semanas |

#### Escenario QAS-INT-02: Integración de tercero externo

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Tercero (empresa de servicios públicos) |
| **Estímulo** | Tercero quiere integrarse para recibir pagos |
| **Artefacto** | Plugin Engine, SDK de terceros |
| **Entorno** | Tercero desarrolla su propio plugin |
| **Respuesta** | Tercero puede desarrollar e integrar su plugin |
| **Medida** | SDK disponible, sandbox funcional, docs completa |

**Tácticas arquitectónicas:**
- API Gateway con versionamiento semántico
- Contratos OpenAPI 3.0 / AsyncAPI 2.0
- SDK en múltiples lenguajes (Java, Python, Node.js)
- Sandbox de pruebas aislado

### 2.10 Observabilidad

#### Escenario QAS-OBS-01: Detección de anomalías

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Sistema de monitoreo (Prometheus) |
| **Estímulo** | Incremento anómalo en latencia de Transaction Service |
| **Artefacto** | Alerting system, dashboards |
| **Entorno** | Producción, degradación gradual |
| **Respuesta** | Alerta generada y enviada al equipo de operaciones |
| **Medida** | MTTD < 1 minuto, alerta con contexto suficiente |

#### Escenario QAS-OBS-02: Troubleshooting distribuido

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Ingeniero de soporte |
| **Estímulo** | Reporte de transacción fallida por usuario |
| **Artefacto** | Distributed tracing, logs centralizados |
| **Entorno** | Investigación de incidente |
| **Respuesta** | Ingeniero puede rastrear request a través de todos los servicios |
| **Medida** | Trace completo disponible en < 30 segundos |

**Tácticas arquitectónicas:**
- Métricas RED (Rate, Errors, Duration) por servicio
- Logging estructurado con correlation ID
- Distributed tracing con Jaeger
- Dashboards de salud por dominio

### 2.11 Consistencia de Datos

#### Escenario QAS-CON-01: Consistencia en transferencias

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Usuario realizando transferencia |
| **Estímulo** | Transferencia de $100,000 entre cuentas |
| **Artefacto** | Transaction Service, Account Service |
| **Entorno** | Producción, operación normal |
| **Respuesta** | Saldo origen decrementado = saldo destino incrementado |
| **Medida** | 0 inconsistencias, balance total invariante |

#### Escenario QAS-CON-02: Reconciliación diaria

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Proceso batch nocturno |
| **Estímulo** | Ejecución de reconciliación a las 2:00 AM |
| **Artefacto** | Reconciliation Service, bases de datos |
| **Entorno** | Batch, baja carga |
| **Respuesta** | Discrepancias detectadas y reportadas |
| **Medida** | 100% de cuentas reconciliadas, discrepancias < 0.001% |

**Tácticas arquitectónicas:**
- Event Sourcing como fuente de verdad
- Saga pattern con compensación
- Reconciliación batch diaria
- Validación de invariantes en cada operación

### 2.12 Trazabilidad

#### Escenario QAS-TRZ-01: Trazabilidad de transacción

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Regulador (Superintendencia Financiera) |
| **Estímulo** | Solicitud de rastreo de transacción específica |
| **Artefacto** | Event Store, Audit Service |
| **Entorno** | Auditoría regulatoria |
| **Respuesta** | Sistema provee cadena completa de eventos de la transacción |
| **Medida** | Trazabilidad completa desde origen hasta destino final |

#### Escenario QAS-TRZ-02: Generación de extractos

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Proceso batch trimestral |
| **Estímulo** | Generación de extractos para bancos filiales |
| **Artefacto** | Reporting Service, Event Store |
| **Entorno** | Fin de trimestre, proceso programado |
| **Respuesta** | Extractos generados con todos los movimientos del período |
| **Medida** | 100% de movimientos incluidos, generación < 4 horas |

#### Escenario QAS-TRZ-03: Reporte a Superintendencia

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Proceso batch semestral |
| **Estímulo** | Generación de reporte regulatorio |
| **Artefacto** | Reporting Service, bases de datos |
| **Entorno** | Fin de semestre, requisito legal |
| **Respuesta** | Reporte consolidado con formato requerido |
| **Medida** | 100% de transacciones reportadas, formato válido |

**Tácticas arquitectónicas:**
- Event Sourcing para historial inmutable
- Correlation ID en toda la cadena de eventos
- Projections optimizadas para reportes
- Serverless (Lambda) para generación batch

### 2.13 Adaptabilidad

#### Escenario QAS-ADP-01: Nuevo tipo de pasarela de pago

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Negocio (alianza con nueva pasarela) |
| **Estímulo** | Requerimiento de integrar Google Pay |
| **Artefacto** | Plugin Engine, Payment Gateway plugins |
| **Entorno** | Sistema en producción |
| **Respuesta** | Nuevo plugin desplegado sin modificar core del sistema |
| **Medida** | Integración sin downtime, sin cambios en servicios existentes |

#### Escenario QAS-ADP-02: Tercero desarrolla su plugin

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Empresa de servicios públicos (EPM) |
| **Estímulo** | EPM quiere desarrollar su propio plugin de pagos |
| **Artefacto** | Plugin SDK, Plugin Registry |
| **Entorno** | Desarrollo externo, sandbox |
| **Respuesta** | EPM desarrolla, prueba y despliega su plugin |
| **Medida** | 0 dependencia del equipo de Empresa X para desarrollo |

#### Escenario QAS-ADP-03: Actualización de plugin sin downtime

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Operador del sistema |
| **Estímulo** | Nueva versión de plugin de banco disponible |
| **Artefacto** | Plugin Engine, Plugin Loader |
| **Entorno** | Producción, tráfico activo |
| **Respuesta** | Plugin actualizado con hot-reload |
| **Medida** | 0 downtime, rollback automático si health check falla |

**Tácticas arquitectónicas:**
- Microkernel architecture para plugins
- Contratos de interfaz estables (IPaymentGateway, IThirdParty)
- Hot-reload de plugins sin reinicio
- Plugin sandbox con aislamiento de recursos
- SDK con generación de código desde OpenAPI

### 2.14 Modificabilidad

#### Escenario QAS-MOD-01: Agregar nuevo banco filial

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Equipo de desarrollo |
| **Estímulo** | Requerimiento de integrar nuevo banco (ej: Banco de Bogotá) |
| **Artefacto** | Plugin Engine, adaptadores de banco |
| **Entorno** | Sistema en producción con 4 bancos existentes |
| **Respuesta** | Nuevo banco integrado sin modificar servicios core |
| **Medida** | Tiempo de integración < 2 semanas, 0 cambios en core services |

#### Escenario QAS-MOD-02: Cambiar proveedor de base de datos

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Decisión de arquitectura |
| **Estímulo** | Migración de PostgreSQL a CockroachDB por escalabilidad global |
| **Artefacto** | Adaptadores de persistencia (Hexagonal) |
| **Entorno** | Sistema en producción |
| **Respuesta** | Migración sin cambiar lógica de negocio |
| **Medida** | 0 cambios en domain layer, solo reemplazo de adaptador |

#### Escenario QAS-MOD-03: Evolución de reglas de negocio

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Regulador (nueva normativa) |
| **Estímulo** | Cambio en límites de transferencia por tipo de cuenta |
| **Artefacto** | Domain Services, reglas de negocio |
| **Entorno** | Sistema en producción |
| **Respuesta** | Reglas actualizadas sin afectar integraciones ni infraestructura |
| **Medida** | Cambio aislado en domain layer, deploy en < 1 día |

**Tácticas arquitectónicas:**
- Hexagonal Architecture (Ports & Adapters) para aislar dominio
- Microkernel para extensibilidad via plugins
- Contratos estables entre capas (interfaces)
- Feature flags para activación gradual

### 2.15 Testabilidad

#### Escenario QAS-TEST-01: Probar lógica de negocio sin infraestructura

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Desarrollador escribiendo tests unitarios |
| **Estímulo** | Validar reglas de transferencia entre cuentas |
| **Artefacto** | Domain layer (Transaction, Account entities) |
| **Entorno** | Desarrollo, CI/CD pipeline |
| **Respuesta** | Tests ejecutan sin BD, sin Kafka, sin servicios externos |
| **Medida** | 100% domain testeable con mocks, ejecución < 1 segundo |

#### Escenario QAS-TEST-02: Probar integración con banco en aislamiento

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Desarrollador de plugin |
| **Estímulo** | Validar plugin de Bancolombia sin conectar al banco real |
| **Artefacto** | Plugin de banco, contract tests |
| **Entorno** | Desarrollo, sandbox |
| **Respuesta** | Plugin testeable con stubs que simulan respuestas del banco |
| **Medida** | Cobertura ≥ 80% del plugin, 0 dependencias de servicios reales |

#### Escenario QAS-TEST-03: Validar flujo completo end-to-end

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Pipeline de CI/CD |
| **Estímulo** | PR listo para merge a main |
| **Artefacto** | Sistema completo en ambiente de staging |
| **Entorno** | Pre-producción con datos sintéticos |
| **Respuesta** | Suite de tests E2E ejecuta y valida flujos críticos |
| **Medida** | Tests E2E completos en < 10 minutos, 0 flaky tests |

**Tácticas arquitectónicas:**
- Hexagonal: domain sin dependencias de infraestructura (mockeable)
- Dependency Injection para intercambiar implementaciones
- Contract Testing (Pact) para integraciones
- Testcontainers para tests de integración con BD real

---

### 2.16 Marco Regulatorio Colombiano

El sistema debe cumplir con el marco regulatorio de la Superintendencia Financiera de Colombia (SFC). A continuación se detallan las principales normativas aplicables:

#### Circulares y Normativas Clave

| Normativa | Descripción | Impacto en la Arquitectura |
|-----------|-------------|---------------------------|
| **Circular Básica Jurídica (C.E. 029/2014)** | Recopila y actualiza instrucciones legales para entidades vigiladas, implementando estándares internacionales de la OCDE | Requiere logs de auditoría inmutables, segregación de funciones, gobierno corporativo |
| **Circular Externa 007/2018** | Requisitos mínimos para gestión de riesgo de ciberseguridad en entidades financieras | MFA obligatorio, cifrado TLS 1.2+, gestión de vulnerabilidades, SIEM, SOC |
| **SARLAFT (Circular Externa 055/2016)** | Sistema de Administración del Riesgo de Lavado de Activos y Financiación del Terrorismo | Monitoreo de transacciones inusuales, reportes ROS a UIAF, validación de listas restrictivas |
| **Circular Externa 042/2012** | Requisitos mínimos de seguridad y calidad para canales electrónicos (incluyendo banca móvil) | Autenticación fuerte, cifrado de información confidencial, notificaciones de transacciones |
| **CENIT (ACH Colombia)** | Sistema de Compensación Electrónica Nacional Interbancaria operado por Banco de la República | Integración con códigos de compensación bancaria, procesamiento de transferencias interbancarias |

#### Reportes Regulatorios Obligatorios

| Reporte | Frecuencia | Formato | Destino | Fundamento Legal |
|---------|------------|---------|---------|------------------|
| Reporte de Operaciones Sospechosas (ROS) | Inmediato (< 24h) | XML vía SIREL | UIAF | Circular 055/2016 (SARLAFT) |
| Ausencia de ROS (AROS) | Trimestral | XML vía SIREL | UIAF | Reglamentación UIAF |
| Reporte de Disponibilidad de Canales | Mensual | Excel/CSV | SFC | Circular 007/2018 |
| Informe de Incidentes de Ciberseguridad | Inmediato | Plataforma SFC | SFC | Circular 007/2018 |
| Informes de Gestión de Riesgos | Semestral | PDF + Anexos | SFC | Circular Básica Jurídica |

#### Implicaciones Arquitectónicas

1. **Event Sourcing obligatorio**: Los eventos inmutables satisfacen el requisito de trazabilidad completa exigido por la Circular 029/2014 para auditoría y gobierno corporativo.

2. **Dominio Jurídico/Compliance**: El dominio transversal de Jurídico consume eventos de todos los dominios para:
   - Detectar operaciones inusuales (SARLAFT - Circular 055/2016)
   - Generar reportes en formato XML para UIAF vía plataforma SIREL
   - Mantener retención de datos por 10 años (requisito legal colombiano)
   - Validación contra listas restrictivas (OFAC, ONU, listas locales)

3. **Monitoreo de Fraude (SARLAFT)**: El dominio Antifraude implementa reglas basadas en:
   - Umbrales de montos según Circular 055/2016
   - Identificación de beneficiarios reales (Beneficial Owner)
   - Clasificación de PEPs (Personas Expuestas Políticamente)
   - Patrones de comportamiento inusual

4. **Gestión de Ciberseguridad (Circular 007/2018)**:
   - **Prevención**: Controles de seguridad de información, políticas y procedimientos
   - **Protección y Detección**: SIEM para eventos de ciberseguridad, SOC
   - **Respuesta y Comunicación**: Notificación a clientes sobre incidentes
   - **Recuperación y Aprendizaje**: Planes de resiliencia, continuidad del negocio

5. **Cifrado y Seguridad**:
   - TLS 1.3 en tránsito (supera requisito mínimo de TLS 1.2 de Circular 007/2018)
   - AES-256 en reposo
   - Tokenización de datos sensibles (PCI-DSS + Circular 042/2012)
   - MFA obligatorio (Circular 007/2018 + Circular 042/2012)

6. **Integración CENIT**: Adaptador específico para Sistema de Compensación Electrónica Nacional Interbancaria:
   - Códigos de compensación bancaria estandarizados
   - Procesamiento de transferencias ACH según reglamentación Banco de la República
   - Ventanas de compensación definidas por CENIT

#### Escenarios QAS Regulatorios

##### Escenario QAS-REG-01: Reporte de Operación Sospechosa (ROS)

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Antifraude Service (detección automática SARLAFT) |
| **Estímulo** | Transacción supera umbral de monitoreo o muestra patrón inusual |
| **Artefacto** | Compliance Service, UIAF Integration (SIREL) |
| **Entorno** | Producción, detección en tiempo real |
| **Respuesta** | ROS generado en formato XML y enviado a UIAF vía plataforma SIREL |
| **Medida** | 100% de operaciones sospechosas reportadas en < 24 horas según Circular 055/2016 |

##### Escenario QAS-REG-02: Notificación de Incidente de Ciberseguridad

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | SIEM / SOC (sistema de monitoreo) |
| **Estímulo** | Detección de incidente de ciberseguridad que afecta confidencialidad o integridad |
| **Artefacto** | Security Service, SFC Integration |
| **Entorno** | Producción, incidente activo |
| **Respuesta** | Notificación inmediata a SFC y a consumidores financieros afectados |
| **Medida** | Reporte a SFC en < 2 horas, notificación a clientes en < 24 horas según Circular 007/2018 |

##### Escenario QAS-REG-03: Procesamiento vía CENIT

| Elemento | Descripción |
|----------|-------------|
| **Fuente** | Usuario solicitando transferencia interbancaria |
| **Estímulo** | Transferencia entre bancos participantes de CENIT |
| **Artefacto** | ACH Service, CENIT Adapter |
| **Entorno** | Producción, horario de operación CENIT |
| **Respuesta** | Transacción procesada usando códigos de compensación estándar |
| **Medida** | Confirmación de compensación en ventanas definidas por Banco de la República |

**Tácticas arquitectónicas:**
- Dominio Jurídico/Compliance como consumidor pasivo de eventos de todos los dominios
- Funciones Lambda serverless para generación de reportes batch regulatorios
- Integración con SIREL (UIAF) mediante API para envío de ROS en formato XML
- S3 bucket con retención de 10 años y políticas WORM para cumplimiento legal
- SNS para notificaciones de eventos críticos (ROS, incidentes de ciberseguridad)
- SIEM centralizado con Elasticsearch para cumplimiento de Circular 007/2018
- Adaptador CENIT para integración con sistema ACH del Banco de la República

> **Nota**: Las circulares se actualizan periódicamente. Este documento refleja el estado regulatorio a febrero 2026. Se recomienda validar con el área de Cumplimiento de la organización y consultar las fuentes oficiales de la [Superintendencia Financiera de Colombia](https://www.superfinanciera.gov.co/), [UIAF](https://www.uiaf.gov.co/) y [Banco de la República](https://www.banrep.gov.co/).

#### Referencias Regulatorias

**Superintendencia Financiera de Colombia:**
- [Circular Básica Jurídica C.E. 029/2014](https://www.superfinanciera.gov.co/publicaciones/10083443/normativanormativa-generalcircular-basica-juridica-ce-10083443/)
- [Circular Externa 007/2018 - Ciberseguridad](https://www.fundacionmicrofinanzasbbva.org/revistaprogreso/wp-content/uploads/2018/05/Col-CE-007-ciberseguridad.pdf)
- [Circular Externa 042/2012 - Canales Electrónicos](https://normativa.colpensiones.gov.co/colpens/docs/circular_superfinanciera_0042_2012.htm)

**UIAF (Unidad de Información y Análisis Financiero):**
- [SARLAFT - Circular Externa 055/2016](https://www.uiaf.gov.co/sistema-nacional-ala-cft/ros-reporte-de-operacion-sospechosa)
- [Reporte de Operaciones Sospechosas (ROS)](https://www.uiaf.gov.co/sites/default/files/inline-images/Anexo%201%20Reporte%20de%20Operaciones%20Sospechosas%20ROS.pdf)

**Banco de la República:**
- [Sistema CENIT (ACH Colombia)](https://www.banrep.gov.co/en/payment-systems/national-interbank-electronic-clearing-system-cenit)
- [Reglamentación CENIT](https://www.banrep.gov.co/es/contenidos/reglamentacion-ach-cenit)
- [Códigos de Compensación Bancaria](https://www.banrep.gov.co/es/sistemas-pago/cenit/codigos-compensacion)

---
