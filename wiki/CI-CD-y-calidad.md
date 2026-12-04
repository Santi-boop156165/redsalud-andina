# CI/CD y calidad

## Integracion continua

El workflow principal se ejecuta en cada pull request y push a `main`:

1. Checkout del repositorio.
2. Configuracion de Java 21 y cache Maven.
3. `mvn verify` sobre el reactor completo.
4. Pruebas unitarias e integrales.
5. Reglas ArchUnit.
6. Testcontainers cuando el entorno Docker esta disponible.
7. Verificacion de cobertura de dominio minima del 70%.
8. Publicacion del reporte JaCoCo como artefacto.

## Controles recomendados en GitHub

- Proteger `main` y exigir pull request.
- Exigir que `CI RedSalud Andina` finalice correctamente.
- Solicitar al menos una aprobacion.
- Impedir force push y borrado de `main`.
- Activar Dependabot y analisis de dependencias.
- Utilizar `CODEOWNERS` para revisiones por contexto.

## Entrega continua propuesta

Cuando se defina un destino de despliegue:

```mermaid
flowchart LR
    TAG[Tag vX.Y.Z] --> VERIFY[mvn verify]
    VERIFY --> IMG[Construir imagen OCI]
    IMG --> GHCR[Publicar en GHCR]
    GHCR --> STG[Ambiente staging]
    STG --> APPROVAL[Aprobacion]
    APPROVAL --> PROD[Produccion]
```

Por ahora el pipeline es de **integracion continua**. Publicar una imagen sin un ambiente destino es entrega de artefactos, no despliegue completo.

## Wiki como codigo

Las paginas se editan en `wiki/`. El workflow `Publicar Wiki` sincroniza esa carpeta con el repositorio Git especial de GitHub Wiki, evitando ediciones divergentes.

