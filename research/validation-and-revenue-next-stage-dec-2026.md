# Shorties: validación comercial y de temas — 11 de diciembre de 2026

## Decisión de esta etapa

La siguiente apuesta no debe ser «un canal de Excel» ni «un canal de IA». La hipótesis que merece una prueba barata es **tutoriales de resolución de problemas de datos operativos**, empezando por CSV/Excel/Power Query. El formato es grabación de pantalla + voz original, sin cámara.

Esto sigue siendo una hipótesis: las fuentes públicas prueban que hay contenido y problemas existentes, no que un canal nuevo vaya a captar visitas ni clientes.

## Evidencia nueva

### 1. Existe una categoría activa de Power Query, pero está competida

- Developer Educators indexa 49 creadores y 194 videos de Power Query. Entre los resultados aparecen videos evergreen con cientos de miles de vistas y videos recientes; su índice declara 20 videos publicados en los últimos seis meses. Es un directorio de terceros, no Analytics de YouTube. Fuente: https://developereducators.com/best/power-query/
- Su listado de canales registra 225 canales que enseñan Power Query. Esto confirma competencia y amplitud de oferta; no estima búsquedas mensuales. Fuente: https://developereducators.com/lists/best-power-query-channels/
- Un video de Leila Gharani sobre Power Query para principiantes acumulaba más de 900.000 vistas en el resultado de YouTube consultado. Es un benchmark de gran creadora, no una expectativa para un canal nuevo. Fuente: https://www.youtube.com/watch?v=x7mzOYEn0XA
- Un agregador de uploads registró el tutorial de excelisfun «Append .CSV, .JSON, .XLSB, .XLSX, .XML Files Into One Table» con 3.447 vistas el 8 de diciembre de 2026. Es una observación puntual del contador público, no una curva de crecimiento ni un outlier normalizado. Fuente: https://digitalcreators.jp/en/channel/en/UCkndrGoNpUDV-uia6a9jwVg/videos/

**Lectura:** los tutoriales amplios tienen competencia fuerte. La oportunidad potencial está en búsquedas de tareas y errores concretos, donde el video demuestra una solución completa y descargable.

### 2. YouTube ofrece una herramienta mejor para validar temas

YouTube Studio Research permite explorar búsquedas y videos relacionados, filtrar por videos/Shorts, vistas, fecha, tamaño del canal, antigüedad y *outlier score*. YouTube define los content gaps como búsquedas para las que faltan resultados de calidad, coincidencias exactas o resultados relevantes/actualizados.

Fuentes oficiales:
- https://support.google.com/youtube/answer/17232321?hl=en-LA
- https://support.google.com/youtubecreatorstudio/answer/11962757?hl=en

**Implicación:** no afirmar volumen de búsqueda usando contadores de vistas. Al abrir el canal, guardar capturas/fechas de Research para cada tema y comparar videos recientes de canales pequeños. Los datos públicos actuales sirven para preseleccionar; la validación definitiva exige el panel de Studio y las métricas propias.

### 3. El camino de servicios tiene un cobro más directo que los afiliados

Upwork publica Direct to Local Bank para Argentina en ARS: tarifa de USD 0,99 por retiro, límite de USD 3.000 y plazo habitual de hasta cuatro días hábiles; pueden aplicar cargos bancarios o retenciones locales. La opción se configura desde la cuenta y debe verificarse para el banco concreto.

Fuentes:
- https://support.upwork.com/hc/en-us/articles/211060578-What-are-the-fees-limits-and-timing-of-Direct-to-Local-Bank-payments
- https://support.upwork.com/hc/en-us/articles/211063888-How-to-withdraw-earnings-with-Direct-to-Local-Bank

Esto no hace que Upwork sea necesariamente el mejor canal de adquisición (hay competencia, comisiones de plataforma y presupuestos publicados no equivalen a contratos), pero confirma un rail de retiro argentino documentado para trabajos cobrados en la plataforma. Para clientes directos, todavía hay que acordar método, facturación y condiciones antes de aceptar.

### 4. Afiliados: términos atractivos no equivalen a dinero cobrable

**n8n**
- La página oficial ofrece 30% de los ingresos netos de referencias n8n Cloud durante 12 meses.
- Paga mensualmente por PayPal, solo cuando el saldo alcanza EUR 100.
- La comisión varía con el ingreso neto y el plan; no debe calcularse como 30% del precio bruto mostrado.
- El programa aplica a n8n Cloud; no se debe prometer comisión por instalaciones self-hosted gratuitas.
- Fuente: https://n8n.io/affiliates/

Ejemplo de fricción: si una referencia genera una comisión pequeña cada mes, puede tardar bastante en alcanzar el mínimo de EUR 100; una persona que prueba una herramienta gratis no genera comisión. El payout argentino efectivo de PayPal no se ha validado en una cuenta real. Por eso n8n es un afiliado de alta relevancia editorial para videos de automatización, pero no una fuente de caja inmediata garantizada.

**Hostinger**
- El acuerdo vigente consultado ofrece hasta 40% para determinadas compras iniciales elegibles de 12 meses o más; no es una tasa plana para todos los productos.
- La ayuda oficial indica mínimo de USD 100 por PayPal o USD 500 por transferencia bancaria, y liberación tras el período de devolución de 30 días.
- Fuentes: https://www.hostinger.com/legal/affiliate-program-agreement y https://www.hostinger.com/support/1583263-how-are-affiliate-commissions-paid-at-hostinger/
- Es un encaje secundario: hosting tiene sentido para videos de publicación/web, no para un tutorial de CSV sin relación. No forzar recomendaciones para perseguir comisión.

## Ranking provisional de hipótesis de contenido

1. **CSV/Excel que pierde ceros iniciales, cambia fechas o separadores decimales.** Problema concreto, fácil de demostrar, riesgo alto de que el público busque una solución puntual y no vuelva; CTA: checklist de preimportación.
2. **Combinar 12 archivos CSV mensuales automáticamente con Power Query.** Tarea recurrente, buen puente a plantillas y servicio; competencia demostrada.
3. **Detectar duplicados que no son realmente duplicados.** Puede conectar con conciliación, CRM y calidad de datos; exige explicar criterios con claridad.
4. **Limpiar un CSV antes de importarlo a Shopify/CRM/contabilidad.** Intención comercial potencialmente mayor, pero hay que evitar prometer compatibilidad con todos los sistemas.
5. **Arreglar un flujo n8n que falla al leer/escribir Google Sheets.** Alta intención de implementación; mayor complejidad técnica y riesgo de credenciales/OAuth.
6. **Convertir un export de ventas en un reporte semanal.** Buen puente a servicio recurrente; se debe diferenciar de tutoriales genéricos de dashboards.

La matriz de temas está en `data/topic-validation-scorecard-dec-2026.csv`. Las puntuaciones son juicios de priorización, no métricas de mercado.

## Experimento recomendado: 6 videos, 30 días

### Antes de grabar
Para cada tema:
1. Buscar 3–5 frases exactas en YouTube Studio Research (si la cuenta lo permite).
2. Registrar el interés mostrado por Studio, content gaps y filtros disponibles.
3. Tomar 5–10 resultados recientes de canales con menos de 50K suscriptores.
4. Registrar fecha, vistas, antigüedad, duración, formato, subs si son públicos y CTA.
5. Separar resultados de búsqueda, recomendaciones y Shorts; no mezclar.
6. No grabar un tema si solo tiene resultados de cursos largos genéricos y ninguna señal de tarea concreta.

### Publicación
- 4 videos largos de 5–9 minutos en 30 días, más 1–2 Shorts derivados por video.
- Grabar pantalla y voz propia; usar datos sintéticos; entregar archivo de práctica/checklist original.
- Un CTA por video: descargar el recurso o solicitar una revisión de archivo. No vender una automatización compleja a quien solo quiere corregir una celda.
- No insertar afiliados que no sean necesarios para resolver el problema.

### Métricas y reglas
Registrar a 48 h, 7, 28 y 90 días:
- impresiones, CTR, vistas, duración media y retención a 30 segundos;
- tráfico de búsqueda, sugeridos y externo;
- clics al recurso, descargas, respuestas, leads calificados;
- solicitudes cotizadas, ventas cobradas y horas reales de producción;
- país/idioma del público, cuando Studio lo permita.

**No usar suscriptores como métrica principal.** Señal de interés comercial: consultas específicas, descarga del recurso y aceptación de una propuesta acotada. Una vista o un comentario no es un lead.

### Umbral de decisión al día 30
- Continuar un tema si muestra señales de búsqueda sostenidas y retención razonable frente a los demás videos, o si produce una consulta comercial cualificada aunque tenga pocas vistas.
- Reformular título/miniatura si hay impresiones sin clics.
- Mejorar el inicio/demostración si hay clics pero abandono temprano.
- Descartar temporalmente un tema si no obtiene impresiones, clics ni consultas tras revisar título, intención y distribución.
- No concluir que el nicho no funciona con solo cuatro videos; el objetivo es elegir el siguiente lote con datos, no proclamar éxito/fracaso prematuro.

## Riesgos y controles
- No usar datos reales de clientes; generar CSV sintéticos.
- No mostrar correos, tokens, credenciales, datos personales o paneles privados.
- Mantener copia del archivo original y mostrar validación antes/después.
- No prometer que un flujo automático es infalible; incluir revisión humana y manejo de excepciones.
- Revelar relaciones de afiliación y patrocinios de acuerdo con las reglas de YouTube y la ley aplicable.
- No enviar spam en comunidades ni publicar enlaces promocionales donde las reglas no lo permitan.

## Conclusión

La investigación respalda **probar primero tutoriales de tareas concretas de CSV/Excel/Power Query**, con un puente de servicio pequeño y medible. No respalda todavía apostar a un canal genérico de Excel, depender de sponsors entrantes ni contar afiliados como ingreso próximo. El próximo gran salto de calidad será ejecutar el experimento y recoger métricas propias.
