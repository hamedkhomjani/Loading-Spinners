# Usage Guide: Hamed's Ultimate Spinners

This project contains 30 professional loading animations created entirely with pure CSS.

## How to Use (For Developers)

### 1. Style Integration
Copy the `style.css` file into your project and link it in the `<head>` section of your HTML file:
```html
<link rel="stylesheet" href="style.css">
```

### 2. Changing the Primary Color
You can change the color of all spinners at once by modifying the CSS variables at the top of the `style.css` file:
```css
:root {
    --sp-col: #6366f1; /* Replace with your brand color */
    --sp-rgb: 99, 102, 241; /* RGB equivalent for transparent effects */
}
```

### 3. Using a Specific Model
Each spinner has a base class `.sp` and a specific model class (e.g., `.sp-solar`). To use a spinner, simply copy the corresponding HTML structure:

**Example (Solar Spinner):**
```html
<div class="sp sp-solar"></div>
```

**Example (Atom Spinner - requires inner core):**
```html
<div class="sp sp-atom">
    <div class="sp-atom-core"></div>
</div>
```

## About the Designer
This collection was designed and implemented by **Hamed Khomjani**. The goal of this project is to provide a lightweight, modern, and optimized set of animations for professional web applications.

---
Designed for high performance and visual excellence.
Developed by Hamed Khomjani
