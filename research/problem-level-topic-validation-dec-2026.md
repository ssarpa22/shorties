# Validación de temas por problema y evidencia observable — 11 Dec 2026

## Objetivo
Bajar de categorías amplias (Excel, n8n, automatización) a tareas concretas que puedan atraer búsquedas con intención clara, resolverse con grabación de pantalla y voz propia, generar una plantilla útil y abrir una conversación comercial.

Esta es una validación exploratoria de resultados públicos, no una medición de volumen de búsquedas ni una prueba de CTR.

## Hallazgos de demanda y competencia visibles

### A. Consolidar varios CSV / Excel en un archivo maestro
- Un video de ExcelWay (canal observado con 1.360 seguidores) sobre combinar CSV y Excel desde una carpeta en Power Query tenía 794 vistas y 7 likes en el snapshot indexado; publicado el 17 Sep 2026.
- Un video de Stringfest Analytics (476 seguidores) sobre combinar CSV mensuales con Power Query tenía 92 vistas y 1 like; publicado el 2 Sep 2026.
- La diferencia no prueba que el tema sea ganador: pueden diferir idioma, distribución, audiencia y packaging. Sí demuestra rendimiento dispar en dos canales pequeños.
- Un agregador de tutoriales de Power Query indexa 194 videos de 49 creadores, con un tutorial de Leila Gharani de unas 803K vistas. Confirma competencia establecida y demanda histórica, no oportunidad fácil para un canal nuevo.

### B. Conectar Google Sheets con n8n y resolver errores OAuth
- Código Espinoza (9.510 seguidores) publicó el 23 Aug 2025 un tutorial para conectar Google Sheets con n8n; el snapshot indexado mostraba 944 vistas y 33 likes.
- Matheus Battisti / Hora de Codar (208K seguidores) publicó un tutorial más amplio el 18 Dec 2025 sobre n8n + Google Sheets + AI agent, con 8.886 vistas y 391 likes.
- El video pequeño es más específico en errores de OAuth (redirect_uri_mismatch, permisos 403, test users, diferencias localhost/cloud). Mejor unidad editorial: resolver una falla concreta, no repetir una integración completa.
- Riesgo: credenciales y pantallas cambian; todo tutorial debe probarse en la versión actual y fechar la grabación.

### C. Limpieza de CSV y planillas como servicio
- La página de Upwork consultada mostraba 154 trabajos de limpieza de datos como muestra, con anuncios recientes: actualizar bases de datos por USD 7, agregar contactos a 3.000 registros por USD 50, organizar Google Sheets y limpiar registros HubSpot duplicados.
- Los presupuestos muy bajos muestran que el trabajo genérico está comoditizado. No son contratos cerrados ni tarifas medias.
- En el catálogo de servicios de Upwork aparecen paquetes publicados de limpieza/deduplicación desde USD 25, USD 35 y USD 75, según alcance y vendedor. Son precios de oferta, no ingresos verificados.
- La propuesta diferenciada debería vender calidad y reducción de riesgo: archivo original intacto, reglas explícitas, conteos antes/después, log de cambios, excepciones para revisión y prueba de importación. No competir por precio en tareas de data entry.

## Decisión provisional: qué producir primero

| Prioridad | Tema de video | Motivo | Puente comercial | Riesgo |
|---|---|---|---|---|
| P0 | Excel/CSV: importar IDs y códigos sin perder ceros iniciales | Dolor concreto y fácil de demostrar; validar más evidencia de búsqueda | Pre-import audit / plantilla de control | Función puede variar por Excel/locale |
| P0 | Unir CSV mensuales y detectar columnas incompatibles | Hay tutoriales pequeños indexados; permite mostrar resultado tangible | Consolidación mensual con QA | Tema competido; diferenciar con validación |
| P0 | Detectar duplicados sin borrar registros legítimos | Alto riesgo de pérdida de datos; demo visual | Limpieza auditada con lista de excepciones | Evitar matching perfecto |
| P1 | n8n + Google Sheets: corregir redirect_uri_mismatch | Problema específico y buscable | Diagnóstico/repair de conexión | Google OAuth cambia; revisar docs |
| P1 | n8n: detectar por qué una ejecución falla y aislar el nodo | Intención de reparación alta | Workflow rescue acotado | Requiere competencia técnica |
| P1 | Convertir export CSV de ventas en reporte semanal confiable | Resultado de negocio, no herramienta | Reporte operativo recurrente | Necesita datos sintéticos realistas |
| P2 | Tutorial genérico de Power Query para principiantes | Demanda histórica, competencia fuerte y baja diferenciación | Afiliados/cursos | No empezar por aquí |
| P2 | 10 mejores herramientas de IA | Muy competido, intención comercial difusa y caducidad | Sponsors/afiliados | No usar como eje |

## Test de seis videos: versión afinada
1. Stop Excel from removing leading zeros in CSV imports — demostrar el error y tres formas seguras de importar; verificar el resultado reabriendo el archivo.
2. Combine monthly CSV files without silently losing columns — incluir un CSV con una columna adicional y mostrar cómo detectar el desajuste.
3. Find duplicate customers without deleting valid records — separar duplicados exactos, posibles duplicados y conflictos; no borrar automáticamente.
4. Fix n8n Google Sheets redirect_uri_mismatch — explicar el origen, comparar URL exacta de callback y probar el flujo con datos sintéticos.
5. Why your n8n workflow fails: inspect the failed node and replay safely — usar un flujo mínimo; no exponer credenciales ni datos privados.
6. Turn a raw sales CSV into a weekly owner report — importar, normalizar, reconciliar totales y generar un resumen de excepciones.

No publicar los seis como serie garantizada. Publicar en tandas de dos, revisar retención, impresiones, CTR, búsquedas reales, comentarios y leads. Si el primer par no genera impresiones o interés útil, cambiar packaging o problema antes de producir el resto.

## Oferta que acompaña al contenido
**CSV / Spreadsheet Reliability Check**
- El cliente entrega una copia anonimizada o dataset de prueba; nunca pedir credenciales ni datos sensibles por chat.
- Entregables: archivo procesado, reporte de calidad, filas ambiguas separadas, reglas aplicadas, conteos de entrada/salida y checklist de importación.
- No prometer cero errores ni deduplicación automática perfecta.
- Primer trabajo piloto de alcance fijo; precio según filas, columnas, cantidad de archivos y reglas. Evitar competir con ofertas de data entry de USD 7.
- Una vez repetible, convertir pasos comunes en plantilla descargable.

## Límites y criterios de honestidad
- Views y likes son snapshots públicos indexados; pueden cambiar.
- Followers/subscribers son snapshots de terceros, no Analytics.
- Listados de Upwork y paquetes de servicio son anuncios/precios solicitados, no trabajos cerrados.
- No se dispone de impresiones, CTR, retención, conversiones ni ventas de los creadores observados.
- No se afirma volumen de búsquedas. Para ello se necesita YouTube Studio/Keyword Planner o un test real del canal.
- No se ha demostrado todavía que este nicho sea el más rentable.

## Fuentes consultadas
- ExcelWay, Combine Multiple Excel & CSV Files into One Master File | Power Query, 17 Sep 2026: https://www.youtube.com/watch?v=W-iqNjzWO5I
- Stringfest Analytics, Combine Multiple CSV Files in Excel with Power Query, 2 Sep 2026: https://www.youtube.com/watch?v=_4m7kEmINF4
- Developer Educators, índice de tutoriales Power Query, consultado 11 Dec 2026: https://developereducators.com/best/power-query/
- Código Espinoza, Connect Google Sheets to n8n, 23 Aug 2025: https://www.youtube.com/watch?v=Nc7gLq7CCkQ
- Matheus Battisti / Hora de Codar, n8n + Google Sheets, 18 Dec 2025: https://www.youtube.com/watch?v=rEt_Z0nlw28
- Upwork, muestra de trabajos de Data Cleaning, consultada 11 Dec 2026: https://www.upwork.com/freelance-jobs/data-cleansing/
- Upwork Project Catalog: https://www.upwork.com/services/product/development-it-a-clean-deduplicated-dataset-from-your-messy-csv-and-excel-files-2123378905970854918 ; https://www.upwork.com/services/product/development-it-cleaned-deduplicated-and-validated-excel-or-csv-data-with-a-change-log-2117462491321225261 ; https://www.upwork.com/services/product/development-it-clean-deduplicated-excel-or-csv-data-with-a-clear-quality-report-2121071495280320083
