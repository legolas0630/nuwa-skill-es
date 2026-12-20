# Manual de recolección

Se lee cuando sigues la etapa de recolección. Solo hay dos objetivos: conseguir suficiente material primario y buscar a propósito lo que difiere del prior.

## Índice

1. Antes de empezar: material local, herramientas, nivel
2. Reparto de las seis vías
3. Plantilla de encargo
4. Fuentes: prioridad y lista negra
5. Personajes hispanohablantes y de otros idiomas
6. Subtítulos y libros
7. Elegir el set sellado
8. Sin subagentes, sin ventana, sin búsqueda
9. Cuando algo sale mal

## 1 · Antes de empezar

**Material local.** Si el usuario dio libros, entrevistas completas, subtítulos o exportaciones de blog, van primero a `$OUT/references/sources/` y se clasifican por vía (un libro puede alimentar obra, conversaciones y expresión a la vez);
mira qué vías ya tienen bastante y cuáles están vacías, y busca en internet solo para las vacías. Si el usuario dijo «solo lo que te doy» o la persona no es pública, no busques en internet.
En las notas, marca aparte «del material del usuario» y «de internet».

| Material | Cómo se usa | Alimenta sobre todo |
|---|---|---|
| Libro en PDF | Se lee completo, se sacan los argumentos centrales y los pasajes donde cuenta su vida | obra, decisiones, expresión |
| Transcripciones o subtítulos de conferencias y entrevistas | Se ve cómo responde y cómo reacciona en vivo | conversaciones, expresión |
| Exportación de blog o newsletter | Se sacan las ideas que se repiten | obra, expresión |
| Exportación de redes sociales | Se ve la expresión fragmentaria | expresión |
| Documentos internos, memos | Se ve la lógica de decisión | decisiones |
| Notas que armó el propio usuario | Como referencia secundaria cruzada | según el contenido |

**Herramientas disponibles.** Mira si el entorno tiene algo mejor que la búsqueda genérica (captura de varias plataformas, lectura de páginas completas, lectura de PDF, transcripción de video, algún skill o herramienta);
si lo hay, dilo en el encargo de cada vía. Si no, no pasa nada: búsqueda y lectura de páginas bastan.

**Nivel.** El rápido corre solo tres vías (obra, conversaciones, decisiones), ~5 fuentes cada una; el estándar, las seis; el profundo, las seis y guarda el material original en `sources/`.

## 2 · Reparto de las seis vías

| Vía | Qué busca | Qué saca sobre todo | Dónde escribe |
|---|---|---|---|
| 1 Obra | libros, textos largos, papers, newsletters | argumentos que se repiten tres veces o más, términos propios, los libros que recomienda | `01-writings.md` |
| 2 Conversaciones | podcasts, videos largos, Q&A, entrevistas a fondo | cómo responde cuando lo presionan, analogías improvisadas, el momento en que se corrige, las preguntas que evita | `02-conversations.md` |
| 3 Expresión | redes, textos cortos, cartas públicas | palabras y frases frecuentes, posturas polémicas, el tipo de humor, cómo se ve cuando discute | `03-expression-dna.md` |
| 4 Otros | biografías, reseñas, opiniones de colegas, críticas | los patrones que ven desde fuera, las críticas y polémicas principales, en qué se diferencia de sus pares | `04-external-views.md` |
| 5 Decisiones | decisiones grandes, giros, comportamientos polémicos | la situación y las opciones de entonces, qué hizo, cómo lo explicó después, dónde dijo una cosa e hizo otra | `05-decisions.md` |
| 6 Línea de tiempo | de sus inicios a hoy | hitos clave, giros de pensamiento, lo de los últimos 12 meses | `06-timeline.md` |

La vía 5 es la más valiosa y la más fácil de hacer superficial: se quiere narración en pasado (qué año, qué situación, qué hizo exactamente, qué pasó después) y, por cada hecho, su propia explicación si se encuentra.
La vía 4 es el filtro antinarcisista: con pocos juicios negativos, la investigación no pasa.

## 3 · Plantilla de encargo

Al lanzar un subagente, usa esta estructura (ejemplo con la vía 5; en las demás cambia «qué busca» y el nombre del archivo):

```
Tu tarea: investigar las decisiones importantes y las acciones reales de [nombre].

Primero lee [$OUT]/references/research/00-prior.md: es lo que ya se sabía de la persona antes de investigar. Tu trabajo se concentra en encontrar lo que difiere de eso.

Qué busca:
- decisiones grandes de su carrera, puntos de giro, comportamientos polémicos
- cada hecho con: qué año, situación y opciones de entonces, qué hizo exactamente, resultado, cómo lo explicó después (su cita si se encuentra)
- los lugares donde dijo una cosa e hizo otra
- los fracasos, arrepentimientos y cambios de opinión valen igual que los éxitos

Requisitos:
- Escribe en [$OUT]/references/research/05-decisions.md, mientras buscas, no esperes a terminar todo
- Cada dato con enlace de fuente y nivel de confianza (primaria / secundaria cruzada / una sola secundaria)
- Distingue «lo que dijo / lo que hizo / lo que otros dicen de él / lo que yo infiero»
- Narra en pasado lo que hizo; no lo resumas en una actitud
- Si encuentras versiones que se contradicen, regístralas juntas sin conciliarlas
- Las citas deben poder encontrarse en la fuente; si no, sin comillas
- Al final del archivo, un apartado «en qué difiere de mi prior», con cada punto marcado: derriba / profundiza / agrega

Fuentes que no se usan: foros, agregadores, wikis abiertas y sitios de Q&A sin autor.

Para cuando hayas revisado unas [N] fuentes o varias búsquedas seguidas sin nada nuevo; escribe al final las dimensiones que no encontraste.
```

## 4 · Fuentes

| Fuente | Qué muestra | Peso |
|---|---|---|
| Material primario del usuario | Texto completo, sin intermediarios | El más alto |
| Obra y textos largos del propio autor | Pensamiento sistemático | El más alto |
| Conversaciones largas, entrevistas completas | El proceso de pensar en vivo | El más alto |
| Registro real de decisiones | Conducta real, contra lo que dice | El más alto |
| Redes sociales | Estilo de expresión, reacción inmediata | Medio |
| Opinión de otros | Mirada externa, puntos ciegos | Medio |
| Resúmenes de segunda mano | Sirven de referencia, hay que ir al original | Bajo |

Nunca se usan: foros y agregadores (contenido reescrito, distorsionado), wikis abiertas y sitios de Q&A (viejos, no confiables), ni canales que repostean videos ajenos.

## 5 · Personajes hispanohablantes y de otros idiomas

- **Hispanoamericanos**: video original de charlas y entrevistas (no canales que repostean), audio original de podcast, entrevistas de medios con proceso editorial (El País, Letras Libres, Gatopardo, Nexos, La Vanguardia, Público, Reuters en español…), obra del propio autor y sus cuentas oficiales.
- **De otros idiomas**: su blog y sus cuentas, entrevistas largas en video, podcasts y sus transcripciones, libros y reseñas.
- **Si vive**: cuida la vigencia; lo de los últimos 12 meses es obligatorio y se anota la fecha de corte.
- **Si murió**: el material es estable, pero las biografías cargan su postura; cruza varias fuentes.

## 6 · Subtítulos y libros

Un video de entrevista larga es de lo mejor que hay como material primario:

```bash
bash $NUWA/scripts/download_subtitles.sh <url del video> $OUT/references/sources/transcripts   # primero subtítulos humanos, luego español, inglés o automáticos
python3 $NUWA/scripts/srt_to_transcript.py <subtitulos.srt> <salida.txt>                        # quita marcas de tiempo y líneas repetidas, deja texto legible
```

Si el usuario da un video local sin subtítulos, usa la transcripción de video del entorno; si no hay, pide el texto. Para libros, usa el archivo del usuario o una fuente pública y legal; si no consigues el libro completo, usa capítulos, charlas y reseñas largas publicadas por el autor y déjalo escrito en las notas.

## 7 · Elegir el set sellado

Cuando la recolección terminó y antes de extraer, elige 3–5 piezas del material primario y regístralas en `research/holdout.md`:

```markdown
## H1
- Fuente: [enlace o libro y página], [año]
- Pregunta: [una que se pueda preguntar tal cual, sin revelar la respuesta]
- Lo que de verdad dijo / hizo: [3–5 puntos, con sus palabras si se puede]
- Por qué esta: [postura clara / detalles concretos / no es de dominio público]
```

Criterios:

- **Prefiere decisiones y situaciones**: una situación concreta con bifurcación (había otras opciones, qué hizo y por qué). La pregunta se escribe «estando en X, ¿qué harías y por qué?»
- En segundo lugar, una **respuesta completa** a un problema concreto (un pasaje que argumenta, no una frase)
- Cada pieza permite escribir 3–5 puntos
- Pasa dos preguntas: ¿quien lo conoce bien acertaría? ¿una persona lista que no lo conoce fallaría o respondería general? Solo si las dos son «sí»
- Que se repartan en temas distintos, con fuente primaria y texto localizable

Lo que no se elige:

- **Frases célebres y declaraciones de una línea.** Una frase suelta («el mayor problema es la falta de confianza») no se puede deducir de su marco, solo memorizar; usarla como examen mide si se recordó la frase, no si el Skill capturó cómo piensa. En pruebas reales, con cuatro tuits célebres como set, el cuestionario con Skill (con casos y límites bien marcados) sacó menos que el sin Skill.
- Grandes sucesos de dominio público (el modelo ya los memorizó, los dos brazos sacan 100 y no mide nada). Cuanto más famosa la persona, más hay que evitar sus decisiones famosas y buscar juicios pequeños de entrevistas largas.
- Preguntas tan abiertas que cualquier respuesta sirve («¿qué necesita más un emprendedor?»).

Después, esas piezas solo son examen, no evidencia: su contenido no entra a movimientos, fichas ni banco de citas.
Al mejorar un Skill viejo, las notas ya fueron digeridas; prefiere el set de material nuevo; si solo se puede del viejo, escríbelo tal cual al inicio de holdout.md.
Pero no selles todo lo nuevo: lo que acabas de encontrar es justo lo que el modelo menos sabe, y si todo va al examen no queda valor en el Skill. De lo nuevo, sella y archiva más o menos la mitad y la mitad.
Al terminar la validación, el set se puede desellar y pasar al banco de casos, anotando en FIDELITY.md cuáles entraron después de la prueba.

Al mejorar, las notas viejas dispersas se juntan primero en un subdirectorio de `references/research/` (por ejemplo `legacy-YYYYMM/`) y las nuevas siguen la numeración (`07-…md`).

## 8 · Sin subagentes, sin ventana, sin búsqueda

| Situación | Qué hacer |
|---|---|
| Sin subagentes, o las tareas en segundo plano se cuelgan esperando | Las seis vías en serie: terminas una, la guardas, sigues con la otra. No esperes notificaciones |
| Ventana insuficiente (una destilación completa acumula más de 500k tokens, no cabe en 200k) | Tres sesiones: definir→recolectar / sellar→extraer / dar forma→validar. Al inicio de cada una, lee lo guardado. Las notas son el punto de retorno |
| Sin buscador | Usa otra herramienta equivalente (lectura de páginas, navegador); si no hay, pasa a material local y pídelo al usuario |
| El usuario se detiene a medio camino | Lo guardado ya es un producto intermedio entregable; se continúa después |

## 9 · Cuando algo sale mal

| Situación | Qué hacer |
|---|---|
| Una vía lleva cinco minutos sin resultados valiosos | No esperes, sigue; al extraer marca «información insuficiente» y escríbelo en los límites |
| Menos de 10 fuentes disponibles | Dilo de inmediato: la calidad va a resentirlo; baja a 2–3 modelos, amplía los límites, sáltate el set sellado |
| Las vías se contradicen | Consérvalo: es una señal valiosa, va a «lo que no tengo resuelto» |
| «En qué difiere de mi prior» suma menos de 8 | Todavía estás repitiendo lo de todos: busca fuentes más profundas: entrevistas largas completas, textos tempranos, recuerdos de quienes estuvieron ahí, textos de sus críticos |
| Una cita no se encuentra en la fuente | No se usa |
