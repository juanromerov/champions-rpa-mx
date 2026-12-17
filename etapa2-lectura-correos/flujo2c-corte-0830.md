# Flujo Etapa 2 · C · Corte 0830 (corre a las 8:25)

> v1.1 (2026-12-17) · Disparador por hora, L–V 8:25 (hora Colombia). El flujo y el archivo conservan el nombre `0830` (D-05). 🟠 entrada · 🟢 salida

```mermaid
flowchart TD
    classDef entrada fill:#fdba74,stroke:#c2410c,color:#111
    classDef salida fill:#86efac,stroke:#15803d,color:#111
    classDef paso fill:#e0f2fe,stroke:#0369a1,color:#111
    classDef decision fill:#fef9c3,stroke:#a16207,color:#111
    classDef gris fill:#e5e7eb,stroke:#6b7280,color:#111
    classDef nota fill:#fff,stroke:#9ca3af,color:#444,stroke-dasharray:4 3

    IN(("ENTRADA<br/>Hora 8:25 L–V<br/>(hora Colombia)")):::entrada
    FEST{"¿Hoy es festivo?<br/>(hoja Festivos)"}:::decision
    ENV{"¿El día ya está cerrado?<br/>(lista Control: enviando,<br/>enviado o sin_errores)"}:::decision
    FIN(["Fin: no se hace nada más"]):::gris
    ABRIR["Abrir la hoja de la semana<br/>(verificar que exista)"]:::paso
    PEND{"¿Hay filas esperadas sin estado?<br/>(los 17 esperados del catálogo + los LOG en_espera_log)"}:::decision
    RELEER["Releer los correos de hoy recibidos entre<br/>1:00 y 8:25, solo del remitente del robot, en la<br/>bandeja de entrada y los no deseados<br/>(se descartan los que ya están en el Registro)"]:::paso
    OUTA(("SALIDA → Flujo A<br/>mover cada correo hallado a la carpeta<br/>que escucha A (eso dispara A)")):::salida
    INB(("ENTRADA ← Flujo A<br/>filas que A creó en el Registro<br/>con los correos movidos")):::entrada
    ESPERA["Esperar hasta 120 s, revisando el Registro cada 10 s,<br/>a que A procese los correos movidos<br/>y volver a leer el Registro de hoy"]:::paso
    SIGUE{"¿Alguna fila esperada<br/>sigue sin estado?"}:::decision
    SINLL["Por cada una, crear su fila con su id_fila (un guid<br/>generado una sola vez) o actualizar la en_espera_log<br/>por su ID de SharePoint: estado sin_llegar · cod_error 0<br/>observacion corte_0830 · id_correo y recibido vacíos<br/>paso clasificado (el 0 se pone siempre, sin aviso)"]:::paso
    OUTE(("SALIDA → Etapa 3 (pasada final)<br/>todas las filas clasificado del día,<br/>incluido sin_llegar · cod_error 0")):::salida
    NOTA["La pasada final deja la bitácora completa antes del consolidado.<br/>A las 8:31 (seis minutos después de que arranca el corte) la Etapa 4 corre con su propio disparador<br/>y reintenta hasta 4 veces si el corte aún no termina (D-54).<br/>Después del consolidado la bitácora no se modifica"]:::nota

    IN --> FEST
    FEST -- Sí --> FIN
    FEST -- No --> ENV
    ENV -- Sí --> FIN
    ENV -- No --> ABRIR --> PEND
    PEND -- No --> OUTE
    PEND -- Sí --> RELEER --> OUTA
    OUTA -.-> INB
    INB --> ESPERA --> SIGUE
    SIGUE -- No --> OUTE
    SIGUE -- Sí --> SINLL --> OUTE
    OUTE -.-> NOTA
```

## Lectura rápida

| Conexión | Variable | Con quién |
|---|---|---|
| 🟠 Entrada | Hora 8:25 L–V | Disparador por hora |
| 🟢 Salida | Cada correo hallado se mueve a la carpeta que escucha A (A lo procesa) | Flujo A |
| 🟠 Entrada | Filas que A creó en el Registro con los correos movidos | Flujo A |
| 🟢 Salida | Pasada final: todas las filas `clasificado` del día (incluye rpa, sin_llegar, cod_error 0) | Etapa 3 |

## Reglas básicas de arranque

1. Si hoy es festivo, la ejecución termina sin hacer nada.
2. Si el día ya está cerrado en la lista Control, la ejecución termina sin hacer nada.
3. Siempre termina llamando a la Etapa 3 como pasada final, haya o no RPA sin llegar: así la bitácora queda completa (y lo que haya fallado antes se vuelve a escribir) antes del consolidado.
4. La Etapa 4 arranca a las 8:31 con su propio disparador, seis minutos después de que arranca el corte, y reintenta hasta 4 veces (D-54).
