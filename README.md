# Lumina Dashboard Kit

A sleek, single-file dashboard boilerplate featuring Tailwind CSS, Lucide Icons, and Chart.js with dynamic theming, primary color customization, and dark/light mode support out of the box.

## Features

- **Single File** - Everything in one `index.html` - no build step required
- **Tailwind CSS** - Utility-first CSS via CDN with custom configuration
- **Lucide Icons** - Beautiful, consistent icon set
- **Chart.js** - Responsive, interactive charts
- **Dynamic Theming**
  - 7 primary color presets (Indigo, Violet, Blue, Teal, Emerald, Rose, Amber)
  - Dark/Light mode with system preference detection
  - All preferences persist in localStorage
- **Responsive Design** - Mobile-first with collapsible sidebar
- **Modern UI** - Clean, professional aesthetic

## Quick Start

1. Download `index.html`
2. Open in your browser
3. That's it!

## Customization

### Primary Colors

Click the palette icon in the top bar to select from 7 color presets. Your choice is saved automatically.

### Adding New Colors

Edit the `colorPalettes` object in the script section:

```javascript
const colorPalettes = {
  // Add your custom color
  mycolor: {
    50: "#...",
    100: "#...",
    // ... through 950
    500: "#your-main-color",
  },
};
```

Then add a button in the color picker dropdown:

```html
<button
  class="color-option w-6 h-6 rounded-full"
  style="background-color: #your-main-color"
  data-color="mycolor"
  title="My Color"
></button>
```

### Modifying Charts

Charts are configured in the `initCharts()` function. Refer to the [Chart.js documentation](https://www.chartjs.org/docs/) for all options.

## Tech Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| Tailwind CSS | Latest (CDN) | Styling |
| Lucide Icons | Latest (CDN) | Icons |
| Chart.js | Latest (CDN) | Charts |

## Browser Support

Works in all modern browsers. IE is not supported.

## License

MIT License - feel free to use for personal and commercial projects.
