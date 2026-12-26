# kernel-assets

Imágenes públicas de Kernel. Las de `slack/` acompañan los avisos de deploy: Slack las baja desde internet.

**Este repo es público: solo imágenes. Nada de código, configuración ni datos internos.**

| Archivo | Cuándo se usa |
|---|---|
| `slack/normal.gif` | Deploy de lunes a jueves, de 9 a 18 |
| `slack/valiente.gif` | Deploy fuera de hora, en viernes, en fin de semana o en las fiestas (24, 25 y 31 de diciembre, 1 de enero y Jueves Santo) |
| `slack/falla.gif` | Deploy que falló, en cualquier momento |

Hora de Uruguay. En estas fechas se usan las mismas tres, disfrazadas:

| Carpeta | Fechas |
|---|---|
| `slack/halloween/` | 25 al 31 de octubre |
| `slack/navidad/` | 8 al 25 de diciembre |
| `slack/anio-nuevo/` | 26 de diciembre al 6 de enero |
| `slack/pascuas/` | Domingo de Ramos a Domingo de Pascua (cambia cada año) |

El criterio está en `scripts/slack-notify.sh` de `platform-workflows`. Son GIF animados de 320 × 320 con fondo transparente.
Al lado de cada uno hay un PNG fijo con el mismo nombre.

No cambiar los nombres: los avisos los usan tal cual.
