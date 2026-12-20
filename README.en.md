# term-lift

English · [简体中文](README.md)

> Turn plain-language intent into **high-leverage anchor terms** and precise, executable AI prompts — while teaching you the vocabulary along the way.

---

## Why `term-lift`?

Most people do not struggle with writing *long* prompts. They struggle with **not knowing the one domain term that actually anchors an AI model's output space**.

Saying "make it look premium, cinematic, clean, and easier to maintain" forces the model to guess near an average. Replacing vague adjectives with 5–7 high-leverage terms (e.g., `Practical Lighting`, `Pure Functions`, `Dependency Injection`) constrains the result immediately.

`term-lift` is a lightweight Agent Skill (`SKILL.md` ≤ 100 lines, reference cards loaded on demand):
- **Never hijacks execution tasks**: triggers only on explicit meta-requests ("what's the professional term for this?", "upgrade this prompt", "domain glossary"), not when you ask to build a page, fix a bug, or translate text.
- **Anti-jargon & anti-slop guardrails**: applies a deletion test and distinguishes **user hard constraints** from **swappable defaults `[optional]`**.
- **Works beyond preset cards**: uses a 4-step general domain-lifting method so niche domains (e.g., home renovation inspection, legal review, bioinformatics) work with zero hardcoded cards.

---

## Before / After

### Example 1: Rainy Night Street Photo (Anti-Slop)

- **Before**: "Draw a cinematic rainy night street in Tokyo with strong atmosphere, don't make it look fake."
- **Problem**: Naive prompt enhancers pile on `Teal and Orange + Volumetric Mist + Wet Asphalt`, producing the most recognizable AI neon cliché.
- **Term Map**:

| Plain Intent | High-Leverage Term | What It Controls |
| --- | --- | --- |
| Cinematic, not staged | `Candid Documentary Street Photography` | Suppresses studio lighting and posed aesthetics |
| Real film texture | `35mm Film Grain` + `Halation` | Restores subtle highlight bloom and organic grain |
| Realistic wet reflections | `Specular Highlights on Wet Pavement` | Replaces vague "atmosphere" with optical behavior |
| Natural color | `Natural Mixed Practical Lighting` | Preserves real mixed light sources (signs, lamps) |
| Clean framing | `Shallow Depth of Field` `[optional]` | Separates subject from background clutter |

- **After**:
  > `Candid documentary street photography of a rainy Tokyo alley at night, shot on 35mm film. Natural mixed practical lighting from convenience store signs and streetlamps, subtle halation and natural film grain, specular highlights on wet pavement, unposed solitary pedestrian, shallow depth of field [optional], muted realistic color palette, no heavy teal-and-orange grading.`

### Example 2: Software Refactoring (No Empty Buzzwords)

- **Before**: "This code is messy. Refactor it cleanly so it's easy to change and test."
- **Problem**: Words like "clean", "best practices", or "high cohesion, low coupling" rarely give actionable constraints.
- **Term Map**:

| Plain Intent | High-Leverage Term | What It Controls |
| --- | --- | --- |
| Easy to test, no hidden side effects | `Pure Functions` | Isolates logic from I/O and global state |
| Easy to swap dependencies | `Dependency Injection` | Passes interfaces/instances explicitly |
| Flat, readable control flow | `Guard Clauses` | Returns early on edge cases to reduce nesting |
| Preserve existing behavior | `Characterization Tests` | Locks current input/output contracts before editing |
| Clear module boundaries | `Separation of Concerns` `[optional]` | Splits responsibilities cleanly |

- **After**:
  > "Refactor this module without changing external behavior: first add **Characterization Tests** covering core paths; extract core logic into **Pure Functions** and pass external I/O via **Dependency Injection**; flatten nested branches with **Guard Clauses**; apply **Separation of Concerns** `[optional: keep in one file if the module is very small]`."

---

## Four Low-Friction Modes

| Mode | When It Runs | Output |
| --- | --- | --- |
| **Mode A: Direct Lift (Default)** | Domain and goal are inferable | **Zero questions**: term map + upgraded prompt + 1–2 swappable variants |
| **Quick Micro-Answer** | Single word or short phrase lookup | 2–3 concise terms + one-line rewrite |
| **Mode B: Clarify (Strictly Capped)** | True cross-domain ambiguity or incompatible target tool | Max **1 round, ≤ 2 multiple-choice questions**, then straight to Mode A |
| **Mode C: Term Glossary** | "What terms do pros use here?" / "Difference between A and B?" | Compact mini-table grouped by control dimension |

---

## Four Anti-Jargon & Anti-Slop Rules

1. **Deletion test**: keep a term only if removing it would noticeably drift the AI's output.
2. **Buzzword blacklist**: drop zero-information fillers (e.g., "synergy", "epic", "masterpiece", "best practices", "elegant", "high cohesion/low coupling").
3. **Hard intent vs. `[optional]` defaults**: never silently lock in an industry, palette, or stack the user did not specify; mark defaults explicitly as swappable.
4. **Target-tool language & anti-slop**: use English anchors by default for image/video generators, and pair native language with English terms in parentheses for collaboration/code; actively avoid overfitted clichés and conflicting modifiers.

---

## Installation

Clone the repository into your Agent's skills directory:

### Antigravity (Global)

```bash
git clone https://github.com/liubendou/term-lift.git ~/.gemini/config/skills/term-lift
```

> For project-scoped use, clone into `.agents/skills/term-lift` inside your repository.

### Claude Code

```bash
git clone https://github.com/liubendou/term-lift.git ~/.claude/skills/term-lift
```

### Generic

```bash
git clone https://github.com/liubendou/term-lift.git
# Copy or symlink term-lift/ into your agent's skills directory
```

---

## Repository Structure & Reference Cards

```text
term-lift/
├── SKILL.md                  # Core skill definition (≤100 lines, progressive disclosure)
├── references/               # On-demand domain cards (≤80 lines each, max 1 loaded per turn)
│   ├── ui-frontend.md        # UI / frontend visual design & interaction
│   ├── visual-media.md       # AI image / photography / video (with anti-slop notes)
│   ├── software-arch.md      # Software engineering / architecture / refactoring / debugging
│   └── data-research.md      # Data analysis / experiment design / statistics & visualization
├── evals/
│   └── test-cases.md         # 5 evaluation cases (including non-trigger negative cases)
├── CONTRIBUTING.md           # Guide for adding new domain reference cards
├── README.md
├── README.en.md
└── LICENSE
```

**Zero-hardcode generalization**: when a request falls outside the 4 reference cards, `term-lift` skips loading any card and applies the 4-step method directly from `SKILL.md`: `identify domain → decompose orthogonal control dimensions → select terms passing the deletion test → assemble prompt + term map`.

---

## Evaluation

Evaluation cases live in [evals/test-cases.md](evals/test-cases.md), covering 4 positive scenarios (UI landing page, anti-slop rainy night photo, software refactoring, and a zero-card niche domain test) plus negative non-trigger cases (direct coding, debugging, and translation).

## Contributing

Contributions for new domain cards and better anti-slop guidance are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT License](LICENSE)
