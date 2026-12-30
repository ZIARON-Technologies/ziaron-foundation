# DevOps

Esta sección documenta las prácticas DevOps de ZIARON, incluyendo integración continua, despliegue continuo, automatización, pipelines, ambientes, control de versiones, monitoreo y operación técnica.

---

## Definido a nivel de plataforma

- GitHub y GitHub Actions
- Azure Container Apps (imágenes Docker construidas en GitHub Actions)
- Microsoft 365 (colaboración)

Ver [08-infrastructure](../08-infrastructure/README.md).

Cómo viaja un cambio, rollback, alertas y emergencias: [despliegue y operación](DESPLIEGUE-Y-OPERACION.md).
Ramas, pull requests y versiones: [flujo de Git](../07-engineering/FLUJO-GIT.md). Infraestructura y fases:
[plan de despliegue en Azure](../08-infrastructure/PLAN-DESPLIEGUE-AZURE.md).

## Estado

Decidido (27/12/2026): `develop` → dev automático, `main` → test automático, test → producción con aprobación de
Wilmer; rollback por revisiones de Container Apps (el tráfico pasa a la versión nueva solo si responde sana);
migraciones con bundle de EF Core antes de cada despliegue. Hoy existe el CI que compila y prueba cada PR; los flujos
de despliegue se crean en el paso 7 del plan.
