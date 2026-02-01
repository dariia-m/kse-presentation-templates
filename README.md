# KSE Presentation Templates

Presentation templates for Kyiv School of Economics (KSE) based on official brand guidelines.

## Folder Structure

```
├── LaTeX template/      # Beamer presentation template
├── Quarto template/     # Revealjs presentation template
└── Original docs/       # Original PowerPoint files and theme
```

## Brand Colors

| Color | Hex | Usage |
|-------|-----|-------|
| Primary (Navy) | `#003964` | Main headings, text |
| Blue (Cyan) | `#00BBCE` | Accents, links, highlights |
| Green | `#A7C539` | Success states, tips |
| Red | `#F15B43` | Alerts, important notes |
| Dark Red | `#D33E2C` | Alternative red |
| Yellow | `#E4E541` | Warnings |

## LaTeX Beamer Template

Located in `LaTeX template/`

### Files
- `kse-beamer-template.tex` - Main template file
- `logo_primary_color.png` - KSE logo
- `KSE_colours-01.png` - Color reference

### Usage
```bash
cd "LaTeX template"
pdflatex kse-beamer-template.tex
```

### Features
- 16:9 aspect ratio
- KSE logo on title slide
- Styled blocks (normal, alert, example)
- Custom commands: `\ksehighlight{}`, `\ksealert{}`, `\ksesuccess{}`
- Sample slides for academic presentations

## Quarto Revealjs Template

Located in `Quarto template/`

### Files
- `kse-revealjs-template.qmd` - Main Quarto document
- `kse-theme.scss` - Custom SCSS theme
- `kse-presentation-example.html` - Standalone HTML example (no Quarto needed)
- `logo_primary_color.png` - KSE logo
- `KSE_colours-01.png` - Color reference

### Usage (with Quarto)
```bash
cd "Quarto template"
quarto render kse-revealjs-template.qmd
```

### Usage (standalone HTML)
Open `kse-presentation-example.html` directly in a browser. No installation required.

### Features
- 16:9 aspect ratio
- Scrollable slides for overflow content
- Section headers with dark blue background
- Callout boxes (note, important, tip)
- Two-column layouts
- Math equations (KaTeX)
- Keyboard navigation (arrows, `o` for overview, `f` for fullscreen)

## Original Documents

Located in `Original docs/`

- `15-03-21-KSE.PPTX` - Original PowerPoint presentation
- `KSE-Presentation-Web-16x9-Arial (2).thmx` - PowerPoint theme file
- Brand assets (logo, color palette)
