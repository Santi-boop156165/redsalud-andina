# Offline-first e idempotencia

El contexto `sincronizacion` permite recibir cambios acumulados durante desconexiones rurales y procesarlos de forma segura cuando regresa la conectividad.

## Idempotencia

`POST /sync/episodios` exige `Idempotency-Key`. La clave se persiste con una restriccion unica y un reintento devuelve el resultado previo sin repetir efectos.

## Conflictos

| Operacion | Politica |
| --- | --- |
| Evolucion y signos vitales | Last-writer-wins por campo, conservando ambos valores |
| Reserva de cupo | Rechazo `409`; decide el servidor |
| Receta firmada | Rechazo `409`; no admite conciliacion automatica |

## Transactional Outbox

El cambio clinico y el evento de salida se registran en la misma transaccion. Un publicador posterior envia los eventos a una cola FIFO agrupada por agregado.

```mermaid
sequenceDiagram
    participant App as Cliente offline
    participant Sync as Sincronizacion
    participant DB as PostgreSQL
    participant Out as Publicador Outbox
    participant Q as SQS FIFO
    App->>Sync: Lote + Idempotency-Key
    Sync->>DB: Guardar resultado y evento
    Sync-->>App: Resultado estable
    App->>Sync: Reintento de la misma clave
    Sync-->>App: Resultado anterior
    Out->>DB: Leer pendientes
    Out->>Q: Publicar por agregado
```

Consulta el [documento offline-first completo](https://github.com/Santi-boop156165/redsalud-andina/blob/main/Offline-first%20e%20idempotencia/markdown/OFFLINE_FIRST_IDEMPOTENCIA.md).

