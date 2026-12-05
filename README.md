# essence-of-discovery

**La pregunta.** ¿Cómo se mide si una IA descubre algo? Descubrir en el sentido de Stephen Wolfram:
encontrar un **atajo**, una forma de saber qué hace un sistema sin calcular todos sus pasos, donde nadie lo
tenía. Y medirlo con cuentas, sin que otra IA haga de juez.

**Estado (5-dic-2026).** Hay una propuesta para decidir y no se construyó nada nuevo.

- [Un atajo que nadie tenía](research/proposals/2026-11-16-shortcuts-in-sampled-worlds.md): mundos con
  reglas sorteadas, no dibujadas por nosotros. La IA entrega un programa que predice el mundo, y tiene que
  ganarle a todo lo que no es descubrir (correr paso a paso lo más rápido posible, recetas generales, una
  búsqueda a ciegas) con el mismo presupuesto. Antes de cualquier IA, un piloto sin IA que diga si existen
  mundos así. Espera el OK de Lucas.

## Para entender de qué se trata

La [explicación paso a paso](docs/discovery-explainer.html) (una página con figuras; se va completando de a un
paso), o la sección "En cinco líneas" de la [propuesta vigente](research/proposals/2026-11-16-shortcuts-in-sampled-worlds.md).

## Los juegos anteriores

| Juego | La idea en una línea | Estado |
|---|---|---|
| [`jump-ahead`](games/jump_ahead/) | La IA ve la regla completa y contesta por un futuro lejísimo; el atajo lo plantábamos y disfrazábamos nosotros. | Cerrado: disfrazar no le esconde nada al mejor modelo ([lectura](experiments/2026-11-16-mixing-ladder/reading.md)). |
| [`outrun`](games/outrun/) | La IA entrega un programa que predice el mundo y se lo compara contra la regla corrida paso por paso. | Su forma de medir se reusa en la propuesta; los mundos dibujados salieron fáciles ([lectura](experiments/2026-11-16-outrun-first-two-games/reading.md)). |

Cada juego vive en su carpeta. Si un juego no da señal, se cierra y el siguiente va al lado.

## Cómo está ordenado

En la raíz va solo lo oficial. Abajo, cada cosa en su lugar:

```
games/<game>/    el juego: su código y cómo se juega (games/shared/: lo que usan todos)
experiments/     cada corrida: reglas, resultados crudos, lectura
docs/            lo oficial y vigente: discovery-explainer, lessons-learned, decisions/
research/        material de trabajo: proposals, readings, notes, reviews, legacy/ (lo viejo, congelado)
CLAUDE.md        reglas para las sesiones de trabajo con IA
```

Los nombres de carpetas y archivos van en inglés; el contenido, en castellano.

## Reglas de la casa

1. Una sola pregunta, arriba de este README. Si cambia, se cambia acá.
2. Ningún documento de teoría nuevo antes del primer resultado.
3. Cada corrida es una carpeta en `experiments/`, con sus reglas escritas antes de correr.
4. Este README entra en una página. `CLAUDE.md` entra en 40 líneas.
5. En `docs/decisions/` van solo las decisiones que cambian el rumbo, una por archivo.

## De dónde viene

Continúa [`research-worlds-envs`](https://github.com/lucaspecina/research-worlds-envs) (proyecto WAGER).
Lo que quedó viejo en este repo (la primera guía, los primeros juegos, el paso de WAGER a jump-ahead) está
archivado en [`research/legacy/superseded/`](research/legacy/superseded/).
