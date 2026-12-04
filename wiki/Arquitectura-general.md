# Arquitectura general

RedSalud Andina es un **monolito modular**: los contextos tienen limites explicitos en el codigo y los datos, pero se ensamblan y despliegan en un solo proceso.

```mermaid
flowchart LR
    UI[Aplicacion web] --> API[Spring Boot / Identidad]
    API --> MOD[9 modulos de negocio]
    MOD --> PG[(PostgreSQL)]
    MOD --> BUS[Canales locales]
    MOD --> REDIS[(Redis)]
    MOD --> AWS[S3 / KMS / SQS]
    MOD --> SOAP[Sistema legado SOAP]
```

## Capas por contexto

```mermaid
flowchart LR
    IN[Entrada HTTP o mensajeria] --> UC[Puerto de entrada]
    UC --> APP[Servicio de aplicacion]
    APP --> DOM[Dominio]
    APP --> OUT[Puerto de salida]
    OUT --> ADP[Adaptador JPA / memoria / AWS / SOAP]
```

El dominio evita dependencias con Spring, JPA, AWS y otros frameworks. Los adaptadores traducen entre tecnologia y modelos propios del contexto.

## Propiedad de datos

Todos los contextos utilizan una instancia PostgreSQL, pero cada uno es propietario de su esquema. No se permiten asociaciones JPA entre contextos ni imports directos entre modulos.

## Despliegue

- Una aplicacion Spring Boot iniciada desde `identidad`.
- Un JAR por modulo dentro del reactor Maven.
- Dependencias runtime desde `identidad` hacia los otros ocho modulos.
- Escalamiento conjunto del proceso completo.
- Servicios gestionados regionales para objetos, claves y colas en la arquitectura objetivo.

## Documentos fuente

- [Arquitectura C4 completa](https://github.com/Santi-boop156165/redsalud-andina/blob/main/DIAGRAMA%20C4/markdown/DIAGRAMA_C4.md)
- [Diagramas Mermaid C4](https://github.com/Santi-boop156165/redsalud-andina/tree/main/DIAGRAMA%20C4/mermaid)

