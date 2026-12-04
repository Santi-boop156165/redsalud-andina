# Seguridad y auditoria

La seguridad se aplica en profundidad: identidad, autorizacion contextual, cifrado, residencia y auditoria demostrable.

## Autenticacion y autorizacion

- OAuth2/OIDC y JWT aislados en el contexto Identidad.
- ABAC evalua rol, estado, centro, relacion con el paciente y motivo.
- Las reglas se aplican en servicios y configuracion, no solo en controladores.
- Las denegaciones tambien generan evidencia de auditoria.

## Proteccion de datos

- Adjuntos cifrados con claves gestionadas por KMS en la arquitectura objetivo.
- Adaptador local AES-256-GCM para el perfil PostgreSQL de demostracion.
- Validacion de region permitida y rechazo de replicacion externa.
- Recetas firmadas y representadas como contenido canonico inmutable.

## Auditoria

Cada traza incluye la huella anterior y la actual, formando una cadena SHA-256. La arquitectura objetivo archiva evidencia en almacenamiento WORM con Object Lock en modo `COMPLIANCE`.

```mermaid
flowchart LR
    R[Solicitud clinica] --> P[Politica ABAC]
    P -->|permitida| U[Caso de uso]
    P -->|denegada| D[403]
    U --> T[Traza de acceso]
    D --> T
    T --> H[Cadena SHA-256]
    H --> W[Archivo WORM]
```

Consulta [Seguridad, auditoria y operacion](https://github.com/Santi-boop156165/redsalud-andina/blob/main/Seguridad,%20auditoria%20y%20operacion/markdown/SEGURIDAD_AUDITORIA_OPERACION.md).

