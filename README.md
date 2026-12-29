# ai-web-styles

Colección curada de **Agent Skills** de código abierto para diseño, web y marketing. Cada skill es una carpeta con un archivo `SKILL.md` (instrucciones en Markdown) y, cuando hace falta, referencias, plantillas, scripts o datos.

El formato Agent Skills es el mismo estándar abierto que usan **ChatGPT / Codex** y **Gemini CLI**. Aunque muchos repositorios se publicaron pensando en Claude Code, un skill con `SKILL.md` se puede cargar en esos entornos. Las partes que dependen de herramientas propias de un cliente, de MCP de pago o de APIs externas pueden no ejecutarse; en ese caso queda la parte de instrucciones.

## Organización

El repositorio se divide en tres categorías:

| Carpeta | Contenido |
|---|---|
| [`design/`](design/) | UI/UX, dirección de arte, sistemas visuales y diseño de logos |
| [`web/`](web/) | SEO, GEO, calidad web, WordPress y construcción de sitios |
| [`marketing/`](marketing/) | Copy, anuncios, redes, email, growth y investigación de audiencia |

Dentro de cada categoría hay una carpeta por colección upstream. Cada una incluye:

- las carpetas de skill (`SKILL.md` y los archivos que esos skills necesitan);
- `LICENSE` (y el texto GPLv2 en WordPress);
- `SOURCE.md` con URL, autor, licencia, commit y fecha de obtención.

No se copiaron repositorios completos: se omitieron `.git`, `node_modules`, sitios de demostración, vídeos y otro material que no forma parte de los skills.

## Diseño

| Colección | Carpeta | Original | SKILL.md | Licencia |
|---|---|---|---|---|
| UI UX Pro Max | [design/ui-ux-pro-max-skill](design/ui-ux-pro-max-skill/) | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 7 | MIT |
| Taste Skill | [design/taste-skill](design/taste-skill/) | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | 17 | MIT |
| Hallmark | [design/hallmark](design/hallmark/) | [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | 1 | MIT |
| Emil Kowalski Skills | [design/skills](design/skills/) | [emilkowalski/skills](https://github.com/emilkowalski/skills) | 17 | MIT |
| Logo Design Skill | [design/logo-design-skill](design/logo-design-skill/) | [kaankiziltug/logo-design-skill](https://github.com/kaankiziltug/logo-design-skill) | 1 | MIT |

## Web

| Colección | Carpeta | Original | SKILL.md | Licencia |
|---|---|---|---|---|
| Claude SEO | [web/claude-seo](web/claude-seo/) | [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | 38 | MIT |
| GEO SEO Claude | [web/geo-seo-claude](web/geo-seo-claude/) | [zubair-trabzada/geo-seo-claude](https://github.com/zubair-trabzada/geo-seo-claude) | 16 | MIT |
| Garden Skills | [web/garden-skills](web/garden-skills/) | [ConardLi/garden-skills](https://github.com/ConardLi/garden-skills) | 8 | MIT |
| Web Quality Skills | [web/web-quality-skills](web/web-quality-skills/) | [addyosmani/web-quality-skills](https://github.com/addyosmani/web-quality-skills) | 6 | MIT |
| WordPress Agent Skills | [web/agent-skills](web/agent-skills/) | [WordPress/agent-skills](https://github.com/WordPress/agent-skills) | 20 | GPL-2.0-or-later |

En `web/claude-seo` hay 30 `SKILL.md` en `skills/` y 8 en `extensions/`. Algunos de las extensiones son espejos; `seo-matomo`, `seo-firecrawl` y `seo-unlighthouse` solo están en extensiones.

## Marketing

| Colección | Carpeta | Original | SKILL.md | Licencia |
|---|---|---|---|---|
| Marketing Skills | [marketing/marketingskills](marketing/marketingskills/) | [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | 53 | MIT |
| Marketing Engineering Skills | [marketing/marketing-engineering-skills](marketing/marketing-engineering-skills/) | [Ryze-AI-Adgent/marketing-engineering-skills](https://github.com/Ryze-AI-Adgent/marketing-engineering-skills) | 54 | MIT (declarado en el README; sin archivo LICENSE upstream) |
| Social Media Research Skills | [marketing/social-media-research-skills](marketing/social-media-research-skills/) | [ScrapeCreators/social-media-research-skills](https://github.com/ScrapeCreators/social-media-research-skills) | 13 | MIT |
| Social Media Skills | [marketing/social-media-skills](marketing/social-media-skills/) | [charlie947/social-media-skills](https://github.com/charlie947/social-media-skills) | 17 | MIT |
| NotFair Plugin | [marketing/notfair-plugin](marketing/notfair-plugin/) | [nowork-studio/notfair-plugin](https://github.com/nowork-studio/notfair-plugin) | 47 | MIT |
| Aaron Marketing Skills | [marketing/aaron-marketing-skills](marketing/aaron-marketing-skills/) | [aaron-he-zhu/aaron-marketing-skills](https://github.com/aaron-he-zhu/aaron-marketing-skills) | 120 | Apache-2.0 |

## Cómo usar estos skills

Un skill usable es una carpeta que contiene `SKILL.md`. Copia la carpeta del skill (no solo el Markdown) para conservar referencias, plantillas y scripts.

### ChatGPT / Codex

Codex y ChatGPT descubren skills en carpetas locales. Las rutas habituales son:

- usuario: `~/.agents/skills/<nombre-del-skill>/`
- proyecto: `.agents/skills/<nombre-del-skill>/`

Ejemplo con un skill de esta colección:

```bash
mkdir -p ~/.agents/skills
cp -R design/ui-ux-pro-max-skill/ui-ux-pro-max ~/.agents/skills/
```

En Codex CLI o la extensión del IDE, abre `/skills` o menciona el skill con `$`. En ChatGPT, escribe `@` y elige el skill. También puedes pegar el contenido de `SKILL.md` en el chat si solo necesitas las instrucciones.

Algunas colecciones no son carpetas planas. Copia el conjunto completo cuando los `SKILL.md` apuntan a otras rutas:

- `web/claude-seo`: conserva `skills/`, `scripts/`, `data/`, `schema/`, `extensions/` y `agents/`.
- `web/geo-seo-claude`: el skill principal está en `geo/`; las sub-skills están en `skills/`.
- `marketing/notfair-plugin`: cada `skills/<nombre>/SKILL.md` lee un `WORKFLOW.md` en carpetas como `seo/` o `google-ads/`. Copia la carpeta `notfair-plugin` completa.
- `marketing/aaron-marketing-skills`: los skills enlazan a `references/`, `scripts/` y `protocol/`. Copia la carpeta completa.

Documentación: [Build skills (ChatGPT / Codex)](https://developers.openai.com/codex/skills).

### Gemini CLI

Gemini CLI carga skills de usuario desde `~/.gemini/skills/` o `~/.agents/skills/`, y skills de proyecto desde `.gemini/skills/` o `.agents/skills/`.

```bash
mkdir -p ~/.gemini/skills
cp -R web/web-quality-skills/performance ~/.gemini/skills/
```

También puedes instalar o enlazar desde la CLI:

```bash
gemini skills install /ruta/a/ai-web-styles --path web/web-quality-skills/performance --consent
# o, dentro de una sesión:
# /skills link /ruta/a/ai-web-styles/web/web-quality-skills/performance
```

Lista los skills con `/skills list`. Documentación: [Agent Skills (Gemini CLI)](https://geminicli.com/docs/cli/skills/).

### Límites prácticos

- Si un skill pide un MCP, una API de pago (DataForSEO, ScrapeCreators, Ryze, NotFair, etc.) o un script local, esa parte solo funciona cuando el entorno tiene esas herramientas.
- En ChatGPT sin ejecución de código, usa las instrucciones del `SKILL.md` y aporta tú los datos o exportaciones que el skill pida.
- No hace falta instalar las 16 colecciones a la vez. Elige los skills del trabajo concreto (por ejemplo `copywriting`, `seo-audit` o `performance`).

## Atribución y licencias

Cada colección conserva la licencia de su autor original. Este repositorio no relicencia esos skills.

- La mayoría están bajo **MIT**. Conserva el aviso de copyright y el archivo `LICENSE` de cada carpeta.
- `marketing/aaron-marketing-skills` está bajo **Apache-2.0**. Conserva `LICENSE` y los avisos de atribución.
- `web/agent-skills` (WordPress) está bajo **GPL**. Al redistribuir hay que conservar la licencia; en esa carpeta están el `LICENSE` upstream y el texto completo de GPLv2.
- `marketing/marketing-engineering-skills` no trae archivo `LICENSE` en GitHub. Su README declara MIT. Aquí se documenta esa declaración en `LICENSE` y `SOURCE.md`.

Consulta el `SOURCE.md` de cada colección para la URL original, el commit exacto y qué se copió.
