# UI Art Director

`ui-art-director` is a Codex Skill that makes AI behave like a senior UI art director instead of a random UI generator.

It helps Codex choose the right visual style for each product task, establish a project-level style system, and produce UI that is beautiful, premium, coherent, usable, and consistent across screens.

## What Problem This Solves

AI-generated UI often has five problems:

1. It is visually unstable: one output looks decent, the next looks cheap or unfinished.
2. It chooses styles poorly: a CRM becomes neon, a therapy app becomes corporate, a finance flow becomes decorative.
3. It lacks project consistency: each page uses a different visual language.
4. It treats style words as magic: "minimal", "glassmorphism", or "magazine style" become surface-level decoration.
5. It has no aesthetic quality gate: the AI does not reliably judge whether the result looks senior, premium, or shippable.

This Skill turns UI generation into a design governance workflow:

```text
Inspect project context
-> understand the user task
-> choose or create the right style strategy
-> establish a Project Style Profile
-> design or code the UI
-> self-review for premium quality and consistency
```

## Core Philosophy

The Skill does not force every project into one visual style.

Instead, it enforces one professional process:

- Different tasks may need different UI styles.
- The same project must use one coherent style system.
- A style is only good when it supports the product task.
- Beauty and premium quality must be visible in composition, color, typography, spacing, hierarchy, surface treatment, and component craft.
- Trend effects such as glass, neon, gradients, 3D, or bento grids are tools, not goals.

The highest priority is:

```text
task fit > project consistency > refined beauty > style expression
```

## When To Use

Use this Skill when you want Codex to:

- Design a new UI screen
- Redesign an existing UI
- Improve AI-generated UI that looks like a demo
- Decide what visual style fits a product or task
- Create a consistent UI direction for a project
- Review UI aesthetics and identify why a screen looks cheap
- Turn rough product ideas into premium, shippable UI
- Keep multiple pages in one project visually unified
- Code frontend UI with stronger design quality

Example prompts:

```text
Use $ui-art-director to design a premium onboarding page for this AI writing tool.
```

```text
Use $ui-art-director to review this dashboard and tell me why it feels cheap.
```

```text
Use $ui-art-director before coding. First establish the Project Style Profile, then redesign the settings page.
```

```text
Use $ui-art-director to make this app feel like it was designed by a senior UI designer, while keeping the existing project style consistent.
```

## What The Skill Contains

```text
ui-art-director/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    ├── aesthetic-rubric.md
    ├── output-templates.md
    ├── style-decision-model.md
    └── style-library.md
```

### `SKILL.md`

The main instructions Codex loads when the Skill is triggered. It defines the non-negotiable quality standard, required workflow, response behavior, and absolute avoids.

### `references/style-decision-model.md`

A decision model for matching UI style to:

- Product task
- User behavior
- Information density
- Decision pressure
- Risk level
- Emotional goal
- Brand role

### `references/style-library.md`

A high-frequency style library. It includes common style directions such as:

- Professional SaaS tool
- Enterprise admin console
- Data dashboard / mission control
- Developer tool / technical console
- AI workbench
- Minimal premium / white space
- Editorial / magazine
- Luxury brand / boutique commerce
- Content community / feed
- Healing / wellness
- Financial trust
- Medical / health trust
- Dark technical
- Glassmorphism
- Neon gradient
- 3D spatial
- Bento grid
- Neo-brutalism
- Native mobile app
- Game / gamified interface
- Institutional / public service

The style library is not a fixed menu. Codex may combine styles or create a new style direction when the task requires it.

### `references/aesthetic-rubric.md`

A review rubric for judging whether the UI is actually beautiful, premium, coherent, and production-ready.

It checks:

- Task fit
- Project consistency
- Composition and layout
- Visual hierarchy
- Color maturity
- Typography quality
- Spacing and density
- Surface, depth, and material
- Component craft
- Product realism

### `references/output-templates.md`

Reusable templates for:

- Project Style Profile
- Style Strategy
- UI Design Direction
- AI-generated UI Review
- Implementation Handoff

## Installation

Copy or clone this folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R ui-art-director ~/.codex/skills/
```

Then start a new Codex session or reload skills if your environment supports it.

## Recommended GitHub Setup

If you want to publish it as a GitHub repository:

```bash
cd ui-art-director
git init
git add .
git commit -m "Add UI Art Director skill"
```

Then create a GitHub repository and push:

```bash
git remote add origin git@github.com:<your-name>/ui-art-director.git
git branch -M main
git push -u origin main
```

## Usage Pattern

For a new project, ask Codex to establish the style profile first:

```text
Use $ui-art-director. This is a new AI product for product managers. First create the Project Style Profile, then design the first dashboard screen.
```

For an existing project, ask Codex to inspect the current UI before changing it:

```text
Use $ui-art-director. Inspect the current project style first, then redesign the billing page without breaking visual consistency.
```

For review:

```text
Use $ui-art-director to review this UI screenshot. Focus on why it does not feel premium and how to fix it.
```

## Expected Output

The Skill should make Codex produce output like:

```text
Style strategy
- Base style: Professional AI workbench
- Modifier: Minimal premium
- Why this fits: The user needs trust, control, and repeated task execution.
- Information density: Medium-high
- Decision pressure: Medium
- Emotional goal: Confidence and focus
- What makes it premium: Clear hierarchy, disciplined surfaces, restrained accent color, precise spacing
- What would make it cheap: Purple AI gradients, random glass panels, oversized hero text, decorative metrics
```

Then the UI work should follow that direction.

## Design Quality Rules

This Skill should push Codex to avoid:

- Generic AI-purple gradients
- Full-page glassmorphism
- Random glows
- Unnecessary 3D objects
- Decorative cards without product purpose
- Mixed radii and inconsistent shadows
- Low-contrast text
- Overly large marketing typography inside tools
- One-off components
- Every page using a different visual style

It should push Codex toward:

- Clear product reasoning
- Strong visual hierarchy
- Mature color systems
- Precise typography
- Consistent spacing
- Reusable components
- Complete states
- Responsive layouts
- Project-level visual coherence
- UI that feels designed, not prompted

## Relationship To Other UI Skills

This Skill is best used as the aesthetic and style-governance layer.

It can work alongside implementation-focused skills. For example:

- Use `ui-art-director` to decide the design direction and quality bar.
- Use a frontend or production UI skill to implement the interface in code.

## License

Choose a license before publishing to GitHub. MIT is a common default for public skill repositories.
