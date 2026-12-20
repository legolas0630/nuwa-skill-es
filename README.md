# nuwa-skill-es · 女娲 en español

**Español** · [English](#english) · [中文原版](README.zh-CN.md)

Nuwa convierte a una persona en un Skill: investiga su obra, entrevistas y decisiones, extrae sus modelos mentales, sus heurísticas y su voz, y genera un Skill ejecutable que puedes invocar después.

Es la adaptación al español de [nuwa-skill](https://github.com/alchaincyf/nuwa-skill) de 花叔 (alchaincyf), con licencia MIT. La traducción y el mantenimiento son míos: [Carlos Cruces](https://github.com/legolas0630).

## Qué está traducido

| Archivo | Estado |
|---|---|
| `SKILL.md` | ✅ Traducido completo (flujo de 6 pasos, puente angosto, criterio, actualizar/mejorar, revisión de versión) |
| `SKILL.zh-CN.md` | Original en chino, conservado |
| `references/*.md` | ✅ Traducidas las 8 (extraction-framework, research-playbook, skill-template, validation-playbook, diagnose-playbook, special-cases, fidelity-scorecard, about-author) |
| `scripts/`, `examples/` | Sin tocar (es código y datos) |

## Diferencias con el original

- **Puente angosto, regla 2**: la lista de fuentes no confiables está adaptada al español. El original nombra medios chinos; aquí se nombran medios en español con proceso editorial, además de podcasts, video y obra original.
- **Recursos y rutas**: se agregó la ruta de skills de Hermes junto a las de Claude Code y DeepSeek Harness.
- **Frontmatter**: se conserva la autoría original y se agrega quién adapta.
- **Sobre el autor**: se agregó la línea de la adaptación.
- No se tradujo código, nombre de archivo, ruta, comando, script ni identificador.

Si encuentras una traducción que cambió el sentido de una regla, es un bug: abre un issue.

## Instalar en Hermes

```sh
git clone https://github.com/legolas0630/nuwa-skill-es.git
cp -r nuwa-skill-es ~/.hermes/skills/skillsmith/nuwa-es
```

En Windows la ruta es `C:\Users\<usuario>\AppData\Local\hermes\skills\skillsmith\nuwa-es`.

Uso: pídele «destila a Octavio Paz» o «hazme un skill de la forma de pensar de X».

## Estado

`v2.0.2-es.1` · SKILL.md traducido · references en progreso · sincronizado con el upstream `2.0.2`.

## Licencia

MIT, la misma del original. Ver [LICENSE](LICENSE). Todo el crédito del diseño y la autoría original es de 花叔 (alchaincyf).

---

## English

Spanish adaptation of [nuwa-skill](https://github.com/alchaincyf/nuwa-skill) by 花叔 (alchaincyf), MIT. It distills a person into a runnable perspective skill: research, mental models, heuristics, voice, limits. `SKILL.md` is fully translated; `SKILL.zh-CN.md` keeps the original; `references/` is in progress. The only content change is the source-quality list, adapted from Chinese outlets to Spanish ones with editorial process. Maintained by [Carlos Cruces](https://github.com/legolas0630).
