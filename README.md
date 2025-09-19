# Türkiye AI Monitor 2025

**Ipsos Turkey AI Monitor** - Interactive data visualization of Turkey's AI landscape

## Overview

This project presents Turkey's AI landscape through an interactive scroll-driven storytelling experience. Built using the Odyssey framework, it visualizes AI awareness, adoption, and sentiment data across 20 key metrics.

## Features

- **Interactive Data Visualization**: 100-dot animations that split and merge based on AI metrics
- **Scroll-Driven Storytelling**: Narrative unfolds as users scroll through the page
- **Professional Design**: McKinsey-style presentation with Ipsos branding
- **Responsive Layout**: Works across desktop and mobile devices

## Data Sources

- **Primary Dataset**: `turkey_ai_monitor_refined_20steps.csv` - 20 key AI metrics
- **Narrative**: `aiquestions.md` - Story structure and insights
- **Visualization**: `data.csv` - Odyssey framework formatted data

## Quick Start

### Option 1: Using npm (Recommended)

```bash
npm install
npm run dev
```

### Option 2: Using npx serve

```bash
npx serve .
```

### Option 3: Using Python

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Project Structure

```
ipsos/
├── index.html          # Main HTML file with narrative and styling
├── index.js            # Odyssey framework JavaScript
├── data.csv            # Visualization data (Odyssey format)
├── turkey_ai_monitor_refined_20steps.csv  # Source AI data
├── aiquestions.md      # Story narrative
├── package.json        # Node.js dependencies
└── images/             # Logo assets
```

## Deployment

### GitHub Pages

1. Create a new repository on GitHub
2. Push this code to the repository
3. Enable GitHub Pages in repository settings
4. Select source branch (usually `main`)

### Netlify

1. Connect your GitHub repository to Netlify
2. Set build command: `npm install`
3. Set publish directory: `.` (root)
4. Deploy

### Vercel

1. Import project from GitHub
2. No build configuration needed (static site)
3. Deploy

## Customization

### Updating Data

1. Modify `turkey_ai_monitor_refined_20steps.csv` with new data
2. Update `data.csv` to match Odyssey format
3. Adjust narrative in `index.html` sections

### Styling

- Colors are defined in CSS variables at the top of `index.html`
- Ipsos brand colors: `--ipsos-niagara`, `--ipsos-deep-teal`, `--story-blue`
- Footer styling can be customized in the footer section

## Technical Details

- **Framework**: Odyssey (scroll-driven storytelling)
- **Data Format**: CSV with `measure,comparison,group,value` structure
- **Styling**: Custom CSS with Ipsos brand guidelines
- **Dependencies**: Minimal - only `serve` for local development

## License

This project is created for Ipsos Turkey AI Monitor 2025.

## Contact

For questions about this visualization, contact the Ipsos Turkey AI Monitor team.
