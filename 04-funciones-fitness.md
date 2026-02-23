## 4. Funciones Fitness

Las funciones fitness son métricas que validan que la arquitectura mantiene sus características deseadas a lo largo del tiempo.

### 4.0 Clasificación de Funciones Fitness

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

### 4.1 Disponibilidad

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-DISP-01** | Uptime Check | ≥ 99.95% mensual | Atómica | Continua | Automatizada |
| **FF-DISP-02** | Service Health | ≥ 90% instancias sanas | Holística | Continua | Automatizada |

```python
# FF-DISP-01: Uptime Check [Atómica | Continua | Automatizada]
def fitness_uptime(period_days=30):
    total_checks = get_health_checks_count(period_days)
    successful_checks = get_successful_checks_count(period_days)
    uptime_percentage = (successful_checks / total_checks) * 100
    return uptime_percentage >= 99.95

# FF-DISP-02: Service Health [Holística | Continua | Automatizada]
def fitness_service_health():
    services = get_all_services()
    healthy_ratio = sum(s.healthy_instances / s.total_instances for s in services) / len(services)
    return healthy_ratio >= 0.90
```

### 4.2 Rendimiento

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-PERF-01** | Response Time P95 | < 2000ms | Atómica | Continua | Automatizada |
| **FF-PERF-02** | Throughput | ≥ 500 TPS | Atómica | Continua | Automatizada |
| **FF-PERF-03** | Load Test Results | Sin degradación | Holística | Activada (pre-release) | Automatizada |

```python
# FF-PERF-01: Response Time P95 [Atómica | Continua | Automatizada]
def fitness_response_time_p95():
    latencies = get_api_latencies(last_minutes=5)
    p95 = percentile(latencies, 95)
    return p95 < 2000

# FF-PERF-02: Throughput [Atómica | Continua | Automatizada]
def fitness_throughput():
    tps = get_transactions_per_second(last_minutes=1)
    return tps >= 500

# FF-PERF-03: Load Test Results [Holística | Activada | Automatizada]
def fitness_load_test():
    """Se ejecuta en pipeline de CI/CD antes de release"""
    results = run_load_test(duration_minutes=30, target_tps=1000)
    return results.p95_latency < 2000 and results.error_rate < 0.01
```

### 4.3 Escalabilidad

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-ESCL-01** | Auto-scaling Response | < 2 min | Atómica | Activada (scaling event) | Automatizada |
| **FF-ESCL-02** | Linear Scalability | ≥ 0.8 eficiencia | Holística | Activada (semanal) | Automatizada |

```python
# FF-ESCL-01: Auto-scaling Response [Atómica | Activada | Automatizada]
def fitness_autoscaling_response():
    scaling_events = get_scaling_events(last_days=7)
    if not scaling_events:
        return True
    avg_scale_time = mean([e.time_to_scale for e in scaling_events])
    return avg_scale_time < 120  # seconds

# FF-ESCL-02: Linear Scalability [Holística | Activada | Automatizada]
def fitness_linear_scalability():
    """Se ejecuta semanalmente en ambiente de staging"""
    baseline_tps = get_baseline_throughput()
    current_replicas = get_current_replicas()
    expected_tps = baseline_tps * current_replicas
    actual_tps = get_current_throughput()
    efficiency = actual_tps / expected_tps
    return efficiency >= 0.8
```

### 4.4 Seguridad

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-SEC-01** | Vulnerability Scan (SAST) | 0 críticas | Atómica | Activada (PR/deploy) | Automatizada |
| **FF-SEC-02** | OWASP Compliance | 100% controles | Holística | Activada (semanal) | Automatizada |
| **FF-SEC-03** | Penetration Test | Sin brechas críticas | Holística | Activada (trimestral) | Manual |

```python
# FF-SEC-01: Vulnerability Scan [Atómica | Activada | Automatizada]
def fitness_vulnerability_scan():
    """Se ejecuta en cada PR y deploy"""
    scan_results = run_security_scan()
    critical = scan_results.count_by_severity('CRITICAL')
    high = scan_results.count_by_severity('HIGH')
    return critical == 0 and high < 5

# FF-SEC-02: OWASP Compliance [Holística | Activada | Automatizada]
def fitness_owasp_compliance():
    """Se ejecuta semanalmente"""
    owasp_controls = get_owasp_top10_controls()
    implemented = sum(1 for c in owasp_controls if c.is_implemented)
    return (implemented / len(owasp_controls)) == 1.0

# FF-SEC-03: Penetration Test [Holística | Activada | Manual]
# Ejecutado por equipo de seguridad externo cada trimestre
# Resultado documentado en reporte de auditoría
```

### 4.5 Resiliencia

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-RES-01** | Circuit Breaker Effectiveness | ≥ 95% aislados | Atómica | Continua | Automatizada |
| **FF-RES-02** | Recovery Time (MTTR) | < 5 min | Atómica | Activada (incidente) | Automatizada |
| **FF-RES-03** | Chaos Engineering Results | Sistema estable | Holística | Activada (mensual) | Automatizada |

```python
# FF-RES-01: Circuit Breaker Effectiveness [Atómica | Continua | Automatizada]
def fitness_circuit_breaker():
    failures = get_downstream_failures(last_hours=24)
    if not failures:
        return True
    isolated = sum(1 for f in failures if f.was_isolated)
    return (isolated / len(failures)) >= 0.95

# FF-RES-02: Recovery Time [Atómica | Activada | Automatizada]
def fitness_recovery_time():
    """Se calcula después de cada incidente"""
    incidents = get_incidents(last_days=30)
    if not incidents:
        return True
    avg_mttr = mean([i.recovery_time for i in incidents])
    return avg_mttr < 300  # seconds

# FF-RES-03: Chaos Engineering Results [Holística | Activada | Automatizada]
def fitness_chaos_engineering():
    """Se ejecuta mensualmente con Chaos Monkey/Litmus"""
    experiments = get_chaos_experiments(last_month=1)
    passed = sum(1 for e in experiments if e.system_remained_stable)
    return (passed / len(experiments)) >= 0.95 if experiments else True
```

### 4.6 Tolerancia a Fallos

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-TOL-01** | Saga Completion Rate | ≥ 99.9% | Holística | Continua | Automatizada |
| **FF-TOL-02** | DLQ Pending Messages | < 100 | Atómica | Continua | Automatizada |

```python
# FF-TOL-01: Saga Completion Rate [Holística | Continua | Automatizada]
def fitness_saga_completion():
    sagas = get_sagas(last_days=1)
    if not sagas:
        return True
    completed_or_compensated = sum(1 for s in sagas if s.status in ['COMPLETED', 'COMPENSATED'])
    return (completed_or_compensated / len(sagas)) >= 0.999

# FF-TOL-02: DLQ Processing [Atómica | Continua | Automatizada]
def fitness_dlq_processing():
    dlq_messages = get_dlq_pending_count()
    return dlq_messages < 100
```

### 4.7 Auditabilidad

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-AUD-01** | Event Coverage | 100% | Atómica | Continua | Automatizada |
| **FF-AUD-02** | Log Integrity | 100% sin alteraciones | Holística | Activada (diario) | Automatizada |
| **FF-AUD-03** | Audit Trail Review | Cumplimiento regulatorio | Holística | Activada (trimestral) | Manual |

```python
# FF-AUD-01: Event Coverage [Atómica | Continua | Automatizada]
def fitness_audit_coverage():
    transactions = get_transactions(last_days=1)
    if not transactions:
        return True
    audited = sum(1 for t in transactions if t.has_complete_audit_trail)
    return (audited / len(transactions)) == 1.0

# FF-AUD-02: Log Integrity [Holística | Activada | Automatizada]
def fitness_log_integrity():
    """Se ejecuta diariamente"""
    log_chains = get_audit_log_chains(last_days=1)
    if not log_chains:
        return True
    valid_chains = sum(1 for c in log_chains if verify_chain_integrity(c))
    return (valid_chains / len(log_chains)) == 1.0

# FF-AUD-03: Audit Trail Review [Holística | Activada | Manual]
# Ejecutado por equipo de compliance cada trimestre
# Verifica que los registros cumplen requisitos de Superintendencia
```

### 4.8 Usabilidad

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-USA-01** | Task Success Rate | ≥ 95% | Holística | Continua | Automatizada |
| **FF-USA-02** | UX Error Rate | < 0.5/sesión | Atómica | Continua | Automatizada |
| **FF-USA-03** | SUS Score | ≥ 80 | Holística | Activada (trimestral) | Manual |

```python
# FF-USA-01: Task Success Rate [Holística | Continua | Automatizada]
def fitness_task_success():
    user_sessions = get_user_sessions(last_days=7)
    if not user_sessions:
        return True
    successful_tasks = sum(s.completed_tasks for s in user_sessions)
    total_tasks = sum(s.attempted_tasks for s in user_sessions)
    return (successful_tasks / total_tasks) >= 0.95 if total_tasks > 0 else True

# FF-USA-02: Error Rate UX [Atómica | Continua | Automatizada]
def fitness_ux_error_rate():
    sessions = get_user_sessions(last_days=1)
    if not sessions:
        return True
    avg_errors = mean([s.user_errors for s in sessions])
    return avg_errors < 0.5

# FF-USA-03: SUS Score [Holística | Activada | Manual]
# System Usability Scale survey ejecutado trimestralmente
# Requiere participación de usuarios reales
```

### 4.9 Integrabilidad

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-INT-01** | API Contract Compliance | 100% | Atómica | Activada (deploy) | Automatizada |
| **FF-INT-02** | Integration Health | ≥ 95% | Holística | Continua | Automatizada |
| **FF-INT-03** | Contract Test Pass Rate | 100% | Atómica | Activada (PR) | Automatizada |

```python
# FF-INT-01: API Contract Compliance [Atómica | Activada | Automatizada]
def fitness_api_contracts():
    """Se ejecuta en cada deploy"""
    apis = get_all_apis()
    compliant = sum(1 for a in apis if validate_openapi_contract(a))
    return (compliant / len(apis)) == 1.0

# FF-INT-02: Integration Health [Holística | Continua | Automatizada]
def fitness_integration_health():
    integrations = get_external_integrations()
    if not integrations:
        return True
    healthy = sum(1 for i in integrations if i.is_healthy)
    return (healthy / len(integrations)) >= 0.95

# FF-INT-03: Contract Test Pass Rate [Atómica | Activada | Automatizada]
def fitness_contract_tests():
    """Pact tests ejecutados en cada PR"""
    contract_results = run_pact_tests()
    return contract_results.all_passed
```

### 4.10 Observabilidad

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-OBS-01** | Metric Coverage | 100% servicios | Atómica | Activada (deploy) | Automatizada |
| **FF-OBS-02** | Trace Completeness | ≥ 99% | Holística | Continua | Automatizada |
| **FF-OBS-03** | Alert Response Time | < 5 min | Atómica | Activada (alerta) | Automatizada |

```python
# FF-OBS-01: Metric Coverage [Atómica | Activada | Automatizada]
def fitness_metric_coverage():
    """Se valida en cada deploy"""
    services = get_all_services()
    with_metrics = sum(1 for s in services if s.has_required_metrics)
    return (with_metrics / len(services)) == 1.0

# FF-OBS-02: Trace Completeness [Holística | Continua | Automatizada]
def fitness_trace_completeness():
    requests = get_requests(last_hours=1)
    if not requests:
        return True
    traced = sum(1 for r in requests if r.has_complete_trace)
    return (traced / len(requests)) >= 0.99

# FF-OBS-03: Alert Response Time [Atómica | Activada | Automatizada]
def fitness_alert_response():
    """Se mide después de cada alerta"""
    alerts = get_alerts(last_days=7)
    if not alerts:
        return True
    avg_response = mean([a.time_to_acknowledge for a in alerts])
    return avg_response < 300  # 5 minutes
```

### 4.11 Consistencia de Datos

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-CON-01** | Balance Reconciliation | 0 discrepancias | Holística | Activada (diario) | Automatizada |
| **FF-CON-02** | Event Ordering | 100% ordenados | Atómica | Continua | Automatizada |

```python
# FF-CON-01: Balance Reconciliation [Holística | Activada | Automatizada]
def fitness_balance_reconciliation():
    """Se ejecuta diariamente a las 2:00 AM"""
    accounts = get_all_accounts()
    discrepancies = reconcile_balances(accounts)
    return len(discrepancies) == 0

# FF-CON-02: Event Ordering [Atómica | Continua | Automatizada]
def fitness_event_ordering():
    event_streams = get_event_streams(last_hours=1)
    if not event_streams:
        return True
    ordered = sum(1 for s in event_streams if verify_ordering(s))
    return (ordered / len(event_streams)) == 1.0
```

### 4.12 Trazabilidad

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-TRZ-01** | Transaction Chain Completeness | 100% | Holística | Activada (diario) | Automatizada |
| **FF-TRZ-02** | Report Generation Success | 100% | Atómica | Activada (batch) | Automatizada |
| **FF-TRZ-03** | Regulatory Compliance Audit | Sin hallazgos críticos | Holística | Activada (semestral) | Manual |

```python
# FF-TRZ-01: Transaction Chain Completeness [Holística | Activada | Automatizada]
def fitness_transaction_chain():
    """Se ejecuta diariamente"""
    transactions = get_transactions(last_days=1)
    if not transactions:
        return True
    complete_chains = sum(1 for t in transactions if has_complete_event_chain(t))
    return (complete_chains / len(transactions)) == 1.0

def has_complete_event_chain(transaction):
    required_events = ['Created', 'Validated', 'Debited', 'Credited', 'Completed']
    actual_events = get_events_for_transaction(transaction.id)
    return all(e in actual_events for e in required_events) or 'Failed' in actual_events

# FF-TRZ-02: Report Generation Success [Atómica | Activada | Automatizada]
def fitness_report_generation():
    """Se valida después de cada ejecución de reporte batch"""
    scheduled_reports = get_scheduled_reports(last_quarter=1)
    if not scheduled_reports:
        return True
    successful = sum(1 for r in scheduled_reports if r.status == 'COMPLETED')
    return (successful / len(scheduled_reports)) == 1.0

# FF-TRZ-03: Regulatory Compliance Audit [Holística | Activada | Manual]
# Auditoría realizada por Superintendencia Financiera cada semestre
# Verifica cumplimiento de requisitos de trazabilidad y reportes
```

### 4.13 Adaptabilidad

| ID | Función Fitness | Umbral | Alcance | Cadencia | Automatización |
|----|-----------------|--------|---------|----------|----------------|
| **FF-ADP-01** | Plugin Deployment Time | < 1 hora | Atómica | Activada (deploy plugin) | Automatizada |
| **FF-ADP-02** | Plugin Hot-Reload Success | 100% sin downtime | Atómica | Activada (actualización) | Automatizada |
| **FF-ADP-03** | Plugin Isolation | 0 fallos propagados | Holística | Continua | Automatizada |
| **FF-ADP-04** | Third-Party SDK Usability | < 2 semanas integración | Holística | Activada (nueva integración) | Manual |

```python
# FF-ADP-01: Plugin Deployment Time [Atómica | Activada | Automatizada]
def fitness_plugin_deployment_time():
    """Se mide en cada despliegue de plugin"""
    deployments = get_plugin_deployments(last_days=30)
    if not deployments:
        return True
    avg_time = mean([d.deployment_time_minutes for d in deployments])
    return avg_time < 60  # menos de 1 hora

# FF-ADP-02: Plugin Hot-Reload Success [Atómica | Activada | Automatizada]
def fitness_plugin_hotreload():
    """Se valida en cada actualización de plugin"""
    updates = get_plugin_updates(last_days=30)
    if not updates:
        return True
    successful = sum(1 for u in updates if u.zero_downtime and u.health_check_passed)
    return (successful / len(updates)) == 1.0

# FF-ADP-03: Plugin Isolation [Holística | Continua | Automatizada]
def fitness_plugin_isolation():
    """Verifica continuamente que fallo de un plugin no afecta a otros"""
    plugins = get_active_plugins()
    for plugin in plugins:
        if plugin.had_failure_last_24h:
            other_plugins = [p for p in plugins if p.id != plugin.id]
            if any(p.affected_by(plugin.failure_time) for p in other_plugins):
                return False
    return True

# FF-ADP-04: Third-Party SDK Usability [Holística | Activada | Manual]
# Se mide cuando un tercero completa su primera integración
# Incluye encuesta de satisfacción y tiempo real de integración
```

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
