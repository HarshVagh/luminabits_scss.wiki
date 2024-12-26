# Directory Structure 🗂️

The `luminabits_scss` library is organized to promote modularity and ease of maintenance. Below is an overview of the directory structure:

```
luminabits_scss/
├── dist/                      # Compiled CSS files
│   └── main.css               # Main compiled CSS file
├── src/                       # Source SCSS files
│   ├── base/                  # Base styles (resets, typography)
│   │   ├── _reset.scss        # CSS reset styles
│   │   ├── _typography.scss   # Typography styles
│   ├── components/            # Component-specific styles (buttons, cards)
│   │   ├── _buttons.scss      # Styles for buttons
│   │   ├── _cards.scss        # Styles for card components
│   ├── layouts/               # Layout styles (grid, header)
│   │   ├── _grid.scss         # Grid system styles
│   │   ├── _header.scss       # Header styles
│   ├── themes/                # Theme styles (dark, light)
│   │   ├── _dark.scss         # Styles for dark theme
│   │   ├── _light.scss        # Styles for light theme
│   ├── utilities/             # Utility classes and mixins
│   │   ├── _mixins.scss       # Reusable mixins
│   │   ├── _variables.scss    # SCSS variables
│   └── main.scss              # Main SCSS file importing all partials
├── LICENSE                    # License information
└── package.json               # Project metadata and dependencies
```

### Folder Details

- **dist/**: Contains the compiled CSS files ready for production use.
- **src/**: Houses all source SCSS files, organized into subdirectories for better modularity:
  - **base/**:
    - `_reset.scss`: CSS reset styles for consistent rendering across browsers.
    - `_typography.scss`: Typography settings including fonts and text styles.
  - **components/**:
    - `_buttons.scss`: Contains styles for buttons.
    - `_cards.scss`: Defines styles for card components.
  - **layouts/**:
    - `_grid.scss`: Styles for creating responsive grid systems.
    - `_header.scss`: Header styles including navigation bar.
  - **themes/**:
    - `_dark.scss`: Styles for the dark theme.
    - `_light.scss`: Styles for the light theme.
  - **utilities/**:
    - `_mixins.scss`: Contains reusable SCSS mixins.
    - `_variables.scss`: Defines SCSS variables for colors, spacing, and more.
  - **main.scss**: The primary SCSS file that imports all other partials; serves as the entry point for compilation.
- **LICENSE**: Contains the MIT license under which this project is distributed.
- **package.json**: Includes metadata about the project, such as its name, version, and dependencies.

This structured approach ensures that styles are modular, maintainable, and scalable across various projects within the LuminaBits suite.

