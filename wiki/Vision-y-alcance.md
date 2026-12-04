# Vision y alcance

## Problema

RedSalud Andina conecta centros primarios rurales con especialistas. Cinco de catorce centros operan con enlaces cercanos a 2 Mbps y cortes diarios. El sistema debe permitir continuar el trabajo clinico durante una desconexion, sincronizar al recuperar conectividad y proteger informacion sensible durante todo el ciclo.

## Actores

- **Medico rural:** registra episodios, signos vitales y solicita interconsultas.
- **Especialista:** consulta antecedentes, atiende interconsultas y emite conceptos.
- **Personal administrativo:** coordina agenda y operacion.
- **Administrador de red:** gestiona usuarios, roles y configuracion.
- **Sistema legado:** aporta historial clinico mediante SOAP.
- **Farmacia:** recibe recetas firmadas mediante mensajeria ordenada.

## Capacidades principales

1. Gestionar cupos y evitar reservas dobles.
2. Gestionar el ciclo de vida de una interconsulta.
3. Registrar episodios y adjuntos clinicos cifrados.
4. Emitir recetas inmutables y firmadas.
5. Sincronizar cambios offline de manera idempotente.
6. Consultar el legado con traduccion y degradacion controlada.
7. Autorizar por rol, relacion, centro, paciente y motivo.
8. Auditar accesos permitidos y denegados.
9. Medir adopcion y objetivos de nivel de servicio.

## Restricciones relevantes

- Presupuesto y volumen que no justifican microservicios prematuros.
- Datos clinicos confinados a una region permitida.
- Reintentos inevitables por conectividad rural.
- Servicio legado lento y potencialmente no disponible.
- Necesidad de evidencia reproducible de auditoria.

## Fuera de alcance

- Implementacion de una plataforma real de videollamadas.
- Procesamiento de datos clinicos reales.
- Certificacion regulatoria o despliegue productivo completo.
- Aplicaciones moviles offline; el backend solo expone los contratos necesarios.

