# Arquitectura

Esta sección contiene las decisiones de arquitectura técnica de ZIARON, incluyendo frontend, backend, persistencia, infraestructura, comunicación en tiempo real, modularidad, escalabilidad y lineamientos técnicos generales.

---

> **Stack vigente** (InvoiceSystemPE, 27/12/2026): .NET 11 + EF Core 11 + SQL Server, Angular 22 + Tailwind CSS 4,
> QuestPDF, Azure (Container Apps, SQL, Blob, Key Vault, Communication Services). Estructura detallada de backend y
> frontend en la sección 5 de [ESTADO-INVOICESYSTEM.md](../03-products/invoice-system/ESTADO-INVOICESYSTEM.md). Los productos nuevos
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

- SQL Server y EF Core (en uso)
- Blob Storage (en uso al desplegar en Azure)
- Redis (previsto para caché; aún sin uso)

## Realtime

- SignalR (previsto, por ejemplo para el punto de venta o la cocina; aún sin uso)

## Datos y almacenamiento: criterios compartidos

Esta área abarca el modelo relacional, entidades principales, convenciones, migraciones, persistencia, auditoría y criterios de integridad. A nivel de plataforma se contemplan SQL Server como motor principal, EF Core como ORM, Redis para caché y Blob Storage para archivos. El uso concreto debe confirmarse por producto; esta lista no implica que todos estén desplegados.

Están pendientes de definición las convenciones generales de datos y migraciones. El modelo de datos y sus entidades se definen por producto; el de Restaurant OS sigue pendiente.

## APIs e integración: criterios compartidos

Esta área abarca contratos, endpoints, autenticación, versionado, estándares REST, respuestas, errores, seguridad y criterios de integración. Estos estándares compartidos están pendientes de definición. El backend de referencia es ASP.NET Core; consulta el stack vigente al inicio de este documento y el contrato de cada producto en su repositorio.

El subdominio `api.ziaron.com` se contempla para una API pública futura; su uso no está decidido. La API específica de Restaurant OS está pendiente de definición. InvoiceSystemPE dispone de una API pública cuya documentación reside en su repositorio.

## Infraestructura

Ver [08-infrastructure](../08-infrastructure/README.md) y el [plan de despliegue](../08-infrastructure/PLAN-DESPLIEGUE-AZURE.md)
(Azure Container Apps, dev/test/prod, East US 2).

---

## Pendientes

- [ ] Arquitectura detallada por producto cuando corresponda; ferreterías está primero en planificación funcional y Restaurant OS viene después.
- [ ] Diagramas de componentes y despliegue.
- [ ] Definición de límites del monolito modular (módulos, contratos internos).

---

## Estado

Stack decidido y aplicado en InvoiceSystemPE. Falta la arquitectura del sistema para ferreterías y diagramas formales.
