# Champions - Automatización del monitoreo, validación y notificación de resultados RPA

Automatización de la actividad diaria de ejecuciones RPA Sura México: genera el Excel de cada semana, lo diligencia a partir de los correos de ejecución y envía un único consolidado diario de incidentes, por correo y por Teams, para que el equipo genere el ticket en JIRA.

## Qué resuelve

Hoy el seguimiento de las ejecuciones RPA se hace de forma manual: crear la bitácora de la semana, revisar los correos de cada RPA y reportar los errores. Este proyecto automatiza ese ciclo en cuatro etapas:

1. **Generar la bitácora**: cada lunes a las 0:00 se crea la hoja de la semana y se marcan los festivos según calendario Mexicano.
2. **Leer y clasificar correos**: se identifica cada RPA y si terminó con éxito o con error, y se asigna el código de incidente. Tiene tres flujos: A (cada correo que llega), B (espera del LOG cuando un RPA falla) y C (corte 0830, que corre a las 8:25 y marca con código 0 lo que no llegó).
3. **Actualizar la bitácora**: éxito en verde; error en rojo con su código de incidente.
4. **Consolidar**: un único envío diario con los incidentes del día. Si hay errores, sale un correo y un aviso en Teams al equipo interno; si el día termina sin errores, solo el aviso en Teams (sin correo). En ambos casos queda registrado el cierre del día, y el equipo genera el ticket en JIRA.

## Cómo funciona en un día típico (hora Colombia)

| Hora | Qué pasa |
|---|---|
| Lunes 0:00 | Etapa 1: se crea la hoja de la semana |
| Desde ~1:30 | Llegan los correos de los RPA; cada uno se clasifica (Etapa 2) y se refleja en la bitácora (Etapa 3) |
| Antes del corte | Si todos los RPA esperados ya tienen estado, el consolidado se envía de inmediato |
| 8:25 | Corte 0830: se marca con código 0 lo que no llegó y se hace la pasada final sobre la bitácora |
| 8:31 | Consolidado: se envía y se cierra el día. Si falta algo, reintenta hasta 4 veces (8:31, 8:33, 8:35 y 8:37) antes de alertar |

Dos reglas valen para todas las puertas de entrada: si hoy es festivo no se hace nada, y el consolidado es el punto final del día (la bitácora no se modifica después de enviarlo).

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `flujo-general.md` | Diagrama del flujo general (Mermaid), un día típico y cómo se conectan las etapas |
| `flujo1-bitacora.md` | Etapa 1: generar la bitácora |
| `flujo2-etapa2-general.md` | Etapa 2: vista general de leer y clasificar correos |
| `flujo2a-correo.md` | Etapa 2, flujo A: clasificación de cada correo |
| `flujo2b-log.md` | Etapa 2, flujo B: espera del LOG |
| `flujo2c-corte-0830.md` | Etapa 2, flujo C: corte 0830 (corre a las 8:25) |
| `flujo3-actualizar-bitacora.md` | Etapa 3: actualizar la bitácora |
| `flujo4-consolidado.md` | Etapa 4: consolidado y aviso para el ticket |
| `README.md` | Esta portada |

## Tecnologías

- Power Automate (flujos de nube y flujos secundarios, en una solución)
- Microsoft 365: Outlook, Teams, Excel en línea y SharePoint (listas de Registro y Control)
- Office Scripts (escritura de la bitácora)

## Estado actual

- Flujo general y flujos por etapa en **v1.1**.
- Las cuatro etapas están construidas. En pruebas desde el 1 de diciembre de 2026 en el entorno de desarrollo y desde el 8 de diciembre en el entorno del equipo, a la espera de aprobación con la evidencia de funcionamiento.
- Los mensajes de correo y de Teams se actualizaron el 17 de diciembre de 2026 en todos los flujos.
- Pendientes: pruebas de integración de punta a punta, con requisitos específicos del equipo.
