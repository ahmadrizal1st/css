# CSS Mastery Path: A Structured Curriculum

This comprehensive roadmap provides a structured approach to mastering CSS development. The curriculum is designed sequentially, with each module building upon previous knowledge to ensure a solid foundation and progressive skill development.

```mermaid
flowchart TD
    A[Start CSS Journey] --> B[Fundamentals<br>Weeks 1-3]
    B --> C[Layout & Positioning<br>Weeks 4-6]
    C --> D[Advanced Styling<br>Weeks 7-9]
    D --> E[Modern CSS<br>Weeks 10-12]
    E --> F[Professional Tools<br>Week 13+]
    
    B --> B1[CSS Basics<br>Syntax, Selectors]
    B1 --> B2[Box Model<br>Margin, Padding, Border]
    B2 --> B3[Typography<br>Fonts, Text Properties]
    B3 --> B4[Colors & Backgrounds]
    B4 --> B5[Display Properties]
    
    C --> C1[Positioning<br>Static, Relative, Absolute, Fixed, Sticky]
    C1 --> C2[Traditional Layouts<br>Float, Clearfix]
    C2 --> C3[Flexbox<br>Flex Container & Items]
    
    D --> D1[CSS Grid<br>Grid Container & Items]
    D1 --> D2[Transforms & Transitions]
    D2 --> D3[Animations<br>Keyframes]
    D3 --> D4[Advanced Selectors<br>Pseudo-classes, Pseudo-elements]
    
    E --> E1[Responsive Design<br>Media Queries, Mobile First]
    E1 --> E2[CSS Variables<br>Custom Properties]
    E2 --> E3[Modern Features<br>CSS Functions, Calc, Clamp]
    
    F --> F1[CSS Methodologies<br>BEM, SMACSS]
    F1 --> F2[Preprocessors<br>SASS/SCSS]
    F2 --> F3[Build Tools<br>PostCSS, Autoprefixer]
    F3 --> F4[Frameworks<br>Tailwind, Bootstrap]
```

---

## Phase 1: CSS Fundamentals & Core Concepts (Weeks 1-3)

*   [**Module 1: Introduction to CSS**](https://github.com/ahmadrizal1st/css-intro/#readme)
    *   What is CSS? Role in Web Development and Separation of Concerns
    *   CSS Syntax: Selectors, Properties, Values, and Declarations
    *   Methods of Including CSS: Inline, Internal (`<style>`), and External Stylesheets
    *   CSS Cascade: Specificity, Inheritance, and Importance (`!important`)
    *   Developer Tools: Using Browser DevTools for CSS Inspection and Debugging

*   [**Module 2: CSS Selectors**](https://github.com/ahmadrizal1st/css-selectors/#readme)
    *   Basic Selectors: Type, Class (`.`), ID (`#`), and Universal (`*`)
    *   Attribute Selectors: `[attr]`, `[attr=value]`, `[attr^=value]`, etc.
    *   Combinator Selectors: Descendant (` `), Child (`>`), Adjacent Sibling (`+`), General Sibling (`~`)
    *   Pseudo-classes: `:hover`, `:focus`, `:active`, `:nth-child()`, `:first-child`, `:last-child`
    *   Pseudo-elements: `::before`, `::after`, `::first-letter`, `::first-line`

*   [**Module 3: Box Model & Display Properties**](https://github.com/ahmadrizal1st/css-box-model/#readme)
    *   The CSS Box Model: Content, Padding, Border, and Margin
    *   Box-Sizing: `content-box` vs `border-box`
    *   Display Properties: `block`, `inline`, `inline-block`, `none`
    *   Width and Height: Fixed, Percentage, and Viewport Units
    *   Overflow: `visible`, `hidden`, `scroll`, `auto`

*   [**Module 4: Typography & Text Styling**](https://github.com/ahmadrizal1st/css-typography/#readme)
    *   Font Properties: `font-family`, `font-size`, `font-weight`, `font-style`
    *   Web Fonts: Using `@font-face` and Google Fonts
    *   Text Properties: `color`, `text-align`, `text-decoration`, `text-transform`, `line-height`
    *   Spacing: `letter-spacing`, `word-spacing`
    *   Text Shadows and Effects

*   [**Module 5: Colors & Backgrounds**](https://github.com/ahmadrizal1st/css-colors-backgrounds/#readme)
    *   Color Values: Named Colors, HEX, RGB, RGBA, HSL, HSLA
    *   Background Properties: `background-color`, `background-image`, `background-repeat`, `background-position`, `background-size`
    *   Gradient Backgrounds: Linear and Radial Gradients
    *   Multiple Backgrounds and Background Attachment
    *   Opacity vs RGBA: Understanding the Differences

---

## Phase 2: Layout & Positioning Techniques (Weeks 4-6)

*   [**Module 6: CSS Positioning**](https://github.com/ahmadrizal1st/css-positioning/#readme)
    *   Position Property: `static`, `relative`, `absolute`, `fixed`, `sticky`
    *   Offset Properties: `top`, `right`, `bottom`, `left`
    *   Z-index and Stacking Context
    *   Centering Techniques: Different Approaches for Various Scenarios

*   [**Module 7: Traditional Layout Methods**](https://github.com/ahmadrizal1st/css-traditional-layouts/#readme)
    *   Float-Based Layouts: `float` and `clear` Properties
    *   Clearfix Hack for Containing Floats
    *   Table Display Properties for Layout
    *   Limitations of Traditional Layout Methods

*   [**Module 8: Flexbox Layout**](https://github.com/ahmadrizal1st/css-flexbox/#readme)
    *   Flex Container Properties: `display: flex`, `flex-direction`, `flex-wrap`, `justify-content`, `align-items`, `align-content`
    *   Flex Item Properties: `order`, `flex-grow`, `flex-shrink`, `flex-basis`, `align-self`
    *   Practical Flexbox Examples: Navigation Bars, Card Layouts, Holy Grail Layout
    *   Browser Support and Fallbacks

*   [**Module 9: CSS Grid Layout**](https://github.com/ahmadrizal1st/css-grid/#readme)
    *   Grid Container: `display: grid`, `grid-template-columns`, `grid-template-rows`, `gap`
    *   Grid Items: `grid-column`, `grid-row`, `grid-area`
    *   Advanced Grid: `grid-template-areas`, Named Grid Lines
    *   Responsive Grids: `repeat()`, `minmax()`, `auto-fill`, `auto-fit`
    *   Combining Grid with Flexbox

---

## Phase 3: Advanced Styling & Visual Effects (Weeks 7-9)

*   [**Module 10: Transforms & Transitions**](https://github.com/ahmadrizal1st/css-transforms-transitions/#readme)
    *   2D Transforms: `translate()`, `rotate()`, `scale()`, `skew()`
    *   3D Transforms: `translate3d()`, `rotate3d()`, `scale3d()`
    *   CSS Transitions: `transition-property`, `transition-duration`, `transition-timing-function`, `transition-delay`
    *   Transition Examples: Hover Effects, Smooth State Changes

*   [**Module 11: CSS Animations**](https://github.com/ahmadrizal1st/css-animations/#readme)
    *   Keyframes: `@keyframes` Rule and Animation Definition
    *   Animation Properties: `animation-name`, `animation-duration`, `animation-timing-function`, `animation-delay`, `animation-iteration-count`, `animation-direction`, `animation-fill-mode`
    *   Complex Animations: Chaining, Pausing, and Performance Considerations
    *   Animation vs Transition: When to Use Each

*   [**Module 12: Advanced Selectors & Combinators**](https://github.com/ahmadrizal1st/css-advanced-selectors/#readme)
    *   Structural Pseudo-classes: `:nth-of-type()`, `:nth-last-of-type()`, `:only-child`, `:empty`
    *   Form Pseudo-classes: `:checked`, `:disabled`, `:valid`, `:invalid`
    *   Complex Combinator Patterns for Specific Styling Scenarios
    *   Selector Performance and Best Practices

---

## Phase 4: Modern CSS & Responsive Design (Weeks 10-12)

*   [**Module 13: Responsive Web Design**](https://github.com/ahmadrizal1st/css-responsive/#readme)
    *   Mobile-First Approach: Philosophy and Implementation
    *   Media Queries: Syntax, Breakpoints, and Feature Detection
    *   Responsive Units: `rem`, `em`, `vw`, `vh`, `vmin`, `vmax`
    *   Responsive Images: `srcset`, `sizes`, `picture` element
    *   Responsive Typography and Spacing

*   [**Module 14: CSS Custom Properties (Variables)**](https://github.com/ahmadrizal1st/css-variables/#readme)
    *   Variable Declaration: `--variable-name: value;`
    *   Variable Usage: `var(--variable-name)`
    *   Scoping Variables: Global vs Local Scope
    *   Dynamic Theming with CSS Variables
    *   JavaScript Integration with CSS Variables

*   [**Module 15: Modern CSS Features**](https://github.com/ahmadrizal1st/css-modern-features/#readme)
    *   CSS Functions: `calc()`, `min()`, `max()`, `clamp()`
    *   Advanced Layout: `aspect-ratio`, `gap` for flexbox
    *   Scroll Snap: `scroll-snap-type`, `scroll-snap-align`
    *   Filter Effects: `blur()`, `brightness()`, `contrast()`
    *   Blend Modes and Masking

---

## Phase 5: Professional Development & Workflow

*   [**Module 16: CSS Methodologies & Architecture**](https://github.com/ahmadrizal1st/css-methodologies/#readme)
    *   BEM (Block, Element, Modifier) Methodology
    *   SMACSS (Scalable and Modular Architecture for CSS)
    *   OOCSS (Object-Oriented CSS) Principles
    *   CSS Organization and File Structure
    *   Naming Conventions and Best Practices

*   [**Module 17: CSS Preprocessors**](https://github.com/ahmadrizal1st/css-preprocessors/#readme)
    *   SASS/SCSS: Variables, Nesting, Mixins, Extends/Inheritance
    *   Partials and Import System
    *   Control Directives: `@if`, `@for`, `@each`, `@while`
    *   Functions and Operations
    *   Compilation and Build Processes

*   [**Module 18: Modern CSS Workflow & Tools**](https://github.com/ahmadrizal1st/css-workflow/#readme)
    *   PostCSS and Autoprefixer
    *   CSS Frameworks: Tailwind CSS, Bootstrap, Foundation
    *   CSS-in-JS: Styled Components, Emotion
    *   Performance Optimization: Critical CSS, Minification
    *   Browser Support and Progressive Enhancement

*   [**Module 19: Capstone Project**](https://github.com/ahmadrizal1st/css-capstone/#readme)
    *   **Build a Responsive Website** from Scratch
    *   **Implement a Design System** with CSS Variables
    *   **Create Reusable Components** using Modern Methodologies
    *   **Optimize for Performance** and Cross-Browser Compatibility
    *   **Document Your CSS** for Maintainability
