# Plan de ejecución

Seis fases. Cada una tiene un criterio de salida explícito. No se avanza sin cumplirlo.

---

## Fase 0 — Elegir el blanco y entenderlo

**Qué se hace.** Revisar las competencias abiertas en Proteinbase y elegir un desafío.
Conseguir la estructura del blanco (PDB), identificar en qué parte de su superficie
queremos que el binder se pegue (el **epítopo**), y leer por qué esa región importa
biológicamente.

**Por qué importa.** Un binder que se pega al lugar equivocado de la proteína correcta
es inútil. Esta fase es 80% lectura y 20% software, y es la que más separa a alguien
que entiende el dominio de alguien que corre scripts.

**Criterio de salida.** Un documento de una página que explique: qué es el blanco, qué
hace en el cuerpo, por qué es un blanco terapéutico, qué región vamos a atacar y por
qué, y qué exige exactamente la competencia elegida.

---

## Fase 1 — Reproducir algo que ya funciona

**Qué se hace.** Tomar un par blanco-binder ya resuelto y publicado, y verificar que el
stack local reproduce su estructura y su afinidad aproximada.

**Por qué importa.** Si el pipeline no puede reproducir una respuesta conocida, los
resultados sobre lo desconocido no valen nada. Acá se calibran expectativas y se
detectan errores de instalación, de formato de archivo y de interpretación de métricas.

**Criterio de salida.** Una corrida de Boltz-2 sobre un complejo conocido, con las
métricas comparadas contra el valor publicado, registrada en la bitácora.

---

## Fase 2 — Generar diseños

**Qué se hace.** Correr BindCraft (o BoltzDesign1 si el blanco no es una proteína) sobre
el epítopo elegido. Son cientos o miles de intentos; la mayoría se descarta sola durante
la generación.

**Requisito duro.** GPU NVIDIA con CUDA. La memoria de la GPU limita el tamaño: del
orden de 550 residuos (blanco + binder) en una tarjeta de 32 GB. En Colab corre, unas
10 veces más lento. No se paraleliza entre varias GPUs.

**Criterio de salida.** Al menos 200 candidatos generados con sus métricas de
confianza, guardados con la semilla y los parámetros usados.

---

## Fase 3 — Filtrar

**Qué se hace.** Aplicar los criterios de `docs/03-filtrado.md`: métricas de confianza
de la predicción, predicción de afinidad con Boltz-2, y revisión visual de los
finalistas. Bajar de cientos a los 20 que se envían.

**Por qué importa.** Acá se gana o se pierde el proyecto. Un modelo puede entregar con
altísima confianza algo físicamente absurdo. Aprender a ver eso es la habilidad real.

**Criterio de salida.** Una tabla con los 20 finalistas, cada uno con sus métricas y una
línea escrita a mano explicando por qué sobrevivió. Y una lista de descartados
representativos con el motivo.

---

## Fase 4 — Enviar

**Qué se hace.** Cumplir el formato de la competencia y enviar antes de la fecha límite.
Dejar en el repo, con hash de commit, exactamente lo que se envió y cuándo.

**Criterio de salida.** Envío confirmado y congelado en el repo. Nada de editar los
diseños después de ver resultados.

---

## Fase 5 — Analizar los resultados reales

**Qué se hace.** Cuando el laboratorio publique las mediciones, comparar predicción
contra realidad. ¿La predicción de afinidad ordenó bien los candidatos? ¿Las métricas de
confianza predijeron algo? ¿Qué tipo de diseño falló sistemáticamente?

**Por qué es la fase más valiosa.** Casi nadie hace esto. La mayoría publica el pipeline
y se va. Un análisis honesto de dónde el modelo acertó y dónde no, contra datos
experimentales públicos, es contenido que un laboratorio o una empresa nota.

**Criterio de salida.** Un informe de resultados y un post o notebook público. Si todo
falló, el informe explica por qué, y eso también sirve.
