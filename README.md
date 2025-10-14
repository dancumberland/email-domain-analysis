# Email Domain Distribution Analysis

An interactive data visualization that analyzes and displays email domain distribution across 12,705 subscribers using an elegant sunburst chart with drill-down capabilities.

🔗 **[Live Demo](https://dancumberland.github.io/email-domain-analysis/)**

![Email Domain Analysis Screenshot](https://img.shields.io/badge/subscribers-12%2C705-blue) ![Domains](https://img.shields.io/badge/domains-5%2C932-green) ![Gmail Users](https://img.shields.io/badge/gmail-30.3%25-orange)

## Features

### 📊 Interactive Sunburst Visualization
- **Hierarchical data display** showing category-level and domain-level breakdowns
- **Click to drill down** into any category to see individual domains
- **Double-click to zoom out** back to the overview
- **Hover tooltips** with detailed subscriber counts
- **Smooth animations** and responsive design

### 🔍 Smart Categorization
Automatically categorizes domains into meaningful groups:
- **Personal Email** (Gmail, Yahoo, Hotmail, Outlook, etc.)
- **Business (US)** - US-based business domains
- **Business (Non-US)** - International business domains
- **Education** (.edu domains)
- **Government** (.gov, .mil domains)
- **Other Global** - Uncategorized international domains

### 🎯 Detail Panel
- **Searchable domain list** with real-time filtering
- **Visual bar charts** showing relative subscriber counts
- **Performance optimized** - initially loads top 100 domains with "Show all" option
- **Responsive layout** that works on all screen sizes
- **Domain highlighting** on click for easy identification

### ⚡ Performance Optimizations
- **Lazy loading** - Renders top 100 domains initially for categories with thousands of entries
- **Debounced search** - 150ms delay prevents lag while typing
- **RequestAnimationFrame** - Smooth DOM updates
- **ResizeObserver** - Automatic chart resizing on layout changes
- **Fragment-based rendering** - Efficient DOM manipulation

## Technology Stack

- **Plotly.js** - Interactive sunburst chart visualization
- **Vanilla JavaScript** - No framework dependencies
- **CSS Flexbox** - Responsive split-pane layout
- **GitHub Pages** - Static site hosting

## Data Structure

The visualization expects a `domain_analysis.json` file with the following structure:

```json
[
  {
    "domain": "gmail.com",
    "count": 3844
  },
  {
    "domain": "yahoo.com",
    "count": 652
  }
]
```

## Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/dancumberland/email-domain-analysis.git
   cd email-domain-analysis
   ```

2. **Serve locally** (required for JSON loading)
   ```bash
   python3 -m http.server 8000
   ```

3. **Open in browser**
   ```
   http://localhost:8000
   ```

## File Structure

```
email-domain-analysis/
├── index.html              # Main visualization page
├── domain_analysis.json    # Email domain data
└── README.md              # This file
```

## Key Statistics

- **Total Subscribers**: 12,705
- **Unique Domains**: 5,932
- **Gmail Users**: 30.3%
- **Largest Category**: Personal Email (5,464 subscribers)
- **Most Domains**: Business (US) with 3,879 unique domains

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Notes

For categories with thousands of domains (like Business US with 3,879 domains):
- Initial render shows top 100 domains
- Click "Show all X domains" to load the complete list
- Search functionality works across all domains regardless of display limit

## Customization

### Updating Data
Replace `domain_analysis.json` with your own domain data following the same structure.

### Modifying Categories
Edit the `categorizeDomain()` function in `index.html` to adjust categorization logic:

```javascript
function categorizeDomain(domain) {
    if (personalDomains.has(domain)) {
        return 'Personal Email';
    }
    // Add your custom logic here
}
```

### Styling
All styles are embedded in `index.html` within the `<style>` tag. Key CSS classes:
- `.detail-panel` - Right sidebar styling
- `.detail-row` - Individual domain row styling
- `.sunburst-chart` - Main chart container

## Credits

**Data visualization by Dan Cumberland**  
[Dan Cumberland Labs](https://dancumberlandlabs.com)

## License

MIT License - Feel free to use and modify for your own projects.

## Changelog

### v1.0.0 (October 2025)
- Initial release with interactive sunburst chart
- Split-pane layout with detail panel
- Performance optimizations for large datasets
- Responsive design with mobile support
- Search and filtering capabilities
