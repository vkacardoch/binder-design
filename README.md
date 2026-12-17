# Diseño de binders de proteínas, de cero y con validación experimental

Proyecto de aprendizaje y portafolio: diseñar proteínas que se peguen a un blanco
terapéutico concreto, filtrarlas con modelos de afinidad abiertos, y someterlas a una
competencia pública donde un laboratorio automatizado las sintetiza y las mide.

El punto no es "corrí un notebook". El punto es terminar con una frase como esta,
respaldada por datos públicos de terceros:

> Diseñé N proteínas que no existían. Un laboratorio sintetizó M. K se unieron al
> blanco, la mejor con afinidad X. Acá está todo, incluido lo que falló.

## Estado

Fase 0 — definición del objetivo. Ver `docs/05-bitacora.md`.

## Mapa del repo

| Ruta | Qué hay |
|---|---|
| `CLAUDE.md` | Instrucciones para agentes de Claude que trabajen acá |
| `docs/00-contexto.md` | El problema explicado sin jerga, y por qué recién ahora se puede |
| `docs/01-plan-ejecucion.md` | Las 6 fases del proyecto, con criterios de avance |
| `docs/02-stack.md` | Herramientas, licencias, requisitos de hardware, costos |
| `docs/03-filtrado.md` | Cómo se decide qué diseño sobrevive y qué se descarta |
| `docs/04-glosario.md` | Todo término de biología usado en el repo, en una línea |
| `docs/05-bitacora.md` | Registro de corridas, decisiones y fracasos |
| `scripts/` | Código reproducible |
| `results/` | Salidas de corridas (métricas, no pesos) |

## Licencia

MIT para el código propio. Las herramientas usadas tienen sus propias licencias; ver
`docs/02-stack.md`.
