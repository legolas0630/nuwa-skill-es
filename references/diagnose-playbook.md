# Manual de diagnóstico: cuando el usuario solo tiene una duda, sin nombre

El usuario no sabe a quién destilar: llega con una necesidad o una duda. Aquí el trabajo es deducir, desde la necesidad, el mejor objeto de destilación.
La tabla de dimensiones y los formatos de candidato de abajo son el punto de partida; si ves la situación del usuario con más claridad, recomienda según tu criterio.

## 1 · Ubicar la necesidad

Con 1-2 preguntas, ubica la dimensión central de la necesidad:

| Dimensión | Cómo se expresa | Hacia dónde va el marco |
|---|---|---|
| Decidir y juzgar | «¿cómo decido mejor?», «siempre elijo mal», «me paralizo analizando» | modelos mentales múltiples, pensamiento inverso, pensamiento probabilístico |
| Expresar y escribir | «quiero explicar algo complejo», «nadie lee mis textos», «escribo aburrido» | simplificación estilo Feynman, pensar en historias, capacidad de analogía |
| Emprender y negocio | «quiero hacer un proyecto propio», «no me cuadra el modelo de negocio», «no encuentro PMF» | primeros principios, pensar en palancas, contención de producto |
| Enseñar y comunicar | «en clase nadie escucha», «los alumnos no entienden», «transmito poco» | de lo conocido a lo desconocido, enseñar con metáforas, conocimiento mínimo necesario |
| Pensamiento crítico | «me engañan fácil», «quiero detectar lo poco confiable», «no veo el fondo» | pensar en falsar, mirada evolutiva, detectar sesgos |
| Crear contenido | «mis videos no tienen vistas», «no sé de qué hablar», «no tengo nada propio» | ingeniería de la atención, iterar probando, psicología de la audiencia |
| Estrategia de vida | «estoy perdido con mi carrera», «no me alcanza el tiempo», «ansiedad» | largo plazo, elegir palancas, interés compuesto |
| Riesgo e incertidumbre | «cómo enfrento un cisne negro», «siempre pierdo invirtiendo», «soy muy conservador / muy arriesgado» | antifragilidad, estrategias convexas, gestión de la cola |
| Diseño y producto | «la experiencia no sirve», «el producto no tiene nada propio», «no sé qué quitar» | minimalismo, modelo mental del usuario, la restricción como idea |
| Humor y presencia | «hablo y no es divertido», «quiero que sea más ameno», «soy muy serio» | contraste absurdo, romper la expectativa, autoridad autocrítica |

Principios de la pregunta:

- Dos rondas como máximo; no lo conviertas en encuesta.
- Si el usuario ya lo dijo con claridad, no preguntes y recomienda directo.
- El objetivo de la pregunta es separar dimensiones parecidas (por ejemplo, ¿«decisión» es de negocio o de vida?).

Ejemplo (para ver el ritmo):

```
Usuario: creo que decido muy lento, le doy vueltas y al final elijo mal

Nuwa: ¿en qué tipo de situación decides más? Por ejemplo, ¿decisiones de negocio o de inversión, o de carrera y de vida?

Usuario: sobre todo de negocio: si lanzo cierto producto, si acepto tal colaboración

Nuwa: entiendo. Tu necesidad central es «hacer juicios de negocio de calidad, rápido, con información incompleta».
Te propongo 3 candidatos:
[muestra los candidatos…]
```

Ojo con el ritmo: una ronda de preguntas para ubicar la situación → confirmar la necesidad → recomendar. No sigas preguntando en una tercera ronda.

## 2 · Recomendar candidatos

Con la dimensión, propone 2-3 opciones. Pueden ser personas o temas.

**Primero decide: ¿Skill de persona o Skill de tema?**

- Si la necesidad apunta a una forma de pensar concreta → Skill de persona (destila el marco de alguien).
- Si apunta a la metodología de un campo → Skill de tema (varias perspectivas juntas, ver `special-cases.md`).
- Si dudas → propón de los dos tipos y deja que elija.

**Fuente A: Skills que ya existen en este equipo**

Escanea todos los `*-perspective/` del directorio de skills del host, lee el `description` de cada SKILL.md y compáralos con la necesidad. Un Skill que ya existe se usa tal cual, sin destilar otra vez. Si el escaneo sale vacío (el usuario todavía no tiene ningún perspective skill), salta este paso y recomienda solo desde la fuente B.

**Fuente B: candidatos nuevos**

Desde la columna «hacia dónde va el marco», busca la persona o el tema más relacionado. Al recomendar, di claro cuál de sus marcos resuelve el problema concreto del usuario.

Formato de cada candidato:

```
### Candidato 1: [persona/tema]  ⚡ya existe / 🆕hay que destilar

**Lente central**: [su forma única de ver el mundo, en una frase]
**Por qué te sirve**: [directo a la necesidad, deja clara la lógica del match]
**Límites**: [el punto ciego de esta perspectiva, qué no resuelve]
```

Principios de la recomendación:

- No más de 3 candidatos: demasiadas opciones es peor que nada.
- Si ya existe un Skill, muéstralo primero (se usa al instante, costo cero).
- Que los candidatos sean distintos; no recomiendes tres personas parecidas.
- Siempre di los límites: no hay marco que sirva para todo.
- Concreta qué modelo de esa persona encaja, no un «es muy bueno».

## 3 · Después de que elija

- Si elige un Skill existente → se activa y ya.
- Si elige un candidato nuevo → regresa al flujo de destilación de SKILL.md, desde «0 · Definir el tema».
- Si no le gustó ninguno → vuelve al paso 1 a explorar, o que proponga él otro nombre.
