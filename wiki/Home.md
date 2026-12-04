# RedSalud Andina

Bienvenido a la base de conocimiento de **RedSalud Andina**, un proyecto educativo de arquitectura para teleconsulta rural. La solucion demuestra como traducir restricciones de conectividad, seguridad clinica, integracion legada y presupuesto en decisiones de software verificables.

> **Alcance:** monolito modular Spring Boot 3.5 sobre Java 21, organizado en nueve contextos delimitados y desplegado como una sola aplicacion.

## Objetivos del proyecto

- Atender centros rurales con conectividad intermitente.
- Evitar doble reserva de cupos y duplicacion durante reintentos.
- Aislar un historial clinico legado expuesto mediante SOAP.
- Aplicar autorizacion contextual ABAC a la informacion clinica.
- Conservar trazabilidad demostrable de accesos y denegaciones.
- Mantener limites modulares comprobados automaticamente.

## Recorrido recomendado

1. [Vision y alcance](Vision-y-alcance)
2. [Arquitectura general](Arquitectura-general)
3. [Contextos y modulos](Contextos-y-modulos)
4. [Procesos y modelo DDD](Procesos-y-modelo-DDD)
5. [Desarrollo local](Desarrollo-local)
6. [CI/CD y calidad](CI-CD-y-calidad)
7. [Decisiones arquitectonicas](Decisiones-arquitectonicas)

## Resumen ejecutivo

| Dimension | Decision |
| --- | --- |
| Estilo | Monolito modular con arquitectura hexagonal |
| Dominio | 9 contextos delimitados |
| Ejecucion | 1 proceso Spring Boot |
| Persistencia | PostgreSQL con un esquema por contexto |
| Integracion interna | Spring Integration, request/reply y pub/sub |
| Integracion externa | SOAP, S3/KMS, SQS FIFO y Redis |
| Seguridad | OAuth2/OIDC, JWT y ABAC |
| Resiliencia rural | Offline-first, idempotencia y outbox |
| Verificacion | Maven, JUnit, ArchUnit, Testcontainers y JaCoCo |

## Aviso

Este repositorio es educativo. No debe almacenar datos personales ni historias clinicas reales. Las configuraciones locales son demostrativas y requieren controles adicionales antes de cualquier uso productivo.

