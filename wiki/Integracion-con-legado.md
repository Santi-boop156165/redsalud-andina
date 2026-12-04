# Integracion con legado

El contexto `legado` implementa una **capa anticorrupcion (ACL)** que impide que contratos SOAP y campos administrativos contaminen el dominio clinico.

## Flujo

```mermaid
flowchart LR
    API[GET historial] --> CACHE[Cache L1/L2]
    CACHE -->|miss| ACL[Puerto HistorialClinico]
    ACL --> CB[Circuit breaker]
    CB --> SOAP[Sistema SOAP]
    SOAP --> MAP[Traductor a modelo canonico]
    MAP --> CACHE
```

## Controles

- Traduccion explicita de `SoapHistorialDto` a `HistorialCanonico`.
- Timeout objetivo menor o igual a cinco segundos.
- Circuit breaker `legadoSoap`.
- Caffeine como cache L1 y Redis como L2.
- Cabecera `X-Data-Freshness`: `live`, `fresh` o `stale`.
- Fallback a informacion persistida cuando el proveedor no responde.

## Objetivo de calidad

La consulta debe degradarse de manera controlada y comunicar la frescura del dato. El consumidor recibe una respuesta util o una condicion de negocio explicita, no una fuga del modelo SOAP.

Consulta el [documento completo de la ACL](https://github.com/Santi-boop156165/redsalud-andina/blob/main/Frontera%20con%20el%20legado%20(ACL)/markdown/FRONTERA_LEGADO_ACL.md).

