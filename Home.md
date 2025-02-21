

# SVG Scout

SVG Scout is a Visual Studio Code extension that helps you discover and manage SVG icons in your project. It scans your codebase for inline SVG icons and presents them in a visual grid, making it easy to find and navigate to specific icons.

[Install from VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=julianlires.svg-scout)

## Overview

SVG Scout simplifies the process of managing and finding SVG icons in your codebase. Whether your icons are inline SVGs in React components, Vue files, or plain HTML, SVG Scout will find them and present them in an intuitive visual interface.

## Key Features

- 🔍 **Smart Scanning**: Scans your project for inline SVG icons across multiple file types
- 📊 **Visual Grid Layout**: Displays all icons in an easy-to-browse grid
- 🔗 **Quick Navigation**: Click to instantly jump to the source file containing the icon
- 🚫 **Git-Aware**: Respects your .gitignore patterns to avoid scanning unnecessary files
- 💻 **Framework Support**: Works with React, Vue, and vanilla HTML files
- 🔎 **Search Functionality**: Filter icons to quickly find what you need

## Supported File Types

SVG Scout searches for inline SVG icons in:
- `.jsx` and `.tsx` (React files)
- `.js` and `.ts` (JavaScript/TypeScript files)
- `.html` (HTML files)
- `.vue` (Vue files)
- `.svg` (SVG files)

## Usage

1. Open your project in VS Code
2. Access SVG Scout in one of these ways:
   - Press `Ctrl+Shift+P` (Windows/Linux) or `Cmd+Shift+P` (macOS)
   - Type "Show Icons List" and press Enter
   - Or use the "SVG Scout: Show Icons List" command from the command palette

## Features in Detail

### Visual Grid Layout
- Each SVG is displayed in a grid cell
- Hover over an icon to see a larger preview
- Click an icon to navigate to its source file
- Icons maintain their original appearance
- Search bar for quick filtering

### Smart Scanning
- Automatically detects inline SVGs in your code
- Respects your project's `.gitignore` patterns
- Handles both standalone SVG files and inline SVGs
- Preserves SVG attributes and styling

## Requirements

- Visual Studio Code version 1.85.0 or higher
- A workspace containing SVG icons

## Contributing

We welcome contributions! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests

Visit our [GitHub repository](https://github.com/julianlires/svg-scout) to contribute.

## License

This extension is licensed under the [MIT License](LICENSE).

---

For more information, visit:
- [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=julianlires.svg-scout)
- [GitHub Repository](https://github.com/julianlires/svg-scout)
- [Issue Tracker](https://github.com/julianlires/svg-scout/issues)
