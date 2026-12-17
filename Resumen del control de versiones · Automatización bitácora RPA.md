# Resumen del control de versiones · Automatización bitácora RPA

Dec 17, 2026 · @Juan Romero

## Resumen&#32;

Las cuatro etapas quedaron construidas en siete flujos de Power Automate. Están en prueba desde el 1 de diciembre en el entorno personal y desde el 8 en el entorno del equipo Cali, a la espera de aprobación con la evidencia del funcionamiento. Hoy se actualizaron los mensajes de correo y de Teams en todos los flujos.

- **Qué es:** el registro de versiones de la automatización que genera la bitácora semanal de ejecuciones RPA, la llena leyendo correos y envía el consolidado diario de errores.
- **Dónde vive:** solución `2611- Bitacora RPA MX`, en el entorno Sandbox Productividad.
- **Para qué sirve:** cada versión anota qué cambió, por qué y con qué pruebas (requisito de P-02: control de versiones desde el desarrollo).
- **Corte de información:** 2026-12-17. El registro de versiones llega hasta el 2026-12-07; los cambios posteriores (D-64 y la actualización de los `.md` de flujo) están en la sección “Cambios al 2026-12-17”.

## Esquema de versiones

Las versiones siguen cuatro niveles, del diseño a la solución final.

| Versión | Qué significa |
| --- | --- |
| Diseño v1.0 | Cuatro etapas y flujo general cerrados (2026-11-21) |
| E1 v0.x, E2 v0.x, E3 v0.x, E4 v0.x | Construcción y pruebas por etapa (D-32) |
| Solución v1.0 | Las cuatro etapas integradas y probadas; versión inicial para la retroalimentación |
| Solución v2.0 | Versión mejorada tras la retroalimentación, con su registro de cambios |

## Línea de tiempo

El desarrollo avanzó por etapas en 12 hitos entre el 2026-11-21 y el 2026-12-17; el último tramo estuvo dominado por la reparación de conexiones.

| Fecha | Hito | Versiones |
| --- | --- | --- |
| 2026-12-17 | Se actualizan los mensajes de correo y de Teams en todos los flujos; D-64: aviso en Teams al equipo interno, también en un día sin errores | - |
| 2026-12-07 | Reparación del corte: `rpa` y `grupo` vacíos en las filas `sin_llegar`; el 0 vuelve a la bitácora | E2C v0.4 |
| 2026-12-04 | Cambio de conexiones sin registro de qué se tocó | sin versión |
| 2026-12-03 | Flujo de las 8:31 y llamada desde A al consolidado; prueba de punta a punta T18 | E4B v0.1, E2A v0.13 |
| 2026-12-01 al 2026-12-02 | Hijo `2611-E4-Consolidar`: reserva, tabla HTML, envío del ticket y Catch | E4 v0.1 a v0.3 |
| 2026-11-30 | Espera del LOG (B), relectura y 0 del corte (C), aviso de correo no reconocido y cierre de la espera (D-62 y D-63) | E2B v0.1, E2C v0.2 y v0.3, E2A v0.10 y v0.11, E3 v0.4 |
| 2026-11-28 | Catch y avisos del hijo de la Etapa 3; arranca el flujo de corte | E3 v0.3, E2C v0.1 |
| 2026-11-27 | Registro y `Control` pasan a listas de SharePoint (D-61); se crea la solución; el hijo de la Etapa 3 escribe en la bitácora | E2A v0.8 y v0.9, E3 v0.1 y v0.2 |
| 2026-11-25 | Guardas, catálogo, reconocimiento del asunto, primeras filas en el Registro y lectura del error | E2A v0.2 a v0.7 |
| 2026-11-24 | Prueba de viabilidad (Office Scripts, 9 s), Etapa 1 completa y esqueleto del flujo A | E1 v0.1 y v0.2, E2A v0.1 |
| 2026-11-23 | Arranca la construcción por la Etapa 1 | — |
| 2026-11-21 | Diseño de las cuatro etapas y del flujo general cerrado | Diseño v1.0 |

## Qué se construyó por etapa

Las cuatro etapas tienen flujo construido; la Etapa 1 espera la verificación de su disparador y las etapas 3 y 4 dependen de una corrección pendiente.

| Etapa | Flujos | Última versión | Qué hace | Estado al 2026-12-07 |
| --- | --- | --- | --- | --- |
| 1 · Generar bitácora | `2611-E1-Generar bitacora` | E1 v0.2 | Crea la hoja de la semana el lunes a las 0:00 | El disparador del 2026-11-30 no corrió; la hoja se generó a mano. Fallo en los criterios disparador&#32; |
| 2 · Leer y clasificar correos | `2611-E2A-Correo RPA`, `2611-E2B-Espera LOG`, `2611-E2C-Corte 0830` | A v0.13, B v0.1, C v0.4 | A clasifica cada correo y crea la fila; B espera el LOG si el RPA falló; C pone el 0 a lo que no llegó (corre a las 8:25) | A, B y C probados. |
| 3 · Actualizar bitácora | `2611-E3-Actualizar bitacora` (hijo) | E3 v0.4 | Escribe valor y color en la hoja de la semana con un script de Office Scripts | Escribe bien y marca `en_bitacora`&#32; |
| 4 · Consolidado | `2611-E4-Consolidar` (hijo), `2611-E4B-Consolidado 0831` | E4 v0.3, E4B v0.1 | Un solo consolidado por día: correo del ticket con los errores; reintenta hasta 4 veces desde las 8:31 | Probados por separado. |

## Hallazgos y lecciones principales

Siete hallazgos explican la mayor parte del trabajo de corrección; el más costoso fue un cambio de conexiones que no se registró.

1. **El Excel como base de datos no servía.** Daba caché, admitía filtros de una sola condición y guardaba fechas como número de serie. El 2026-11-27 el Registro y `Control` pasaron a listas de SharePoint (D-61).
2. **Copiar acciones entre flujos rompe las expresiones.** Se pierden las fichas fx y quedan referencias a acciones que no existen. Regla: reescribir la expresión por fx y renombrar a mano.
3. **Los flujos hijo solo admiten conexiones integradas.** Cada conexión del hijo necesita “Usar esta conexión”; si no, aparece `ChildFlowUnsupportedForInvokerConnections`.
4. **No ordenar ni filtrar por una columna que puede venir vacía.** Las filas `sin_llegar` no tienen `recibido`, y el `sort` falló; el hijo ahora ordena por `ID` (E3 v0.4).
5. **Mirar la salida de un filtro antes de escribir la expresión que la usa.** En el corte, el filtro entregaba textos `rpa|grupo` y no filas, y se escribió mal la propiedad.
6. **Registrar cada cambio de conexiones.** El del 2026-12-04 no quedó anotado y el 2026-12-07 aparecieron campos vacíos en el corte, errores 403 y filas que no pasan a `en_bitacora`. No hay prueba previa y posterior que aisle la causa.
7. **Un disparador de periodicidad no recupera ejecuciones pasadas.** El del lunes 2026-11-30 no corrió.

## Cambios al 2026-12-17

- **D-64:** el consolidado de la Etapa 4 avisa por correo y Teams al equipo interno cuando hay errores, y solo por Teams cuando finaliza sin errores, para que generen el ticket en JIRA. La lógica no cambia; los destinatarios del correo y el grupo de Teams los define el equipo.
- **Flujos `.md` actualizados a v1.1:** Etapa 2 (A, B, C y general), Etapa 3 y Etapa 4. El corte conserva el nombre “Corte 0830” y corre a las 8:25.
