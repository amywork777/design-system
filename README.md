# Amy's Design System

A warm, cozy design system for personal tools and dashboards. Think: craft paper meets glass morphism, soft autumn palette, editorial but not corporate.

## Vibe

**Warm Paper + Soft Glass**

The aesthetic balances two ideas:
- **Craft paper warmth** — cream backgrounds, subtle grain textures, hand-picked serif headers
- **Modern glass panels** — frosted blur effects, soft shadows, rounded corners

It feels personal and homemade, not SaaS-y or startup-y. Like a well-loved notebook crossed with a cozy app.

## Color Palette

### Base Colors
| Name | Hex | Usage |
|------|-----|-------|
| Cream | `#fdfbf7` | Primary background |
| Warm White | `#fffefa` | Card/panel backgrounds |
| Ink | `#2c2416` | Primary text |
| Muted | `#6b5c4d` | Secondary text, labels |

### Accent Colors (Soft Autumn)
| Name | Hex | Usage |
|------|-----|-------|
| Terracotta | `#c4715b` | Primary accent, active states, links |
| Rust Soft | `#d4a088` | Hover states, highlights |
| Sage | `#8b9a7d` | Success, positive states |
| Dusty Rose | `#c9a8a0` | Secondary accent |
| Warm Gold | `#d4b483` | Warnings, special highlights |
| Muted Plum | `#9a8595` | Tertiary accent |

### Gradients
```css
/* Subtle page tint */
background: radial-gradient(ellipse at 20% 0%, rgba(212,160,136,0.08) 0%, transparent 50%),
            radial-gradient(ellipse at 80% 100%, rgba(196,113,91,0.06) 0%, transparent 50%),
            #fdfbf7;

/* Glass panel */
background: rgba(255,254,250,0.7);
backdrop-filter: blur(12px);
```

## Typography

### Font Stack
| Role | Font | Weight | Fallback |
|------|------|--------|----------|
| Headers | Fraunces | 500-700 | Georgia, serif |
| Body | IBM Plex Sans | 400-500 | system-ui, sans-serif |
| Code/Data | IBM Plex Mono | 400 | monospace |

### Import
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,500;9..144,600;9..144,700&family=IBM+Plex+Mono:wght@400;500&family=IBM+Plex+Sans:wght@400;500;600&display=swap" rel="stylesheet">
```

### Scale
```css
--text-xs: 0.75rem;    /* 12px */
--text-sm: 0.875rem;   /* 14px */
--text-base: 1rem;     /* 16px */
--text-lg: 1.125rem;   /* 18px */
--text-xl: 1.5rem;     /* 24px */
--text-2xl: 2rem;      /* 32px */
--text-3xl: 2.5rem;    /* 40px */
```

## Spacing & Radius

```css
--space-1: 0.25rem;   /* 4px */
--space-2: 0.5rem;    /* 8px */
--space-3: 0.75rem;   /* 12px */
--space-4: 1rem;      /* 16px */
--space-6: 1.5rem;    /* 24px */
--space-8: 2rem;      /* 32px */
--space-12: 3rem;     /* 48px */

--radius-sm: 8px;
--radius-md: 16px;
--radius-lg: 24px;
--radius-full: 9999px;
```

## Shadows

```css
/* Subtle lift */
--shadow-sm: 0 1px 2px rgba(44,36,22,0.04);

/* Card elevation */
--shadow-md: 0 4px 12px rgba(44,36,22,0.06), 
             0 1px 3px rgba(44,36,22,0.04);

/* Modal/overlay */
--shadow-lg: 0 8px 32px rgba(44,36,22,0.1), 
             0 2px 8px rgba(44,36,22,0.06);
```

## Components

### Glass Panel
```css
.panel {
  background: rgba(255,254,250,0.7);
  backdrop-filter: blur(12px);
  border: 1px solid rgba(44,36,22,0.06);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-md);
}
```

### Button (Primary)
```css
.button {
  background: var(--terracotta);
  color: white;
  padding: var(--space-2) var(--space-4);
  border-radius: var(--radius-full);
  font-family: 'IBM Plex Sans', sans-serif;
  font-weight: 500;
  border: none;
  cursor: pointer;
  transition: background 0.15s ease;
}
.button:hover {
  background: var(--rust-soft);
}
```

### Tag/Badge
```css
.tag {
  display: inline-flex;
  align-items: center;
  gap: var(--space-1);
  padding: var(--space-1) var(--space-2);
  background: rgba(196,113,91,0.12);
  color: var(--terracotta);
  border-radius: var(--radius-full);
  font-size: var(--text-xs);
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.02em;
}
```

### Input
```css
.input {
  background: rgba(255,254,250,0.8);
  border: 1px solid rgba(44,36,22,0.1);
  border-radius: var(--radius-md);
  padding: var(--space-3) var(--space-4);
  font-family: 'IBM Plex Sans', sans-serif;
  font-size: var(--text-base);
  color: var(--ink);
  transition: border-color 0.15s ease;
}
.input:focus {
  outline: none;
  border-color: var(--rust-soft);
}
```

## Texture

### Subtle Grain (Optional)
```css
.grain::before {
  content: '';
  position: fixed;
  inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.8' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)'/%3E%3C/svg%3E");
  opacity: 0.015;
  pointer-events: none;
  z-index: 9999;
}
```

## Usage

This system is used across:
- wiki.amypretzel.com (Amypedia)
- diary.amypretzel.com (Daily diary)
- content.amypretzel.com (Content calendar)
- stats.amypretzel.com (Life stats)
- home.amypretzel.com (Hub)

## License

Personal use. Feel free to adapt for your own projects.
