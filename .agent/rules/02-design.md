---
trigger: model_decision
description: This document establishes a mandatory 5x5 framework for 3DMS design and UX. It enforces a Premium Dark Mode aesthetic, Inter/Roboto typography, Modular Grid layouts, and Glowing Glassmorphism effects for a minimal, professional experience.
---

# 02 - Design & UX Standards for 3DMS

## 1. Color Palette & Premium Dark Theme
Establishing a sophisticated, deep dark mode that makes 3D content stand out.

### 1.1 Default Theme Architecture
- Mandate a **Premium Dark Mode** as the absolute default, utilizing deep charcoal, obsidian, and void-black tones for background layers to reduce eye strain.
- Strictly avoid pure absolute black (`#000000`) for large background areas, instead opting for deeply saturated, cool-toned dark greys (e.g., `#09090b`).

### 1.2 Contrast & Depth Management
- Use varying shades of dark grey to communicate elevation, ensuring that floating panels appear lighter than the background canvas.
- Ensure all text maintains a high contrast ratio against dark backgrounds, utilizing soft whites (`#f8fafc`) and muted greys for optimal legibility.

### 1.3 Brand & Accent Colors
- Utilize a distinct, vibrant accent color (e.g., electric blue, neon purple, or laser green) to highlight primary actions and active states.
- Apply accent colors sparingly to maintain the minimalist aesthetic, ensuring they draw the eye only when interaction is required.

### 1.4 Validation & Feedback Colors
- Standardize feedback colors strictly: neon red for destruction/errors, bright green for success, and amber for warnings.
- Desaturate these feedback colors slightly when used in large backgrounds (like alert banners) while keeping them vivid for icons and text.

### 1.5 Shadow & Illumination
- Replace traditional drop shadows with subtle, colored "glow" effects beneath active or floating components to simulate a backlit environment.
- Use soft, low-opacity white or accent-colored inner borders to give elements a premium, embossed edge against dark backgrounds.

## 2. Typography & Readability
Ensuring technical clarity, a modern aesthetic, and effortless scanning.

### 2.1 Primary Font Selection
- Exclusively utilize modern, clean Sans-Serif fonts like **Inter** or **Roboto** for all UI elements to ensure a highly technical and professional feel.
- Prohibit the use of decorative or serif fonts anywhere in the application interface, maintaining a strict focus on utility.

### 2.2 Hierarchy & Scale
- Establish a strict typographic scale, reserving large, bold fonts exclusively for page titles and critical statistics.
- Distinguish hierarchy primarily through font size and color opacity (e.g., primary text is pure white, secondary text is muted grey) rather than excessive underlining.

### 2.3 Spacing & Line Height
- Enforce generous line heights (e.g., `1.5` or `1.6`) for blocks of descriptive text to improve readability on digital screens.
- Keep line heights tight (e.g., `1.2` or `tight`) for headings, buttons, and badges to ensure they appear as solid, cohesive graphical units.

### 2.4 Weight & Emphasis
- Rely on medium (`font-medium`) and semi-bold (`font-semibold`) weights to anchor tables, labels, and primary buttons.
- Avoid ultra-thin or ultra-black font weights, as they can cause rendering issues or visual harshness on standard monitors.

### 2.5 Numeric & Data Display
- Enable tabular lining features (`tabular-nums`) for all data tables, statistics, and 3D coordinate displays to ensure columns align perfectly.
- Use monospaced fonts (e.g., JetBrains Mono, Fira Code) strictly for code blocks, file paths, or raw technical output.

## 3. Layout & Modular Grid System
Organizing the application canvas for maximum efficiency and structure.

### 3.1 Modular Grid Foundation
- Construct all dashboard and management interfaces using a strict **Modular Grid** system based on 12 responsive columns.
- Ensure all UI panels, cards, and viewports snap predictably to this grid, preventing arbitrary widths or floating misalignments.

### 3.2 Container Modularity
- Encapsulate distinct features (e.g., object hierarchy, properties, viewer) into clearly defined, distinct rectangular modules or "cards".
- Eliminate unnecessary borders between modules when possible, relying instead on background color differentiation and negative space.

### 3.3 Responsiveness & Breakpoints
- Design all modular grid layouts to collapse gracefully on smaller screens, moving from multi-column dashboards to single-column streams.
- Ensure that the core 3D viewport remains accessible and prominent, regardless of the device's screen size or orientation.

### 3.4 The 3D Viewport Focus
- Dedicate the absolute maximum available screen real estate to the 3D Canvas, treating the UI as an overlay or framing device rather than the main content.
- Ensure UI panels surrounding the 3D viewport are easily collapsible or resizable to provide the user with a distraction-free viewing mode.

### 3.5 Whitespace & Breathing Room
- Apply generous and consistent padding (e.g., `p-4` or `p-6` in Tailwind) within all modular containers to prevent UI cramping.
- Treat negative space as an active design element, using it to group related controls without adding physical divider lines.

## 4. UI Materials & Glassmorphism
Crafting a futuristic, tactile, and visually stunning interface layer.

### 4.1 The Glass Surface
- Implement **Glassmorphism** for all floating overlays, dropdowns, and modal windows to create a sense of depth over the dark background.
- Combine a highly transparent dark background (e.g., `bg-black/40`) with a subtle sub-pixel border (e.g., `border-white/10`) to define glass surfaces.

### 4.2 Blurring & Backdrop Filters
- Mandate the use of intense backdrop blurs (e.g., `backdrop-blur-md` or `backdrop-blur-lg`) on all glass elements to distort the underlying content beautifully.
- Ensure backdrop filters gracefully degrade or deactivate on low-end devices to prevent severe rendering lag or scrolling stutter.

### 4.3 Glowing & Neon Accents
- Introduce soft **Glowing Effects** behind critical interactive elements, such as primary call-to-action buttons or the active 3D tool.
- Utilize highly diffused `box-shadow` or pseudo-elements (`::before`) to create these ambient glows without cluttering the sharp edges of the UI.

### 4.4 Borders & Separation
- Replace solid, opaque borders with semi-transparent ones (e.g., `border-zinc-800` or `border-white/5`) to maintain the smooth dark mode aesthetic.
- Eliminate internal borders within tables and lists where possible, using subtle background hovers to indicate separation instead.

### 4.5 Micro-interactions & Affordance
- Provide immediate, subtle visual feedback for every user interaction, such as a slight button scale down on press or a gentle glow increase on hover.
- Structure all transitions (opacity, transform, background-color) to be fast and snappy (e.g., `duration-150` or `duration-200`) to feel highly responsive.

## 5. UX Principles & Minimalism
Designing a workflow that is effortless, intuitive, and distraction-free.

### 5.1 Simplification & Focus
- Strictly adhere to a **Minimalist** philosophy, removing any UI element, icon, or text label that does not directly serve a current user goal.
- Strip away decorative graphics or unnecessary branding elements from the functional workspace entirely.

### 5.2 Progressive Disclosure
- Hide advanced settings, secondary tools, and complex configurations within collapsible menus, popovers, or modal dialogs.
- Present the user with only the absolute minimum information required initially, allowing them to explicitly request more detail when needed.

### 5.3 Contextual Navigation
- Ensure navigation is context-aware, showing object-specific tools only when a 3D model is actively selected in the viewport.
- Utilize breadcrumbs and clear page titles to constantly anchor the user, preventing them from feeling lost within nested module settings.

### 5.4 Loading & Transition States
- Implement sleek, non-intrusive skeleton loaders that mimic the final UI layout instead of relying on generic, blocking loading spinners.
- Ensure that long-running 3D processing tasks provide clear, continuous feedback (like percentage bars) to prevent user uncertainty.

### 5.5 Consistency & Predictability
- Maintain strict behavioral consistency; a destructive action must look and behave identically whether it deletes a user, a model, or a setting.
- Rely on established UI patterns (e.g., gear icon for settings, trash can for delete) rather than attempting to reinvent basic interaction paradigms.
