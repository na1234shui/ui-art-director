# Style Decision Model

Use this model before selecting or creating a UI style. The goal is not to pick a fashionable look. The goal is to choose a visual system that makes the product feel beautiful, premium, coherent, and appropriate for the user's task.

## 1. Classify The Product Task

Identify the primary task:

| Task type | User behavior | Better style direction |
| --- | --- | --- |
| Operational work | Repeated actions, filtering, editing, approving, processing | Professional SaaS, enterprise console, native app, restrained tool UI |
| Monitoring | Scanning status, identifying exceptions, comparing metrics | Data dashboard, dark monitoring, mission control, high-contrast system UI |
| Creation | Writing, designing, coding, generating, configuring | Creative workspace, AI workbench, canvas-first, developer tool, focused editor |
| Decision making | Comparing options, approving risk, purchasing, diagnosing | Trustworthy, calm, clear, evidence-forward, low-noise |
| Content browsing | Reading, exploring, collecting, following feeds | Editorial, magazine, feed, gallery, card stream |
| Brand perception | Understanding a product, person, venue, object, or offer | Minimal premium, editorial landing, luxury, high-end brand, immersive visual |
| Emotional support | Reflection, coaching, wellness, therapy, companionship | Healing, soft lifestyle, low-stimulus, warm, human |
| Play and entertainment | Gaming, music, fan, youth culture, events | Expressive, neon, gamified, retro, 3D, high-energy |

## 2. Judge Information Density

Information density controls how expressive the visual style can be.

- **High density**: tables, filters, dashboards, queues, admin tools. Use restrained style, strong grid, clear hierarchy, low decoration.
- **Medium density**: AI tools, editors, commerce, learning, project workspaces. Use a controlled style with selected expressive moments.
- **Low density**: landing pages, portfolios, brand pages, feature showcases. Use stronger visual identity, large imagery, editorial composition, 3D, or motion when appropriate.

If density is high, avoid heavy glassmorphism, large decorative 3D, magazine layouts, or saturated gradients unless they are limited to small accents.

## 3. Judge Decision Pressure And Risk

The higher the risk, the calmer the UI should be.

High-risk examples:

- Financial actions
- Medical or mental health decisions
- Legal or compliance review
- Enterprise permissions
- Security operations
- Irreversible destructive actions

For high-risk tasks:

- Use clear hierarchy, stable components, predictable layouts, explicit states, and accessible contrast.
- Avoid playful, overly atmospheric, ambiguous, or trend-heavy styling.
- Use color semantically; do not let brand effects compete with warning, success, or error states.

## 4. Identify Emotional Goal

Choose the emotional target the interface should create:

| Emotional goal | Visual implications |
| --- | --- |
| Trust | Calm colors, strong readability, restrained decoration, evidence-forward layout |
| Efficiency | Dense but organized layout, clear controls, low ornament, fast scanning |
| Safety | Soft contrast, warm neutrals, generous spacing, non-threatening shapes |
| Premium | Precise typography, intentional white space, limited palette, strong imagery or material quality |
| Excitement | High contrast, motion, glow, gradients, expressive type, but with strict hierarchy |
| Creativity | Canvas space, flexible panels, tactile controls, visible outputs, tasteful expressive details |
| Technical power | Dark or neutral base, structured panels, data density, command surfaces, subtle depth |

## 5. Account For Brand Role

Ask what role the product should play:

- Expert: precise, clear, evidence-based
- Companion: warm, soft, supportive
- Studio: expressive, creative, flexible
- Command center: dense, powerful, controlled
- Luxury object: minimal, slow, tactile, image-led
- Youth culture: bold, playful, high-energy
- Institution: sober, trustworthy, durable

The same product category may require different styles depending on brand role. An AI coding tool, AI therapist, AI design tool, and AI search product should not share one generic "AI style."

## 6. Choose Or Compose A Style

Use this decision:

1. Pick the safest base style for the task.
2. Add one expressive modifier if it supports the brand or emotional goal.
3. Define constraints that prevent the modifier from overwhelming usability.

Examples:

- CRM dashboard: enterprise SaaS base, maybe light premium minimal modifier.
- AI coding tool: developer tool base, dark technical modifier.
- Therapy journal: healing lifestyle base, soft editorial modifier.
- High-end finance app: trustworthy finance base, luxury minimal modifier.
- Music event site: editorial landing base, neon energy modifier.
- Design portfolio: premium minimal base, 3D or editorial modifier.

## 7. Reject Bad Fits

Reject a style when:

- It reduces readability for the core task.
- It makes a serious product feel unserious.
- It adds visual drama without improving comprehension, emotion, or brand.
- It conflicts with existing project style.
- It needs assets or motion quality the project cannot support.
- It creates one-off components that break the design system.

## 8. Final Style Strategy Format

Use this format before UI generation:

```text
Style strategy:
- Base style:
- Expressive modifier:
- Why it fits the task:
- Information density:
- Decision pressure:
- Emotional goal:
- Premium-quality source:
- Constraints:
- Forbidden treatments:
```
