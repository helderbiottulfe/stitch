# Design System Document: Urban Botanical Luxury

This design system serves as the definitive visual and structural framework for a high-end, boutique cannabis experience. It rejects the stereotypical "stoner" aesthetic in favor of "Urban Professional"—a synthesis of architectural minimalism, editorial sophistication, and organic depth.

## 1. Creative North Star: "The Velvet Vault"
The North Star for this system is **The Velvet Vault**. The interface should feel like entering a private, dimly lit members' lounge. We move beyond the "flat web" by treating the UI as a series of physical, layered surfaces. We break the "template" look through:
*   **Intentional Asymmetry:** Using the spacing scale to create editorial layouts where content breathes.
*   **Tonal Depth:** Replacing borders with subtle shifts in charcoal values.
*   **High-Contrast Typography:** Pitting sharp, modern sans-serif labels against the romantic, commanding presence of serif headlines.

---

## 2. Color Palette & Surface Philosophy
The palette is rooted in deep earth tones and metallic accents, designed to feel expensive and hushed.

### The "No-Line" Rule
**Borders are prohibited for sectioning.** To separate a product gallery from a hero section, transition from `surface` (#131313) to `surface-container-low` (#1C1B1B). If a container needs to stand out, use a background shift, never a 1px solid line.

### Surface Hierarchy & Nesting
Treat the UI as stacked sheets of fine material.
*   **Base Layer:** `surface` (#131313)
*   **Secondary Content Areas:** `surface-container` (#201F1F)
*   **Elevated Components (Cards):** `surface-container-high` (#2A2A2A)
*   **Floating Elements (Modals/Popovers):** `surface-container-highest` (#353534)

### The "Glass & Gradient" Rule
To add "soul," use subtle linear gradients for primary actions. A button should not be flat; it should transition from `primary` (#B4CDB8) to `primary-container` (#1B3022) at a 135-degree angle. For floating navigation or overlays, apply **Glassmorphism**: use a semi-transparent `surface-variant` with a 12px backdrop-blur.

---

## 3. Typography: The Editorial Contrast
We use a dual-typeface system to balance authority with accessibility.

*   **Display & Headlines (Noto Serif):** These are the "voice" of the brand. Use `display-lg` (3.5rem) for hero statements with tight letter-spacing (-0.02em) to evoke luxury fashion mastheads.
*   **Body & Labels (Inter):** Clean, architectural, and highly legible. `body-md` (0.875rem) is our workhorse.
*   **Label-SM (0.6875rem):** Always in uppercase with +0.05em letter-spacing. Use this for category tags (e.g., "SATIVA", "INDOOR GROWN") to provide a technical, curated feel.

---

## 4. Elevation & Depth
In this system, light is the primary architect.

*   **Tonal Layering:** Achieve "lift" by placing a `surface-container-lowest` (#0E0E0E) element inside a `surface-container-high` (#2A2A2A) wrapper. This creates a "recessed" look that feels more premium than a drop shadow.
*   **Ambient Shadows:** Use only for high-priority floating elements.
    *   *Shadow Color:* #000000 at 8% opacity.
    *   *Blur:* 32px to 64px (Large and diffused).
*   **The "Ghost Border" Fallback:** If accessibility requires a stroke (e.g., input fields), use `outline-variant` (#434843) at **15% opacity**. It should be felt, not seen.

---

## 5. Signature Components

### The Sleek Navigation Bar
*   **Structure:** A floating container using `surface-container-low` at 80% opacity with `backdrop-blur: 12px`.
*   **Radius:** `full` (9999px) for a "pill" look, or `none` for a full-bleed top bar.
*   **Interaction:** Nav links use `label-md`. The active state is indicated by a subtle `secondary` (#E9C349) dot below the text, not an underline.

### Product Cards
*   **Constraint:** **No dividers.** Separate the image from the product title using `spacing-4` (1.4rem).
*   **Background:** `surface-container-high` (#2A2A2A).
*   **Radius:** `xl` (0.75rem).
*   **Accents:** Use a small `secondary` (#E9C349) "Gold" tag for THC percentages or premium badges.

### CTA Buttons (Primary)
*   **Typography:** `title-sm` (Inter, Bold).
*   **Style:** Background `secondary` (#E9C349) with `on-secondary` (#3C2F00) text.
*   **Signature Touch:** A 1px "Ghost Border" using `secondary-fixed` at 20% opacity to create a subtle outer glow effect.

### Selection Chips
*   **Default:** `surface-container-highest` background.
*   **Selected:** `primary` background with `on-primary` text.
*   **Radius:** `sm` (0.125rem) to maintain the "Urban Professional" sharp-edge aesthetic.

---

## 6. Do’s and Don’ts

### Do
*   **Do** use asymmetrical margins. If a headline is left-aligned, try right-aligning the body text in the next section to create visual tension.
*   **Do** use `primary-container` (#1B3022) for large background sections to lean into the "Forest Green" brand identity without over-saturating the screen.
*   **Do** utilize the `spacing-16` (5.5rem) and `spacing-20` (7rem) tokens for section padding to ensure the "Luxury" feel of breathing room.

### Don't
*   **Don’t** use pure white (#FFFFFF). All "white" text should use `on-surface` (#E5E2E1) or `on-surface-variant` (#C3C8C1) to prevent eye strain in a dark environment.
*   **Don’t** use standard shadows. If the element doesn't feel like it's "floating," it shouldn't have a shadow.
*   **Don’t** use icons with heavy fills. Use light, "outline" style icons (1px or 1.5px stroke) to match the Inter/Noto Serif weight.