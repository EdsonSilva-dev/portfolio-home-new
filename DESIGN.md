# Design System Strategy: The Architectural Narrative

## 1. Overview & Creative North Star: "The Digital Curator"
This design system rejects the "template" aesthetic of generic portfolios. Instead, it adopts the persona of **The Digital Curator**. The goal is to present technical proficiency through the lens of a high-end editorial gallery. 

We achieve this by breaking the rigid, boxy constraints of traditional web grids. Instead of a flat surface, we treat the browser as a multi-layered viewport. By utilizing intentional asymmetry—such as overlapping a `display-lg` heading across two different surface tiers—and aggressive use of white space, we create a sense of "technical luxury." This system communicates that the developer doesn't just write code; they architect experiences with precision and intent.

---

## 2. Color & Atmospheric Depth
Our palette is rooted in a "Deep Charcoal" ecosystem, using `surface` (#131313) as our void. We do not use pure blacks; we use tonal depth to guide the eye.

### The "No-Line" Rule
**Explicit Instruction:** You are prohibited from using 1px solid borders to define sections. Traditional dividers are a sign of a "standard" UI. Boundaries must be defined solely through:
- **Background Color Shifts:** Use a `surface-container-low` (#1C1B1B) section sitting on a `surface` background to denote a change in context.
- **Tonal Transitions:** Use soft gradients between `surface-container` tiers to flow from one content block to another.

### Surface Hierarchy & Nesting
Think of the UI as stacked sheets of frosted glass. 
- **Base Layer:** `surface` (#131313)
- **Primary Content Area:** `surface-container` (#201F1F)
- **Elevated Interactivity (Cards/Modals):** `surface-container-high` (#2A2A2A)
- **Deepest Inset (Code Blocks/Search):** `surface-container-lowest` (#0E0E0E)

### The Glass & Gradient Rule
To achieve the "Innovative" feel, use Glassmorphism for floating navigation bars or hovering "Quick View" cards. Use `surface-variant` (#353534) at 60% opacity with a `backdrop-blur` of 12px. 
**Signature Textures:** For main CTAs, apply a linear gradient from `primary` (#C3F5FF) to `primary-container` (#00E5FF) at a 135-degree angle. This adds a "lithographic" soul to the interface that flat colors cannot replicate.

---

## 3. Typography: Editorial Authority
We pair the technical precision of **Inter** with the bold, geometric character of **Space Grotesk**.

*   **Display Scale (`display-lg` to `display-sm`):** Set in Space Grotesk. These are your "Hero" moments. Use tight letter-spacing (-0.02em) to create a high-impact, architectural look.
*   **Headline & Title Scale:** Also Space Grotesk. Use these for project titles. They should feel authoritative and structural.
*   **Body Scale (`body-lg` to `body-sm`):** Set in Inter. Use a generous line-height (1.6) for `body-lg` to ensure the "Professional" and "Trustworthy" feel. 
*   **Label Scale:** Set in Inter (Medium weight). Use for metadata like "Tech Stack" or "Date Published."

**The Hierarchy Logic:** Display type is for *Emotion*; Body type is for *Information*. Never let them compete. If a headline is large, ensure the surrounding white space is at least 3x the font size.

---

## 4. Elevation & Depth: Tonal Layering
Traditional shadows are often too heavy. In this system, depth is "ambient."

*   **The Layering Principle:** Instead of a shadow, place a `surface-container-high` card on a `surface-container-low` background. The subtle 2% shift in hex value creates a "natural lift" that feels premium.
*   **Ambient Shadows:** If an element must "float" (e.g., a floating action button), use an extra-diffused shadow: `box-shadow: 0 20px 40px rgba(0, 218, 243, 0.08)`. Note the tint: the shadow uses a low-opacity version of the `primary` color, not black.
*   **The "Ghost Border" Fallback:** If accessibility requires a container edge, use `outline-variant` (#3B494C) at **15% opacity**. It should be felt, not seen.

---

## 5. Signature Components

### Buttons
*   **Primary:** Gradient (Primary to Primary-Container), `roundness-md` (0.375rem). No border. Label in `on-primary-fixed` (#001F24).
*   **Secondary:** Ghost style. No background, `outline` (#849396) at 30% opacity. On hover, transition to `surface-container-highest`.
*   **Tertiary:** Text only in `primary`. Use for low-emphasis actions like "Read More."

### Cards (Project Showcases)
*   **Rules:** Forbid divider lines. Use `spacing-6` (2rem) as internal padding. 
*   **Interaction:** On hover, a card should transition from `surface-container` to `surface-container-high` and scale by 1.02x.

### Technical Chips (Tags)
*   Used for languages (e.g., "TypeScript"). 
*   Style: `surface-container-highest` background, `label-md` type. Use `roundness-full` for a pill shape to contrast against the sharp grid.

### Navigation (The Glass Rail)
*   A fixed top-bar using Glassmorphism. `surface-variant` at 40% opacity, `backdrop-filter: blur(20px)`. This keeps the "Technical Proficiency" visible even as the user scrolls.

---

## 6. Do’s and Don’ts

### Do:
*   **Embrace Asymmetry:** Align your `display-lg` text to the left, but place your `body-lg` description in a column shifted to the right. 
*   **Use Massive Scale:** Don’t be afraid to make a project year (e.g., "2024") huge (200px+) and low-contrast (`surface-container-highest`) behind your content.
*   **Prioritize Breathing Room:** If in doubt, add more `spacing-16` or `spacing-20`. White space is a signal of quality.

### Don’t:
*   **Don't use 100% Opaque Borders:** It breaks the "curated" feel and makes the site look like a bootstrap admin panel.
*   **Don't Over-Animate:** Use simple "Fade-In + Slide-Up" transitions. Avoid "bouncy" or "playful" easing; use `cubic-bezier(0.2, 0, 0, 1)` for a sophisticated, dampened motion.
*   **Don't Use Pure White for Body Text:** Use `on-surface-variant` (#BAC9CC) for body text to reduce eye strain against the dark background, reserving `crisp white` (`on-background`) for headings only.