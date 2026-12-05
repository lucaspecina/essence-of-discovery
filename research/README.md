# Research

Material de trabajo: lo que leemos, pensamos y discutimos. **No es lo oficial**; lo vigente está en
[`docs/`](../docs/).

**Dónde va cada cosa**

| Carpeta | Qué va |
|---|---|
| `proposals/` | Propuestas de línea o de juego, con sus críticas |
| `readings/` | Lo que leemos: una nota por fuente o tanda |
| `theory/` | Marcos y definiciones |
| `notes/` | Notas de trabajo y de dirección |
| `reviews/` | Opiniones externas (Codex, GPT Astra) |
| `legacy/` | Lo traído del repo anterior, congelado; en `legacy/superseded/`, lo de este repo que quedó viejo |

Nombre de archivo: `AAAA-MM-DD-short-name.md`. El contenido va en castellano. Las carpetas se crean cuando
aparece el primer documento de ese tipo.

**Sobre `legacy/`.** Son 26 documentos traídos tal cual de
[`research-worlds-envs`](https://github.com/lucaspecina/research-worlds-envs) el 15-nov-2026, elegidos por
título. Usan el vocabulario del proyecto anterior (vicios, saltos, perillas) y sus enlaces internos apuntan
a archivos que quedaron allá. Sirven de fuente y de memoria, no de reglas. Allá quedaron unos 155 más, de
pruebas puntuales de WAGER.

## proposals

- [Descubrir = encontrar un atajo verificable](proposals/2026-11-15-discovery-as-finding-a-shortcut.md) — la cumbre de ARC, la idea, las críticas y el trabajo previo de otros (§8).
- [Un atajo que nadie tenía: cómo medir si una IA descubre](proposals/2026-11-16-shortcuts-in-sampled-worlds.md) — **la propuesta vigente, para decidir**: reglas sorteadas, una máquina nuestra encuentra bolsillos con mucho cómputo, la IA entrega un programa que predice y tiene que ganarle a todos los rivales con poco presupuesto. Primero un piloto sin IA que dice si hay mundos útiles.
- [Que la IA entregue un programa que resuma el mundo, y compararlo con la realidad](proposals/2026-11-16-outrun-a-program-that-summarizes.md) — la forma de medir que se reusa: programa entregado, comparado contra la regla corrida, midiendo tamaño y tiempo. Probada el 16-nov; los mundos dibujados salieron fáciles.
- [Que la IA entregue la "guía de campo" de un mundo que armamos nosotros](proposals/2026-11-16-field-guide-executable-catalog.md) — propuesta tras la primera prueba: mundos con partículas y choques plantados; la IA entrega afirmaciones comprobables y un programa las usa para lograr objetivos que ella no vio. Reemplazada por la de arriba.

## readings

- [Trabajo previo: tres búsquedas del 16-nov](readings/2026-11-16-prior-work-three-searches.md) — unas 150 búsquedas de lectores secundarios, casi todo resúmenes: qué existe, qué no apareció y dónde hay margen medido.
- [Medir descubrimiento según Wolfram: la bibliografía](readings/2026-11-16-measuring-discovery-literature.md) — nueve lectores: Wolfram y el premio de la regla 30 para agentes, los objetos exactos detrás de los bolsillos, bancos y sistemas, cuánta búsqueda ahorra una IA, el Juego de la Vida, filosofía, información algorítmica y estándares. Con marcas de lectura y lo que quedó sin buscar.

## reviews

- [Lo que se les mandó a los críticos](reviews/2026-11-16-critics-briefs.md) — ocho candidatas y las preguntas de las dos vueltas.
- [GPT Astra, dos vueltas](reviews/2026-11-16-astra-two-rounds.md) · [Codex, dos vueltas](reviews/2026-11-16-codex-two-rounds.md) — respuestas completas, con un resumen arriba.
- [Críticos, vueltas 3 a 5](reviews/2026-11-16-critics-rounds-3-to-5.md) — del diagnóstico a la premisa "hacer pasar lo que vimos pasar": pedidos y respuestas completas, y por qué esa premisa no se construye.
- [Críticos, vueltas 6 y 7](reviews/2026-11-16-critics-rounds-6-7.md) — el reinicio desde cero: cinco direcciones, "leyes con comprobante" y sus agujeros.
- [Críticos, vueltas 8 a 11](reviews/2026-11-16-critics-rounds-8-to-11.md) — de "cuánto cómputo vale una idea" a "las tres cerraduras", con un tercer revisor (Grok) y cancha abierta; veredicto: sí con cambios, solo piloto.
- [Críticos, vuelta 12: el diseño técnico de los juegos](reviews/2026-11-16-critics-round-12-game-design.md) — no se juega todavía; sí el piloto sin IA. Responder con conjuntos, filtro invertido, lista de rivales.

## notes

- [Traspaso del 15-nov-2026](notes/2026-11-15-handoff.md) — dónde estamos y qué espera a Lucas.
- [Hallazgos del 15 y 16 de noviembre](notes/2026-11-16-findings-drawn-worlds-small-gap.md) — lo que aprendimos probando de verdad: si el patrón lo dibujamos en la regla, se lee de vuelta; elegir el patrón y tener un hueco grande se pelean; la forma de medir "programa contra realidad" funciona. Con apoyo, límites y preguntas abiertas.
- [Juegos con un programa diseñado debajo](notes/2026-11-16-designed-programs-idea.md) — idea guardada tras la primera prueba: elegir nosotros el fenómeno, reglas a la vista, fenómenos que todavía no ocurrieron. Sin probar.

## legacy/superseded

Lo de este repo que quedó viejo, archivado el 5-dic-2026. No se edita.

- [Guía de los atajos](legacy/superseded/2026-11-15-shortcuts-guide-doc.md) — la primera guía en llano (atajo plantado y disfrazado, "¿lo ve o lo busca?"), copia del documento editable antes de borrarlo. Sus figuras, en [`guide-figures/`](legacy/superseded/guide-figures/).
- [Los dos primeros juegos](legacy/superseded/2026-11-16-first-two-games.html) — fuente de la página interactiva de `jump-ahead`, ya borrada.
- [De WAGER a jump-ahead](legacy/superseded/2026-11-15-from-wager-to-jump-ahead.md) — qué cambió al pasar de WAGER al primer juego.

## legacy/readings

- [Registro de lecturas](legacy/readings/reading-log.md) — qué se leyó de verdad, y cómo.
- [Cinco fuentes sobre insight, a texto completo](legacy/readings/2026-09-22-insight-five-sources-deep-read.md)
- [Klein 2013](legacy/readings/2026-08-10-klein-2013.md) · [Magnani 2001](legacy/readings/2026-08-10-magnani-2001.md) · [Thagard 1992](legacy/readings/2026-08-10-thagard-1992.md) — libros leídos completos.
- [Libros del programa de saltos](legacy/readings/2026-08-09-leap-program-books.md) · [cuatro papers](legacy/readings/2026-08-07-leap-program-papers.md)
- [NewtonBench y LLM-SRBench](legacy/readings/2026-08-06-newtonbench-llm-srbench.md)

## legacy/theory

- [Marco de indagación](legacy/theory/inquiry-framework.md) — el marco teórico; los clásicos están en su §7.
- [Qué es "el salto"](legacy/theory/2026-09-23-what-is-the-leap-definitions.md) — definiciones lado a lado y supuestos propios.
- [Problemas de insight](legacy/theory/2026-09-22-insight-problems.md) — "sin el truco mal, con el truco bien".
- [Cómo miden otros](legacy/theory/how-others-measure.md)
- [Fundamentos de la taxonomía de saltos](legacy/theory/2026-08-05-leap-taxonomy-foundations.md)
- [El marco de las dos mitades](legacy/theory/2026-08-21-two-halves-framework.md)

## legacy/findings

- [Resultado de la tanda D1](legacy/findings/2026-08-10-d1-calibration-result.md) — "compran el test, no escriben lo que creen".
- [Anatomía de la paga del salto](legacy/findings/2026-08-10-anatomy-of-leap-payoff.md)
- [Por qué emergen allá y no acá](legacy/findings/2026-08-18-why-vices-emerge-there-not-here.md)

## legacy/notes

- [Handoff y la pregunta del mito](legacy/notes/2026-09-02-handoff-codex-review-and-myth-question.md)
- [Nota de dirección: juegos mínimos](legacy/notes/2026-09-23-direction-note-minimal-games.md)
- [Definición de trabajo para el mes](legacy/notes/2026-09-23-working-definition-for-the-month.md)
- [Boceto de generador: una base y cinco mutaciones](legacy/notes/2026-09-23-generator-sketch-one-base-five-mutations.md)

## legacy/reviews

- GPT Astra: [1](legacy/reviews/2026-09-23-astra-review-1.md) · [2, sobre la nota de dirección](legacy/reviews/2026-09-23-astra-review-2-direction-note.md) · [3, corrección sobre creatividad](legacy/reviews/2026-09-23-astra-review-3-creativity-correction.md) · [4, propuesta "clean"](legacy/reviews/2026-09-23-astra-review-4-clean-proposal.md) · [5, protocolos y definición](legacy/reviews/2026-09-23-astra-review-5-protocols-and-definition.md)
