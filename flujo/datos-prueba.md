# Datos de prueba · Hotel Catorce

Correos de reservación inventados para probar el Flujo A y el Flujo B. Ningún dato es real: los nombres son inventados y los correos usan el dominio `example.com`, que está reservado para pruebas y no pertenece a nadie.

## Cómo se usan

1. Desde cualquier cuenta de Gmail del equipo se envía cada correo a la cuenta del hotel, con el **asunto** y el **cuerpo** tal como están aquí.
2. Se envían **en orden**, del 1 al 12: el resultado de algunos depende de los anteriores (el traslape y el caso límite).
3. Antes de empezar, la pestaña Reservaciones de la hoja debe estar vacía (solo encabezados).

**Formato.** Cada plataforma abre su correo con un saludo distinto, pero los datos siempre vienen con la misma etiqueta al inicio de la línea (`Plataforma:`, `Código:`, `Huésped:`, `Correo:`, `Habitación:`, `Entrada:`, `Salida:`). Las fechas van como `AAAA-MM-DD` para que no haya duda entre día y mes. Así el Flujo A busca por etiqueta y no por posición.

## Resumen y resultado esperado

| # | Plataforma | Habitación | Entrada → Salida | Qué prueba | Resultado esperado | Requisito |
|---|---|---|---|---|---|---|
| 1 | Booking | 3 | 10 → 12 dic | Reservación correcta | Registrada en la hoja y en el calendario | RF1, RF2, RF5 |
| 2 | Airbnb | 5 | 09 → 11 dic | Reservación correcta | Registrada | RF1, RF2, RF5 |
| 3 | Expedia | 9 | 12 → 14 dic | Reservación correcta | Registrada | RF1, RF2, RF5 |
| 4 | Airbnb | 3 | 11 → 13 dic | **Traslape** con la #1 (misma habitación, otra plataforma) | **No** se registra; fila en Conflictos con `choca_con_id` de la #1 y aviso al responsable | RF4 |
| 5 | Expedia | 3 | 12 → 14 dic | **Caso límite:** entra el día que sale la #1 | Registrada (no es conflicto) | RF4 |
| 6 | Booking | 15 | 16 → 18 dic | **Error:** la habitación no existe | Estado «Error de datos» y aviso al responsable | RF3 |
| 7 | Airbnb | 7 | 15 → 13 dic | **Error:** salida antes de la entrada | Estado «Error de datos» y aviso al responsable | RF3 |
| 8 | Expedia | 10 | 17 → 19 dic | **Error:** falta el nombre del huésped | Estado «Error de datos» y aviso al responsable | RF3 |
| 9 | Booking | 13 | 18 → 20 dic | Correcta, después de tres errores | Registrada (el flujo siguió funcionando) | RF3 |
| 10 | Airbnb | 1 | *mañana* → *pasado mañana* | Llegada dentro de 48 h | Registrada y, en la siguiente vuelta del Flujo B, recibe **un solo** correo de instrucciones | RF6 |
| 11 | Expedia | 2 | *hace 3 días* → *ayer* | Huésped que ya salió | Registrada y recibe **un solo** correo de reseña | RF7 |
| 12 | Booking | 11 | 22 → 24 dic | Llegada lejana | Registrada; **no** recibe instrucciones todavía | RF6 |

**Totales:** 12 correos · 8 se registran · 1 traslape · 3 errores de datos · 1 caso límite.
El reporte diario (RNF1) de ese día debe decir: 8 registradas, 1 conflicto y 3 errores.

> Los correos 10 y 11 dependen del día en que se prueban. Antes de enviarlos se cambian las fechas: en el 10, la entrada es mañana; en el 11, la salida es ayer.

## Los correos

### 1 · Booking · reservación correcta
**Asunto:** Nueva reservación · Booking · BK-10234
```
Tienes una nueva reservación confirmada en Booking.

Plataforma: Booking
Código: BK-10234
Huésped: Ana López
Correo: ana.lopez@example.com
Habitación: 3
Entrada: 2026-12-10
Salida: 2026-12-12
```

### 2 · Airbnb · reservación correcta
**Asunto:** Reservación confirmada · Airbnb · HMX4521
```
¡Reservación confirmada! Un huésped reservó tu espacio.

Plataforma: Airbnb
Código: HMX4521
Huésped: Carlos Méndez
Correo: carlos.mendez@example.com
Habitación: 5
Entrada: 2026-12-09
Salida: 2026-12-11
```

### 3 · Expedia · reservación correcta
**Asunto:** Expedia · Confirmación de reservación EX-778201
```
Expedia: confirmación de reservación para su propiedad.

Plataforma: Expedia
Código: EX-778201
Huésped: Laura Torres
Correo: laura.torres@example.com
Habitación: 9
Entrada: 2026-12-12
Salida: 2026-12-14
```

### 4 · Airbnb · traslape con la #1
**Asunto:** Reservación confirmada · Airbnb · HMX4522
```
¡Reservación confirmada! Un huésped reservó tu espacio.

Plataforma: Airbnb
Código: HMX4522
Huésped: Miguel Ramírez
Correo: miguel.ramirez@example.com
Habitación: 3
Entrada: 2026-12-11
Salida: 2026-12-13
```

### 5 · Expedia · caso límite (entra el día que sale la #1)
**Asunto:** Expedia · Confirmación de reservación EX-778202
```
Expedia: confirmación de reservación para su propiedad.

Plataforma: Expedia
Código: EX-778202
Huésped: Sofía Hernández
Correo: sofia.hernandez@example.com
Habitación: 3
Entrada: 2026-12-12
Salida: 2026-12-14
```

### 6 · Booking · error: habitación que no existe
**Asunto:** Nueva reservación · Booking · BK-10235
```
Tienes una nueva reservación confirmada en Booking.

Plataforma: Booking
Código: BK-10235
Huésped: Jorge Castillo
Correo: jorge.castillo@example.com
Habitación: 15
Entrada: 2026-12-16
Salida: 2026-12-18
```

### 7 · Airbnb · error: fechas al revés
**Asunto:** Reservación confirmada · Airbnb · HMX4523
```
¡Reservación confirmada! Un huésped reservó tu espacio.

Plataforma: Airbnb
Código: HMX4523
Huésped: Valeria Ruiz
Correo: valeria.ruiz@example.com
Habitación: 7
Entrada: 2026-12-15
Salida: 2026-12-13
```

### 8 · Expedia · error: falta el nombre del huésped
**Asunto:** Expedia · Confirmación de reservación EX-778203
```
Expedia: confirmación de reservación para su propiedad.

Plataforma: Expedia
Código: EX-778203
Huésped:
Correo: reservas.sin.nombre@example.com
Habitación: 10
Entrada: 2026-12-17
Salida: 2026-12-19
```

### 9 · Booking · correcta después de los errores
**Asunto:** Nueva reservación · Booking · BK-10236
```
Tienes una nueva reservación confirmada en Booking.

Plataforma: Booking
Código: BK-10236
Huésped: Diego Morales
Correo: diego.morales@example.com
Habitación: 13
Entrada: 2026-12-18
Salida: 2026-12-20
```

### 10 · Airbnb · llegada dentro de 48 h (cambiar fechas el día de la prueba)
**Asunto:** Reservación confirmada · Airbnb · HMX4524
```
¡Reservación confirmada! Un huésped reservó tu espacio.

Plataforma: Airbnb
Código: HMX4524
Huésped: Fernanda Ortiz
Correo: fernanda.ortiz@example.com
Habitación: 1
Entrada: AAAA-MM-DD (mañana)
Salida: AAAA-MM-DD (pasado mañana)
```

### 11 · Expedia · huésped que ya salió (cambiar fechas el día de la prueba)
**Asunto:** Expedia · Confirmación de reservación EX-778204
```
Expedia: confirmación de reservación para su propiedad.

Plataforma: Expedia
Código: EX-778204
Huésped: Ricardo Silva
Correo: ricardo.silva@example.com
Habitación: 2
Entrada: AAAA-MM-DD (hace 3 días)
Salida: AAAA-MM-DD (ayer)
```

### 12 · Booking · llegada lejana
**Asunto:** Nueva reservación · Booking · BK-10237
```
Tienes una nueva reservación confirmada en Booking.

Plataforma: Booking
Código: BK-10237
Huésped: Paola Jiménez
Correo: paola.jimenez@example.com
Habitación: 11
Entrada: 2026-12-22
Salida: 2026-12-24
```
