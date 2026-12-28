# Arquitectura

Esta sección contiene las decisiones de arquitectura técnica de ZIARON, incluyendo frontend, backend, persistencia, infraestructura, comunicación en tiempo real, modularidad, escalabilidad y lineamientos técnicos generales.

---

> **Stack vigente** (InvoiceSystemPE, 27/12/2026): .NET 11 + EF Core 11 + SQL Server, Angular 22 + Tailwind CSS 4,
> QuestPDF, Azure (Container Apps, SQL, Blob, Key Vault, Communication Services). Estructura detallada de backend y
> frontend en la sección 5 de [ESTADO-INVOICESYSTEM.md](../13-billing/ESTADO-INVOICESYSTEM.md). Los productos nuevos
> (ferreterías) parten de esa misma arquitectura.

## Frontend

- Angular (standalone, signals, OnPush)
- Tailwind CSS con tokens propios (sin Bootstrap)
- PWA
- Design System

## Backend

- .NET (hoy .NET 11)
- ASP.NET Core Web API + Worker Service para procesos en segundo plano
- Arquitectura en capas (Domain, Infrastructure, Application, Presentation) con reglas de dependencia verificadas por pruebas
- Monolito Modular

## Persistencia

- SQL Server
- EF Core
- Redis
- Blob Storage

## Realtime

- SignalR

## Infraestructura

- Docker (solo para construir imágenes en GitHub Actions)
- GitHub
- GitHub Actions
- Azure Container Apps (decidido el 27/12/2026; ver [plan de despliegue](../07-infrastructure/PLAN-DESPLIEGUE-AZURE.md))
- Microsoft 365 (activo para el correo y la colaboración de ZIARON)

---

## Pendientes

- [ ] Arquitectura detallada por producto (empezando por Restaurant OS).
- [ ] Diagramas de componentes y despliegue.
- [ ] Definición de límites del monolito modular (módulos, contratos internos).

---

## Estado

Stack decidido y aplicado en InvoiceSystemPE. Falta la arquitectura del sistema para ferreterías y diagramas formales.
