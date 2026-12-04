# Desarrollo local

## Requisitos

- Java 21
- Maven 3.9 o superior
- Docker Desktop o Docker Engine con Compose
- Git

## Base de datos

Desde el backend:

```powershell
cd "caso de uso/redsalud-andina-backend"
docker compose up -d postgres
```

El servicio local crea la base `redsalud` con usuario `redsalud` y contrasena de desarrollo `redsalud_dev`.

## Compilacion y pruebas

```powershell
mvn test
mvn verify
mvn -pl agenda -am compile
mvn -pl identidad -am "-Dtest=ArquitecturaTest" "-Dsurefire.failIfNoSpecifiedTests=false" test
```

## Ejecucion

La clase principal es:

```text
identidad/src/main/java/co/edu/ucc/redsalud/RedSaludAndinaApplication.java
```

El perfil predeterminado es `postgres`. El perfil `local` utiliza adaptadores en memoria y excluye infraestructura externa.

## Configuracion relevante

| Variable | Uso |
| --- | --- |
| `DB_URL`, `DB_USER`, `DB_PASS` | Conexion PostgreSQL |
| `LEGADO_SOAP_URI` | Endpoint del legado |
| `REDSALUD_ADJUNTOS_KEY` | Clave local para adjuntos cifrados |
| `REDSALUD_LOCAL_RECETA_CLAVE` | Archivo de firma local |
| `REDSALUD_PASSWORD_*` | Credenciales iniciales de demostracion |

No confirmes secretos reales en Git. Usa variables de entorno o GitHub Secrets.

