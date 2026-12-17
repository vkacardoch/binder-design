# CLAUDE.md — instrucciones para agentes

Este repositorio es un proyecto de **diseño computacional de binders de proteínas**
llevado por una persona que viene de ingeniería de software y electrónica, **no de
biología molecular**. El objetivo es doble: aprender el dominio de verdad y producir
evidencia externa verificable para un portafolio.

## Antes de hacer nada

1. Lee `docs/00-contexto.md`. Explica el problema en lenguaje llano y por qué este
   proyecto es posible recién desde 2025-2026.
2. Lee `docs/01-plan-ejecucion.md`. Es la secuencia de trabajo. Respeta el orden de
   las fases; no saltes a generar diseños antes de tener el objetivo definido.
3. Lee `docs/05-bitacora.md` para ver en qué fase vamos y qué se intentó ya.

## Reglas de trabajo

- **Explica el dominio, no lo asumas.** Cada vez que uses un término de biología que
  no esté en `docs/04-glosario.md`, agrégalo ahí con una definición de una línea en
  lenguaje llano. El glosario es un entregable, no un apéndice.
- **Nada de números inventados.** Afinidades, tasas de éxito, pLDDT, ipTM, ddG: o
  salen de una corrida real registrada en `results/`, o se citan con su fuente. Si no
  hay dato, se dice que no hay dato.
- **Registra los fracasos.** La mitad del valor del portafolio está en mostrar qué se
  descartó y por qué. Toda corrida va a `docs/05-bitacora.md` con fecha, comando,
  parámetros y resultado, incluso (sobre todo) cuando sale mal.
- **Reproducibilidad.** Todo script en `scripts/` debe correr desde la raíz del repo,
  tomar rutas por argumento y no depender de estado en el home del usuario. Fija
  semillas aleatorias y regístralas.
- **No reescribas estos documentos para "mejorarlos".** Actualízalos cuando cambie un
  hecho, no cuando se te ocurra una redacción más linda.

## Límites no negociables (bioseguridad)

- **Nada de secuencias virales.** No diseñar, completar, optimizar ni analizar genomas
  o proteínas de virus, ni de toxinas. Evo 2 se liberó con salvaguardas explícitas en
  esa dirección y este proyecto se queda muy lejos de esa línea.
- Los objetivos de este proyecto son **proteínas humanas de superficie celular** usadas
  como blanco terapéutico (EGFR, KRAS, receptores), que es exactamente el material de
  las competencias públicas de diseño.
- Si una tarea pedida roza lo anterior, se detiene y se avisa. No se busca una
  formulación alternativa que pase.

## Entorno

- La parte pesada (BindCraft, BoltzDesign1) **necesita GPU NVIDIA con CUDA**. Si el
  entorno no tiene GPU, no intentes correrlo: prepara los inputs y la configuración, y
  deja anotado el comando exacto a correr en Colab o en una GPU arrendada.
- Boltz-2 corre razonable en GPU modesta y existe un notebook de Colab sin setup.
- Nunca instales paquetes pesados "por si acaso". Verifica primero si hay GPU.
