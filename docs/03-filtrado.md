# Criterios de filtrado

El cuello de botella del proyecto. Un modelo puede entregar con altísima confianza algo
físicamente absurdo; aprender a detectarlo es la habilidad central.

Se filtra en tres pasadas, de barata a cara.

---

## Pasada 1 — Confianza de la predicción (automática, sobre todos los candidatos)

Métricas que salen de la propia predicción de estructura. **No miden si el binder
funciona, miden si el modelo cree en su propia respuesta.** Son necesarias pero no
suficientes.

- **pLDDT** — confianza por residuo en la posición local. Un binder con pLDDT bajo está
  mal plegado o es flexible. Umbral de trabajo: descartar bajo 80 en el binder.
- **ipTM / pTM de interfaz** — confianza en la posición *relativa* de las dos cadenas.
  Es la métrica que de verdad importa para un complejo: un binder perfectamente plegado
  pero colocado en el lugar equivocado puede tener pLDDT alto e ipTM bajo. Umbral de
  trabajo: descartar bajo 0,7.
- **PAE de interfaz** — error esperado entre pares de residuos a través de la interfaz.
  Complementa a ipTM.

Trampa conocida: estas métricas son parte de lo que BindCraft optimiza internamente, así
que están sesgadas al alza. **Un candidato que solo se ve bien en estas métricas no es
un buen candidato, es un candidato que aprendió a complacer al evaluador.**

---

## Pasada 2 — Afinidad predicha (Boltz-2, sobre los sobrevivientes)

Acá se pregunta otra cosa: no "¿encaja?" sino "¿se queda pegado?". Esto es lo que no
existía hace dos años.

- Correr Boltz-2 sobre cada complejo candidato y obtener su predicción de afinidad.
- **Usarlo para ordenar, no como verdad absoluta.** El valor de Boltz-2 está en el
  ranking relativo dentro de un mismo blanco, más que en el número absoluto.
- Punto clave de independencia: Boltz-2 no participó de la generación, así que su juicio
  no está contaminado por el proceso de optimización. Por eso esta pasada pesa más que
  la anterior.

---

## Pasada 3 — Revisión humana de los finalistas (manual, ~50 candidatos)

Mirar las estructuras. Sin esto el proyecto no enseña nada.

Señales de descarte que las métricas no capturan:

- **Interfaz demasiado chica.** Pocos contactos reales aunque el ipTM sea alto.
- **Interfaz dominada por un solo residuo** haciendo todo el trabajo: frágil.
- **Hélices sueltas o colas flexibles** que en la predicción apuntan convenientemente
  al blanco pero en solución van a estar bailando.
- **Superficies hidrofóbicas expuestas** fuera de la interfaz: candidato a agregarse y
  precipitar en vez de unirse.
- **Composición de aminoácidos rara**: exceso de un mismo residuo suele indicar que el
  optimizador encontró un atajo adversarial, no una proteína.
- **Se pega al epítopo correcto.** Revisar explícitamente contra lo definido en Fase 0.

Si la competencia exige especificidad (unirse al mutante pero no al tipo salvaje, o
unirse a pH ácido pero no a pH normal), hay que predecir **ambas** condiciones y
seleccionar por la diferencia, no por la unión a secas. Es mucho más difícil que unir
a secas y es donde se pierden la mayoría de los participantes.

---

## Registro obligatorio

Por cada finalista enviado, una línea escrita a mano: por qué este y no otro.
Por cada familia de descartados, un ejemplo con el motivo. Esto es el contenido del
informe final, y es lo que distingue el repo de un notebook cualquiera.
