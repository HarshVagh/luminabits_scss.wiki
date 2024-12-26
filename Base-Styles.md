# Base Styles (`_base.scss`) 🛠️

The `_base.scss` file provides the foundational styles for the LuminaBits SCSS library. It includes resets, global styles, and utility classes to standardize the appearance of HTML elements across the application.

---

## Purpose
- Set up global defaults for typography, spacing, and layouts.
- Normalize browser-specific styles.
- Provide reusable utility classes.

---

## Key Features

### 1. **Global HTML and Body Styles**
Sets up the root and body element for consistent styling.
```scss
html {
  box-sizing: border-box;
  font-size: 100%; /* Set the base font size */
  scroll-behavior: smooth; /* Enable smooth scrolling */
}

*, *::before, *::after {
  box-sizing: inherit;
}

body {
  margin: 0;
  font-family: $font-primary;
  font-size: $font-size-md;
  font-weight: $font-weight-regular;
  line-height: $line-height-md;
  color: $text-light;
  background-color: $background-light;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
```

---

### 2. **Links**
Provides a consistent style for links with hover effects.
```scss
a {
  color: $primary-light;
  text-decoration: none;
  transition: color $transition-fast;

  &:hover,
  &:focus {
    color: $accent-light;
    text-decoration: underline;
  }
}
```

---

### 3. **Images and Media**
Ensures images and videos are responsive and displayed correctly.
```scss
img, video {
  max-width: 100%;
  height: auto;
  display: block;
}
```

---

### 4. **Lists**
Removes default browser styles for lists.
```scss
ul, ol {
  margin: 0;
  padding: 0;
  list-style: none;
}
```

---

### 5. **Forms**
Normalizes form elements and provides consistent focus styles.
```scss
input, button, select, textarea {
  font: inherit;
  margin: 0;
  padding: 0;
  border: none;
  background: none;
  color: inherit;
}

button {
  cursor: pointer;
}

textarea {
  resize: vertical;
}

input:focus, textarea:focus, select:focus {
  outline: none;
  border: $border-width solid $primary-light;
  box-shadow: 0 0 0 3px rgba(0, 86, 240, 0.2);
}
```

---

### 6. **Tables**
Provides a clean and consistent table style.
```scss
table {
  width: 100%;
  border-collapse: collapse;
  border-spacing: 0;
}

th, td {
  text-align: left;
  padding: $spacing-sm;
  border-bottom: $border-width solid $neutral-300;
}
```

---

### 7. **Utility Classes**
Includes utility classes for visibility control.
```scss
.hidden {
  display: none !important;
}

.visible {
  display: block !important;
}
```

---

## Best Practices
1. Use `_base.scss` to apply global styles and resets before defining component-specific styles.
2. Avoid overriding base styles; extend them through additional SCSS files as needed.

---

By using `_base.scss`, you can ensure a consistent and maintainable design system for LuminaBits projects.

