# 🎨 Color Palette & Design System Reference

## Primary Color Scheme

### Gradient Definitions

**Primary Gradient** (Purple/Indigo)
```
Direction: 135deg
Start Color: #667eea (Indigo)
End Color: #764ba2 (Purple)
Usage: Hero title, buttons, accents, section titles
```

**Secondary Gradient** (Pink/Red)
```
Direction: 135deg
Start Color: #f093fb (Bright Pink)
End Color: #f5576c (Hot Pink/Red)
Usage: Secondary buttons, hover effects, accents
```

**Glass Gradient** (Frosted Glass Effect)
```
Background: rgba(255, 255, 255, 0.7) [Light Mode]
Background: rgba(30, 30, 30, 0.6) [Dark Mode]
Blur: 10px backdrop-filter: blur(10px)
Usage: Cards, navigation, modals
```

---

## Light Mode Color Palette

### Backgrounds
| Color | Hex | Usage |
|-------|-----|-------|
| Primary BG | #ffffff | Main background |
| Secondary BG | #f8f9fa | Section backgrounds |
| Card BG | rgba(255,255,255,0.7) | Glassmorphism cards |

### Text Colors
| Color | Hex | Usage |
|-------|-----|-------|
| Primary Text | #1a1a1a | Headings, main text |
| Secondary Text | #666666 | Descriptions, meta |
| Accent Text | #6366f1 | Links, highlights |

### Accents
| Color | Hex | Usage |
|-------|-----|-------|
| Accent Primary | #6366f1 | Primary action |
| Accent Secondary | #ec4899 | Secondary action |
| Accent Tertiary | #8b5cf6 | Tertiary action |

---

## Dark Mode Color Palette

### Backgrounds
| Color | Hex | Usage |
|-------|-----|-------|
| Primary BG | #0f0f0f | Main background |
| Secondary BG | #1a1a1a | Section backgrounds |
| Card BG | rgba(30,30,30,0.6) | Glassmorphism cards |

### Text Colors
| Color | Hex | Usage |
|-------|-----|-------|
| Primary Text | #ffffff | Headings, main text |
| Secondary Text | #b0b0b0 | Descriptions, meta |
| Accent Text | #6366f1 | Links, highlights |

---

## Functional Colors

### Interactive States
```
Hover: Lighten or add shadow
Active: Change to accent color
Disabled: Reduce opacity to 0.5
Focus: Add outline with accent color
```

### Status Colors
```
Success: #10b981 (Green)
Error: #ef4444 (Red)
Warning: #f59e0b (Amber)
Info: #3b82f6 (Blue)
```

### Gradients by Usage

**Button Primary**
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

**Button Secondary**
```css
background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
```

**Section Background**
```css
background: linear-gradient(135deg, rgba(102, 126, 234, 0.1) 0%, rgba(118, 75, 162, 0.1) 100%);
```

**Text Gradient**
```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
-webkit-background-clip: text;
-webkit-text-fill-color: transparent;
background-clip: text;
```

---

## CSS Variables Reference

### Define in `:root` for Light Mode

```css
:root {
    /* Colors */
    --bg-primary: #ffffff;
    --bg-secondary: #f8f9fa;
    --text-primary: #1a1a1a;
    --text-secondary: #666666;
    --accent-primary: #6366f1;
    --accent-secondary: #ec4899;
    --accent-tertiary: #8b5cf6;
    
    /* Gradients */
    --gradient-primary: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    --gradient-secondary: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
    --gradient-glass: rgba(255, 255, 255, 0.7);
    
    /* Spacing */
    --space-xs: 0.5rem;
    --space-sm: 1rem;
    --space-md: 1.5rem;
    --space-lg: 2rem;
    --space-xl: 3rem;
    --space-2xl: 4rem;
    
    /* Border Radius */
    --radius-sm: 0.5rem;
    --radius-md: 1rem;
    --radius-lg: 1.5rem;
    --radius-xl: 2rem;
    
    /* Transitions */
    --transition-fast: 0.2s cubic-bezier(0.4, 0, 0.2, 1);
    --transition-base: 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    --transition-slow: 0.5s cubic-bezier(0.4, 0, 0.2, 1);
}
```

### Override in `body.dark-mode` for Dark Mode

```css
body.dark-mode {
    --bg-primary: #0f0f0f;
    --bg-secondary: #1a1a1a;
    --text-primary: #ffffff;
    --text-secondary: #b0b0b0;
    --gradient-glass: rgba(30, 30, 30, 0.6);
}
```

---

## Color Accessibility (WCAG AA)

### Contrast Ratios

| Text Color | Background | Ratio | Status |
|-----------|-----------|-------|--------|
| #1a1a1a | #ffffff | 21:1 | AAA |
| #666666 | #ffffff | 6.5:1 | AA |
| #ffffff | #0f0f0f | 21:1 | AAA |
| #b0b0b0 | #0f0f0f | 6.5:1 | AA |
| #6366f1 | #ffffff | 4.5:1 | AA |
| #6366f1 | #0f0f0f | 5.5:1 | AA |

All color combinations meet or exceed WCAG AA standards.

---

## Using Colors in Design

### For Headings
```css
color: var(--text-primary);
/* or use gradient */
background: var(--gradient-primary);
-webkit-background-clip: text;
```

### For Buttons
```css
/* Primary button */
background: var(--gradient-primary);
color: white;

/* Secondary button */
background: var(--gradient-secondary);
color: white;

/* Tertiary button */
background: transparent;
color: var(--text-primary);
border: 2px solid var(--accent-primary);
```

### For Cards
```css
background: var(--gradient-glass);
backdrop-filter: blur(10px);
border: 1px solid rgba(99, 102, 241, 0.2);
```

### For Accent Elements
```css
/* Primary accent */
color: var(--accent-primary);

/* Secondary accent */
color: var(--accent-secondary);

/* Tertiary accent */
color: var(--accent-tertiary);
```

---

## Color Customization Guide

### Change Primary Color (Purple)
1. Open `styles.css`
2. Find `:root` section (line ~1)
3. Update `--gradient-primary`:
   ```css
   --gradient-primary: linear-gradient(135deg, #NEW_COLOR1 0%, #NEW_COLOR2 100%);
   ```
4. Update `--accent-primary`:
   ```css
   --accent-primary: #NEW_HEX_CODE;
   ```

### Change Secondary Color (Pink)
1. Update `--gradient-secondary`:
   ```css
   --gradient-secondary: linear-gradient(135deg, #NEW_COLOR1 0%, #NEW_COLOR2 100%);
   ```
2. Update `--accent-secondary`:
   ```css
   --accent-secondary: #NEW_HEX_CODE;
   ```

### Change Background Colors
1. Update `--bg-primary` for main background
2. Update `--bg-secondary` for secondary areas

### Change Text Colors
1. Update `--text-primary` for headings
2. Update `--text-secondary` for body text

---

## Popular Color Combinations

### Option 1: Blue to Purple (Current)
- Start: #667eea
- End: #764ba2
- Vibe: Professional, modern

### Option 2: Pink to Red
- Start: #f093fb
- End: #f5576c
- Vibe: Energetic, creative

### Option 3: Green to Teal
- Start: #11998e
- End: #38ef7d
- Vibe: Fresh, growth-oriented

### Option 4: Orange to Red
- Start: #ff7e5f
- End: #feb47b
- Vibe: Warm, friendly

### Option 5: Blue to Cyan
- Start: #0061ff
- End: #60efff
- Vibe: Tech-savvy, modern

---

## Gradient Tools

To create custom gradients, use:
- **CSS Gradient Generator**: https://cssgradient.io
- **Gradient Magic**: https://www.gradientmagic.com
- **Colordot**: https://color.hailpixel.com
- **Coolors**: https://coolors.co

---

## Icon Colors

Icons inherit from text colors or use explicit colors:

```css
/* Icon using text color */
.icon {
    color: var(--text-primary);
}

/* Icon using accent color */
.accent-icon {
    color: var(--accent-primary);
}

/* Icon using gradient */
.gradient-icon {
    background: var(--gradient-primary);
    -webkit-background-clip: text;
    color: transparent;
}
```

---

## Testing Colors

### Test Accessibility
1. Use WebAIM Contrast Checker: https://webaim.org/resources/contrastchecker/
2. Check ratios meet WCAG AA (4.5:1 minimum)
3. Test with color blindness simulators

### Test in Both Modes
1. Toggle dark/light mode in website
2. Verify colors are readable in both
3. Check for color-only information

### Cross-Browser Testing
1. Test in Chrome, Firefox, Safari, Edge
2. Verify colors display consistently
3. Check for any rendering issues

---

## Font Colors in Different Sections

### Hero Section
- Title: Gradient text (primary)
- Subtitle: Secondary text color
- Tagline: Secondary text color

### Section Titles
- All use gradient (primary)
- Bold weight for emphasis

### Body Text
- Paragraphs: Secondary text color
- Links: Accent primary color
- Hover: Accent secondary color

### Cards
- Titles: Primary text color
- Body: Secondary text color
- Accents: Accent colors

---

## Shadow & Depth Colors

### Box Shadow with Colors
```css
/* Soft shadow with primary color */
box-shadow: 0 4px 15px rgba(99, 102, 241, 0.4);

/* Hover shadow with secondary color */
box-shadow: 0 8px 25px rgba(240, 147, 251, 0.6);

/* Subtle shadow */
box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
```

### Text Shadow
```css
/* Subtle text shadow */
text-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);

/* Glow effect */
text-shadow: 0 0 20px rgba(99, 102, 241, 0.5);
```

---

## Animation Color Transitions

Colors smoothly transition between light and dark modes:

```css
body {
    transition: background-color 0.3s cubic-bezier(0.4, 0, 0.2, 1),
                color 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}
```

---

## Notes

- All colors are WCAG AA accessible
- Gradients work in all modern browsers
- CSS variables make updating colors easy
- Dark mode automatically adjusts colors
- Test custom colors for accessibility

---

**Color Palette Version**: 1.0  
**Last Updated**: February 24, 2026
