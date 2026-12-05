# Misión 6 · Prueba de funcionamiento

El proceso corre en **n8n Cloud** con dos flujos que comparten una hoja de cálculo y un calendario:

- **Flujo A · Entrada de reservaciones:** se dispara con cada correo de reservación. Extrae los datos, los valida, revisa el traslape y registra la reservación o avisa al responsable.
- **Flujo B · Avisos al huésped:** se dispara por horario. Manda las instrucciones de llegada 48 h antes, pide la reseña cuando el huésped ya salió y envía el reporte diario.

## Vista general

```mermaid
flowchart LR
    CORREO["📧 Correo de la plataforma<br/>(Booking, Airbnb, Expedia)"] --> A["⚙️ Flujo A<br/>Entrada de reservaciones"]
    RELOJ["⏰ Reloj<br/>(cada 30 min y 20:00)"] --> B["⚙️ Flujo B<br/>Avisos al huésped"]

    A <--> HOJA[("📊 Hoja «Hotel Catorce · Reservaciones»<br/>Reservaciones · Habitaciones · Conflictos · Configuración")]
    B <--> HOJA
    A --> CAL["📅 Calendario del hotel"]
    A --> RESP["👤 Responsable<br/>(avisos de error y de conflicto)"]
    B --> HUESPED["👤 Huésped<br/>(instrucciones y reseña)"]
    B --> RESP2["👤 Responsable<br/>(reporte diario)"]
```

## Flujo A · Entrada de reservaciones

**Disparador:** Gmail Trigger revisa la bandeja del hotel **cada minuto**. Solo toma correos no leídos que traen las etiquetas `Plataforma`, `Entrada` y `Salida` y que no envió la propia cuenta del hotel (`-from:me`). Así los avisos que manda el sistema no vuelven a entrar como reservaciones.

```mermaid
flowchart TD
    T(["📧 Gmail Trigger<br/>cada minuto"]) --> L{{"🔁 Una por una<br/>(un correo a la vez)"}}
    L -- "loop" --> X["Extraer datos<br/>(Code: busca cada etiqueta)"]
    X --> C["Leer configuración<br/>(Sheets)"]
    C --> H["Leer habitaciones<br/>(Sheets)"]
    H --> V["Validar<br/>(Code)"]
    V --> D{"¿Datos válidos?"}

    D -- "no" --> E1["Agregar error<br/>(Sheets · estado «Error de datos»)"]
    E1 --> E2["✉️ Aviso de error<br/>al responsable"]

    D -- "sí" --> R["Leer registradas<br/>(Sheets)"]
    R --> S["Revisar traslape<br/>(Code)"]
    S --> K{"¿Choca?"}

    K -- "sí" --> C1["Agregar a Conflictos<br/>(Sheets)"]
    C1 --> C2["✉️ Aviso de conflicto<br/>al responsable"]

    K -- "no" --> G1["Agregar reservación<br/>(Sheets · estado «Registrada»)"]
    G1 --> G2["📅 Crear evento<br/>(Calendar, día completo)"]
    G2 --> G3["Guardar id del evento<br/>(Sheets)"]

    E2 --> L
    C2 --> L
    G3 --> L
    L -- "done" --> FIN(["Fin"])
```

| Paso (nodo) | Qué hace |
|---|---|
| Gmail Trigger | Detecta el correo nuevo (RF1). Entrega el cuerpo completo (*Simplify* apagado), no el resumen de Gmail, que se corta a unos 200 caracteres |
| Una por una | Procesa los correos de uno en uno. Cada reservación queda registrada antes de revisar la siguiente, así que dos correos de la misma habitación que llegan en el mismo minuto no pueden pasar los dos |
| Extraer datos | Busca cada etiqueta (`Plataforma:`, `Código:`, `Huésped:`, `Correo:`, `Habitación:`, `Entrada:`, `Salida:`) y saca los 7 datos (RF2). Acepta etiquetas sin acento, fechas `AAAA-MM-DD` o `DD/MM/AAAA` y texto pegado con formato |
| Leer configuración / Leer habitaciones | Traen el correo del responsable y las 14 habitaciones que existen |
| Validar | Revisa que no falte ningún dato, que la habitación exista y que la salida sea posterior a la entrada (RF3) |
| ¿Datos válidos? → Agregar error → Aviso de error | Si algo falla, guarda la fila con estado «Error de datos», avisa al responsable y **sigue con el siguiente correo** |
| Leer registradas → Revisar traslape | Compara contra las reservaciones «Registrada» de la misma habitación: choca si `nueva.entrada < existente.salida` y `nueva.salida > existente.entrada` (RF4, restricción del caso) |
| ¿Choca? → Agregar a Conflictos → Aviso de conflicto | La reservación **no** se registra: queda en Conflictos con el id contra el que chocó y se avisa al responsable |
| Agregar reservación → Crear evento → Guardar id del evento | Registra la reservación, crea su evento de día completo en el calendario y guarda el id del evento en la hoja (RF5) |

## Flujo B · Avisos al huésped

> En construcción (Yordi). El diseño sigue la tabla de trazabilidad de `4-planos.md`; los nombres de los nodos se ajustan cuando el flujo quede exportado en `/flujo`.

```mermaid
flowchart TD
    T1(["⏰ Schedule Trigger<br/>cada 30 min"]) --> LR["Leer reservaciones<br/>(Sheets)"]
    LR --> F1{"Filter «Llegan en 48 h»<br/>Registrada · entrada ≤ 48 h<br/>· instrucciones sin enviar"}
    F1 -- "sí" --> I1["✉️ Instrucciones<br/>al huésped"]
    I1 --> I2["Marcar enviadas<br/>(Sheets)"]
    LR --> F2{"Filter «Ya salieron»<br/>Registrada · salida < hoy<br/>· reseña sin pedir"}
    F2 -- "sí" --> R1["✉️ Reseña<br/>al huésped"]
    R1 --> R2["Marcar reseña<br/>(Sheets)"]

    T2(["⏰ Schedule Trigger<br/>diario 20:00"]) --> LD["Leer reservaciones<br/>y conflictos (Sheets)"]
    LD --> AR["Armar reporte<br/>(Code: registradas,<br/>conflictos y errores del día)"]
    AR --> RP["✉️ Reporte diario<br/>al responsable"]
```

| Decisión | Cuándo se manda | Cómo se evita mandarlo dos veces |
|---|---|---|
| Instrucciones de llegada (RF6) | La entrada está dentro de las próximas 48 h | Se marca la columna `instrucciones_enviadas` y el filtro ignora las filas ya marcadas |
| Solicitud de reseña (RF7) | La fecha de salida ya pasó | Se marca la columna `resena_pedida` |
| Reporte diario (RNF1) | Todos los días a las 20:00 | Corre una sola vez al día |

## La hoja «Hotel Catorce · Reservaciones»

| Pestaña | Columnas | Quién escribe |
|---|---|---|
| Reservaciones | id, plataforma, codigo_plataforma, huesped, correo_huesped, habitacion, entrada, salida, estado, evento_calendario, instrucciones_enviadas, resena_pedida, recibida_el, valido, errores | Flujo A (alta) y Flujo B (marcas) |
| Habitaciones | numero, tipo, capacidad | A mano (14 habitaciones) |
| Conflictos | recibida_el, plataforma, codigo_plataforma, habitacion, entrada, salida, choca_con_id, avisado_el | Flujo A |
| Configuración | clave, valor (correo del responsable, textos y horarios) | A mano |

## Archivos exportados

| Archivo | Contenido |
|---|---|
| [`flujo/flujo-a-entrada-reservaciones.json`](flujo/flujo-a-entrada-reservaciones.json) | Flujo A exportado de n8n 3.4.4 |
| `flujo/flujo-b-avisos.json` | Flujo B (se agrega al terminarlo) |
| [`flujo/datos-prueba.md`](flujo/datos-prueba.md) | Los 12 correos de prueba y su resultado esperado |

Las credenciales de Gmail, Sheets y Calendar viven en n8n; el JSON solo guarda su nombre, nunca la contraseña ni el token (RNF3).

## Prueba del Flujo A

Prueba hecha el **5 de diciembre de 2026** en n8n Cloud, con el flujo publicado, enviando los 12 correos de [`datos-prueba.md`](flujo/datos-prueba.md) desde una cuenta distinta a la del hotel.

| # | Correo | Esperado | Obtenido | Pasa |
|---|---|---|---|---|
| 1 | BK-10234 · hab. 3 · 10→12 dic | Registrada | Registrada, con evento en el calendario | ✅ |
| 2 | HMX4521 · hab. 5 · 09→11 dic | Registrada | Registrada | ✅ |
| 3 | EX-778201 · hab. 9 · 12→14 dic | Registrada | Registrada | ✅ |
| 4 | HMX4522 · hab. 3 · 11→13 dic | Conflicto con la #1 | En Conflictos, choca con BK-10234; llegó el aviso al responsable | ✅ |
| 5 | EX-778202 · hab. 3 · 12→14 dic | Registrada (caso límite) | Registrada | ✅ |
| 6 | BK-10235 · hab. 15 | Error de datos | «habitación inexistente» | ✅ |
| 7 | HMX4523 · 15→13 dic | Error de datos | «la salida no es posterior a la entrada» | ✅ |
| 8 | EX-778203 · sin nombre | Error de datos | «falta huesped» | ✅ |
| 9 | BK-10236 · después de 3 errores | Registrada | Registrada | ✅ |
| 10 | HMX4524 · llega mañana | Registrada | Registrada (6→7 dic) | ✅ |
| 11 | EX-778204 · ya salió | Registrada | Registrada (2→4 dic) | ✅ |
| 12 | BK-10237 · llegada lejana | Registrada | Registrada (22→24 dic) | ✅ |

**Total:** 8 registradas, 1 conflicto y 3 errores de datos, igual a lo esperado. Las reservaciones 10, 11 y 12 quedan listas para probar el Flujo B.

### Problemas encontrados y cómo se corrigieron

| Problema | Causa | Corrección |
|---|---|---|
| Si llegaban varios correos en el mismo minuto, solo se registraba el primero | Los nodos Code leían solo el primer correo del lote | Nodo «Una por una» (Loop Over Items, lote de 1) |
| Los avisos del sistema podían volver a entrar como reservaciones | El disparador leía todos los correos de la bandeja | Filtro de Gmail `-from:me Plataforma Entrada Salida` |
| Correos con la fecha de salida cortada («2026») | El disparador tenía *Simplify* encendido y solo entregaba el resumen de Gmail | *Simplify* apagado: llega el cuerpo completo |
| Correos pegados con formato no se entendían | Espacios especiales y saltos de línea del HTML | Extraer datos limpia el texto antes de buscar las etiquetas |
| Otra automatización de la misma cuenta contestaba y marcaba como leídos los correos | Un activador de Apps Script de otro proyecto | Se desactivó ese activador |

## Supuestos

- Las plataformas mandan los datos con etiqueta al inicio de cada línea (`Habitación: 3`). Un correo sin etiquetas se marca «Error de datos» y se avisa al responsable.
- Las plataformas solo envían reservaciones con fechas futuras, porque no permiten reservar hacia atrás. El sistema no rechaza fechas pasadas; eso además permite probar la solicitud de reseña (RF7) con un huésped que ya salió.
- El traslape se revisa contra la hoja, no contra el calendario. La hoja es la fuente de verdad.
- El día de salida queda libre: una reservación que entra el mismo día que sale otra no es conflicto.

## Video

🎬 [Video de 2 minutos](#): se envía un correo de reservación, no se toca nada y se muestra el resultado en la hoja, el calendario y el aviso. *Se agrega al grabarlo.*
