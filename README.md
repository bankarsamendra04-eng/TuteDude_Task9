# FreshFold – Laundry Services (Interactive CTA Button Transforms)

## 1. Project Title
**TuteDude Task 9 – Laundry Services Button Interactive (Transforms)**

## 2. Project Description
This project extends the responsive **FreshFold – Laundry Services** website from Task 7 and Task 8 by adding smooth, interactive CSS hover effects to the hero section's primary Call-To-Action (CTA) button (`Book a Service Today`). Using pure CSS transitions and transforms (`scale()` and `rotate()`), the button enlarges slightly and tilts naturally when hovered, then smoothly returns to its original state when the cursor moves away—without any JavaScript or external CSS frameworks.

## 3. Objective
To practice and demonstrate CSS3 `transition` and `transform` (`scale()` and `rotate()`) properties on an interactive UI element while preserving all existing responsive layouts, navigation links, and the CSS-only mobile hamburger menu from previous tasks.

## 4. Existing Laundry Services Website Features
- **Brand & Navigation Bar:** Features the `FreshFold` logo, navigation links (`Home`, `Services`, `About Us`, `Contact Us`), and the user badge (`Samendra Bankar`).
- **Hero Section:** Two-column desktop and tablet layout with the tagline `YOUR LAUNDRY, OUR CARE`, main heading `Fresh Clothes. More Time for You.`, service description, CTA button `Book a Service Today`, and a local laundry image (`assets/images/laundry-service.jpg`).
- **Responsive Design (Task 7):** Adapts cleanly across Desktop (`1366px`), Tablet (`768px`), and Mobile (`375px` / `<= 480px`) viewports using Flexbox and media queries.
- **CSS-Only Hamburger Menu (Task 8):** On mobile screens (`<= 480px`), the horizontal navigation links collapse into a hamburger button (`.menu-toggle`) and a right-aligned slide-down panel (`.mobile-menu`) controlled purely with `:focus`, `:focus-within`, and `:active`.

## 5. New CTA Hover Functionality
- **Combined Transform on Hover:** Moving the mouse over `.cta-button` triggers `transform: scale(1.1) rotate(-3deg)` together with a darker forest-green background (`#1F3A2E`) and deeper shadow.
- **Smooth Entry & Exit:** `transition: transform 0.3s ease, background-color 0.3s ease, box-shadow 0.3s ease;` ensures both the hover animation and the return to the normal state are smooth.
- **Keyboard Accessibility:** A `:focus-visible` outline (`3px solid #6B8E7B` with `4px` offset) remains intact for keyboard navigation without interfering with `:hover`.

## 6. Technologies Used
- **HTML5** (semantic page structure preserved from Task 8)
- **CSS3** (`transition`, `transform: scale()`, `transform: rotate()`, `:hover`, `:focus-visible`, Flexbox, Media Queries)

## 7. Project Folder Structure
```text
TuteDude-Task-9-Laundry-Button-Transforms/
├── index.html
├── style.css
├── README.md
└── assets/
    └── images/
        └── laundry-service.jpg
```

## 8. Instructions to Run the Project
1. Open the `TuteDude-Task-9-Laundry-Button-Transforms` folder.
2. Double-click `index.html` to open it in any modern web browser, or serve it with a local static server (such as VS Code Live Server or `python -m http.server`).
3. Hover over the **Book a Service Today** button in the hero section to observe the combined scale and tilt effect.
4. Use browser DevTools to test Desktop (`1366px`), Tablet (`768px`), and Mobile (`375px`) viewports.

## 9. Explanation of CSS `transition`
The `transition` property controls how smoothly CSS property changes animate over time instead of snapping instantly. In `.cta-button`:
```css
transition: transform 0.3s ease, background-color 0.3s ease, box-shadow 0.3s ease;
```
- `transform 0.3s ease` animates the size and rotation changes over `0.3` seconds with an `ease` timing function (starting gently, accelerating slightly, and slowing down at the end).
- Placing `transition` on the base `.cta-button` rule (rather than only on `:hover`) ensures the button animates smoothly both when hovered and when returning to its normal state.

## 10. Explanation of `transform: scale()`
`scale(1.1)` resizes the element proportionally along both the X and Y axes to `110%` of its original dimensions (`1` = `100%`). Because `transform` operates visually without altering document flow, enlarging the button on hover does not push surrounding text or shift the hero layout.

## 11. Explanation of `transform: rotate()`
`rotate(-3deg)` tilts the button `3` degrees counter-clockwise around its `transform-origin: center`. Combining `scale(1.1)` and `rotate(-3deg)` inside a single `transform` declaration applies both effects simultaneously while keeping the button text crisp and easy to read.

## 12. Explanation of the `:hover` Pseudo-Class
The `:hover` pseudo-class matches an element when the user's pointer (such as a mouse cursor) is positioned over it:
```css
.cta-button:hover {
  background-color: #1F3A2E;
  transform: scale(1.1) rotate(-3deg);
  box-shadow: 0 10px 22px rgba(31, 58, 46, 0.26);
}
```
When the cursor leaves the button, `:hover` no longer applies, and the browser smoothly transitions `transform` back to its default identity state.

## 13. Explanation of Responsive Compatibility
- **Desktop (`1366px`) & Tablet (`768px`):** Sufficient padding in `.hero-main` and spacing below `.hero-description` allow the `1.1x` scaled and `-3deg` tilted button to expand cleanly without clipping or overlapping nearby elements.
- **Mobile (`375px`):** The hero section stacks vertically (`.hero-section { flex-direction: column; }`), the hamburger menu remains functional, and no hover state is forced on touch devices. `overflow-x: hidden` on `body` prevents any unintended horizontal scrollbar.

## 14. Learning Outcomes
- Combining multiple CSS transform functions (`scale()` and `rotate()`) in a single declaration.
- Creating smooth bidirectional hover animations using CSS `transition` on the base selector.
- Preserving accessibility with `:focus-visible` alongside `:hover`.
- Extending an existing responsive project cleanly without breaking layout or navigation behavior.

## 15. Author
**Samendra Bankar**
