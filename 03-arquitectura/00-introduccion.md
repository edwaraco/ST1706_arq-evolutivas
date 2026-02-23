## 3. Arquitectura Seleccionada

### 3.1 Estilo Arquitectónico: Arquitectura Híbrida Multi-Patrón

Se propone una arquitectura híbrida que combina múltiples estilos arquitectónicos, cada uno aplicado al contexto donde aporta mayor valor:

| Estilo | Aplicación |
|--------|------------|
| **Microservicios** | Dominios core del negocio (transacciones, billetera, cuentas) |
| **Event-Driven (EDA)** | Comunicación asíncrona y desacoplamiento entre servicios |
| **CQRS + Event Sourcing** | Dominios transaccionales críticos con requisitos de auditoría |
| **Microkernel (Plugin)** | Sistema de integraciones con terceros y pasarelas de pago |
| **Hexagonal (Ports & Adapters)** | Aislamiento del dominio y flexibilidad en integraciones externas |
| **Serverless** | Procesamiento batch y tareas programadas |

### 3.2 Justificación de la Selección

```mermaid
mindmap
  root((Arquitectura Híbrida))
    Microservicios
      Despliegue independiente
      Escalabilidad granular
      Equipos autónomos
      Tecnología heterogénea
    Event-Driven
      Desacoplamiento temporal
      Procesamiento asíncrono
      Resiliencia ante fallos
      Auditoría natural
    CQRS + Event Sourcing
      Optimización lecturas/escrituras
      Trazabilidad completa
      Auditoría inmutable
    Hexagonal
      Puertos como contratos
      Adaptadores intercambiables
      Dominio aislado
      Testabilidad
    Microkernel
      Plugins de terceros
      Adaptadores intercambiables
      Desarrollo externo/interno
      Hot-swappable
    Serverless
      Procesamiento batch
      Escala a cero
      Pago por uso
      Tareas programadas
```

### 3.3 Razones para esta Arquitectura

| Característica del Problema | Solución Arquitectónica |
|----------------------------|------------------------|
| 25M usuarios con picos de carga | Microservicios permiten escalar servicios específicos |
| Integraciones con terceros a demanda | EDA permite agregar consumidores sin modificar productores |
| Requisitos regulatorios de auditoría | Event Sourcing mantiene historial inmutable |
| Transacciones inmediatas vs diferidas | CQRS separa flujos síncronos y asíncronos |
| Múltiples canales (web, móvil, tablet) | API Gateway unificado con BFF (Backend for Frontend) |
| Detección de fraude en tiempo real | Event streaming permite análisis en tiempo real |
| **Heterogeneidad en integraciones** | **Microkernel permite plugins desarrollados por Empresa X o por terceros** |
| **APIs diversas de bancos (REST, SOAP, propietarias)** | **Hexagonal permite adaptadores específicos sin afectar el dominio** |
| **Procesamiento batch (cargas, reportes, nómina)** | **Serverless escala a cero y solo cobra por ejecución** |
| **Pagos masivos en fechas específicas** | **Serverless maneja picos de 20-30K transacciones sin infraestructura ociosa** |
