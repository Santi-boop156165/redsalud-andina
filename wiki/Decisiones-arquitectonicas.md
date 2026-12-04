# Decisiones arquitectonicas

Los Architecture Decision Records documentan el contexto, la tension, la decision y sus consecuencias. La fuente versionada se encuentra en `backend/docs/adr`.

## ADR-001: Monolito modular

Se elige un solo proceso Spring Boot con nueve contextos delimitados. Reduce costo operacional y latencia interna, a cambio de escalar todos los modulos juntos.

[Leer ADR-001](https://github.com/Santi-boop156165/redsalud-andina/blob/main/caso%20de%20uso/redsalud-andina-backend/docs/adr/0001-monolito-modular.md)

## ADR-002: Frontera con legado

Una ACL traduce SOAP a un modelo canonico y utiliza cache de dos niveles y circuit breaker para degradacion controlada.

[Leer ADR-002](https://github.com/Santi-boop156165/redsalud-andina/blob/main/caso%20de%20uso/redsalud-andina-backend/docs/adr/0002-frontera-legado-acl.md)

## ADR-003: Offline-first e idempotencia

Las claves idempotentes, la politica asimetrica de conflictos y el transactional outbox protegen la sincronizacion ante cortes y reintentos.

[Leer ADR-003](https://github.com/Santi-boop156165/redsalud-andina/blob/main/caso%20de%20uso/redsalud-andina-backend/docs/adr/0003-offline-first-idempotencia.md)

## ADR-004: Residencia y auditoria

Se establece region unica, autorizacion ABAC, cifrado con KMS y trazas encadenadas archivadas como evidencia inalterable.

[Leer ADR-004](https://github.com/Santi-boop156165/redsalud-andina/blob/main/caso%20de%20uso/redsalud-andina-backend/docs/adr/0004-residencia-y-auditoria.md)

## Decisiones futuras

- Estrategia definitiva de empaquetado e imagen de contenedor.
- Destino de despliegue y promocion entre ambientes.
- Extraccion de modulos solo si aparecen necesidades independientes de equipo, escala o disponibilidad.
- Politica de versionado, retencion de artefactos y migraciones.

