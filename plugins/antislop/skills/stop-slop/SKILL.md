---
name: stop-slop
description: Remove AI writing patterns from prose. Use when drafting, editing, or reviewing text to eliminate predictable AI tells.
metadata:
  trigger: Writing prose, editing drafts, reviewing content for AI patterns
  author: Hardik Pandya (https://hvpandya.com)
---

> **Ecovita (bloque propio; consérvalo al actualizar desde el original).** Esta skill es un **criterio de revisión** dentro
> de Ecognia, no una dirección de diseño. Mandan, en este orden: `Ecovita-crm/CLAUDE.md`, el kit (`/kit`,
> `components/ui`, `components/ecognia`), `docs/plan-css-propio.md` (R1–R14) y `docs/guia-diseno-modulos.md` del CRM PHP.
> Esas reglas **son** la dirección (`DESIGN.md`) que pide la skill: no se le pregunta a Carlos por ella.
> - **Modo fijo, sin preguntar:** «durante» al migrar una pieza o un módulo a Tailwind + shadcn; «después» (solo
>   informe) en lo ya migrado. En lo ya migrado, **primero se muestra a Carlos** (qué se ve hoy, qué cambiaría y por
>   qué) y solo se aplica lo que apruebe (`docs/revision-impecable.md`). No se usa `~/.config/antislop/settings.json`.
> - **No se corre nada externo:** ni `npx antislop-ai`, ni `npx skills`, ni scripts (`antislop-pixel` y
>   `contrast-check.py` no se copiaron). El contraste lo mide `auditor-tokens-paleta`.
> - **Excepciones de Carlos que la skill no anula:**
>   - Las gráficas de barras y los mapas de calor llevan `Alternar` 2D · 3D y la burbuja de estado: la vista 3D
>     **no** es un adorno (U15, R-13 no aplican a ella).
>   - El vidrio (`.ck-vidrio`) y la paleta son elecciones del usuario en Personalizar. El tope de R-10 aplica a lo que
>     el módulo pone por defecto, no a lo que el usuario elige.
>   - `PestanasGoo` (efecto liquid) y las microinteracciones del kit responden a una acción del usuario: no son U20.
>   - Claro y oscuro existen los dos y ambos deben funcionar (R-21, R-34).
>   - Un script solo mide o borra código muerto revisado; nunca construye ni cambia una pieza (R-33).
> - **Idioma:** los textos son en español (es-DO). Se aplica la intención de cada regla: sin raya «—» en la interfaz,
>   botones con verbo y destino (U22), sin «Haz clic aquí», sin título en mayúsculas de cada palabra; el glosario de
>   `auditor-textos` manda sobre los sinónimos.
> - **Tokens:** cada arreglo de color, espacio, peso, radio o sombra va hacia los tokens de `@theme`; nunca un valor
>   arbitrario (R3).


# Stop Slop

Eliminate predictable AI writing patterns from prose.

## Core Rules

1. **Cut filler phrases.** Remove throat-clearing openers, emphasis crutches, and all adverbs. See [references/phrases.md](references/phrases.md).

2. **Break formulaic structures.** Avoid binary contrasts, negative listings, dramatic fragmentation, rhetorical setups, false agency. See [references/structures.md](references/structures.md).

3. **Use active voice.** Every sentence needs a human subject doing something. No passive constructions. No inanimate objects performing human actions ("the complaint becomes a fix").

4. **Be specific.** No vague declaratives ("The reasons are structural"). Name the specific thing. No lazy extremes ("every," "always," "never") doing vague work.

5. **Put the reader in the room.** No narrator-from-a-distance voice. "You" beats "People." Specifics beat abstractions.

6. **Vary rhythm.** Mix sentence lengths. Two items beat three. End paragraphs differently. No em dashes.

7. **Trust readers.** State facts directly. Skip softening, justification, hand-holding.

8. **Cut quotables.** If it sounds like a pull-quote, rewrite it.

## Quick Checks

Before delivering prose:

- Any adverbs? Kill them.
- Any passive voice? Find the actor, make them the subject.
- Inanimate thing doing a human verb ("the decision emerges")? Name the person.
- Sentence starts with a Wh- word? Restructure it.
- Any "here's what/this/that" throat-clearing? Cut to the point.
- Any "not X, it's Y" contrasts? State Y directly.
- Three consecutive sentences match length? Break one.
- Paragraph ends with punchy one-liner? Vary it.
- Em-dash anywhere? Remove it.
- Vague declarative ("The implications are significant")? Name the specific implication.
- Narrator-from-a-distance ("Nobody designed this")? Put the reader in the scene.
- Meta-joiners ("The rest of this essay...")? Delete. Let the essay move.

## Scoring

Rate 1-10 on each dimension:

| Dimension | Question |
|-----------|----------|
| Directness | Statements or announcements? |
| Rhythm | Varied or metronomic? |
| Trust | Respects reader intelligence? |
| Authenticity | Sounds human? |
| Density | Anything cuttable? |

Below 35/50: revise.

## Examples

See [references/examples.md](references/examples.md) for before/after transformations.

## License

MIT
