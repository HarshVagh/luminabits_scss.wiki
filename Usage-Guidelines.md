# Usage Guidelines 📖

Follow these best practices and guidelines to effectively use the LuminaBits SCSS library and maintain consistency across projects.

## Best Practices

### 1. Modular Imports
- Import only the required SCSS modules to keep the compiled CSS lightweight.
- Example:
  ```scss
  @import 'src/base/_reset';
  @import 'src/components/_buttons';
  ```

### 2. Use Variables
- Leverage the `_variables.scss` file for consistent theming and styling across components.
- Example:
  ```scss
  $primary-color: #3498db;
  $secondary-color: #2ecc71;
  ```

### 3. Utilize Mixins
- Use predefined mixins in `_mixins.scss` to simplify repetitive styles like media queries and box shadows.
- Example:
  ```scss
  @include media-query($breakpoint: md) {
    font-size: 16px;
  }
  ```

### 4. Keep Styles Scoped
- Scope styles to specific components or elements to avoid global conflicts.
- Example:
  ```scss
  .button {
    background-color: $primary-color;
    border-radius: $border-radius;
  }
  ```

## Guidelines for Consistent Styling

### Naming Conventions
- Use **BEM (Block Element Modifier)** naming convention for class names to ensure readability and maintainability.
- Example:
  ```scss
  .card {
    &__header {
      font-size: 1.5rem;
    }
    &--highlighted {
      background-color: $highlight-color;
    }
  }
  ```

### File Organization
- Group styles logically into directories like `base`, `components`, `layouts`, etc.
- Avoid mixing utility classes with component styles.

### Use Theme Variables
- When applying colors, fonts, or spacings, always use theme variables defined in `_variables.scss`.
- Example:
  ```scss
  color: $text-color;
  margin: $spacing-md;
  ```

### Optimize Media Queries
- Centralize media queries using mixins to ensure consistent breakpoints across the project.
- Example:
  ```scss
  @include media-query($breakpoint: lg) {
    max-width: 1200px;
  }
  ```

## Debugging and Troubleshooting

### Enable Source Maps
- Compile SCSS with source maps enabled to debug styles in the browser.
- Example using `node-sass`:
  ```bash
  node-sass src/main.scss dist/main.css --source-map true
  ```

### Linting
- Use a SCSS linter like `stylelint` to enforce coding standards and catch errors early.
- Example configuration in `.stylelintrc`:
  ```json
  {
    "extends": "stylelint-config-standard",
    "rules": {
      "color-no-invalid-hex": true,
      "declaration-colon-newline-after": null
    }
  }
  ```

### Test Styles in Isolation
- Test styles on a single component before integrating them into the full project to catch conflicts early.

## Example Code Structure

```scss
// Import base styles
@import 'src/base/_reset';
@import 'src/base/_typography';

// Import components
@import 'src/components/_buttons';
@import 'src/components/_cards';

// Import utilities
@import 'src/utilities/_mixins';
@import 'src/utilities/_variables';

// Define global styles
body {
  font-family: $primary-font;
  background-color: $background-color;
  margin: 0;
  padding: 0;
}
```

By following these guidelines, you can maintain clean, scalable, and reusable styles for all your LuminaBits projects. 🎨

