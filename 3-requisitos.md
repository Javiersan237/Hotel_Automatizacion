# Misión 3 · Requisitos

## Requisitos funcionales

| ID | Requisito | Se cumple si… | Prioridad |
|---|---|---|---|
| RF1 | El sistema detecta cada correo de reservación que llega a la cuenta del hotel | Con 10 correos de prueba de 3 plataformas distintas, los 10 se procesan sin que nadie intervenga | Debe |
| RF2 | El sistema extrae de cada correo: plataforma, código de reservación, huésped, correo del huésped, habitación, fecha de entrada y fecha de salida | En los 10 correos de prueba, los 7 datos guardados en la hoja coinciden con los del correo | Debe |
| RF3 | El sistema valida los datos extraídos (habitación existente, salida posterior a la entrada, ningún dato vacío) | Con 3 correos con errores (habitación inexistente, fechas invertidas, sin nombre), los 3 quedan con estado «Error de datos», el responsable recibe 3 avisos y el siguiente correo correcto sí se registra | Debe |
| RF4 | El sistema rechaza una reservación si la misma habitación ya está reservada en fechas que se traslapan (restricción del caso) | Con la habitación 3 registrada del 10 al 12, una nueva para la habitación 3 del 11 al 13 no se registra, queda en la hoja Conflictos y el responsable recibe un aviso; una del 12 al 14 sí se registra | Debe |
| RF5 | El sistema crea un evento en el calendario del hotel por cada reservación registrada | Cada reservación con estado «Registrada» tiene un evento con habitación, huésped, plataforma y las mismas fechas de la hoja | Debe |
| RF6 | El sistema envía al huésped las instrucciones de llegada 48 horas antes de su entrada | Una reservación con entrada dentro de las próximas 48 h recibe un solo correo de instrucciones en máximo 30 min; una con entrada en 5 días no recibe nada | Debe |
| RF7 | El sistema envía al huésped una solicitud de reseña después de su salida | Una reservación cuya fecha de salida ya pasó recibe un solo correo de reseña; al volver a correr el flujo no se envía otra vez | Debe |
| RF8 | El sistema funciona en la nube, sin ninguna computadora del equipo encendida | Con las dos computadoras apagadas, un correo de prueba enviado desde un celular queda registrado en la hoja y en el calendario | Debe |

## Requisitos no funcionales

| ID | Requisito | Se cumple si… | Prioridad |
|---|---|---|---|
| RNF1 | El sistema envía un reporte diario al responsable | Cada día a las 20:00 llega un correo con el número de reservaciones registradas, conflictos y errores del día, y los números coinciden con la hoja | Debería |
| RNF2 | El sistema registra una reservación en un tiempo máximo de 5 minutos desde que llega el correo | En 5 correos medidos con cronómetro, ninguno tarda más de 5 minutos en aparecer en la hoja | Debería |
| RNF3 | El sistema no guarda contraseñas, tokens ni claves en el repositorio | Al buscar en todos los archivos del repositorio las palabras «password», «token» y «key», no aparece ninguna credencial; todas están en las credenciales de n8n | Debe |
