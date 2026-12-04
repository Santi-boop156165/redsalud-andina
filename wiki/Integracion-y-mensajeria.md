# Integracion y mensajeria

Los contextos se comunican sin imports cruzados mediante canales locales de Spring Integration. Este mecanismo mantiene el desacoplamiento logico sin introducir latencia de red dentro del monolito.

## Patrones implementados

### Request/reply

- Interconsulta pregunta a Agenda por disponibilidad.
- Receta solicita a Episodio validar paciente y episodio.
- Sincronizacion pide a Episodio aplicar un cambio offline.
- Episodio solicita a Identidad autorizar acceso al paciente.

Las solicitudes utilizan identificadores de correlacion y tiempos maximos de espera.

### Publicador/suscriptor

Agenda publica `CupoReservado` despues de confirmar la transaccion. Interconsulta actualiza el estado y Analitica incrementa la metrica correspondiente.

```mermaid
sequenceDiagram
    participant C as Cliente
    participant A as Agenda
    participant B as Canal CupoReservado
    participant I as Interconsulta
    participant M as Analitica
    C->>A: Reservar cupo
    A->>A: Persistir transaccion
    A-->>B: CupoReservado (afterCommit)
    B-->>I: Actualizar a AGENDADA
    B-->>M: Incrementar metrica
    A-->>C: Reserva confirmada
```

## Evolucion posible

Los contratos permiten sustituir canales locales por un broker si algun contexto se extrae como servicio. Esa evolucion debe responder a necesidades reales de despliegue o escalamiento, no solo a separacion conceptual.

