# Evidencia de problemas en comunidades: CSV y n8n — 11 Dec 2026

## Qué aporta esta muestra
Los hilos públicos no miden búsquedas ni disposición a pagar. Sirven para comprobar que un problema existe en lenguaje natural, observar sus detalles y descubrir qué resultado necesita el usuario. Votos bajos no equivalen a ausencia de demanda; votos altos tampoco equivalen a ventas.

## CSV / Excel: pérdida y transformación de datos
1. En r/excel, un hilo del 18 Jun 2024 describe que Excel elimina ceros iniciales al abrir un CSV, incluso después de haber configurado una columna como texto durante una importación anterior. El post recibió 46 votos positivos en el snapshot consultado. Es un problema antiguo y persistente, aunque no es una señal de demanda de diciembre de 2026.
2. En r/excel, un hilo del 25 Aug 2026 describe que Excel cambia la representación de importes con dos decimales al abrir CSV; recibió 75 votos positivos en el snapshot consultado. El usuario explica que necesita auditar los valores originales sin que Excel los reformatee.
3. En r/QuickBooks, una persona describe fallos al importar CSV bancarios por números y caracteres dentro de descripciones de transacciones. El hilo muestra el coste operativo de transformar miles de líneas manualmente y una solución alternativa (cambiar de banco), pero es de hace más de dos años y no se debe usar como tendencia actual.

### Implicación editorial
El ángulo no debería ser "Excel tips". Debe ser "preservar integridad del dato al importar/exportar":
- conservar IDs, teléfonos y códigos con ceros iniciales;
- evitar que Excel cambie decimales o fechas;
- validar que un CSV exportado mantiene exactamente los valores esperados;
- preparar importaciones para sistemas contables/CRM sin modificar silenciosamente descripciones.

## n8n / Google Sheets: problemas de OAuth y operación
1. En r/n8n, un hilo del 19 May 2026 pregunta por credenciales Google Sheets OAuth que se crean pero no terminan de autenticar en una instancia autoalojada en HostGator. Las respuestas apuntan a callback/redirect URI, pero son sugerencias de usuarios, no diagnóstico confirmado.
2. En r/n8n, un hilo del 7 Sep–14 Oct 2026 sobre conectar Google Sheets y Gmail en self-hosted n8n discute redirect URI que cambia con túneles, APIs no habilitadas, test users y URL pública mal configurada.
3. En r/n8n, un hilo del 24 Jun 2026 describe Google Sheets credentials que fallan por redirect URI y WEBHOOK_URL incorrecta en una instancia con ngrok. Un comentario dice que el flujo terminó funcionando tras reiniciar, por lo que no debe tratarse como una solución universal.
4. En r/n8n, un hilo del 17 Feb 2026 informa que credenciales Google se desconectan tras siete días; respuestas atribuyen el problema a la app OAuth en modo Testing, pero no hay confirmación independiente de la causa.
5. Un hilo del 7 Aug 2026 describe callback OAuth que queda detenido por cold start de Render free tier. Esto señala un límite de infraestructura, no un error de usuario que se arregle siempre con una configuración.

### Implicación editorial
El tema n8n tiene más valor potencial por reparación que por afiliación, pero aumenta la responsabilidad técnica. Un tutorial debe:
- reproducir el error en una versión identificada;
- distinguir n8n Cloud de self-hosted;
- indicar proveedor/hosting y proxy/túnel;
- no recomendar exponer endpoints administrativos ni compartir secretos;
- explicar cómo comprobar el callback sin publicar Client Secret, tokens o credenciales;
- actualizar el video cuando cambien las pantallas o versiones.

## Comparación y recomendación
| Criterio | CSV / Excel reliability | n8n / Google OAuth rescue |
|---|---|---|
| Evidencia comunitaria | Problemas de integridad repetidos en varios años | Varios hilos 2026 con fallos concretos |
| Dificultad de producción | Baja-media; datos sintéticos y demo local | Media-alta; reproducir hosting/OAuth |
| Riesgo de daño | Pérdida o corrupción de datos si se enseña mal | Exposición de credenciales, endpoints o mala configuración |
| Oferta inicial | Auditoría de CSV, reconciliación, control de importación | Diagnóstico de workflow con alcance muy delimitado |
| Primer experimento | Recomendado | Segundo bloque, después de validar la capacidad técnica |

**Decisión:** empezar con un video de integridad CSV/Excel y uno de consolidación con validación. Mantener n8n como segundo cluster; no descartarlo, pero no presentarse como especialista en OAuth hasta reproducir y documentar los casos.

## Fuentes
- r/excel, "Excel keeps removing zeros on cells specifically formatted as Text", 18 Jun 2024: https://www.reddit.com/r/excel/comments/1dil7bq
- r/excel, "How is it possible that Excel does not have a global setting...", 25 Aug 2026: https://www.reddit.com/r/excel/comments/1vygjbh
- r/n8n, "Cannot connect Google Sheets API Credentials", 19 May 2026: https://www.reddit.com/r/n8n/comments/1thbtg5/cannot_connect_google_sheets_api_credentials/
- r/n8n, "Help a beginner! Trying to connect Google Sheets & Gmail in self-hosted n8n", Sep–Oct 2026: https://www.reddit.com/r/n8n/comments/1w7r58s/help_a_beginner_trying_to_connect_google_sheets/
- r/n8n, "Google Sheets n8n credential keeps failing", 24 Jun 2026: https://www.reddit.com/r/n8n/comments/1ue2a5r/google_sheets_n8n_credential_keeps_failing/
- r/n8n, "n8n keeps logging me out of Google", 17 Feb 2026: https://www.reddit.com/r/n8n/comments/1r7buba/n8n_keeps_logging_me_out_of_google/
- r/n8n, "Google OAuth stuck on Render loading splash screen", 7 Aug 2026: https://www.reddit.com/r/n8n/comments/1vhw9hj/google_oauth_stuck_on_render_loading_splash/
- r/QuickBooks, "Unable to import CSV due to numbers in the transaction description": https://www.reddit.com/r/QuickBooks/comments/1clti3u/unable_to_import_csv_due_to_numbers_in_the/
