# Variables File (`_variables.scss`) 🛠️

The `_variables.scss` file is the foundation for maintaining consistent theming and design across the LuminaBits SCSS library. This file defines reusable variables for colors, typography, spacing, and more, making it easy to customize the design system.

## Purpose

- Centralizes the project's design tokens.
- Promotes consistency across components and layouts.
- Simplifies theme customization and maintenance.

## Key Variables

### 1. **Colors** 🎨

#### Light Theme Colors
```scss
$primary-light: #0056f0;  // Vibrant Blue
$secondary-light: #D4E5F9; // Soft Blue
$background-light: #FFFFFF; // White
$text-light: #212121; // Blackish Gray
$accent-light: #9b51e0; // Vibrant Purple
```

#### Dark Theme Colors
```scss
$primary-dark: #287bff; // Vibrant Blue
$secondary-dark: #3A3A3A; // Dark Charcoal
$background-dark: #202020; // Dark Gray
$text-dark: #F1F1F1; // Light Gray
$accent-dark: #bb86fc; // Vibrant Purple
```

#### Neutral Colors
```scss
$neutral-100: #f5f5f5;
$neutral-200: #e0e0e0;
$neutral-300: #bdbdbd;
$neutral-400: #9e9e9e;
$neutral-500: #616161;
$neutral-600: #424242;
```

### 2. **Typography** ✍️

#### Font Families
```scss
$font-primary: 'Roboto', sans-serif;
$font-secondary: 'Merriweather', serif;
```

#### Font Sizes
```scss
$font-size-xs: 0.75rem; // Extra Small
$font-size-sm: 0.875rem; // Small
$font-size-md: 1rem; // Medium
$font-size-lg: 1.25rem; // Large
$font-size-xl: 1.5rem; // Extra Large
$font-size-xxl: 2rem; // Double Extra Large
```

#### Font Weights
```scss
$font-weight-regular: 400;
$font-weight-medium: 500;
$font-weight-bold: 700;
```

#### Line Heights
```scss
$line-height-sm: 1.2;
$line-height-md: 1.5;
$line-height-lg: 1.75;
```

### 3. **Spacing** 📏

```scss
$spacing-0: 0;
$spacing-xs: 4px;
$spacing-sm: 8px;
$spacing-md: 16px;
$spacing-lg: 24px;
$spacing-xl: 32px;
$spacing-xxl: 48px;
```

### 4. **Breakpoints** 📱

```scss
$breakpoint-xs: 480px;  // Extra Small
$breakpoint-sm: 768px;  // Small
$breakpoint-md: 1024px; // Medium
$breakpoint-lg: 1200px; // Large
$breakpoint-xl: 1440px; // Extra Large
```

### 5. **Shadows** 🌟

```scss
$shadow-sm: 0px 1px 3px rgba(0, 0, 0, 0.1);
$shadow-md: 0px 3px 6px rgba(0, 0, 0, 0.1);
$shadow-lg: 0px 10px 20px rgba(0, 0, 0, 0.1);
$shadow-xl: 0px 15px 30px rgba(0, 0, 0, 0.2);
```

### 6. **Borders** 🔲

```scss
$border-radius-sm: 4px;
$border-radius-md: 8px;
$border-radius-lg: 16px;
$border-width: 1px;
```

### 7. **Z-Index** 📊

```scss
$z-index-low: 10;
$z-index-medium: 50;
$z-index-high: 100;
$z-index-top: 999;
```

### 8. **Transitions** 🎞️

```scss
$transition-fast: 0.2s ease-in-out;
$transition-medium: 0.5s ease-in-out;
$transition-slow: 1s ease-in-out;
```

## Customization

Modify these variables to adapt the design system to your specific project requirements. For example, to change the primary color:
```scss
$primary-light: #ff5733; // Update to a new primary color
```

## Example Usage

Variables can be directly used in SCSS files for consistent styling. For instance:
```scss
.button {
  background-color: $primary-light;
  color: $text-light;
  padding: $spacing-md;
  border-radius: $border-radius-md;
}

.header {
  font-family: $font-primary;
  font-size: $font-size-lg;
}
```

## Best Practices

1. **Do Not Hardcode Values:** Always use variables for colors, spacing, and fonts instead of hardcoding values.
2. **Keep Variables Organized:** Group similar variables (e.g., colors, typography) together for better readability.
3. **Use Descriptive Names:** Name variables clearly to reflect their purpose.

By leveraging the `_variables.scss` file, you can maintain a scalable and consistent design system across all LuminaBits projects.

