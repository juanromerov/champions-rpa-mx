# Guía · Qué hacer cuando llega el aviso "correo de RPA con asunto no reconocido"

Lo ideal es actuar antes del consolidado. Si ya salió, la corrección es un correo nuevo, hecho a mano (el consolidado es el punto final).

## 0. Lee el aviso

Revisa el asunto, el remitente, la hora y la vista previa. Si el correo no es de un RPA, no hagas nada: la fila queda `no_reconocido`.

## Completar la fila a mano

1. En la lista `Registro` de SharePoint, abre la fila `no_reconocido` de ese correo.
2. Llena estos campos:

| Campo | Qué poner |
|---|---|
| `rpa` | Nombre del RPA, igual que en el catálogo |
| `grupo` | `inicio`, `finalizacion` o `log` |
| `estado` | `inicio_recibido`, `exito`, `error` o `log_recibido` |
| `cod_error` | El código (solo si es error) |
| `error` | El texto del error del correo |

3. Si hoy ya hay otra fila vigente con el mismo `rpa` y `grupo`, y esta es más reciente, pon la anterior en `solo_registro`.
4. Cambia `paso` a `clasificado`. No toques `observacion`.
5. La Etapa 3 la escribe en la bitácora en su siguiente ejecución.

## Al final: agrega el RPA a la `TablaRPA`

En `Catalogo_RPA.xlsx` → `TablaRPA`, agrega una fila para que el próximo correo con ese asunto se reconozca solo:

- **Asunto:** tal cual llegó, sin `RV:` ni fecha al final.
- **Tipo:** `Inicio`, `Finalizacion`, `Variacion precios` o `LOG`.
- **`rpa` y `fila_bitacora`:** iguales a los de su fila hermana.
