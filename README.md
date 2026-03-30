# CSS Concepts — Practice Project

A hands-on collection of CSS exercises covering layout, animation, and visual effects. Each folder focuses on a single concept with working HTML examples.

---

## Project Structure

```
├── 01 Position CSS/
│   └── index.html
├── 02 Grid CSS/
│   ├── index.html
│   └── index1.html
├── 03 Advance Grid Concept/
│   ├── index.html
│   └── index1.html
├── 04 Media Queries/
│   ├── index.html
│   ├── index1.html
│   └── index2.html
├── 05 Animation CSS/
│   └── index.html
├── 06 Transition CSS/
│   └── index.html
└── 07 Transform CSS/
    ├── index.html
    └── index1.html
```

---

## Modules

### 01 — CSS Position

**File:** `01 Position CSS/index.html`

Demonstrates all five CSS `position` values side by side inside a relative container.

| Box | Color | Position | Behavior |
|-----|-------|----------|----------|
| box1 | Aqua | `fixed` | Sticks to bottom-right of the viewport |
| box2 | Green | `relative` | Offset 100px down from its normal flow position |
| box3 | Pink | `static` (default) | Normal document flow |
| box4 | Blue | `absolute` | Positioned 100px from the top of the nearest `relative` ancestor |
| box5 | Yellow | `static` (default) | Normal document flow |
| box6 | Orange | `sticky` | Sticks to `top: 0` when scrolled into that position |

---

### 02 — CSS Grid

**File:** `02 Grid CSS/index.html` — Responsive page layout using grid + media queries.

- Mobile: single column (`repeat(1, 1fr)`)
- Tablet/Desktop (`min-width: 768px`): 3-column, 4-row grid
- Named sections: Header, Sidebar, Main Content, Content 1, Content 2, Footer
- Header and Footer span all 3 columns via `grid-column-start / end`

**File:** `02 Grid CSS/index1.html` — Per-item alignment inside a grid cell.

- `justify-self` and `align-self` for horizontal/vertical item placement
- `place-self` shorthand (combines both axes)

---

### 03 — Advanced Grid Concepts

**File:** `03 Advance Grid Concept/index.html` — Fluid responsive grid without media queries.

- `grid-template-columns: repeat(auto-fit, minmax(200px, 500px))`
- `auto-fit` collapses empty tracks; columns grow/shrink between 200px and 500px automatically

**File:** `03 Advance Grid Concept/index1.html` — Named template areas.

- `grid-template-areas` to define layout by name
- Each child assigned via `grid-area`: Header, Sidebar, MainContent, Content1, Content2, Footer

---

### 04 — Media Queries

Three progressive examples of responsive design.

| File | Concept |
|------|---------|
| `index.html` | Background color changes at specific breakpoints (`min-width: 800px`, `400–600px` range) |
| `index1.html` | Flex direction switches between `row` (≥800px) and `column` (<800px) |
| `index2.html` | Two-panel layout: nested flex children stack vertically on narrow screens (`max-width: 800px`) |

---

### 05 — CSS Animations

**File:** `05 Animation CSS/index.html`

Three animated elements using `@keyframes`:

- **item1** — Brown pill moves left → right, alternating (`ease-in-out`, infinite)
- **item2** — Brown pill moves right → left, alternating (`ease-in-out`, infinite)
- **circle** — Brown circle follows a 4-point path (0% → 30% → 60% → 100%) using percentage keyframes

Key properties used: `animation-name`, `animation-duration`, `animation-iteration-count`, `animation-timing-function`, `animation-direction`

---

### 06 — CSS Transitions

**File:** `06 Transition CSS/index.html`

Compares targeted vs. full transitions on hover:

- **item1** — Only `width` transitions (color change is instant)
- **item2** — `transition-property: all` — both width and background-color animate smoothly

Both use `transition-duration: 2s` with `ease-in-out`.

---

### 07 — CSS Transform

**File:** `07 Transform CSS/index.html` — Single box demonstrating 2D transforms on hover with smooth transition.

Commented-out alternatives to swap and test:
```css
transform: rotate(90deg);
transform: scale(1.5);
transform: skew(30deg);
transform: translate(100px, 100px);  /* active */
```

**File:** `07 Transform CSS/index1.html` — 3×3 grid showcasing all individual 3D transform functions.

| ID | Transform |
|----|-----------|
| `rotatex` | `rotateX(45deg)` |
| `rotatey` | `rotateY(45deg)` |
| `rotatez` | `rotateZ(45deg)` |
| `translatex` | `translateX(100px)` |
| `translatey` | `translateY(100px)` |
| `translatez` | `perspective(300px) translateZ(100px)` |
| `scalex` | `scaleX(2)` |
| `scaley` | `scaleY(2)` |
| `scalez` | `perspective(300px) scaleZ(2) rotateY(45deg)` |

> **Note:** `translateZ` and `scaleZ` require a `perspective()` value to produce a visible effect.

---

## Key Concepts Summary

| Concept | Key Takeaway |
|---------|--------------|
| Position | `absolute` is relative to the nearest positioned ancestor; `sticky` needs a scroll context |
| Grid | `fr` units and `auto-fit` + `minmax` enable flexible layouts without media queries |
| Media Queries | Use `min-width` (mobile-first) or combine `min-width` + `max-width` for range targeting |
| Animations | `@keyframes` with percentage stops allow multi-step motion paths |
| Transitions | Scope `transition-property` tightly to avoid unintended animated side-effects |
| Transform | Z-axis transforms (`translateZ`, `scaleZ`) are invisible without a `perspective` context |
