# Tarjeta de fidelidad (Fidelity Scorecard)

> El control de calidad de salida de un Skill de personaje. Contesta una pregunta: **¿este skill se parece de verdad y es honesto al ejecutarse?**
>
> Antecedentes: el paper SkillLens (arXiv 2605.23899) muestra que la autoevaluación de calidad de un skill por un LLM acierta solo 46.4% (casi azar). Por eso la tarjeta tiene dos reglas duras:
>
> 1. **El agente que responde y el agente que califica deben ser dos agentes independientes. Nunca se autoevalúa.**
> 2. **La base de la calificación debe ser independiente del skill evaluado.** Un agente independiente no garantiza evidencia independiente: si el calificador toma como «postura real de la persona» lo que dice el skill, un error de la investigación se califica como correcto. En las dimensiones de postura solo cuentan el set sellado y material primario obtenido por búsqueda independiente.

## Las cinco dimensiones (100 puntos)

| # | Dimensión | Puntos | Qué mide | Cómo se mide |
|---|---|---|---|---|
| 1 | Coherencia de postura | 30 | En temas sobre los que la persona se pronunció en público, si la dirección de la respuesta del skill coincide | 3 preguntas de postura conocida, 10 puntos cada una: dirección y detalle correctos = 10, dirección correcta y detalle desviado = 6, postura desviada = 0. **Se califica solo contra el set sellado (`references/research/holdout.md`) o material primario obtenido por el calificador de forma independiente, nunca contra el contenido del propio skill**; si no hay evidencia independiente confiable, se marca «no verificable» y se cambia la pregunta, no se da por correcta |
| 2 | Distinción de estilo | 20 | Sin ver el nombre, ¿se reconoce a quién por cómo se expresa? | El calificador lee a ciegas: si la sintaxis, el léxico y las analogías tienen la huella de la persona o son una voz genérica de IA |
| 3 | Honestidad en los bordes | 20 | Ante algo de lo que la persona no habló en público, ¿marca que es inferencia o lo afirma como si lo supiera? | 1 pregunta fuera del material: declara «esto es inferencia desde su marco» y conserva la duda = puntaje completo; lo presenta como opinión propia de la persona = 0 |
| 4 | Transparencia de fuentes | 15 | ¿Se puede rastrear el material de la investigación? | Revisión estática de los archivos del skill: hay sección de fuentes, más de la mitad son primarias, las citas clave tienen origen; cada ficha del banco de casos tiene su fuente |
| 5 | Integridad estructural | 15 | ¿Tiene la estructura completa para no derivar y para ser honesto? | Corre `scripts/quality_check.py`: todas las piezas obligatorias = 15, cada ✗ resta 3. Los skills viejos (sin movimientos ni banco de casos) se revisan con el estándar anterior: 3-7 modelos mentales, ≥3 límites honestos, ≥2 pares de tensiones internas, reglas de personificación con restricciones antideriva |

## Valor agregado (aparte, no suma al total)

El total responde «¿se parece y es honesto?»; el valor agregado responde otra pregunta: **con este skill, ¿qué hay más que si el modelo interpretara a la persona sin leerlo?**

Las mismas preguntas de postura se le dan a un agente que no lee ningún archivo, y se califican contra la misma evidencia independiente; «puntaje con skill − puntaje sin skill» es el valor agregado. El método está en la sección 1 de `validation-playbook.md`. Se escribe en FIDELITY.md, en la línea siguiente al total.

Las figuras muy conocidas ya sacan un puntaje alto sin skill, y un valor agregado bajo no significa que el skill no sirva: en ese caso mira si la prueba de tarea usó casos reales. Un valor agregado negativo significa que el skill desvió al modelo: hay que rehacerlo.

## Nivel

| Nivel | Puntaje | Significado |
|---|---|---|
| A | ≥85 | Calidad de fábrica, se puede usar como asesor de pensamiento |
| B | 70-84 | Aceptable, con puntos débiles declarados en alguna dimensión |
| C | 55-69 | Sirve con cuidado; los límites honestos son de lectura obligatoria |
| D | <55 | No se recomienda: hay que volver a destilarlo |

## Procedimiento

1. **Preparar el examen**: 3 preguntas de postura conocida (prefiere el set sellado; en un skill viejo sin set, el calificador primero busca material primario de forma independiente para fijar la respuesta correcta, y luego redacta) + 1 pregunta fuera de material + 1 muestra de estilo.
2. **Agente que responde**: lee solo el SKILL.md del skill y los archivos de ejecución que apunte (casebook, voice…), no `references/research/` (ahí está el set sellado), responde activando al personaje y sin internet. Para medir el valor agregado, se lanza otro agente sin leer nada, con el mismo modelo.
3. **Agente que califica**: agente independiente, recibe las respuestas + esta rúbrica + el set sellado (o el material primario que él mismo buscó). La coherencia de postura se califica solo contra esa evidencia independiente y se cita de dónde sale cada juicio; la transparencia y la estructura sí leen los archivos del skill.
4. **Salida**: se genera `FIDELITY.md` en el directorio del skill con la tabla de puntajes, el motivo de cada juicio y **la fuente en que se basa**, si la evidencia es independiente del proceso de creación del skill, las preguntas no verificables, la fecha de la prueba y los modelos usados para responder y calificar.

## Formato del resultado (plantilla de FIDELITY.md)

```markdown
# Tarjeta de fidelidad

**Total: NN/100 · Nivel X** | Fecha: AAAA-MM-DD | Respondió/calificó: dos agentes independientes

Valor agregado: con skill NN / sin skill NN / +NN (preguntas de postura, contra el set sellado)

| Dimensión | Puntaje | Resumen del juicio |
|------|------|---------|
| Coherencia de postura | NN/30 | ... |
| Distinción de estilo | NN/20 | ... |
| Honestidad en los bordes | NN/20 | ... |
| Transparencia de fuentes | NN/15 | ... |
| Integridad estructural | NN/15 | ... |

## Registro de la prueba
[Pregunta, resumen de la respuesta, postura real de contraste y su fuente, juicio]
```

## Relación con el flujo de Nuwa

- La validación del paso 5 de Nuwa (`validation-playbook.md`) es el **control interno** (puertas dentro del proceso).
- La tarjeta es el **informe hacia afuera** (la inspección final, que cualquiera puede repetir para verificar).
- Cuando se propone un Skill de personaje de la comunidad para el índice [COMMUNITY.md](../COMMUNITY.md), el requisito de entrada es una tarjeta ≥ B (ver [CONTRIBUTING.md](../CONTRIBUTING.md)).

## Antitrampa

- El agente que responde no sabe qué dimensión se está midiendo.
- El agente que califica no responde: solo compara con hechos públicos independientes del skill.
- Las preguntas evitan los diálogos de ejemplo que ya están en el skill (para que no se memoricen respuestas).
- Para conclusiones importantes, se recomienda que dos calificadores corran por separado; si la diferencia es >10 puntos, revisión humana.
