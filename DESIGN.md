# Design System Specification: The Grand Proscenium

## 1. Overview & Creative North Star: "The Velvet Curated"
This design system moves away from the sterile, modular "SaaS" look and embraces the dramatic, tactile nature of a bohemian theatrical studio. Our North Star is **The Velvet Curated**: an experience that feels like walking through a dimly lit, high-end theater where every element is intentionally placed. 

We break the "template" look by rejecting rigid symmetry. We utilize **intentional overlapping**, where imagery bleeds into parchment-toned typography, and deep burgundy surfaces act as a stage for antique gold accents. The experience is not about efficiency alone; it is about *atmosphere*.

## 2. Colors & Tonal Depth
The palette is rooted in a high-contrast, moody aesthetic. We use a deep "Midnight" foundation (`surface`) with "Cream Parchment" (`on-surface`) for legibility, punctuated by "Deep Burgundy" (`primary`) and "Antique Gold" (`secondary`).

### The "No-Line" Rule
**Standard 1px borders are strictly prohibited.** Separation of concerns must be achieved through background shifts. For example, a "Call to Action" section should use `surface-container-low` (#1c1b1b) to sit quietly behind a `surface-container` (#201f1f) card. We define space through weight and value, not outlines.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers.
- **Base Level:** `surface` (#131313) for the main stage.
- **Receded Elements:** `surface-container-lowest` (#0e0e0e) for immersive backgrounds.
- **Elevated Content:** `surface-container-high` (#2a2a2a) for interactive elements.
- **Glass & Gradient Rule:** For floating headers or navigational overlays, use `surface` at 80% opacity with a `20px` backdrop-blur. This creates a "frosted lens" effect that feels premium and integrated.

### Signature Textures
Avoid flat primary blocks. For main CTAs and Hero sections, apply a subtle linear gradient from `primary` (#ffb3b5) at 10% opacity to `primary_container` (#800020) at 100%. This mimics the way light hits velvet.

## 3. Typography: The Script & The Stage
Our type scale balances the romanticism of the theater with the clarity of modern performance.

*   **The Script (Display & Headlines):** Using **Newsreader**. This serif is our "voice." Headlines should use `display-lg` (3.5rem) with tight letter-spacing (-0.02em) to create a bold, editorial impact.
*   **The Stage Directions (Body & Labels):** Using **Manrope**. A clean, geometric sans-serif that ensures accessibility. Use `body-lg` (1rem) for standard reading. 
*   **Hierarchy Note:** To achieve a "bohemian" feel, occasionally break the grid by indenting `headline-md` by `spacing.12` while keeping the body text aligned to the standard margin.

## 4. Elevation & Depth: The Layering Principle
We reject traditional "Material" drop shadows. We create depth through **Tonal Layering**.

*   **The Layering Principle:** Place a `surface-container-highest` card (#353534) on top of a `surface` background. The difference in hex value provides enough "lift" to be felt without being seen as a "box."
*   **Ambient Shadows:** If a card must float (e.g., a modal), use a shadow color tinted with `#8e0f28` (on_primary_fixed_variant) at 5% opacity, with a blur of `40px`. It should look like a soft glow, not a shadow.
*   **The "Ghost Border" Fallback:** If accessibility requires a stroke, use `outline_variant` (#584141) at 15% opacity. It should be a suggestion of a line, a whisper of a boundary.

## 5. Components: The Ensemble Cast

### Buttons (The Leading Role)
*   **Primary:** Background `primary_container` (#800020), Text `on_primary` (#680018). Shape: `md` (0.375rem). Use a subtle antique gold `secondary` border at 20% opacity for a "gilded" feel.
*   **Secondary:** Background `transparent`, Border `outline` (#a78a8a) at 30%.
*   **Interaction:** On hover, buttons should expand slightly (scale 1.02) rather than just changing color, mimicking a performer stepping forward.

### Cards & Lists (The Narrative)
*   **Forbid Divider Lines:** Separate list items using `spacing.4` (1.4rem) of vertical whitespace.
*   **Imagery:** All imagery within cards should have a subtle `0.5rem` (`lg`) corner radius and a `10%` burgundy color overlay to unify disparate photography into the brand's moody aesthetic.

### Input Fields (The Prompt)
*   **Style:** Minimalist. Use `surface_container_low` as the background. No bottom border; instead, use a high-contrast `on_surface_variant` (#e0bfbf) for the label to guide the eye.

### Additional Component: The "Spotlight" Chip
*   **Selection Chips:** Use `secondary_container` (#675900) with `on_secondary_container` (#e5d173) text. These act as "Spotlights" to highlight categories or tags, popping against the dark burgundy/black background.

## 6. Do's and Don'ts

### Do:
*   **Embrace Asymmetry:** Let text overlap the edge of an image by `spacing.10`.
*   **Use High-Contrast Type:** Pair a very large `display-lg` title with a very small `label-sm` metadata tag.
*   **Atmospheric Space:** Use `spacing.24` (8.5rem) between major sections to let the design breathe like a quiet theater before the curtain rises.

### Don't:
*   **Don't use pure white (#FFFFFF).** It kills the "parchment" vibe. Always use `on_surface` (#e5e2e1).
*   **Don't use standard icons.** Use thin-stroke, custom-styled icons that feel hand-drawn or etched.
*   **Don't use sharp corners.** While we avoid "bubbly" looks, use the `DEFAULT` (0.25rem) or `md` (0.375rem) radius to soften the theatrical "edge."