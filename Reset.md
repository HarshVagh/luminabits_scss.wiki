# SCSS Reset File (`_reset.scss`) 🛠️

The `_reset.scss` file is a core part of the LuminaBits SCSS library. It resets browser-specific default styles to ensure a consistent baseline for your design system across different environments.

---

## Purpose
- Normalize inconsistent browser styles.
- Provide a clean slate for custom styles.
- Improve cross-browser compatibility.

---

## Key Features

### 1. **Box Sizing**
Ensures all elements, pseudo-elements, and their borders are included in the element's total width and height.
```scss
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

---

### 2. **Default Margin and Padding Removal**
Removes default margins and paddings from common elements.
```scss
body,
h1, h2, h3, h4, h5, h6,
p, blockquote, pre,
figure, dl, dd {
  margin: 0;
}

ul[class],
ol[class] {
  padding: 0;
  list-style: none;
}
```

---

### 3. **Typography Reset**
Sets a default `line-height` and font-family, and ensures smooth font rendering.
```scss
body {
  line-height: 1.5;
  font-family: 'Roboto', sans-serif; /* Default Font */
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
```

---

### 4. **Links**
Removes the default underline and ensures links inherit the text color.
```scss
a {
  text-decoration: none;
  color: inherit;
}
```

---

### 5. **Media Elements**
Resets images and videos for responsive designs.
```scss
img,
video {
  max-width: 100%;
  height: auto;
  display: block;
}
```

---

### 6. **Tables**
Provides a clean table style by collapsing borders and spacing.
```scss
table {
  border-collapse: collapse;
  border-spacing: 0;
  width: 100%;
}

th,
td {
  text-align: left;
  padding: 0.5rem;
}
```

---

### 7. **Forms and Buttons**
Normalizes form elements and buttons for consistent behavior.
```scss
button,
input,
select,
textarea {
  margin: 0;
  font: inherit;
  color: inherit;
}

button {
  background: none;
  border: none;
  padding: 0;
  cursor: pointer;
}

textarea {
  resize: vertical;
}
```

---

### 8. **Accessibility**
Improves focus visibility for better accessibility.
```scss
:focus {
  outline: 2px dashed #0056f0; /* Primary color */
  outline-offset: 2px;
}
```

---

### 9. **Additional Resets**
- Removes default quotes from `blockquote` elements.
- Removes borders from `fieldset`.
```scss
blockquote {
  quotes: none;
}

fieldset {
  border: none;
}
```

---

## Best Practices
1. Include `_reset.scss` at the top of your main SCSS file to ensure other styles build on a clean foundation.
2. Avoid overriding reset styles unless necessary for specific project requirements.

## Example Usage
Include the reset file in your project:
```scss
@import 'src/core/_reset';
```

This ensures all elements start with a normalized style baseline.

---

By using `_reset.scss`, you can maintain a consistent, clean slate for all your LuminaBits projects.

