# Servia_Contexto

Contexto del proyecto **Servia** para el equipo y sus agentes de IA. Aquí no hay código de la app. Aquí está:

- la documentación viva del producto (`docs/`),
- las **épicas** y los **registros de sprint** como issues de GitHub (las historias viven en el repo donde se programan),
- el contexto que leen los agentes (`AGENTS.md`, `CLAUDE.md`),
- las **skills** del equipo (`skills/`), empaquetadas como plugin de Claude Code,
- los documentos originales y corregidos (`fuentes/`).

## Estructura

```
Servia_Contexto/
├── AGENTS.md                      Contexto principal para cualquier agente
├── CLAUDE.md                      Lo mismo + instrucciones para Claude Code
├── docs/
│   ├── producto.md                Qué es Servia, usuarios, alcance del MVP
│   ├── mvp.md                     Las 29 historias con criterios, puntos y sprints
│   ├── reglas-de-negocio.md       RN-01 a RN-62 y ciclo de vida de una reserva
│   ├── decisiones.md              Decisiones del PO y pendientes
│   ├── arquitectura.md            Stack, flujo y modelo de datos
│   ├── equipo-y-forma-de-trabajo.md
│   ├── glosario.md
│   ├── flujo-de-trabajo-git.md    Paso a paso: fetch, rama, commits y PR
│   ├── tablero.md                 Pestañas, campos Prioridad y Sprint, IDs y comandos
│   ├── estado-del-proyecto.md     Qué issues existen hoy y en qué sprint
│   └── historias-de-usuario.md    Backlog completo (212 historias)
├── skills/                        Skills del equipo (plugin "servia")
├── plantillas/                    CLAUDE.md para los repos de código y el formato de las issues
├── fuentes/                       Word, Excel y PDF originales y corregidos, y la guía de GitHub con capturas
└── .claude-plugin/                Manifiesto del plugin y del marketplace
```

## Cómo usarlo

### 1. Clona los repos uno al lado del otro

```bash
mkdir -p ~/servia && cd ~/servia
gh repo clone akirasoftutl/Servia_Contexto
gh repo clone akirasoftutl/Servia_BE
gh repo clone akirasoftutl/Servia_UI
gh repo clone akirasoftutl/Servia_Movil
```

### 2. Conecta cada repo de código con este contexto

Copia `plantillas/CLAUDE.md` a la raíz de `Servia_BE`, `Servia_UI` y `Servia_Movil` y ajusta la parte del repo. Esa plantilla importa `../Servia_Contexto/AGENTS.md`, así que cualquier sesión de Claude Code en esos repos ya conoce el proyecto. Para otros agentes que leen `AGENTS.md`, copia también la plantilla como `AGENTS.md`.

### 3. Instala las skills (Claude Code)

El repo es privado, así que primero deja que git use tu sesión de `gh`:

```bash
gh auth setup-git
```

Después, dentro de Claude Code:

```
/plugin marketplace add akirasoftutl/Servia_Contexto
/plugin install servia@servia
```

Para recibir cambios: `/plugin marketplace update servia`.

## Skills

| Skill | Para qué |
|---|---|
| `contexto-servia` | Carga el contexto del proyecto en cualquier repo, aunque `Servia_Contexto` no esté clonado al lado. |
| `historia-a-issue` | Convierte una historia del MVP en una issue por repo donde se programa (API, app o panel), cada una con su rama, más su issue de QA, todas ligadas a su épica. |
| `planear-sprint` | Prepara el registro de sprint con su objetivo, historias y capacidad. |
| `verificar-reglas` | Revisa código, diseño o criterios contra las reglas de negocio y las decisiones. |
| `revisar-pr` | Revisa un pull request contra los criterios de su issue, las reglas y las convenciones del equipo. |
| `actualizar-contexto` | Registra una decisión o un cambio de regla y lo propaga a todos los documentos. |

## Mantenerlo al día

Si cambia una decisión, una regla o el plan, se actualiza aquí en el mismo pull request (skill `actualizar-contexto`). Los documentos de `fuentes/` son la versión entregada; si no coinciden con `docs/`, manda `docs/`.
