# Reglas para Angular (TypeScript, plantillas y estilos)

Además de las [generales](GENERALES.md). Cada producto suma las suyas en su repositorio (`docs/REGLAS-DESARROLLO.md`).
Comandos sin `npx`: `ng build`, `ng lint`, `ng test`.

| Código | Regla | Nivel | Verificación |
|---|---|---|---|
| NG-01 | `ng build` sin errores ni advertencias, `ng lint` sin errores y formato de Prettier. | Obligatoria | Auto |
| NG-02 | Componentes standalone, `ChangeDetectionStrategy.OnPush`, `inject()` en lugar del constructor y **signals** para el estado. | Obligatoria | Auto + IA |
| NG-03 | PascalCase en clases, interfaces y tipos; camelCase en variables, funciones y propiedades; constantes de módulo en MAYÚSCULAS_CON_GUION; archivos `kebab-case.tipo.ts`. | Obligatoria | Auto + IA |
| NG-04 | Comentario `/** … */` en funciones, métodos y propiedades públicas. | Obligatoria | IA |
| NG-05 | Sin `any` (el tipo real o `unknown`), sin `console.log` ni código muerto. | Obligatoria | Auto |
| NG-06 | Las pantallas no usan `HttpClient` directo: un servicio por entidad con las rutas en un archivo de configuración. | Obligatoria | IA |
| NG-07 | Suscripciones cerradas (`takeUntilDestroyed`, `toSignal`); sin suscripciones anidadas. | Obligatoria | IA |
| NG-08 | Tokens y datos sensibles solo en memoria: nunca en `localStorage`, `sessionStorage`, la URL ni la consola. | Obligatoria | IA |
| NG-09 | Plantillas con control de flujo moderno (`@if`, `@for` con `track`, `@switch`). | Obligatoria | Auto |
| NG-10 | Accesibilidad: cada campo con su `label`, botones con texto o `aria-label`, todo usable con teclado y foco visible. | Obligatoria | Auto + IA |
| NG-11 | Textos en español claro, sin jerga técnica ni IDs internos; errores que digan qué hacer. | Obligatoria | IA |
| NG-12 | CSP: sin `<script>` en línea, sin atributos `on*=` y sin recursos de otros dominios. | Obligatoria | IA |
| NG-13 | Colores siempre por token de diseño, nunca fijos; CSS de un componente dentro de su presupuesto. | Obligatoria | Auto + IA |
| NG-14 | Se ve bien en modo claro y oscuro y de 320 px a 4K, sin scroll horizontal. | Obligatoria | Persona (capturas) |
| NG-15 | Lógica con su prueba (`*.spec.ts`): servicios, utilidades y reglas de formularios. | Recomendada | IA + Persona |
