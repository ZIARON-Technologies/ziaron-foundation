# Reglas para bases de datos (SQL Server, EF Core y scripts)

Además de las [generales](GENERALES.md). Aplican a entidades y su configuración, migraciones, consultas y cualquier
script SQL (incluidos los de emergencia).

| Código | Regla | Nivel | Verificación |
|---|---|---|---|
| SQL-01 | Todo cambio de base va en una **migración nueva** con nombre descriptivo (`AgregarIndiceAuditoriaFecha`). La migración inicial se congela con el primer despliegue a la nube. No faltan migraciones (`has-pending-model-changes`). | Obligatoria | Auto |
| SQL-02 | Tipos modernos: `varchar`/`char` (nunca `nvarchar`, `text`, `ntext`, `image`, `datetime` ni `money`); fechas `datetime2`/`date`; importes `decimal` con precisión; booleanos `bit`. Tablas en singular y PascalCase. | Obligatoria | Auto + IA |
| SQL-03 | Claves foráneas para toda relación e índice para cada filtro o búsqueda frecuente; en tablas grandes (auditoría, eventos), índice por fecha. | Obligatoria | IA |
| SQL-04 | Consultas con solo las columnas necesarias (nunca `SELECT *`), `AsNoTracking` en lecturas y paginación en listados. | Obligatoria | IA |
| SQL-05 | **Script de datos** (insert, update, delete o regularización): dentro de `BEGIN TRY` y `BEGIN TRANSACTION`, con `COMMIT` al final y `ROLLBACK` + `THROW` en el `CATCH`; **idempotente** (se puede ejecutar dos veces sin daño); comprueba las filas afectadas y, si no son las esperadas, hace `ROLLBACK`. | Obligatoria | IA |
| SQL-06 | SQL escrito a mano: lista de columnas en `INSERT`, `IF EXISTS (SELECT 1 ...)`, `JOIN` explícito, parámetros (`sp_executesql`) en SQL dinámico, palabras reservadas en mayúsculas, `SET NOCOUNT ON` en procedimientos y comentario de cabecera (qué hace, por qué, fecha, issue). | Obligatoria | IA |
| SQL-07 | Las migraciones son compatibles hacia atrás: primero se agrega y en una versión posterior se quita, para que la versión anterior de la aplicación siga funcionando si hay que revertir. | Obligatoria | IA + Persona |
| SQL-08 | Índices en tablas con datos de producción con `ONLINE = ON` cuando el plan lo permite. | Recomendada | IA |
| SQL-09 | **Una sola migración por rama**: las de prueba se quitan antes del PR y queda una con el cambio final. La migración no se aplicó a mano en la base de dev compartida sin el [turno de migración](../FLUJO-GIT.md#migraciones-de-base-de-datos), y se revirtió antes del PR. | Obligatoria | Auto + Persona |
