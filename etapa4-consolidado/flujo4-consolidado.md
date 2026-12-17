# Flujo Etapa 4 · Consolidado de errores

> v1.1 (2026-12-17, D-64) · Detalle de la Etapa 4 · Lee el Registro del día y envía un único consolidado de errores por correo, solo cuando hay errores, y avisa por Teams al equipo interno siempre; cierra el día en la lista `Control`.
> 🟠 entrada · 🟢 salida (con la variable que viaja)

```mermaid
flowchart TD
    classDef entrada fill:#fdba74,stroke:#c2410c,color:#111
    classDef salida fill:#86efac,stroke:#15803d,color:#111
    classDef paso fill:#e0f2fe,stroke:#0369a1,color:#111
    classDef decision fill:#fef9c3,stroke:#a16207,color:#111
    classDef gris fill:#e5e7eb,stroke:#6b7280,color:#111
    classDef alerta fill:#fecaca,stroke:#b91c1c,color:#111

    INA(("ENTRADA · consolidación inmediata<br/>Llamada desde el flujo A<br/>(después de llamar a la Etapa 3)")):::entrada
    INB(("ENTRADA<br/>Hora 8:31 L-V<br/>(hora Colombia)")):::entrada

    FEST{"¿Hoy es festivo?"}:::decision
    FIN([" Fin: no se hace nada más "]):::gris
    CAND{"¿Ya hay fila de hoy en Control?<br/>(candado contra el doble envío)"}:::decision
    COMP{"¿Todos los esperados tienen estado<br/>y no queda ninguna fila en clasificado?<br/>(17 del catálogo + LOG esperados)"}:::decision
    ES831{"¿Es la entrada de las 8:31?"}:::decision
    REINT{"¿Quedan llamadas?<br/>(hasta 4: 8:31, 8:33, 8:35 y 8:37)"}:::decision
    ESPERA["Esperar 2 minutos"]:::paso
    ALERTA1["⚠️ Alerta por correo y Teams (motivo, hora<br/>y enlace de la ejecución)<br/>no se envía; Control sin fila de hoy"]:::alerta

    RESV["Control: fila de hoy con enviando<br/>(reserva ANTES de enviar)"]:::paso
    UNICA{"¿Mi fila es la única de hoy<br/>en Control?"}:::decision
    BORRA1["Borrar mi fila de Control<br/>(responde carrera; las 8:31 reintenta)"]:::paso

    subgraph ALC["Envío · si algo falla aquí se activa la rama de falla"]
        LEER["Leer del Registro las filas de hoy<br/>(se ignora solo_registro)"]:::paso
        ERR{"¿Hay errores?<br/>error (código 1 a 18)<br/>o no llegó (código 0)"}:::decision
        SIN["Control: sin_errores<br/>hora_envio vacía · no se envía correo"]:::paso
        NOMB["Por cada error, ubicar el nombre del RPA<br/>en la hoja de la semana de la bitácora<br/>(fila_bitacora)"]:::paso
        ARMAR["Armar la tabla HTML con dos columnas:<br/>RPA (nombre de la bitácora)<br/>y Texto del error<br/>(columna error; código 0 = texto fijo<br/>No llegó el correo)"]:::paso
        ENV["Enviar el correo del ticket<br/>Asunto: Incidencia monitoreo cierre DD/MM/AAAA<br/>Para y CC: de la configuración"]:::paso
        LISTO["Control: estado enviado<br/>+ hora_envio (hora Colombia)"]:::paso
    end

    TSIN["Aviso en Teams al equipo interno:<br/>día sin errores (sin correo)"]:::paso
    TERR["Aviso en Teams al equipo interno:<br/>resumen de errores (remite al correo)"]:::paso
    FALLA["⚠️ Falla después de reservar:<br/>borrar la fila de hoy de Control<br/>y alerta de falla de la automatización"]:::alerta
    OUT((" SALIDA<br/>Día cerrado en Control<br/>Correo enviado si hubo errores y aviso en Teams siempre:<br/>el equipo genera el ticket en JIRA a mano ")):::salida

    INA --> FEST
    INB --> FEST
    FEST -- Sí --> FIN
    FEST -- No --> CAND
    CAND -- Sí --> FIN
    CAND -- No --> COMP
    COMP -- No --> ES831
    ES831 -- No --> FIN
    ES831 -- Sí --> REINT
    REINT -- Sí --> ESPERA --> COMP
    REINT -- No --> ALERTA1 --> FIN
    COMP -- Sí --> RESV --> UNICA
    UNICA -- No --> BORRA1 --> FIN
    UNICA -- Sí --> LEER --> ERR
    ERR -- No --> SIN --> TSIN --> OUT
    ERR -- Sí --> NOMB --> ARMAR --> ENV --> LISTO --> TERR --> OUT
    ALC -- falla --> FALLA --> FIN
```

## Lectura rápida

| Elemento | Detalle |
|---|---|
| Entradas | Dos formas de arrancar: consolidación inmediata (llamada desde el flujo A) y un disparador propio a las **8:31**, seis minutos después de que arranca el corte (8:25) |
| Guardas | Festivo en cada entrada. Antes de enviar se revisa `Control` como candado contra el doble envío (no es la guarda de día cerrado de las demás etapas) |
| Condición para consolidar | Todos los esperados tienen estado (17 filas del catálogo: 8 inicio, 8 finalización y 1 variación de precios, más los LOG esperados) y no queda ninguna fila en `clasificado` |
| Si no se cumple | En la consolidación inmediata termina sin hacer nada. A las 8:31 espera 2 minutos entre llamadas y hace hasta 4 en total (8:31, 8:33, 8:35 y 8:37); si sigue sin cumplirse, alerta y no envía |
| Qué entra al correo | Filas del día con error (código 1 a 18) o que no llegaron (código 0, incluidos los LOG esperados que no llegaron) |
| Tabla del correo | Dos columnas: `RPA` (nombre de la fila en la bitácora) y `Texto del error` (columna `error`; en código 0, el texto fijo `No llegó el correo`) |
| Día sin errores | `Control` queda en `sin_errores`, sin `hora_envio` y sin correo; el día queda cerrado; se avisa por Teams al equipo interno (D-64) |
| Aviso en Teams (D-64) | Siempre, al equipo interno. Con errores: resumen (cantidad, RPA y código) que remite al correo. Sin errores: solo el aviso. Sale solo en la ejecución que ganó la reserva y después del correo; si falla, es un aviso suave y no pasa por la rama de falla |
| Falla después de reservar | Se borra la fila de hoy de `Control` y salta la alerta; el siguiente disparador puede reintentar |
| Respuestas del hijo | `festivo`, `ya_cerrado`, `no_cumple`, `carrera`, `sin_errores`, `enviado` y `error`. El flujo de las 8:31 reintenta con `no_cumple` y `carrera`; con las demás termina sin alerta (con `error`, el Catch del hijo ya avisó) |
| Cómo se dibuja | El flujo de las 8:31 llama al mismo hijo que llama A. El diagrama los muestra juntos; el bucle de llamadas es del flujo de las 8:31 y el resto es del hijo |
| Salida | Fila del día en `Control` (`enviado` con `hora_envio`, o `sin_errores`) y, si hubo errores, el correo del ticket; en ambos casos, el aviso en Teams |
| `ticket` | Lo llena una persona a mano; fuera del alcance de la automatización |

## Decisiones aplicadas a esta etapa

1. **Un solo consolidado por día hábil**, no correos de corrección. Es una foto estable del día y el punto final de la bitácora: no se modifica después de enviarlo.
2. **Consolidación inmediata + disparador de las 8:31.** La inmediata detecta y comunica errores más temprano; la de las 8:31 cubre lo que no llegó. Los esperados se comparan por estado de cada fila, no por "llegó el RPA 17", porque los correos pueden llegar fuera de orden.
3. **No se envía con filas pendientes.** Hace falta que todos los esperados tengan estado y que no quede ninguna fila en `clasificado` (no está todavía en la bitácora). A las 8:31 se hacen hasta cuatro llamadas (la primera y tres reintentos, con 2 minutos entre una y otra) antes de alertar, para cubrir un corte lento.
4. **Lee el Registro.** Depende de la Etapa 2 y no de la Etapa 3. De la bitácora solo toma el nombre de cada fila con error.
5. **Candado en `Control`.** Si la consolidación inmediata ya envió (o está enviando), el disparador de las 8:31 lo ve y se detiene. Sin él saldrían dos correos.
6. **Reservar antes de enviar.** `enviando` → enviar → `enviado`. Después de reservar se comprueba que la fila propia sea la única de hoy, porque el conector de Excel no es atómico. La concurrencia de cada disparador se limita a 1.
7. **Si algo falla después de reservar**, se borra la fila de hoy de `Control` y se alerta; una fila `enviando` atascada cerraría el día sin correo.
8. **El texto del error se copia tal como viene en el correo**, en todos los errores. Lo que no llegó (código 0) lleva un texto fijo, definido en la configuración.
9. **El nombre del RPA sale de la bitácora**, no del Registro, para distinguir un cierre de su LOG.
10. **Correo solo cuando hay errores.** Un día sin errores se cierra en `Control` sin correo. El aviso por Teams sale siempre (D-64).
11. **Un inicio que no llegó se informa con código 0**, aunque el RPA haya terminado bien. El equipo correspondiente decide cómo lo maneja.
12. **Solo esta etapa escribe en `Control`** (estado y hora). Las demás solo leen.
13. **Si falla la automatización, se avisa** (alerta de falla); no se marcan falsos errores de RPA. Si el hijo falla después de reservar, borra la reserva por su `ID` en paralelo con el aviso y responde `error` (D-55).
14. **Aviso por Teams al equipo interno** (D-64): el consolidado se avisa también por Teams, con errores o sin ellos, para que se genere el ticket en JIRA. Con errores va además el correo; un día limpio solo lleva el aviso.
