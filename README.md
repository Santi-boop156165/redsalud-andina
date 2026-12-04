# RedSalud Andina

Proyecto educativo de arquitectura y DevOps para una plataforma de teleconsulta rural. El repositorio integra el backend Spring Boot, los modelos C4 y DDD, los procesos BPMN, las decisiones arquitectonicas y la documentacion de seguridad, resiliencia y operacion.

## Contenido

- `caso de uso/redsalud-andina-backend/`: monolito modular Java 21 y Spring Boot.
- `DIAGRAMA C4/`: contexto, contenedores, componentes, despliegue y datos.
- `diagrama DDD/`: subdominios, contextos delimitados y agregados.
- `diagrama BPMN (procesos)/`: procesos clinicos y administrativos.
- `Frontera con el legado (ACL)/`: integracion SOAP y capa anticorrupcion.
- `Offline-first e idempotencia/`: sincronizacion rural, conflictos y outbox.
- `Seguridad, auditoria y operacion/`: ABAC, residencia, auditoria y SLO.
- `wiki/`: fuente versionada de la GitHub Wiki.

## Inicio rapido

Requisitos: Java 21, Maven 3.9+, Docker y Docker Compose.

```powershell
cd "caso de uso/redsalud-andina-backend"
docker compose up -d postgres
mvn verify
```

La aplicacion arranca desde `identidad` y ensambla los otros ocho modulos como dependencias de runtime.

## Documentacion

La lectura recomendada comienza en la [Wiki de arquitectura](https://github.com/Santi-boop156165/redsalud-andina/wiki). Las decisiones formales se encuentran tambien en `caso de uso/redsalud-andina-backend/docs/adr/`.

## Estado

Proyecto educativo. Los adaptadores y configuraciones de nube representan una arquitectura objetivo y deben endurecerse antes de un uso productivo con datos reales de salud.

