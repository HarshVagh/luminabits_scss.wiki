# SCSS Global Styles File (`_global.scss`) 🌐

The `_global.scss` file establishes the foundational styles for your LuminaBits projects. It includes global typography, body styles, utility classes, and form controls to ensure consistency across the application.

---

## Purpose
- Define global styles for the entire application.
- Ensure consistency in typography, spacing, and layout.
- Provide utility classes for reusable patterns.

---

## Key Features

### 1. **Body and Root Styles**
Sets up the body and root element for a clean baseline.
```scss
body {
  font-family: $font-primary;
  font-size: $font-size-md;
  font-weight: $font-weight-regular;
  line-height: $line-height-md;
  color: $text-light;
  background-color: $background-light;
  overflow-x: hidden; /* Prevent horizontal scroll */
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

html {
  scroll-behavior: smooth; /* Smooth scrolling for anchor links */
}
```

---

### 2. **Typography**
Defines consistent typography styles for headings, paragraphs, and links.
```scss
h1, h2, h3, h4, h5, h6 {
  margin: 0 0 $spacing-md 0;
  font-weight: $font-weight-bold;
  line-height: $line-height-lg;
  color: $text-light;
}

h1 {
  font-size: $font-size-xxl;
}
h2 {
  font-size: $font-size-xl;
}

p {
  margin: 0 0 $spacing-md 0;
  line-height: $line-height-md;
  color: $text-light;
}

a {
  color: $primary-light;
  transition: color $transition-fast;
  
  &:hover,
  &:focus {
    color: $accent-light;
  }
}
```

---

### 3. **Buttons**
Provides a consistent button style with hover effects.
```scss
button {
  font-family: inherit;
  font-size: inherit;
  cursor: pointer;
  border: none;
  border-radius: $border-radius-md;
  padding: $spacing-sm $spacing-md;
  background-color: $primary-light;
  color: $background-light;
  transition: background-color $transition-fast;

  &:hover {
    background-color: $accent-light;
  }
}
```

---

### 4. **Forms**
Styles inputs, textareas, and selects for consistency.
```scss
input, select, textarea {
  width: 100%;
  font-family: inherit;
  font-size: inherit;
  line-height: inherit;
  padding: $spacing-sm;
  border: $border-width solid $neutral-300;
  border-radius: $border-radius-sm;
  transition: border-color $transition-fast;

  &:focus {
    outline: none;
    border-color: $primary-light;
  }
}

textarea {
  resize: vertical;
}
```

---

### 5. **Utility Classes**
Includes reusable classes for layouts and responsive design.
```scss
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 $spacing-md;
}

.row {
  display: flex;
  flex-wrap: wrap;
}

.column {
  flex: 1 1 0;
  padding: $spacing-sm;
}
```

---

## Best Practices
1. Include `_global.scss` as one of the first imports in your main SCSS file to apply global styles.
2. Avoid overriding global styles directly; extend them using specific class names or components.

---

By using `_global.scss`, you can ensure a consistent and maintainable design foundation for your LuminaBits projects.

