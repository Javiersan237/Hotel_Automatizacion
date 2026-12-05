# Misión 5 · Las herramientas

El proceso a automatizar es: **llega una reservación por correo → se registra en el calendario → 48 h antes se mandan instrucciones al huésped → al salir se pide una reseña**, sin registrar nunca dos reservaciones que se traslapen. Esta misión documenta qué herramienta se eligió para lograrlo y por qué.

## Matriz de decisión

Calificación de 1 a 5 por criterio; el total es la suma de (calificación × peso).

| Criterio | Peso | n8n Cloud | Make | Google Apps Script |
|---|---|---|---|---|
| Cumple la restricción del caso | 3 | 5 | 4 | 5 |
| Corre en la nube, sin la computadora encendida | 3 | 5 | 5 | 5 |
| Tiene el disparador que necesito (correo nuevo) | 3 | 5 | 5 | 4 |
| La sabemos usar o aprender a tiempo | 2 | 4 | 3 | 3 |
| Es gratis o su prueba alcanza | 1 | 3 | 2 | 5 |
| Se exporta y se guarda en el repositorio | 1 | 5 | 5 | 5 |
| **Criterio propio del caso:** compara fechas entre reservaciones con lógica propia | 2 | 5 | 3 | 5 |
| **Total ponderado** | | **71** | **61** | **68** |

**Resultado:** gana **n8n Cloud** por su disparador de Gmail y porque el flujo se ve completo en pantalla, lo que ayuda a explicarlo en la defensa. Google Apps Script queda cerca y es el respaldo si la prueba de n8n falla. Make queda abajo porque cada paso gasta un crédito de los 1,000 mensuales de su plan gratuito. El caso aparece en el catálogo de n8n y de Make, así que la elección queda dentro de lo validado.

**Por qué el criterio propio.** El corazón del caso es decidir si dos reservaciones se enciman (`nueva.entrada < existente.salida` y `nueva.salida > existente.entrada`). Eso no lo resuelve un nodo ya hecho: requiere escribir la comparación. Por eso se califica qué tan cómodo es meter lógica propia en cada herramienta (en n8n, un nodo Code con JavaScript; en Make, funciones de fecha más limitadas).

## Ficha del stack

| Pieza | Tipo | Versión exacta | Qué hace en el proyecto | Qué se descartó y por qué |
|---|---|---|---|---|
| n8n Cloud | Herramienta sin código | n8n 3.4.4 | Corre los flujos A y B en la nube | Make: gasta un crédito por paso |
| JavaScript | Lenguaje de programación | El Node.js que trae n8n 3.4.4 (no se instala aparte) | Solo en los nodos Code: leer el texto de cada plataforma y comparar fechas. n8n corre sobre Node.js, así que el código se escribe en JavaScript dentro de la herramienta | Python: el nodo Code también lo acepta, pero con más limitaciones; JavaScript es el lenguaje nativo de n8n |
| Gmail | Servicio o API | Gmail Google V1 | Recibe las reservaciones y envía los avisos | Outlook: Calendar y Sheets ya están en la misma cuenta de Google |
| Google Sheets | Servicio o API | RESTful versión v4 | Base de datos del proyecto (4 hojas) | SQLite: obligaría a subirlo al repositorio en cada cambio |
| Google Calendar | Servicio o API | Google Calendar V3 | Calendario del hotel, un evento por reservación | La hoja sola: el caso pide calendario |
| JSON | Formato de datos | n/a (estándar) | Export de cada flujo en `/flujo` | — |
| Markdown con Mermaid | Formato de datos | La que usa GitHub para dibujar los diagramas (no se instala) | Archivos de cada misión y sus diagramas | Imágenes: no se pueden revisar en un diff |
| Git y GitHub | Servicio o API | git version 2.55.0 | Repositorio, issues, hitos y tablero | — |

## Decisiones de diseño

| Decisión | Opciones | Elegimos | Consecuencia |
|---|---|---|---|
| Dónde guardar las reservaciones | Google Sheets, CSV, SQLite | Google Sheets | El dueño del hotel la consulta sin instalar nada y n8n la lee y escribe con su nodo oficial. El traslape se revisa contra la hoja (no contra el calendario). No sirve si las reservaciones crecen a miles de filas |
| Cómo leer los datos de cada correo | Por posición en el texto, por etiqueta («Habitación:», «Entrada:»), con IA | Por etiqueta, en un nodo Code con JavaScript | Aguanta que cada plataforma salude distinto y ponga los datos en otro orden. Un correo sin etiquetas no se entiende y pasa a «Error de datos». No usa IA, así que no depende de cuotas externas |
| Qué hacer con un correo que no se entiende | Detener el flujo, ignorarlo, marcarlo «Error de datos» y avisar | Marcarlo «Error de datos», avisar al responsable y seguir con el siguiente | No se pierden las reservaciones que llegan después. El responsable debe atender los avisos a mano |

