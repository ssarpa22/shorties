# Evidencia adicional: compradores y canales de Power Query/CSV — 11 Dec 2026

## Señales de compradores

Se revisaron páginas públicas de Upwork y conversaciones públicas de Reddit. Son ejemplos de problemas expresados y ofertas publicadas; no prueban que el presupuesto se haya pagado ni que todos los usuarios representen compradores.

### Casos concretos

1. **Power Query para reporte automatizado de facturación (Upwork; publicado como reciente en el snapshot consultado).** Una distribuidora pequeña de EE. UU. busca terminar y probar un workbook existente con unas ocho queries: importar reportes recurrentes desde SharePoint, limpiar/consolidar transacciones, validar precios efectivos y producir resúmenes/detalle de facturas para QuickBooks. Lo que piden no es un dashboard genérico, sino confiabilidad operativa y completar un proceso existente. Fuente: https://www.upwork.com/freelance-jobs/apply/Excel-Power-Query-Specialist-Complete-Existing-Reporting-Automation_~022119977630889557081/

2. **Limpieza de 2.000 registros de clientes (Upwork; presupuesto fijo publicado USD 20, 50+ propuestas).** El pedido incluye deduplicación aproximada por email/teléfono/nombre, normalización de nombres/teléfonos/direcciones, validación de email y una pestaña de auditoría con registros fusionados o eliminados. Un solo encargo y presupuesto muy bajo; demuestra competencia y presión de precio, no tarifa sostenible. Fuente: https://www.upwork.com/freelance-jobs/apply/Data-Cleanup-Duplicate-Removal-and-Data-Validation-for-Excel-Customer-List_~022120221523052771400/

3. **Limpieza + dashboard KPI (Upwork; USD 35 fijo, 50+ propuestas).** Dataset desordenado, duplicados, valores faltantes, normalización y dashboard. Cliente declara presupuesto limitado. Señal de demanda, pero también de commoditización y competencia por precio. Fuente: https://www.upwork.com/freelance-jobs/apply/Excel-Expert-Needed-for-Data-Cleaning-Interactive-KPI-Dashboard_~022122248726537853598/

4. **Unir 132 libros Excel y manejar estructuras inconsistentes (r/excel, abril 2026).** El usuario describe que Power Query deja algunos archivos vacíos o incompletos y solicita un método más rápido que copiar/pegar. Muestra un dolor de excepción real: combinar no es solo pulsar From Folder; hay que detectar archivos con estructura distinta. Fuente: https://www.reddit.com/r/excel/comments/1srt3b7/how-to-merge-tables-from-different-files-on-one/

5. **Combinar datos de sensores de varios archivos (r/excel, abril 2026).** La conversación revela una limitación práctica importante: Power Query consulta los archivos de origen al refrescar; borrar/mover archivos puede hacer que desaparezcan registros, y la arquitectura de almacenamiento importa. No convertir el tutorial en una promesa de que Power Query resuelve todos los pipelines incrementales. Fuente: https://www.reddit.com/r/excel/comments/1sbccs0/combining_several_files_into_one_matching_by_date/

## Señales de canales

- **How to Learn Excel (@howtolearnexcel):** snapshot público consultado con 11,2K suscriptores, 427 videos y 3,64M vistas totales. El creador se presenta como analista que usa Excel/Power Query en su trabajo diario. Es un canal pequeño/mediano dentro de la categoría, no un caso de lanzamiento reciente; el acumulado no indica ingreso ni vistas por video. Fuente: https://youtubesubhub.com/%40howtolearnexcel
- **excelisfun:** un snapshot de diciembre registra 1,36M suscriptores y 3.910 videos. Su upload reciente de CSV append registraba 3.447 vistas el 8 dic. Este benchmark confirma actividad reciente, pero no sirve para estimar rendimiento inicial. Fuente: https://digitalcreators.jp/en/channel/en/UCkndrGoNpUDV-uia6a9jwVg/videos/
- **El Inge Francisco:** un tutorial de mayo 2026 sobre limpieza de CSV con Power Query registraba 17.996 vistas en un snapshot de YouTube. Es una pieza de creador grande (aprox. 1,03M seguidores), por lo que se usa solo como referencia de packaging/tema, no como benchmark de canal nuevo. Fuente: https://www.youtube.com/watch?v=hQriWL7NtY8
- Developer Educators lista 49 creadores y 194 videos de Power Query, con 20 videos de los últimos seis meses. El directorio es tercero y puede tener sesgo de indexación. Fuente: https://developereducators.com/best/power-query/

## Qué cambia en la estrategia

La evidencia favorece vender **fiabilidad y control de excepciones**, no «limpieza de datos barata»:

- conservar el archivo fuente y entregar copia procesada;
- mostrar conteo antes/después y reglas aplicadas;
- separar duplicados exactos de coincidencias aproximadas;
- entregar hoja de excepciones para revisión humana;
- documentar los pasos para poder repetir el proceso;
- limitar el alcance a una fuente/estructura concreta y cotizar por complejidad, no por prometer limpiar cualquier archivo.

Los trabajos publicados de USD 20–35 con 50+ propuestas son advertencia explícita: competir como data entry genérico probablemente destruye el margen. La oferta debería ser un resultado verificable, con validación y trazabilidad.

## Próximo experimento de contenido

El mejor primer video para conectar contenido y servicio no es «Power Query completo». Es:

**“Combinar varios CSV sin perder filas: detectar archivos con columnas distintas y crear una hoja de excepciones”**

Demostrar:
1. carpeta con 6 CSV sintéticos;
2. uno con columnas en distinto orden;
3. uno con una columna faltante;
4. uno con fechas y separadores inconsistentes;
5. consolidación y validación de filas;
6. reporte de archivos/filas que necesitan revisión.

CTA: descargar el checklist de importación y, solo si corresponde, pedir una revisión de un archivo anonimizado. No pedir que envíen información sensible ni archivos de clientes sin un canal y acuerdo adecuados.

## Límites de evidencia

- Upwork publica presupuestos y actividad de propuestas, no pagos completados.
- Los contadores de YouTube son snapshots; registrar la fecha de consulta.
- Reddit es autoseleccionado y no representa tamaño de mercado.
- Ningún dato aquí es volumen de búsqueda ni previsión de ingresos.
