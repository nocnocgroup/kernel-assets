# kernel-assets

Imágenes públicas de Kernel. Las de `slack/` acompañan los avisos de deploy: Slack las baja desde internet.

**Este repo es público: solo imágenes. Nada de código, configuración ni datos internos.**

| Archivo | Cuándo se usa |
|---|---|
| `slack/normal.png` | Deploy de lunes a jueves, de 9 a 18 |
| `slack/valiente.png` | Deploy fuera de hora, en viernes, en fin de semana o en las fiestas (24, 25 y 31 de diciembre y 1 de enero) |
| `slack/falla.png` | Deploy que falló, en cualquier momento |

Hora de Uruguay. En estas fechas se usan las mismas tres, disfrazadas:

| Carpeta | Fechas |
|---|---|
| `slack/halloween/` | 25 al 31 de octubre |
| `slack/navidad/` | 8 de diciembre al 6 de enero |

El criterio está en `scripts/slack-notify.sh` de `platform-workflows`. Las imágenes son PNG de 256 × 256.

No cambiar los nombres: los avisos los usan tal cual.
