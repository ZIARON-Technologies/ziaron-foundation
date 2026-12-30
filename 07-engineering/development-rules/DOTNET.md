# Reglas para .NET (C#)

Además de las [generales](GENERALES.md). Cada producto suma las suyas en su repositorio (`docs/REGLAS-DESARROLLO.md`).

| Código | Regla | Nivel | Verificación |
|---|---|---|---|
| NET-01 | **0 advertencias y 0 mensajes** de los analizadores (.NET y Sonar), con `-warnaserror` en el CI. La configuración va en cada `.csproj` (sin `.editorconfig`, `Directory.Build.props`, `global.json`, `dotnet-tools.json` ni `GlobalSuppressions.cs`); una supresión es puntual y con justificación. | Obligatoria | Auto |
| NET-02 | `/// <summary>` en todo tipo, método y propiedad pública, **en el propio archivo**: la clase lleva su texto aunque implemente una interfaz (no `inheritdoc`). En contratos públicos, `<param>` y `<returns>` cuando aportan. | Obligatoria | Auto (CS1591) + IA |
| NET-03 | PascalCase en tipos, métodos, propiedades, constantes y campos `static readonly`; camelCase en variables locales y parámetros; `_camelCase` en campos privados; interfaces con `I`. | Obligatoria | Auto (IDE1006) |
| NET-04 | Un tipo por archivo, con su nombre; `namespace X;` de archivo; `sealed` si no se hereda; `record` para datos de entrada y salida; constructor primario cuando la clase solo guarda dependencias. | Obligatoria | Auto + IA |
| NET-05 | Todo servicio se registra y se recibe por su **interfaz** (`AddScoped<IXxx, Xxx>()`), en su propio archivo. Sin interfaz propia solo: opciones, `BackgroundService`, middleware e interceptores de EF Core. | Obligatoria | IA |
| NET-06 | Respeta las capas de la arquitectura (Application no depende de Infrastructure ni de la presentación). | Obligatoria | Auto (pruebas de arquitectura) |
| NET-07 | Asincronía de punta a punta: `async`/`await` con `CancellationToken`; nunca `.Result`, `.Wait()` ni `async void`. | Obligatoria | Auto + IA |
| NET-08 | Recursos con `using` (`Stream`, respuestas HTTP, transacciones); `IHttpClientFactory`, nunca `new HttpClient()`. | Obligatoria | Auto + IA |
| NET-09 | Nullable deshabilitado: sin operador `!`; sin conversiones (*casting*) innecesarias. | Obligatoria | Auto (S8970) |
| NET-10 | Guard clauses con llaves (`if (...) { return ...; }`); ternario solo para elecciones simples de una línea, nunca encadenado ni con `throw`; más de dos `if` sobre el mismo valor → `switch`. | Recomendada | IA |
| NET-11 | Listas: `[.. consulta]` cuando el destino tiene tipo declarado y `.ToList()` con `var` (IDE0305). | Recomendada | Auto |
| NET-12 | Logs con valores calculados dentro de `if (logger.IsEnabled(...))`; objetos costosos reutilizables (`JsonSerializerOptions`) en campos `static readonly`. | Recomendada | Auto + IA |
| NET-13 | Fechas de texto con `TryParseExact` y cultura invariable; lo técnico en UTC. | Obligatoria | IA |
| NET-14 | Pruebas con NUnit: varios `Assert` seguidos dentro de `Assert.EnterMultipleScope()`; datos esperados en campos `static readonly`. | Obligatoria | Auto (NUnit2045) |
| NET-15 | Archivo `.cs` sin línea vacía al final; `using` agrupados (System primero). | Recomendada | IA |
