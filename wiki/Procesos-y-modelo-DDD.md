# Procesos y modelo DDD

La documentacion relaciona cada proceso BPMN con agregados y contextos DDD. Esto evita que el modelo de codigo se desconecte del flujo clinico.

## Procesos principales

| Proceso | Contextos predominantes | Resultado |
| --- | --- | --- |
| Agendamiento | Agenda, Interconsulta, Analitica | Cupo reservado e interconsulta agendada |
| Atencion y registro | Episodio, Identidad, Sincronizacion | Evolucion clinica autorizada y persistida |
| Prescripcion | Receta, Episodio | Receta validada, firmada y enviada |
| Consulta de historial | Legado, Identidad, Auditoria | Historial canonico con frescura y trazabilidad |

## Estados de interconsulta

```mermaid
stateDiagram-v2
    [*] --> SOLICITADA
    SOLICITADA --> AGENDADA: cupo reservado
    AGENDADA --> ATENDIDA: teleconsulta realizada
    ATENDIDA --> CERRADA: registro final
```

## Material completo

- [Procesos BPMN](https://github.com/Santi-boop156165/redsalud-andina/blob/main/diagrama%20BPMN%20(procesos)/markdown/DIAGRAMA_BPMN.md)
- [Diseno estrategico y tactico DDD](https://github.com/Santi-boop156165/redsalud-andina/blob/main/diagrama%20DDD/markdown/DIAGRAMA_DDD.md)
- [Fuentes Mermaid BPMN](https://github.com/Santi-boop156165/redsalud-andina/tree/main/diagrama%20BPMN%20(procesos)/mermaid)
- [Fuentes Mermaid DDD](https://github.com/Santi-boop156165/redsalud-andina/tree/main/diagrama%20DDD/mermaid)

