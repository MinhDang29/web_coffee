# Design System Document: The Sensory Roast

## 1. Overview & Creative North Star
**Creative North Star: "The Tactile Editorial"**

This design system rejects the "templated" look of modern web design in favor of a high-end, editorial experience that mirrors the sensory indulgence of a premium coffee shop. It is designed to feel like a boutique lifestyle magazine—intentional, quiet, and deeply atmospheric.

We achieve this by moving away from rigid grids and clinical borders. Instead, we embrace **intentional asymmetry**, where high-quality photography "bleeds" off the edges, and typography scales are used with dramatic contrast. Elements should feel like they are resting on fine stationery or viewed through a soft, morning mist. By layering warm tones and utilizing "breathable" white space, we invite the user to linger, just as they would over a perfectly poured latte.

---

## 2. Colors & Surface Philosophy

The palette is a sophisticated blend of caffeine-inspired tones and organic vitality. We do not use "pure" blacks or grays; every color is infused with a warm undertone to maintain the "cozy" brand promise.

### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders for sectioning or containment. Boundaries must be defined solely through background color shifts or tonal transitions.
- **Example:** A `surface-container-low` (#f8f3f0) section sitting on a `background` (#fdf8f5) provides all the separation required.

### Surface Hierarchy & Nesting
Treat the UI as a physical stack of premium papers. 
- **The Base:** Use `surface` (#fdf8f5) for the primary canvas.
- **The Inset:** Use `surface-container-low` or `surface-container` for subtle structural shifts.
- **The Focal Point:** Use `surface-container-lowest` (#ffffff) for high-impact cards or containers to create a "lifted" appearance without heavy shadows.

### The "Glass & Gradient" Rule
To add "soul" to the digital interface:
- **Glassmorphism:** For floating navigation or modals, use `surface` at 80% opacity with a `backdrop-blur` (12px-20px). This allows the warm latte and forest green accents to bleed through, softening the UI.
- **Signature Textures:** For Hero sections or primary CTAs, apply a subtle linear gradient from `primary` (#25160e) to `primary-container` (#3c2a21). This mimics the rich, oily sheen of fresh espresso beans.

---

## 3. Typography: The Editorial Voice

The typographic system relies on a high-contrast pairing: a timeless serif for personality and a functional sans-serif for modern utility.

*   **Headings (Noto Serif):** These are the "narrative" voice. Use `display-lg` (3.5rem) for hero statements with tight letter-spacing (-0.02em) to create an authoritative, premium feel. 
*   **Body (Manrope):** This is the "informative" voice. Manrope provides a clean, geometric counterpoint to the serif, ensuring that menu items and descriptions remain legible at all sizes.
*   **Hierarchy as Identity:** Always lead with the Serif. Even small labels (`label-md`) should occasionally use the Serif font in All Caps with wide tracking (+0.1em) when used for "Premium Selection" or "Reserve" tags.

---

## 4. Elevation & Depth

We move beyond Material shadows toward **Tonal Layering**.

*   **The Layering Principle:** Depth is achieved by "stacking" the surface-container tiers. Placing a `#ffffff` card on a `#f2edea` background creates a soft, natural lift that feels organic rather than digital.
*   **Ambient Shadows:** For floating elements (e.g., a "Order Now" FAB), use a large blur (24px+) and low opacity (6%) shadow. The shadow color must be a tinted brown (using a transparent version of `primary`), never a neutral gray.
*   **The "Ghost Border" Fallback:** If a border is required for accessibility, use the `outline-variant` (#d3c3bd) at **15% opacity**. This creates a suggestion of a container without breaking the editorial flow.
*   **Roundedness:** All corners must follow the `md` (0.75rem) or `lg` (1.0rem) tokens. This "squircle" feel mimics the soft edges of ceramic mugs and organic coffee beans.

---

## 5. Components

### Buttons & Interaction
*   **Primary Button:** Uses the Espresso `primary` (#25160e) background with `on-primary` (#ffffff) text. Use `rounded-full` (9999px) for a modern, friendly feel.
*   **Secondary Button:** A "Ghost" style. No background, no border. Only `primary` text with a `primary-fixed` (#fbdcce) background appearing on hover.
*   **Input Fields:** Use `surface-container-high` (#ece7e4) with no border. On focus, transition the background color slightly or add the subtle "Ghost Border."

### Cards & Lists
*   **The "No-Divider" Rule:** Forbid 1px divider lines in menus. Use vertical white space (Spacing `8` or `10`) to separate items.
*   **Menu Cards:** Use a `surface-container-lowest` background with an asymmetrical image placement. The image should overlap the edge of the card slightly using a negative margin to break the "box" feel.

### Specialized Components
*   **The "Flavor Profile" Chip:** Use `tertiary-fixed` (#cdebc1) with `on-tertiary-fixed` (#082007) for notes like "Fruity," "Earthy," or "Organic." These provide the "touch of forest green" freshness.
*   **The "Brew Progress" Stepper:** A minimal horizontal line using `outline-variant` with a moving dot in `tertiary` to signify the stages of a bean-to-cup journey.

---

## 6. Do's and Don'ts

### Do
*   **Do** use high-quality, "lifestyle" photography with warm color grading.
*   **Do** use "Breathing Room." If you think a section needs more space, double the padding using the Spacing Scale (e.g., move from `12` to `24`).
*   **Do** lean into the forest green (`tertiary` tokens) as an accent for sustainability-related content or fresh food items.

### Don't
*   **Don't** use 100% black (#000000). It kills the "cozy" atmosphere. Use `primary` or `on-surface`.
*   **Don't** use sharp corners. Everything should feel soft and approachable.
*   **Don't** use standard "drop shadows." If an element doesn't feel distinct enough, use a background color shift instead of a shadow.
*   **Don't** clutter the screen. If a page feels busy, move secondary information into a "Reveal on Scroll" or a nested layer.

---

## 7. Spacing & Rhythm

Use the spacing scale to create a rhythmic "pulse." 
- **Sections:** Use `20` (7rem) or `24` (8.5rem) for vertical padding between major story blocks.
- **Content Groups:** Use `6` (2rem) for spacing between headings and body text.
- **Asymmetry:** Occasionally offset images by a value of `10` or `12` from the grid to create that high-end, editorial look.