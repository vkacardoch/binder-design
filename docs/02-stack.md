# Stack, licencias, hardware y costos

## Generación de diseños

**BindCraft** — pipeline abierto y automatizado de diseño *de novo* de binders de
proteínas. Reporta tasas de éxito experimental de 10% a 100% según el blanco. Funciona
retropropagando a través de la red de AlphaFold2 para buscar secuencias que encajen.

- Requiere GPU NVIDIA con CUDA. GPUs adecuadas: L40, V100, A100, H100.
- La memoria escala casi lineal con el total de residuos (blanco + binder): ~550
  residuos en 32 GB, ~950 en 80 GB.
- No se paraleliza entre múltiples GPUs.
- Hay notebook de Colab, pero corre ~10× más lento que una instalación local con
  hardware equivalente.
- Repo: `github.com/martinpacesa/BindCraft`

**BoltzDesign1** — de los mismos grupos (MIT, EPFL) detrás de BindCraft y ColabDesign.
Extiende el diseño a blancos que **no son proteínas**: moléculas pequeñas, ácidos
nucleicos, iones metálicos y modificaciones post-traduccionales. Usa Boltz-1 por debajo,
intercambiable por Chai-1 o AF3 en contexto académico.

- Nota importante: al momento de escribir esto sigue en desarrollo activo y **no tenía
  validación experimental publicada de sus binders**. Usarlo solo si el blanco lo exige.

## Filtrado por afinidad

**Boltz-2** — modelo abierto (licencia MIT) que predice estructura y afinidad de unión
conjuntamente, acercándose a la precisión de los cálculos de energía libre (FEP) a una
velocidad del orden de mil veces mayor. Incluye pesos, código de inferencia y de
entrenamiento.

- Existe un notebook de Colab abierto y sin setup para correrlo (predicción de
  estructura, complejos, afinidad y cribado por lotes).
- Hay además un framework abierto para hacerle fine-tuning de afinidad a un proyecto
  específico, si llegamos a tener datos propios.
- Sitio: `boltz.bio/boltz2`

## Validación experimental

**Proteinbase / Adaptyv Bio** (`design.adaptyvbio.com`) — plataforma de competencias de
diseño de proteínas con medición en laboratorio automatizado y publicación de todas las
mediciones.

- La edición Anthropic × Adaptyv corrió entre septiembre y diciembre de 2026, con cinco
  desafíos, más de 5.000 proteínas testeadas y más de un millón de dólares en validación
  experimental. Gratuita y abierta a cualquiera, con tracks separados para expertos,
  para académicos e industria, y uno general.
- Ediciones previas y paralelas: EGFR (2024 y repetición), Nipah, TREM2 con BioArena,
  RBX1 con GEM. Los datasets de resultados quedan públicos en la plataforma.
- **Verificar al iniciar el proyecto qué desafío está abierto.** Las fechas límite son
  de semanas, no de meses.

## Otras competencias relevantes

- Liberum Bio Protein Design Winter Games
- BioML Challenge (UT Austin)
- Open Protein Design Tournament
- AIntibody challenge

## Costos

| Ítem | Costo |
|---|---|
| Generación y filtrado en Colab | Gratis a ~US$10/mes |
| GPU arrendada por horas (A100/L40) | ~US$1-2/hora, bastan pocas decenas de horas |
| Envío a la competencia | Gratis |
| Validación experimental | La paga el organizador |

El proyecto completo se puede hacer por debajo de US$100 en cómputo. El recurso escaso
es el criterio, no la plata.

## Lo que NO se usa acá

- Nada que requiera laboratorio propio, cultivo celular o reactivos.
- Nada de modelos cerrados por API de pago para el núcleo del pipeline: el punto es que
  sea reproducible por cualquiera que clone el repo.
