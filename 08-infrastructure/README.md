# Infraestructura

Esta sección documenta la infraestructura tecnológica de ZIARON, incluyendo Docker, GitHub, GitHub Actions, despliegues, servicios cloud, dominios, subdominios, ambientes, monitoreo y observabilidad.

---

> **Plan de despliegue (decisiones de la Fase 0 tomadas el 27/12/2026):** ambientes dev, test y prod en Azure,
> dominios, CI/CD y pase a producción para todos los productos → [PLAN-DESPLIEGUE-AZURE.md](PLAN-DESPLIEGUE-AZURE.md).

## Cuentas y servicios en uso (27/12/2026)

| Servicio | Para qué | Estado |
|---|---|---|
| **Vercel** | Registrador y DNS de `ziaron.com`; hosting de la landing `ziaron-website` | Activo. El DNS se queda aquí; las apps de los productos no van en Vercel |
| **Microsoft 365 Empresa Básico + Teams** | Correo `@ziaron.com`, Teams, OneDrive y SharePoint para Wilmer y futuros colaboradores | Activo (prueba hasta el 25/01/2027). MFA obligatorio, cuenta de emergencia, buzones compartidos `contacto@` y `soporte@`, SPF + DKIM + DMARC (`p=none`). Colaboradores: usuario `@ziaron.com` con licencia propia y sin rol de administrador |
| **Azure** | Nube de los productos | Cuenta creada con la identidad de ZIARON (crédito de prueba). En uso: Azure Communication Services para el correo de los sistemas desde `notificaciones.ziaron.com` (SPF y DKIM verificados). Siguiente: presupuesto con alertas y ambientes |
| **GitHub** | Repos de la organización `ZIARON-Technologies` y CI | Activo |

## Definido

- GitHub y GitHub Actions (CI en cada PR; despliegue automático en preparación)
- Azure Container Apps, Azure SQL, Blob Storage, Key Vault, Application Insights (región East US 2)
- Docker solo para construir imágenes en GitHub Actions
- Microsoft 365 para el correo y la colaboración

## Dominio

- ziaron.com (registrado en Vercel)

### Subdominios previstos

> Lista histórica de nombres considerados; no implica que estén activos. El esquema acordado y los nombres actuales
> están en el [plan de despliegue](PLAN-DESPLIEGUE-AZURE.md#4-dominios-y-subdominios).

- app.ziaron.com
- api.ziaron.com
- auth.ziaron.com
- billing.ziaron.com
- docs.ziaron.com
- status.ziaron.com
- ai.ziaron.com

---

## Pendientes

- [x] Microsoft 365 (activo el 27/12/2026).
- [ ] Azure: presupuesto con alertas, ambientes dev/test/prod (ver el plan).
- [ ] Observabilidad (Application Insights).
- [ ] CI/CD con despliegue automático y rollback.
- [ ] DMARC a `p=quarantine` en unas semanas; revisar la licencia de Microsoft 365 (1) antes del 25/01/2027.

---

## Estado

Microsoft 365, Vercel (DNS y landing) y el correo de los sistemas en Azure están activos. Las decisiones del despliegue
están tomadas; falta crear los ambientes de Azure y el CI/CD (pasos 4 a 7 del
[estado de InvoiceSystemPE](../03-products/invoice-system/ESTADO-INVOICESYSTEM.md#9-lo-que-sigue-orden-acordado)).
