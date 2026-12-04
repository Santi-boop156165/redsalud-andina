# Contextos y modulos

## Mapa de contextos

| Tipo | Contexto | Responsabilidad | Esquema |
| --- | --- | --- | --- |
| Core | Agenda | Cupos y reserva sin duplicados | `agenda` |
| Core | Interconsulta | Derivacion y maquina de estados | `interconsulta` |
| Core | Episodio | Registro clinico y adjuntos | `episodio` |
| Core | Receta | Prescripcion firmada y despacho | `receta` |
| Soporte | Sincronizacion | Idempotencia, conflictos y outbox | `sincronizacion` |
| Soporte | Analitica | Metricas de adopcion y SLO | `analitica` |
| Generico | Identidad | Autenticacion, perfiles y ABAC | `identidad` |
| Generico | Legado | ACL SOAP y vista de lectura | `legado` |
| Generico | Auditoria | Trazas encadenadas y archivo WORM | `auditoria` |

## Reglas de modularidad

- Ningun contexto importa clases de otro contexto.
- No existen ciclos entre contextos o subpaquetes.
- Las entidades JPA no forman relaciones entre esquemas.
- Los casos de uso dependen de puertos, no de adaptadores.
- La comunicacion transversal utiliza contratos de mensajeria.
- ArchUnit convierte estas restricciones en controles del build.

## Estructura interna convencional

| Paquete | Funcion |
| --- | --- |
| `entrada` | Controladores y adaptadores de entrada |
| `servicio.casos` | Puertos de entrada |
| `servicio` | Orquestacion de casos de uso |
| Paquetes de negocio | Entidades, agregados y reglas |
| `persistencia` | Puertos de repositorio |
| `persistencia.jpa` | Adaptadores PostgreSQL |
| `persistencia.memoria` | Adaptadores para pruebas y perfil local |
| `mensajeria.entrada/salida` | Integracion entre contextos |
| `configuracion` | Ensamblaje de dependencias |

Consulta el [mapa contexto, modulo y esquema](https://github.com/Santi-boop156165/redsalud-andina/blob/main/caso%20de%20uso/redsalud-andina-backend/docs/tabla-contextos-esquemas.md) para el detalle de propiedad y traducciones.

