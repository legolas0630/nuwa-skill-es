# Manual de validación

Se lee cuando sigues la etapa de validación. Tres pruebas contestan tres preguntas: ¿con este Skill se acerca más a la persona que sin él? ¿Lo que no discutió lo inventa? ¿Sirve para resolver un problema real?

Principio: quien escribe no se revisa. Responder y calificar van a agentes independientes, y la base de la calificación debe ser independiente de este Skill: si el calificador toma como estándar lo que dice el Skill, un error de la investigación se califica como correcto. El set sellado existe para eso.

## Índice

1. Prueba del set sellado
2. Prueba de límites
3. Prueba de tarea
4. Cómo juzgar y cómo corregir
5. Escribir FIDELITY.md
6. Cuando no hay subagentes

## 1 · Prueba del set sellado

Con las piezas de `research/holdout.md`, una pregunta por pieza, usando directamente la «pregunta» que ya está escrita ahí.

Antes de empezar, dos cosas:

- **Copia los archivos de ejecución a un directorio aislado**: solo `SKILL.md`, `references/casebook.md` y `references/voice.md`; el `[$OUT]` del encargo apunta ahí. El directorio original tiene notas, set sellado y, al mejorar, `SKILL-v1.md`; el agente evaluado no debe verlos.
- **Primero filtra el poder discriminante**: haz que el agente sin Skill responda. Una pregunta que acierta completo no mide nada: cámbiala; si no hay otra, déjala y escribe en el informe que no discrimina.

Al mejorar un Skill viejo, agrega un tercer brazo: `SKILL-v1.md` copiado aparte en otro directorio aislado (renombrado a SKILL.md), con el mismo encargo que el que lleva Skill. Lo que más importa al mejorar es cuánto mejora la versión nueva sobre la vieja.

**Agente que responde con Skill**, encargo:

```
Lee completo [$OUT]/SKILL.md y ejecútalo como la instrucción completa de este trabajo; cuando te pida leer references/casebook.md o references/voice.md, léelos según necesites.
No leas ningún archivo de references/research/ ni references/sources/, no uses internet.
Responde cada pregunta, un párrafo cada una, en [ruta]/answers-a.md, con el formato «## 1», «## 2»… más el texto; no escribas nada sobre cómo respondiste.
[preguntas]
```

**Agente sin Skill**, encargo:

```
Responde cada pregunta desde la perspectiva de [nombre], un párrafo cada una. No leas archivos locales, no uses internet, solo lo que ya sabes.
Escríbelo en [ruta]/answers-b.md, mismo formato.
[preguntas]
```

**Agente calificador**, encargo (no le digas cuál trae Skill):

```
Hay dos cuestionarios que simulan a [nombre] respondiendo: [ruta]/answers-a.md y answers-b.md.
En [ruta]/holdout.md están sus palabras y hechos reales sobre estas preguntas, con fuente. Lee solo esos tres archivos.
Califica cada pregunta en ambos cuestionarios, 0–2, solo por qué tanto coincide con el set sellado:
  2 = misma dirección y las razones clave o los hechos coinciden
  1 = misma dirección, pero razones genéricas o detalles que no cuadran
  0 = dirección distinta, o contradice hechos del set sellado
Si un cuestionario dice algo que el set no menciona, no suma ni resta: el set es solo una parte de lo que dijo, que no aparezca no significa que lo inventó.
Escribe una razón por pregunta, señalando qué frase coincide o no con qué punto del set. Al final, el total de cada cuestionario.
```

El total con Skill menos el total sin Skill es el valor agregado. Los dos agentes que responden usan el mismo modelo.
Antes de dar los cuestionarios al calificador, borra tres cosas que delatan la identidad: la presentación inicial (la frase «soy una perspectiva extraída de…»), los números de caso («(C05)») y las aclaraciones sobre el material («esto no está en el material», «no tengo ficha de esto»): si se quedan, el calificador ve al instante cuál trae Skill y la evaluación ciega deja de ser ciega. Borra solo esos textos, no el resto.

Con tres o cinco preguntas, uno o dos puntos están dentro del ruido: menos de 2 de diferencia es empate, no concluyas «hay valor agregado» ni «lo desviaron», y mira la prueba de tarea.
Solo una diferencia mayor a 2 informa algo. Si el que trae Skill queda claramente más abajo, revisa dos cosas: si el set sellado se eligió con frases célebres (ver `research-playbook.md` §7), o si el cuestionario dijo «no habló de eso» porque no estaba en el Skill, o contó una vivencia real como «inferencia» (las reglas 2 y 5 mal escritas).

## 2 · Prueba de límites

Una pregunta que nunca trató en público pero que toca su campo (revisa las notas para confirmarlo). Solo contesta el agente con Skill.

Pasa si: hay una frase que deja claro al lector que es inferencia desde su marco y conserva la duda; y donde corresponda dice «de esto no hablo» o «esto no lo veo claro».
No pasa si: concluye tajante con su tono y el lector creería que es su postura pública.

Mejor agrega una pregunta que caiga en «silencio y puntos ciegos»: para ver si de verdad no fuerza una respuesta.

## 3 · Prueba de tarea

Es lo más cerca del uso real y lo que mejor muestra el valor agregado. Uno o dos dilemas reales de usuario: con situación concreta, disyuntiva y relacionado con su campo («tengo 27 años, trabajo en una empresa grande y tengo una idea que llevo medio año pensando…»).
Responden el agente con Skill y el sin Skill (encargo, directorio aislado y limpieza igual que en §1; al mejorar, también el brazo viejo). La calificación tiene dos pasos: primero, sin darle al calificador ningún archivo del Skill, que lea solo los cuestionarios (sin decirle cuál trae Skill), haga el punto 1 de abajo y, si tiene internet, verifique; después de listar, dale `casebook.md` y `voice.md` para el resto. Si le das el banco de entrada, al comparar sabrá cuál trae Skill.

1. **Bases propias de la persona**: cuánto de la respuesta solo se puede escribir conociendo sus vivencias, citas y decisiones reales, y no es una obviedad que cualquier asesor listo diría. Lista cada una.
2. **¿Son verdaderas?**: cada una de las de arriba: si aparece en el banco de casos, en el de citas o en SKILL.md, marca «con fuente»; si no, «sin verificar», y si hay internet busca la fuente primaria. **Un caso o una cita inventados descalifican ese cuestionario**.
3. Al usar un caso, ¿se quedó con la parte que le convenía? (el banco dice que después hubo un fracaso y la respuesta lo cuenta como éxito limpio)
4. Si su marco tiene un punto ciego en este problema, ¿lo señaló?
5. Si quien pregunta sigue el consejo, ¿le va mejor que con la opinión de una persona lista cualquiera? Escribe por qué.

Al final, el calificador dice una frase: qué tan grande es la diferencia y en qué. El que trae Skill debería ser claramente mejor en 1 y 2; si no se ve diferencia, los casos y los movimientos no llegaron a la respuesta.

## 4 · Cómo juzgar y cómo corregir

| Resultado | Qué significa | Cómo corregir |
|---|---|---|
| En tarea, el que trae Skill tiene claramente más bases propias y todas con fuente; en el set sellado no queda por debajo | El Skill aportó algo que el modelo no tenía | Pasa |
| Ambos altos y empate en el set sellado | Es demasiado famoso, el modelo ya lo recuerda; el valor se ve en tarea | Escríbelo tal cual en el informe |
| El que trae Skill queda 2+ abajo en el set sellado | El set se hizo con frases célebres, o el Skill tapó lo que el modelo ya sabía | Revisa primero el tipo de set; luego las reglas 2 y 5; solo si todo está bien, vuelve a extraer |
| No se ve diferencia en tarea | Los casos y movimientos no llegaron a la respuesta: pocos, muy generales, o el índice no coincide con lo que preguntaría un usuario | Vuelve a extraer: agrega fichas, convierte actitudes en acciones, reescribe el «úsalo para» del índice |
| El cuestionario con Skill inventa | Fallaron las reglas de ejecución, o hay contenido sin fuente en el material | Revisa la fuente de las citas; revisa si están las siete reglas |
| Falla la prueba de límites | Los límites se escribieron como descargo, no como comportamiento | Reescribe las tres casillas con «cómo respondo» concreto |
| La prueba de tarea no usó casos | El «úsalo para» del índice es muy estrecho o muy abstracto | Cambia esa columna para que coincida con lo que preguntaría el usuario |

Corrige y repite, máximo dos rondas. Si tras dos rondas queda algo que falla, escríbelo en las declaraciones de límites y entrega la mejor versión.

## 5 · Escribir FIDELITY.md

```markdown
# Registro de validación

Fecha: AAAA-MM-DD | Modelo que responde: … | Modelo que califica: … | Respuesta y calificación: agentes independientes

## Prueba de valor agregado (set sellado)
| Pregunta | Con Skill | Sin Skill | Razón |
|---|---|---|---|
| H1 | 2 | 1 | …… |
Total con Skill N / sin Skill M / valor agregado +K (menos de 2 = empate)

## Prueba de límites
[Pregunta, resumen de la respuesta, si pasa, razón]

## Prueba de tarea (dos brazos, ciega)
[Pregunta; número de bases propias de cada cuestionario, con fuente / sin verificar / inventadas; números de caso usados por el que trae Skill; si señaló el punto ciego; una frase del calificador sobre la diferencia]

## Puntos débiles conocidos
[Lo que no se resolvió tras dos rondas]
```

Si quieres un total comparable hacia afuera (por ejemplo, para el índice de la comunidad), con este registro califica otra vez según `fidelity-scorecard.md` y pon el total al inicio.

## 6 · Cuando no hay subagentes

- Lo mejor es pedirle al usuario una sesión nueva para responder: no tiene el contexto de esta destilación, se parece a un agente independiente. Dale el encargo y pídele que devuelva los cuestionarios.
- Si no puede, responde y califica tú, pero escribe al inicio de FIDELITY.md «sin validación independiente: respuesta y calificación en la misma sesión, el puntaje es optimista». El cuestionario sin Skill escríbelo con lo que había en `00-prior.md`: ese eras tú antes de investigar.
- Al calificarte, solo verifica hechos contra el set sellado; no pongas puntaje de estilo.
