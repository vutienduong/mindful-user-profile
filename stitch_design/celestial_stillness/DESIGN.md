# Design System Document: Celestial Mindfulness

## 1. Overview & Creative North Star

### The Creative North Star: "The Celestial Observer"
This design system rejects the "utility-first" clutter of traditional meditation apps in favor of an editorial, immersive experience. We are not building a dashboard; we are curating a digital planetarium. The visual language centers on **Atmospheric Depth**, utilizing layered surfaces and vast negative space to simulate the infinite expanse of a night sky.

**Breaking the Template:**
To move beyond the "standard app" look, we employ **Intentional Asymmetry**. Major headlines should not always center-align; they should float like constellations. Overlapping elements—such as a typography block partially obscuring a glass-morphic card—create a sense of physical space and premium craftsmanship.

---

## 2. Colors

The palette is rooted in the transition from dusk to deep space, using high-chroma purples to accent a foundation of near-black indigos.

### The "No-Line" Rule
**Standard 1px borders are strictly prohibited.** Separation of concerns must be achieved through tonal shifts. For example, a `surface-container-low` section should sit against a `surface` background to create a soft, organic boundary. If you feel the need for a line, use a gap of whitespace instead.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers. We use the Material surface tiers to define "altitude":
*   **Base Layer (`surface` / `#111417`):** The infinite void. Used for the primary background.
*   **The Mid-Ground (`surface-container-low` to `high`):** For content blocks and sections.
*   **The Foreground (`surface-bright`):** Reserved for interactive elements that need to "pop" toward the user.

### The "Glass & Gradient" Rule
To evoke a premium feel, floating elements (like music players or navigation bars) must use **Glassmorphism**. Apply `surface-container-highest` at 60% opacity with a `24px` backdrop blur. This allows the celestial background colors to bleed through, ensuring the UI feels integrated into the environment.

### Signature Textures
Main CTAs and Hero headers should utilize a subtle linear gradient: 
*   **Start:** `primary` (`#bac3ff`) 
*   **End:** `primary-container` (`#072189`) at a 135-degree angle. 
This adds a "shimmer" effect reminiscent of starlight.

---

## 3. Typography

The typography is our primary editorial tool. By using **Noto Serif** for almost all roles, we evoke the feeling of a high-end wellness magazine.

*   **Display (Lg/Md/Sm):** Set with `-0.02em` tracking. Use these for atmospheric quotes or session titles. They should feel heavy and authoritative.
*   **Headline & Title:** Use these to guide the user through the "story" of the interface. 
*   **Body (Lg/Md/Sm):** Ensure generous line height (1.6x) to maintain a sense of "tranquil breathing room."
*   **Labels (Manrope):** We break the serif rule for functional labels. **Manrope** is used at `label-md` and `label-sm` for technical data (e.g., "15 MINS" or "SLEEP") to provide a modern, legible contrast to the editorial serif.

---

## 4. Elevation & Depth

### The Layering Principle
Depth is achieved by "stacking" the surface-container tiers. 
*   **Example:** A `surface-container-lowest` card placed on a `surface-container-low` section creates a recessed, "carved-in" look, suggesting a place for the user to "rest" their eyes.

### Ambient Shadows
Shadows must never be black. Use a tinted shadow:
*   **Color:** `#00105c` (on-primary-fixed) at 8% opacity.
*   **Blur:** `32px` to `64px` for a soft, atmospheric glow rather than a harsh drop shadow.

### The "Ghost Border" Fallback
If a boundary is required for accessibility, use the `outline-variant` token (`#454652`) at **15% opacity**. It should be felt, not seen.

---

## 5. Components

### Buttons
*   **Primary:** A gradient fill (`primary` to `primary-container`). Roundedness: `full`. No shadow, but a subtle `primary` outer glow on hover.
*   **Secondary:** `surface-container-high` background with `on-surface` text.
*   **Tertiary:** Transparent background with `primary` text. No border.

### Cards & Lists (The "No-Divider" Policy)
Cards should not have borders. Use the `md` (`0.75rem`) or `lg` (`1rem`) roundedness scale. For lists, **forbid divider lines.** Separate items using `12px` of vertical whitespace and a slight background color shift on the active item.

### The "Breath" Component (App Specific)
An animated, pulsing ring using `tertiary` (`#debbe4`) with a `40px` blur. This component guides the user's breathing rhythm and should be the focal point of meditation screens.

### Inputs
Text fields should use `surface-container-highest` with a `none` border. The "active" state is signaled by the label moving into a `title-sm` position and the background shifting to `surface-bright`.

---

## 6. Do's and Don'ts

### Do
*   **Do** use asymmetrical margins (e.g., 24px left, 40px right) for header text to create a bespoke, editorial layout.
*   **Do** use `tertiary` accents sparingly to highlight "Deep Mindfulness" moments.
*   **Do** embrace negative space. If a screen feels empty, it is likely working.

### Don't
*   **Don't** use pure white (#FFFFFF) for text; use `on-surface` (#e1e2e7) to reduce eye strain in low-light environments.
*   **Don't** use standard Material icons in boxes. Use thin-stroke, open-path icons to match the lightness of Noto Serif.
*   **Don't** use high-speed animations. All transitions should have a duration of at least `400ms` with a `cubic-bezier(0.4, 0, 0.2, 1)` easing to mimic natural movement.