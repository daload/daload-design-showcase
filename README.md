# Daload Design Skills

A guide to the Daload Design Skills suite and a real redesign made with it.

Daload Design is a modular Agent Skills suite for software product design. Each skill is a self-contained `SKILL.md` package that a compatible AI agent loads when a task matches its description. Use the `product-design` router for broad work, or a focused skill for a specific step.

The skill files are distributed separately through [Agensi](https://www.agensi.io/skills/daload-design-skills) and are not part of this repository. This repo contains the guide and the comparison below.

---

## Skill guide

### How the suite fits together

Skills are organized around the way product design work actually moves:

1. **Shape the work** — `product-design` routes broad requests and orders the workflow. `product-discovery` clarifies users, goals, tasks, requirements and research gaps.
2. **Evaluate and choose a direction** — `ux-audit` diagnoses an existing experience; `software-ux-patterns` chooses application-level patterns; `design-inspiration` turns reference designs into original mechanisms and a buildable direction.
3. **Design the interface** — `interface-design` covers hierarchy, layout, visual direction, components, states and interface copy. `design-systems` handles foundations, tokens, themes and component rules. `motion-design`, `accessibility` and `data-visualization` cover their domains.
4. **Explore, build and verify** — `prototyping` makes disposable interactive prototypes for decisions; `frontend-design-qa` implements and checks interfaces in an existing codebase.

### Skills at a glance

| Skill | Use it when | What it does |
| --- | --- | --- |
| `product-design` | You have a broad, multi-discipline request — a new product, a redesign, or work spanning several areas. | Routes the work to focused skills and orders the workflow. Start here for broad product work. |
| `product-discovery` | Requirements are unclear or the product is still being defined. | Clarifies users, goals, tasks, requirements, journeys, research gaps and information architecture. |
| `ux-audit` | You want to evaluate an existing product or flow. | Evaluates the experience and reports ranked findings before changing anything. |
| `software-ux-patterns` | You are choosing patterns for a complex application. | Selects and specifies app shells, navigation, forms, tables, search, filtering, bulk actions, settings, permissions and multi-step workflows. |
| `interface-design` | You are designing or refining screens, components or a visual direction. | Designs hierarchy, layout, color, typography, components, interactions, states and interface copy. |
| `design-inspiration` | You have references or design libraries, or want a more distinctive direction without copying. | Captures the creative mechanism behind references and turns it into an original, buildable page direction. |
| `design-systems` | Foundations, tokens, themes or component rules need to be created or made consistent. | Creates, audits or extends a design system’s foundations, tokens, themes and component contracts. |
| `motion-design` | Animation, transitions, drag behavior or feedback are in scope. | Designs purposeful tap feedback, state transitions, dialogs, drawers, drag interactions and reduced-motion behavior. |
| `accessibility` | You are building or reviewing interface accessibility. | Guides semantic HTML, keyboard behavior, focus, screen-reader support, forms, contrast, touch targets, zoom, reduced motion and WCAG/ARIA practice. |
| `data-visualization` | You are choosing or designing charts, metrics, tables or analytics views. | Selects visual encodings and designs accurate, accessible, responsive data displays. |
| `prototyping` | You need to explore a flow or compare directions before committing to production work. | Builds a disposable, interactive prototype to test a decision or get feedback. |
| `frontend-design-qa` | You are implementing or verifying an interface in an existing codebase. | Does framework-aware responsive work, component integration, browser checks and visual or interaction bug fixes. |

### Choosing the right starting point

- **Broad request** → start with `product-design`; it will route to the specialists.
- **One clear stage** → call the specialist directly, such as `ux-audit` for an audit or `frontend-design-qa` for implementation checks.
- **Reference-led direction** → run `design-inspiration` before `interface-design`; it turns references into mechanisms and a buildable recipe first.
- **Audit vs implementation** → `ux-audit` reports findings and does not change the product unless you ask.
- **Prototype vs production** → a `prototyping` result explores a decision; it is not production code or user research.

### Limits to know

- The skills guide an AI agent; they do not perform work until an agent activates them.
- Browser QA needs browser tools.
- An audit or automated scan does not establish WCAG conformance and does not replace research with users.

---

## Example: portfolio redesign

A real project made with the suite.

### Original

| Home | Projects |
| --- | --- |
| ![Original portfolio home page with an olive side rail, lime active Home state, and the heading David Lopez on a light canvas.](images/original-home.jpg) | ![Original portfolio projects page with the olive side rail and a list of personal projects.](images/original-projects.jpg) |

### Proposed concepts

**Lumen / Refraction**

| Light | Dark |
| --- | --- |
| ![Lumen / Refraction concept in light mode: soft blue, lilac and pink aurora behind a dark Space Grotesk headline and a circular portrait ring.](images/lumen-light.jpg) | ![Lumen / Refraction concept in dark mode: deep navy field with blue, cyan and magenta glows and a luminous headline.](images/lumen-dark.jpg) |

**Print Riot**

| Light | Dark |
| --- | --- |
| ![Print Riot concept in light mode: fluorescent lime background, oversized black all-caps headline, cobalt accents and a tilted portrait frame.](images/poster-light.jpg) | ![Print Riot concept in dark mode: a high-contrast dark poster layout with bright accent blocks and oversized type.](images/poster-dark.jpg) |

**The Daload Broadsheet**

| Light | Dark |
| --- | --- |
| ![The Daload Broadsheet concept in light mode: cream newsprint, burgundy serif headlines, a masthead, column rules and a black-and-white portrait.](images/broadsheet-light.jpg) | ![The Daload Broadsheet concept in dark mode: a night-edition newspaper layout with light serif type on a dark field.](images/broadsheet-dark.jpg) |

**Daload OS**

| Light | Dark |
| --- | --- |
| ![Daload OS concept in light mode: a retro desktop interface with pixel type, window chrome, a grid-paper background and colourful sidebar icons.](images/os-light.jpg) | ![Daload OS concept in dark mode: the same retro desktop interface rendered in a dark night theme.](images/os-dark.jpg) |

The end result is live at [daload.eu](https://www.daload.eu).

---

## Where to get the skills

The full Daload Design Skills suite is sold separately on [Agensi](https://www.agensi.io/skills/daload-design-skills). The skill files, prompts and reference material are not included in this repository.

## License

The screenshots, guide text and comparison in this repository are © 2026 Daload and are shown for portfolio demonstration. See [LICENSE](LICENSE). The skills themselves are licensed separately under the Daload Design Commercial License.
