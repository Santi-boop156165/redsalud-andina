# Operacion y observabilidad

## Salud y metricas

Spring Boot Actuator expone:

- `/actuator/health`
- `/actuator/info`
- `/actuator/metrics`
- `/actuator/prometheus`

Micrometer registra metricas funcionales, como cupos reservados por centro, y OpenTelemetry permite propagar trazas.

## Objetivos operativos

| Area | Objetivo o control |
| --- | --- |
| Disponibilidad | SLO de referencia mayor o igual a 99,5% |
| Legado | Timeout menor o igual a 5 s y circuit breaker |
| Datos | Region unica sin replica externa |
| Auditoria | Registro del 100% de lecturas y denegaciones |
| Sincronizacion | Reintentos idempotentes y outbox durable |
| Mensajeria | Orden por agregado mediante FIFO |

## Dependencias locales

`docker-compose.yml` incluye PostgreSQL, Redis y LocalStack. El perfil PostgreSQL predeterminado desactiva integraciones de nube que no sean necesarias para la demostracion local.

## Consideraciones de produccion

- Externalizar secretos y rotar claves.
- Definir copias de seguridad y pruebas de restauracion.
- Configurar alertas por SLO, circuit breaker y colas pendientes.
- Limitar la exposicion de Actuator.
- Validar retencion y acceso a trazas de auditoria.
- Ejecutar pruebas de carga y recuperacion antes de tratar datos reales.

