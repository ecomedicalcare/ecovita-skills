# ecovita-antislop

Pedido de Carlos (5-dic-2026): instalar de forma permanente tres repos anti-slop y usarlos como **criterio** en la
migración del CSS propio a Tailwind v4 + shadcn/ui (`Ecovita-crm/docs/plan-css-propio.md`, reglas R11–R14).
**Solo se copiaron los textos** (`SKILL.md`, referencias y licencias). No se copiaron scripts, binarios, el servidor MCP
de contraste ni los instaladores. Cada `SKILL.md` lleva al principio un bloque **Ecovita** con las reglas del CRM: al
actualizar desde el original, se conserva ese bloque.

| Origen | Licencia | Versión | Qué se tomó |
|---|---|---|---|
| [miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop) | MIT | 4.0.2 · 80ff9f6 | `antislop` (núcleo R-01…R-40), `antislop-ui`, `antislop-layoutmobile`, `antislop-human` (accesibilidad), `antislop-copywriting`, `antislop-code`. **No:** `antislop-pixel` (scripts de Python que clonan una página), `contrast-check.py`, `contrast-mcp.py` y su lanzador |
| [felipebasurto/unslop-ui](https://github.com/felipebasurto/unslop-ui) | MIT | 1.0.2 · 78cf65d | `unslop-ui` (U1…U25 y sus referencias). **No:** `evals/`, `examples/`, `agents/openai.yaml` |
| [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop) | MIT | 8da1f03 | `stop-slop` y sus referencias (textos largos: ayuda, correos, documentos) |

Las referencias de `antislop-ui` y `antislop-human` vienen de
[web-quality-skills](https://github.com/addyosmani/web-quality-skills) (MIT, Addy Osmani); su licencia va junto a cada skill
y en `licencias/`.

## Cuál se usa para qué

| Skill | Cuándo |
|---|---|
| `unslop-ui` | Pase final de cada pieza o pantalla migrada a Tailwind: textos, adornos, gráficas y, con `--surface`, espacios, pesos, movimiento y bordes alineados (U25) |
| `antislop-ui` + `antislop` | Revisar que una pieza del kit o una pantalla tenga propósito en cada técnica (sombra, radio, vidrio, acento) |
| `antislop-layoutmobile` | Celular y tablet (240–1440 px) |
| `antislop-human` | Accesibilidad y contraste |
| `antislop-copywriting` + `stop-slop` | Textos de la interfaz (cortos) y textos largos (ayuda, correos, documentos) |
| `antislop-code` | Comentarios del código |

Para actualizar: volver a copiar solo los textos, reponer el bloque Ecovita y anotar aquí la versión.
