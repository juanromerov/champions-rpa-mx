# Flujo Etapa 2 · B · Verificación de llegada del LOG

> v1.1 (2026-12-17) · Corre cuando un RPA con LOG asociado termina en error. No tiene arranque propio: lo llama el Flujo A. 🟠 entrada · 🟢 salida

```mermaid
flowchart TD
    classDef entrada fill:#fdba74,stroke:#c2410c,color:#111
    classDef salida fill:#86efac,stroke:#15803d,color:#111
    classDef paso fill:#e0f2fe,stroke:#0369a1,color:#111
    classDef decision fill:#fef9c3,stroke:#a16207,color:#111
    classDef gris fill:#e5e7eb,stroke:#6b7280,color:#111
    classDef nota fill:#fff,stroke:#9ca3af,color:#444,stroke-dasharray:4 3

    IN(("ENTRADA ← Flujo A<br/>rpa (solo si la fila quedó clasificado)")):::entrada
    TIENE{"¿El RPA tiene un LOG en el catálogo?<br/>(fila de tipo LOG con el mismo rpa)"}:::decision
    FIN(["Fin: no se espera LOG<br/>(responde sin_log)"]):::gris
    YA{"¿Ya hay una fila de LOG de hoy para ese rpa?<br/>(el LOG pudo llegar antes, o ya hay una espera)"}:::decision
    ESP["Crear la fila del LOG en el Registro con su id_fila<br/>(un guid generado una sola vez):<br/>estado log_esperado · paso en_espera_log<br/>(sin sondeo: el flujo no se queda esperando)<br/>(responde espera_creada)"]:::paso
    NOTA["Si el LOG llega después, lo atiende el Flujo A<br/>y la fila pasa a log_recibido (se actualiza por id_fila).<br/>Si el RPA manda después un éxito, A cierra la espera (D-63).<br/>Si a las 8:25 sigue sin llegar, el corte (Flujo C)<br/>la marca sin_llegar con código 0"]:::nota
    OUT1(("SALIDA → Etapa 4<br/>LOG ya existe · rpa<br/>(responde log_ya_existe; no crea nada)")):::salida
    OUT2(("SALIDA → Etapa 4 y Flujo C<br/>LOG esperado · rpa")):::salida

    IN --> TIENE
    TIENE -- No --> FIN
    TIENE -- Sí --> YA
    YA -- Sí --> OUT1
    YA -- No --> ESP --> OUT2
    ESP -.-> NOTA
```

## Lectura rápida

| Conexión | Variable | Con quién |
|---|---|---|
| 🟠 Entrada | rpa | Flujo A |
| 🟢 Salida | LOG recibido · rpa | Etapa 4 |
| 🟢 Salida | LOG esperado · rpa | Etapa 4 y Flujo C |

## Reglas básicas de arranque

Este flujo no arranca solo: hereda las guardas del Flujo A (festivo y día cerrado), que ya pasaron antes de llamarlo. No lleva guardas propias: A es su único llamador (D-34).
