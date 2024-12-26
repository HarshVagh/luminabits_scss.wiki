# SCSS Mixins File (`_mixins.scss`) 🛠️

The `_mixins.scss` file provides a collection of reusable SCSS mixins designed to simplify and standardize common styling patterns in the LuminaBits SCSS library.

---

## Purpose
- Simplify repetitive styling tasks.
- Promote consistency across components and layouts.
- Improve code maintainability and readability.

---

## Key Mixins

### 1. **Flexbox Utilities**

#### Center Content with Flexbox
Centers items both horizontally and vertically.
```scss
@mixin flex-center {
  display: flex;
  justify-content: center;
  align-items: center;
}
```

#### Space Between Items
Aligns items with space in between.
```scss
@mixin flex-between {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
```

#### Column Layout with Gap
Creates a flex column layout with customizable gaps.
```scss
@mixin flex-column($gap: 0) {
  display: flex;
  flex-direction: column;
  gap: $gap;
}
```

---

### 2. **Grid Utilities**

#### Grid Layout
Defines a grid layout with customizable columns and gaps.
```scss
@mixin grid($columns, $gap: $spacing-md) {
  display: grid;
  grid-template-columns: repeat($columns, 1fr);
  gap: $gap;
}
```

#### Center Grid Content
Centers items within a grid layout.
```scss
@mixin grid-center {
  display: grid;
  place-items: center;
}
```

---

### 3. **Responsive Breakpoints**

#### Respond Above
Applies styles for screen sizes above a specified breakpoint.
```scss
@mixin respond-above($breakpoint) {
  @media (min-width: $breakpoint) {
    @content;
  }
}
```

#### Respond Below
Applies styles for screen sizes below a specified breakpoint.
```scss
@mixin respond-below($breakpoint) {
  @media (max-width: $breakpoint) {
    @content;
  }
}
```

---

### 4. **Typography Utilities**

#### Font Styles
Defines font size, weight, and line height.
```scss
@mixin font($size, $weight: $font-weight-regular, $lineHeight: $line-height-md) {
  font-size: $size;
  font-weight: $weight;
  line-height: $lineHeight;
}
```

#### Truncate Text
Applies styles to truncate overflowing text with an ellipsis.
```scss
@mixin text-truncate {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}
```

---

### 5. **Shadows**

Applies a box shadow.
```scss
@mixin box-shadow($shadow: $shadow-md) {
  box-shadow: $shadow;
}
```

---

### 6. **Transitions**

Defines transitions for properties.
```scss
@mixin transition($properties: all, $duration: $transition-fast) {
  transition: $properties $duration;
}
```

---

### 7. **Borders**

#### Border Radius
Defines border radius with a default value.
```scss
@mixin border-radius($radius: $border-radius-md) {
  border-radius: $radius;
}
```

#### Custom Border
Defines a customizable border style.
```scss
@mixin border($width: $border-width, $style: solid, $color: $neutral-300) {
  border: $width $style $color;
}
```

---

### 8. **Utility Mixins**

#### Visually Hidden
Hides content visually while keeping it accessible to screen readers.
```scss
@mixin visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  margin: -1px;
  padding: 0;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  border: 0;
}
```

#### Center Content Absolutely
Centers content using absolute positioning.
```scss
@mixin center-content {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}
```

---

## Best Practices
1. Use mixins to avoid repetitive code.
2. Customize mixins where necessary to fit project requirements.
3. Include only the mixins you need to keep your stylesheets efficient.

---

By using `_mixins.scss`, you can standardize common patterns and create a more maintainable codebase for LuminaBits projects.

