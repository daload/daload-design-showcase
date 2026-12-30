# Daload Design Skills

A guide to the Daload Design Skills suite and a real redesign made with it.

[Daload Design](https://www.daload.eu) is a modular Agent Skills suite for software product design. Each skill is a self-contained `SKILL.md` package that a compatible AI agent loads when a task matches its description. Use the `product-design` router for broad work, or a focused skill for a specific step.

The skill files are distributed separately through [Agensi](https://www.agensi.io/) and are not part of this repository. This repo contains the guide and the comparison below.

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

## Portfolio redesign: original → concepts → shipped

A real project made with the suite: [daload.eu](https://www.daload.eu) was redesigned from the same portfolio content. The previous Side Index portfolio was kept as the before, four complete directions were generated, one was selected and refined, and the result shipped.

| | Direction | Status | In one line |
| --- | --- | --- | --- |
| Before | **Original — Side Index** | Archived snapshot | Olive side rail, lime active state and a light paper canvas. |
| A | **Lumen / Refraction** | **Selected** | Iridescent glass, original aurora palette, Space Grotesk, light/dark. |
| B | **Print Riot** | Archived direction | Loud poster style in fluorescent lime and cobalt. |
| C | **The Daload Broadsheet** | Archived direction | Editorial newspaper style with serif headlines and burgundy ink. |
| D | **Daload OS** | Archived direction | Retro desktop with pixel type and window chrome. |
| Shipped | **Lumen / Slate** | **Live** | Lumen / Refraction refined for production with a cool slate-blue palette. |

### Original — Side Index

The old portfolio used a dark olive rounded side rail with a lime active state and a light paper canvas. It was light-only, and the rail took horizontal space from the content.

<table>
  <tr>
    <td width="50%"><img src="images/original-home.jpg" alt="Original Side Index portfolio home page: olive side rail, lime active Home state, and the heading David Lopez on a light canvas." width="100%"></td>
    <td width="50%"><img src="images/original-projects.jpg" alt="Original Side Index portfolio projects page: the same olive side rail with Projects active and a list of personal projects." width="100%"></td>
  </tr>
  <tr>
    <td><sub>Original — Home</sub></td>
    <td><sub>Original — Projects</sub></td>
  </tr>
</table>

### Generated directions

Four complete directions were generated from the same content — each with Home, About, Projects and Contact pages and a light/dark theme.

#### A. Lumen / Refraction — selected direction

An iridescent glass portfolio. Space Grotesk for display type, Manrope for prose and IBM Plex Mono for labels; glass surfaces, pointer-reactive aurora, a rotating portrait ring, hover-tilt project cards and a light-first theme with a stored dark mode.

<table>
  <tr>
    <td width="50%"><img src="images/lumen-light.jpg" alt="Lumen / Refraction in light mode: a soft blue, lilac and pink aurora behind a dark Space Grotesk headline and a circular portrait ring." width="100%"></td>
    <td width="50%"><img src="images/lumen-dark.jpg" alt="Lumen / Refraction in dark mode: a deep navy field with blue, cyan and magenta glows and a luminous headline." width="100%"></td>
  </tr>
  <tr>
    <td><sub>Lumen / Refraction — light</sub></td>
    <td><sub>Lumen / Refraction — dark</sub></td>
  </tr>
</table>

#### B. Print Riot — archived direction

A loud poster-style portfolio: fluorescent lime and cobalt, oversized all-caps type, sticker labels and a running ticker band.

<table>
  <tr>
    <td width="50%"><img src="images/poster-light.jpg" alt="Print Riot in light mode: fluorescent lime background, oversized black all-caps headline, cobalt accents and a tilted portrait frame." width="100%"></td>
    <td width="50%"><img src="images/poster-dark.jpg" alt="Print Riot in dark mode: a high-contrast dark poster layout with bright accent blocks and oversized type." width="100%"></td>
  </tr>
  <tr>
    <td><sub>Print Riot — light</sub></td>
    <td><sub>Print Riot — dark</sub></td>
  </tr>
</table>

#### C. The Daload Broadsheet — archived direction

An editorial, newspaper-style portfolio: a masthead, Instrument Serif headlines, column rules, burgundy ink on cream newsprint and a monochrome portrait treatment.

<table>
  <tr>
    <td width="50%"><img src="images/broadsheet-light.jpg" alt="The Daload Broadsheet in light mode: cream newsprint, burgundy serif headlines, a masthead, column rules and a black-and-white portrait." width="100%"></td>
    <td width="50%"><img src="images/broadsheet-dark.jpg" alt="The Daload Broadsheet in dark mode: a night-edition newspaper layout with light serif type on a dark field." width="100%"></td>
  </tr>
  <tr>
    <td><sub>The Daload Broadsheet — light</sub></td>
    <td><sub>The Daload Broadsheet — dark</sub></td>
  </tr>
</table>

#### D. Daload OS — archived direction

A retro desktop portfolio framed as an operating system: pixel and Silkscreen type, window chrome, a grid-paper background and light/dark themes.

<table>
  <tr>
    <td width="50%"><img src="images/os-light.jpg" alt="Daload OS in light mode: a retro desktop interface with pixel type, window chrome, a grid-paper background and colourful sidebar icons." width="100%"></td>
    <td width="50%"><img src="images/os-dark.jpg" alt="Daload OS in dark mode: the same retro desktop interface rendered in a dark night theme." width="100%"></td>
  </tr>
  <tr>
    <td><sub>Daload OS — light</sub></td>
    <td><sub>Daload OS — dark</sub></td>
  </tr>
</table>

### Shipped — Lumen / Slate

Lumen / Refraction was selected and refined for production as **Lumen / Slate**. It keeps the glass surfaces, Space Grotesk type, portrait ring, tilt cards and light-first dark mode from the concept, and swaps the aurora for a cool slate-blue palette.

<table>
  <tr>
    <td width="50%"><img src="images/final-home-light.jpg" alt="The shipped daload.eu homepage in light mode: glass navigation, large Space Grotesk headline and a circular portrait ring over a cool slate-blue background." width="100%"></td>
    <td width="50%"><img src="images/final-home-dark.jpg" alt="The shipped daload.eu homepage in dark mode: deep navy background, luminous light-blue headline and glowing portrait ring." width="100%"></td>
  </tr>
  <tr>
    <td><sub>Shipped — Home, light</sub></td>
    <td><sub>Shipped — Home, dark</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td width="33.33%"><img src="images/final-projects.jpg" alt="The shipped projects page: a large Projects heading above glass project cards." width="100%"></td>
    <td width="33.33%"><img src="images/final-about.jpg" alt="The shipped about page: a glass panel with biography copy and a framed portrait." width="100%"></td>
    <td width="33.33%"><img src="images/final-contact.jpg" alt="The shipped contact page: a glass contact form and contact details." width="100%"></td>
  </tr>
  <tr>
    <td><sub>Projects</sub></td>
    <td><sub>About</sub></td>
    <td><sub>Contact</sub></td>
  </tr>
</table>

<p>
  <img src="images/final-home-mobile.jpg" alt="The shipped homepage at mobile width: stacked headline, buttons and the portrait ring with a bottom navigation dock." width="280">
</p>
<p><sub>Shipped — Home, mobile</sub></p>

The live site is at [www.daload.eu](https://www.daload.eu).

---

## Where to get the skills

The full Daload Design Skills suite is sold separately on [Agensi](https://www.agensi.io/). The skill files, prompts and reference material are not included in this repository.

## License

The screenshots, guide text and comparison in this repository are © 2026 Daload and are shown for portfolio demonstration. See [LICENSE](LICENSE). The skills themselves are licensed separately under the Daload Design Commercial License.

## Credits

The Lumen direction was informed by the [Eva Sánchez Portfolio](https://www.awwwards.com/sites/eva-sanchez-portfolio-2024) (Awwwards listing and case study text only; the live site was not opened) plus non-web references to prisms, dichroic glass and light installations. Mechanisms were adapted into an original direction; no source assets, copy, fonts or layout were reproduced.
