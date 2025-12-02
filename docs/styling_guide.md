# TrendScout Frontend Styling Guide

## Design Philosophy

**"Professional simplicity with data-driven clarity"**

TrendScout's visual design reflects our core users - freelance marketers who need professional, trustworthy tools that make complex data instantly understandable. Every design decision prioritizes clarity, efficiency, and professionalism while maintaining approachability.

### Core Design Principles

1. **Data First, Chrome Second**: The interface should fade into the background, letting insights and data take center stage
2. **Progressive Disclosure**: Don't overwhelm users; reveal complexity only when needed
3. **Trust Through Design**: Professional appearance builds confidence in data accuracy
4. **Mobile-Responsive by Default**: Freelancers work anywhere - our design must too
5. **Accessibility is Non-Negotiable**: WCAG 2.1 AA compliance minimum

## Brand Identity

### Brand Personality
- **Professional**: Enterprise-quality appearance at freelancer prices
- **Approachable**: Not intimidating or overly technical
- **Efficient**: Clean, uncluttered, focused on productivity
- **Modern**: Current design trends without being trendy
- **Trustworthy**: Consistent, reliable, accurate

### Logo & Branding
```css
/* Logo variations */
.logo-primary { /* Full logo with text */ }
.logo-mark { /* Icon only for mobile/compact views */ }
.logo-inverse { /* White version for dark backgrounds */ }
```

## Color System

### Primary Palette

```css
:root {
  /* Core Brand Colors - See color-palette.html for visual reference */
  --color-charcoal: #2C3E50;      /* Primary dark - headers, main CTAs */
  --color-denim: #3A6E8F;          /* Primary blue - interactive elements */
  --color-aqua: #82C6D9;           /* Light accent - highlights, active states */
  --color-ivory: #F5F5F0;          /* Primary background - warm off-white */
  
  /* Extended Palette */
  --color-slate-dark: #1A252F;    /* Darker variant for high contrast */
  --color-denim-dark: #2A526B;    /* Deeper blue for hover states */
  --color-aqua-light: #A8D8E8;    /* Lighter aqua for subtle backgrounds */
  --color-cream: #FAFAF8;         /* Lightest background option */
  
  /* Semantic Colors */
  --color-success: #52C41A;       /* Positive sentiment, success states */
  --color-warning: #FAAD14;       /* Neutral sentiment, warnings */
  --color-danger: #FF4D4F;        /* Negative sentiment, errors */
  --color-info: #1890FF;          /* Informational messages */
  
  /* Sentiment Colors (for data visualization) */
  --sentiment-positive: #52C41A;   /* Green - positive mentions */
  --sentiment-neutral: #FAAD14;    /* Amber - neutral mentions */
  --sentiment-negative: #FF4D4F;   /* Red - negative mentions */
  
  /* Text Colors */
  --text-primary: #2C3E50;        /* Primary text - charcoal */
  --text-secondary: #5A6C7D;      /* Secondary text */
  --text-light: #8B9AAB;          /* Muted text */
  --text-inverse: #FFFFFF;        /* White text on dark backgrounds */
  
  /* Neutral Grays */
  --color-gray-50: #FAFAFA;       /* Light backgrounds */
  --color-gray-100: #F5F5F5;      /* Card backgrounds */
  --color-gray-200: #E2E8F0;      /* Borders */
  --color-gray-300: #CBD5E1;      /* Disabled states */
  --color-gray-400: #94A3B8;      /* Placeholder text */
  --color-gray-500: #64748B;      /* Secondary text */
  --color-gray-600: #475569;      /* Icon color */
  --color-gray-700: #334155;      /* Body text */
  --color-gray-800: #1E293B;      /* Headers */
  --color-gray-900: #0F172A;      /* Darkest text */
}
```

### Dark Mode Palette

```css
[data-theme="dark"] {
  --color-background: #1A252F;     /* Deep slate - based on slate-dark */
  --color-surface: #2C3E50;        /* Card backgrounds - charcoal */
  --color-surface-hover: #3A6E8F;  /* Hover states - denim */
  --color-border: #475569;         /* Borders */
  --color-text-primary: #F5F5F0;   /* Primary text - ivory */
  --color-text-secondary: #A8D8E8; /* Secondary text - light aqua */
  --color-text-muted: #8B9AAB;     /* Muted text */
}
```

### Color Usage Guidelines

- **Primary Actions**: Use `--color-charcoal` for main CTAs and important buttons
- **Interactive Elements**: Use `--color-denim` for links, secondary buttons, and interactive components
- **Highlights & Accents**: Use `--color-aqua` sparingly for active states and drawing attention
- **Backgrounds**: Use `--color-ivory` as primary background for warmth without sacrificing professionalism
- **Data Visualization**: Use sentiment colors consistently across all charts
- **Status Indicators**: Success/warning/danger for system states
- **Text Hierarchy**: Charcoal for headers, text-secondary for body, text-light for muted content
- **Accessibility**: All color combinations maintain WCAG AA standards (4.5:1 for normal text, 3:1 for large text)

## Typography

### Font Stack

```css
:root {
  /* Primary Font - Clean, professional, excellent readability */
  --font-primary: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', 
                  'Roboto', 'Oxygen', 'Ubuntu', 'Cantarell', 'Fira Sans', 
                  'Droid Sans', 'Helvetica Neue', sans-serif;
  
  /* Monospace - For data, codes, IDs */
  --font-mono: 'JetBrains Mono', 'SF Mono', 'Monaco', 'Inconsolata', 
               'Courier New', monospace;
  
  /* Display Font - For marketing pages only */
  --font-display: 'Poppins', var(--font-primary);
}
```

### Type Scale

```css
:root {
  /* Font Sizes - Perfect Fourth Scale (1.333) */
  --text-xs: 0.75rem;     /* 12px - Labels, captions */
  --text-sm: 0.875rem;    /* 14px - Secondary text */
  --text-base: 1rem;      /* 16px - Body text */
  --text-lg: 1.125rem;    /* 18px - Lead text */
  --text-xl: 1.333rem;    /* 21px - Section headers */
  --text-2xl: 1.777rem;   /* 28px - Page headers */
  --text-3xl: 2.369rem;   /* 38px - Main headers */
  --text-4xl: 3.157rem;   /* 50px - Hero text */
  
  /* Line Heights */
  --leading-tight: 1.25;
  --leading-normal: 1.5;
  --leading-relaxed: 1.75;
  
  /* Font Weights */
  --font-normal: 400;
  --font-medium: 500;
  --font-semibold: 600;
  --font-bold: 700;
}
```

### Typography Components

```css
/* Headings */
.h1 {
  font-size: var(--text-3xl);
  font-weight: var(--font-bold);
  line-height: var(--leading-tight);
  color: var(--color-gray-900);
  letter-spacing: -0.02em;
}

.h2 {
  font-size: var(--text-2xl);
  font-weight: var(--font-semibold);
  line-height: var(--leading-tight);
  color: var(--color-gray-800);
  letter-spacing: -0.01em;
}

.h3 {
  font-size: var(--text-xl);
  font-weight: var(--font-semibold);
  line-height: var(--leading-normal);
  color: var(--color-gray-800);
}

/* Body Text */
.body-large {
  font-size: var(--text-lg);
  line-height: var(--leading-relaxed);
  color: var(--color-gray-700);
}

.body-regular {
  font-size: var(--text-base);
  line-height: var(--leading-normal);
  color: var(--color-gray-700);
}

.body-small {
  font-size: var(--text-sm);
  line-height: var(--leading-normal);
  color: var(--color-gray-600);
}

/* Data Text */
.metric-value {
  font-family: var(--font-mono);
  font-size: var(--text-2xl);
  font-weight: var(--font-bold);
  letter-spacing: -0.01em;
}

.metric-label {
  font-size: var(--text-xs);
  font-weight: var(--font-medium);
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--color-gray-500);
}
```

## Spacing System

### Base Unit System

```css
:root {
  /* 8px base unit for consistent spacing */
  --space-0: 0;
  --space-1: 0.25rem;   /* 4px */
  --space-2: 0.5rem;    /* 8px */
  --space-3: 0.75rem;   /* 12px */
  --space-4: 1rem;      /* 16px */
  --space-5: 1.25rem;   /* 20px */
  --space-6: 1.5rem;    /* 24px */
  --space-8: 2rem;      /* 32px */
  --space-10: 2.5rem;   /* 40px */
  --space-12: 3rem;     /* 48px */
  --space-16: 4rem;     /* 64px */
  --space-20: 5rem;     /* 80px */
  --space-24: 6rem;     /* 96px */
  --space-32: 8rem;     /* 128px */
}
```

### Component Spacing

```css
/* Card Padding */
.card {
  padding: var(--space-6);
}

.card-compact {
  padding: var(--space-4);
}

/* Section Spacing */
.section {
  padding-top: var(--space-16);
  padding-bottom: var(--space-16);
}

/* Form Spacing */
.form-group {
  margin-bottom: var(--space-6);
}

.form-label {
  margin-bottom: var(--space-2);
}

/* Button Group Spacing */
.button-group {
  gap: var(--space-3);
}
```

## Component Library

### Buttons

```css
/* Base Button */
.btn {
  font-family: var(--font-primary);
  font-weight: var(--font-medium);
  font-size: var(--text-sm);
  padding: var(--space-2) var(--space-4);
  border-radius: var(--radius-md);
  transition: all 150ms ease;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--space-2);
  border: 1px solid transparent;
  line-height: 1.5;
}

/* Button Variants */
.btn-primary {
  background-color: var(--color-charcoal);
  color: white;
  box-shadow: 0 1px 2px 0 rgb(0 0 0 / 0.05);
}

.btn-primary:hover {
  background-color: var(--color-slate-dark);
  box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.1);
}

.btn-secondary {
  background-color: white;
  color: var(--color-denim);
  border-color: var(--color-denim);
}

.btn-ghost {
  background-color: transparent;
  color: var(--color-charcoal);
}

/* Button Sizes */
.btn-sm {
  padding: var(--space-1) var(--space-3);
  font-size: var(--text-xs);
}

.btn-lg {
  padding: var(--space-3) var(--space-6);
  font-size: var(--text-base);
}

/* Button States */
.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-loading {
  color: transparent;
  position: relative;
}

.btn-loading::after {
  content: "";
  position: absolute;
  width: 16px;
  height: 16px;
  border: 2px solid currentColor;
  border-radius: 50%;
  border-top-color: transparent;
  animation: spin 0.6s linear infinite;
}
```

### Cards

```css
.card {
  background: white;
  border-radius: var(--radius-lg);
  border: 1px solid var(--color-gray-200);
  padding: var(--space-6);
  box-shadow: 0 1px 3px 0 rgb(0 0 0 / 0.1);
}

.card-hover {
  transition: all 200ms ease;
  cursor: pointer;
}

.card-hover:hover {
  box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1);
  transform: translateY(-2px);
}

/* Metric Cards */
.metric-card {
  background: white;
  border-radius: var(--radius-lg);
  padding: var(--space-5);
  border: 1px solid var(--color-gray-200);
}

.metric-card-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: var(--space-3);
}

.metric-card-value {
  font-size: var(--text-3xl);
  font-weight: var(--font-bold);
  color: var(--color-gray-900);
  line-height: 1;
}

.metric-card-change {
  display: inline-flex;
  align-items: center;
  gap: var(--space-1);
  font-size: var(--text-sm);
  font-weight: var(--font-medium);
  padding: var(--space-1) var(--space-2);
  border-radius: var(--radius-full);
}

.metric-card-change.positive {
  color: var(--color-success);
  background: rgba(76, 175, 80, 0.1);
}

.metric-card-change.negative {
  color: var(--color-danger);
  background: rgba(244, 67, 54, 0.1);
}
```

### Forms

```css
/* Input Fields */
.input {
  width: 100%;
  padding: var(--space-2) var(--space-3);
  font-size: var(--text-base);
  border: 1px solid var(--color-gray-300);
  border-radius: var(--radius-md);
  background: white;
  transition: all 150ms ease;
}

.input:focus {
  outline: none;
  border-color: var(--color-denim);
  box-shadow: 0 0 0 3px rgba(58, 110, 143, 0.1);
}

.input-error {
  border-color: var(--color-danger);
}

.input-error:focus {
  box-shadow: 0 0 0 3px rgba(244, 67, 54, 0.1);
}

/* Labels */
.label {
  display: block;
  font-size: var(--text-sm);
  font-weight: var(--font-medium);
  color: var(--color-gray-700);
  margin-bottom: var(--space-2);
}

.label-required::after {
  content: " *";
  color: var(--color-danger);
}

/* Help Text */
.help-text {
  font-size: var(--text-xs);
  color: var(--color-gray-500);
  margin-top: var(--space-1);
}

.error-text {
  font-size: var(--text-xs);
  color: var(--color-danger);
  margin-top: var(--space-1);
}
```

### Data Visualization

```css
/* Chart Container */
.chart-container {
  background: white;
  border-radius: var(--radius-lg);
  padding: var(--space-6);
  border: 1px solid var(--color-gray-200);
}

.chart-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: var(--space-4);
}

.chart-title {
  font-size: var(--text-lg);
  font-weight: var(--font-semibold);
  color: var(--color-gray-800);
}

/* Chart Colors */
.chart-colors {
  --chart-1: #3A6E8F;  /* Denim blue */
  --chart-2: #52C41A;  /* Success green */
  --chart-3: #FAAD14;  /* Warning amber */
  --chart-4: #82C6D9;  /* Aqua */
  --chart-5: #2C3E50;  /* Charcoal */
  --chart-6: #FF4D4F;  /* Danger red */
}

/* Sentiment Bars */
.sentiment-bar {
  display: flex;
  height: var(--space-8);
  border-radius: var(--radius-md);
  overflow: hidden;
  background: var(--color-gray-100);
}

.sentiment-segment {
  transition: all 300ms ease;
}

.sentiment-positive {
  background: var(--sentiment-positive);
}

.sentiment-neutral {
  background: var(--sentiment-neutral);
}

.sentiment-negative {
  background: var(--sentiment-negative);
}
```

### Navigation

```css
/* Top Navigation */
.navbar {
  background: white;
  border-bottom: 1px solid var(--color-gray-200);
  height: 64px;
  display: flex;
  align-items: center;
  padding: 0 var(--space-6);
  position: sticky;
  top: 0;
  z-index: 100;
}

.nav-brand {
  font-size: var(--text-xl);
  font-weight: var(--font-bold);
  color: var(--color-charcoal);
  text-decoration: none;
}

.nav-menu {
  display: flex;
  gap: var(--space-6);
  margin-left: auto;
}

.nav-link {
  color: var(--color-gray-600);
  text-decoration: none;
  font-weight: var(--font-medium);
  transition: color 150ms ease;
  position: relative;
}

.nav-link:hover {
  color: var(--color-denim);
}

.nav-link.active {
  color: var(--color-denim);
}

.nav-link.active::after {
  content: "";
  position: absolute;
  bottom: -20px;
  left: 0;
  right: 0;
  height: 2px;
  background: var(--color-aqua);
}

/* Sidebar Navigation */
.sidebar {
  width: 240px;
  background: white;
  border-right: 1px solid var(--color-gray-200);
  height: 100vh;
  padding: var(--space-4);
}

.sidebar-item {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: var(--space-2) var(--space-3);
  border-radius: var(--radius-md);
  color: var(--color-gray-700);
  text-decoration: none;
  transition: all 150ms ease;
  margin-bottom: var(--space-1);
}

.sidebar-item:hover {
  background: var(--color-ivory);
  color: var(--color-denim);
}

.sidebar-item.active {
  background: var(--color-aqua-light);
  color: var(--color-charcoal);
  font-weight: var(--font-medium);
}
```

### Alerts & Notifications

```css
.alert {
  padding: var(--space-3) var(--space-4);
  border-radius: var(--radius-md);
  display: flex;
  align-items: flex-start;
  gap: var(--space-3);
  margin-bottom: var(--space-4);
}

.alert-info {
  background: rgba(0, 188, 212, 0.1);
  border: 1px solid rgba(0, 188, 212, 0.3);
  color: #00838F;
}

.alert-success {
  background: rgba(76, 175, 80, 0.1);
  border: 1px solid rgba(76, 175, 80, 0.3);
  color: #2E7D32;
}

.alert-warning {
  background: rgba(255, 152, 0, 0.1);
  border: 1px solid rgba(255, 152, 0, 0.3);
  color: #E65100;
}

.alert-error {
  background: rgba(244, 67, 54, 0.1);
  border: 1px solid rgba(244, 67, 54, 0.3);
  color: #C62828;
}

/* Toast Notifications */
.toast {
  position: fixed;
  bottom: var(--space-6);
  right: var(--space-6);
  background: white;
  border-radius: var(--radius-md);
  box-shadow: 0 10px 25px -5px rgb(0 0 0 / 0.1);
  padding: var(--space-4);
  min-width: 320px;
  max-width: 420px;
  z-index: 1000;
  animation: slideUp 300ms ease;
}

@keyframes slideUp {
  from {
    transform: translateY(100%);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}
```

## Layout System

### Grid System

```css
.container {
  width: 100%;
  max-width: 1280px;
  margin: 0 auto;
  padding: 0 var(--space-6);
}

.grid {
  display: grid;
  gap: var(--space-6);
}

.grid-cols-1 { grid-template-columns: repeat(1, 1fr); }
.grid-cols-2 { grid-template-columns: repeat(2, 1fr); }
.grid-cols-3 { grid-template-columns: repeat(3, 1fr); }
.grid-cols-4 { grid-template-columns: repeat(4, 1fr); }

/* Responsive Grid */
@media (max-width: 768px) {
  .md\:grid-cols-1 { grid-template-columns: repeat(1, 1fr); }
  .md\:grid-cols-2 { grid-template-columns: repeat(2, 1fr); }
}

@media (max-width: 1024px) {
  .lg\:grid-cols-2 { grid-template-columns: repeat(2, 1fr); }
  .lg\:grid-cols-3 { grid-template-columns: repeat(3, 1fr); }
}
```

### Dashboard Layout

```css
/* Audio Player Layout */
.audio-layout {
  display: grid;
  grid-template-columns: 320px 1fr;
  height: 100vh;
}

.audio-sidebar {
  background: white;
  border-right: 1px solid var(--color-gray-200);
  overflow-y: auto;
}

.audio-main {
  overflow-y: auto;
  background: var(--color-gray-50);
}

.audio-header {
  background: white;
  border-bottom: 1px solid var(--color-gray-200);
  padding: var(--space-4);
  position: sticky;
  top: 0;
  z-index: 10;
}

.audio-content {
  padding: var(--space-4);
}

/* Playlist Grid */
.playlist-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: var(--space-4);
  margin-bottom: var(--space-6);
}

/* Now Playing Bar */
.now-playing-bar {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background: white;
  border-top: 1px solid var(--color-gray-200);
  padding: var(--space-3) var(--space-6);
  z-index: 100;
}

.now-playing-content {
  display: grid;
  grid-template-columns: 1fr auto auto;
  gap: var(--space-4);
  align-items: center;
}

@media (max-width: 1024px) {
  .audio-layout {
    grid-template-columns: 1fr;
  }
  
  .audio-sidebar {
    display: none;
  }
}
```

## Animation & Transitions

```css
:root {
  /* Timing Functions */
  --ease-in: cubic-bezier(0.4, 0, 1, 1);
  --ease-out: cubic-bezier(0, 0, 0.2, 1);
  --ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
  
  /* Durations */
  --duration-fast: 150ms;
  --duration-base: 250ms;
  --duration-slow: 350ms;
}

/* Skeleton Loading */
.skeleton {
  background: linear-gradient(
    90deg,
    var(--color-gray-200) 25%,
    var(--color-gray-100) 50%,
    var(--color-gray-200) 75%
  );
  background-size: 200% 100%;
  animation: loading 1.5s infinite;
  border-radius: var(--radius-md);
}

@keyframes loading {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}

/* Pulse Animation */
.pulse {
  animation: pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}

/* Spinner */
.spinner {
  border: 2px solid var(--color-gray-200);
  border-top-color: var(--color-aqua);
  border-radius: 50%;
  width: 20px;
  height: 20px;
  animation: spin 0.6s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}
```

## Responsive Design

### Breakpoints

```css
:root {
  --screen-sm: 640px;   /* Mobile landscape */
  --screen-md: 768px;   /* Tablet */
  --screen-lg: 1024px;  /* Desktop */
  --screen-xl: 1280px;  /* Large desktop */
  --screen-2xl: 1536px; /* Extra large */
}

/* Mobile First Approach */
@media (min-width: 640px) { /* sm */ }
@media (min-width: 768px) { /* md */ }
@media (min-width: 1024px) { /* lg */ }
@media (min-width: 1280px) { /* xl */ }
```

### Mobile Optimizations

```css
/* Touch Targets - Minimum 44x44px */
.mobile-touch-target {
  min-height: 44px;
  min-width: 44px;
}

/* Mobile Navigation */
@media (max-width: 768px) {
  .navbar {
    padding: 0 var(--space-4);
  }
  
  .nav-menu {
    position: fixed;
    top: 64px;
    left: 0;
    right: 0;
    background: white;
    border-bottom: 1px solid var(--color-gray-200);
    flex-direction: column;
    padding: var(--space-4);
    transform: translateY(-100%);
    transition: transform 250ms ease;
  }
  
  .nav-menu.open {
    transform: translateY(0);
  }
  
  .dashboard-layout {
    grid-template-columns: 1fr;
  }
  
  .sidebar {
    display: none;
  }
}

/* Responsive Tables */
@media (max-width: 640px) {
  .table-responsive {
    display: block;
    overflow-x: auto;
    white-space: nowrap;
  }
}
```

## Accessibility Guidelines

### Focus States

```css
/* Custom focus styles */
:focus-visible {
  outline: 2px solid var(--color-denim);
  outline-offset: 2px;
}

/* Skip to content link */
.skip-to-content {
  position: absolute;
  top: -40px;
  left: 0;
  background: var(--color-charcoal);
  color: white;
  padding: var(--space-2) var(--space-4);
  text-decoration: none;
  border-radius: var(--radius-md);
  z-index: 100;
}

.skip-to-content:focus {
  top: var(--space-2);
}
```

### Screen Reader Support

```css
/* Visually hidden but screen reader accessible */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border-width: 0;
}

/* Announce dynamic changes */
.aria-live {
  position: absolute;
  left: -10000px;
  width: 1px;
  height: 1px;
  overflow: hidden;
}
```

### Color Contrast

```css
/* Ensure WCAG AA compliance */
.high-contrast {
  /* 4.5:1 for normal text */
  color: var(--color-gray-900);
  background: white;
}

.medium-contrast {
  /* 3:1 for large text */
  color: var(--color-gray-700);
  background: white;
}
```

## Implementation with Tailwind CSS

### Tailwind Configuration

```javascript
// tailwind.config.js
module.exports = {
  content: ['./src/**/*.{js,jsx,ts,tsx}'],
  theme: {
    extend: {
      colors: {
        charcoal: '#2C3E50',
        denim: '#3A6E8F',
        aqua: '#82C6D9',
        ivory: '#F5F5F0',
        'slate-dark': '#1A252F',
        'denim-dark': '#2A526B',
        'aqua-light': '#A8D8E8',
        cream: '#FAFAF8',
        sentiment: {
          positive: '#52C41A',
          neutral: '#FAAD14',
          negative: '#FF4D4F',
        }
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
        mono: ['JetBrains Mono', 'monospace'],
        display: ['Poppins', 'sans-serif'],
      },
      animation: {
        'slide-up': 'slideUp 300ms ease',
        'skeleton': 'loading 1.5s infinite',
      },
      borderRadius: {
        'md': '6px',
        'lg': '8px',
        'xl': '12px',
      }
    },
  },
  plugins: [
    require('@tailwindcss/forms'),
    require('@tailwindcss/typography'),
  ],
}
```

### Component Classes with Tailwind

```jsx
// Audio Play Button Component
const PlayButton = ({ isPlaying, size = 'md', ...props }) => {
  const baseClasses = 'rounded-full transition-all duration-150 inline-flex items-center justify-center text-white';
  
  const sizes = {
    sm: 'w-8 h-8',
    md: 'w-12 h-12',
    lg: 'w-16 h-16',
  };
  
  const bgClass = isPlaying ? 'bg-slate-dark' : 'bg-charcoal hover:bg-slate-dark';
  
  return (
    <button 
      className={`${baseClasses} ${sizes[size]} ${bgClass}`}
      {...props}
    >
      {isPlaying ? '⏸️' : '▶️'}
    </button>
  );
};

// Tweet Card Component
const TweetCard = ({ content, author, source, isPlaying }) => {
  const sourceColors = {
    twitter: 'text-blue-600 bg-blue-50',
    competitor: 'text-orange-600 bg-orange-50',
    opportunity: 'text-purple-600 bg-purple-50',
  };
  
  return (
    <div className={`bg-white rounded-lg border p-4 transition-all duration-150 ${
      isPlaying ? 'border-denim shadow-md' : 'border-gray-200'
    }`}>
      <div className="flex items-center justify-between mb-2">
        <span className="text-sm font-medium text-gray-900">@{author}</span>
        <span className={`inline-flex items-center px-2 py-1 rounded-full text-xs font-medium ${
          sourceColors[source] || 'text-gray-600 bg-gray-50'
        }`}>
          {source}
        </span>
      </div>
      <p className="text-gray-800 leading-relaxed">{content}</p>
      {isPlaying && (
        <div className="mt-3 flex items-center gap-2 text-sm text-denim">
          <div className="w-2 h-2 rounded-full bg-denim animate-pulse"></div>
          Now Playing
        </div>
      )}
    </div>
  );
};

// Playlist Summary Component
const PlaylistSummary = ({ title, duration, tweetCount }) => {
  return (
    <div className="bg-white rounded-lg border border-gray-200 p-5">
      <h3 className="text-lg font-semibold text-gray-900 mb-2">{title}</h3>
      <div className="grid grid-cols-2 gap-4">
        <div>
          <div className="text-2xl font-bold text-charcoal">{duration}</div>
          <div className="text-xs font-medium uppercase tracking-wider text-gray-500">Duration</div>
        </div>
        <div>
          <div className="text-2xl font-bold text-charcoal">{tweetCount}</div>
          <div className="text-xs font-medium uppercase tracking-wider text-gray-500">Tweets</div>
        </div>
      </div>
    </div>
  );
};
```

## Performance Considerations

### CSS Optimization

```css
/* Use CSS custom properties for dynamic values */
.dynamic-width {
  width: var(--dynamic-width, 100%);
}

/* Prefer transform over position changes */
.slide-transition {
  transform: translateX(var(--slide-x, 0));
  transition: transform 250ms ease;
}

/* Use will-change sparingly */
.will-animate {
  will-change: transform;
}

/* Remove will-change after animation */
.animation-done {
  will-change: auto;
}
```

### Critical CSS

```html
<!-- Inline critical CSS in <head> -->
<style>
  /* Above-the-fold styles */
  :root {
    --color-primary-500: #2196F3;
    --color-gray-900: #212121;
    --font-primary: 'Inter', sans-serif;
  }
  
  body {
    font-family: var(--font-primary);
    color: var(--color-gray-900);
    margin: 0;
  }
  
  .skeleton {
    background: #f0f0f0;
    border-radius: 4px;
  }
</style>
```

## Design Tokens Export

```javascript
// design-tokens.js
export const colors = {
  brand: {
    charcoal: '#2C3E50',
    denim: '#3A6E8F',
    aqua: '#82C6D9',
    ivory: '#F5F5F0',
    slateDark: '#1A252F',
    denimDark: '#2A526B',
    aquaLight: '#A8D8E8',
    cream: '#FAFAF8',
  },
  audio: {
    primary: '#52C41A',        // Playing/active
    secondary: '#FAAD14',      // Buffering/loading
    inactive: '#FF4D4F',       // Stopped/error
    background: '#F5F5F0',     // Control backgrounds
  },
  sources: {
    twitter: '#1DA1F2',        // Twitter blue
    competitor: '#FF6B35',     // Competitor tracking
    opportunity: '#7B68EE',    // Business opportunities
  },
  semantic: {
    success: '#52C41A',
    warning: '#FAAD14',
    danger: '#FF4D4F',
    info: '#1890FF',
  }
};

export const typography = {
  fontFamily: {
    primary: "'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif",
    mono: "'JetBrains Mono', 'Monaco', monospace",
  },
  fontSize: {
    xs: '0.75rem',
    sm: '0.875rem',
    base: '1rem',
    lg: '1.125rem',
    xl: '1.333rem',
    '2xl': '1.777rem',
    '3xl': '2.369rem',
  }
};

export const spacing = {
  0: '0',
  1: '0.25rem',
  2: '0.5rem',
  3: '0.75rem',
  4: '1rem',
  5: '1.25rem',
  6: '1.5rem',
  8: '2rem',
};
```

## Best Practices Summary

1. **Audio-First Design**: Visual interface supports but never competes with audio workflow
2. **One-Handed Operation**: All critical controls accessible with minimal visual attention
3. **Mobile-Optimized**: Design for commutes, workouts, and multitasking scenarios
4. **Performance Matters**: Optimize for background processing and minimal battery drain
5. **Accessibility Always**: Strong focus on audio accessibility and screen reader support
6. **Progressive Enhancement**: Core audio functionality works offline, visual features enhance
7. **Multitasking Friendly**: Interface adapts to peripheral attention and interrupted usage
8. **Voice Command Ready**: Design anticipates voice control integration

## Audio-Specific Design Guidelines

### Audio Player Design
- **Large Touch Targets**: Minimum 44px for primary controls (play/pause, skip)
- **High Contrast States**: Clear visual feedback for playing, paused, buffering states
- **Minimal Cognitive Load**: Simple, recognizable iconography and layouts
- **Background Operation**: Visual feedback for background playback status

### Content Presentation
- **Scannable Layout**: Quick visual reference when multitasking
- **Source Identification**: Clear visual cues for Twitter, competitors, opportunities
- **Progress Indicators**: Visual progress through playlists and individual tweets
- **Voice Command Integration**: Visual feedback for voice interactions

## Resources & References

- **Design Inspiration**: Spotify, Apple Podcasts, Audible, Google Podcasts
- **Audio UI Patterns**: iOS Media Controls, Android Audio UI, Car Play interfaces
- **Color Tools**: colorhunt.co, coolors.co, contrast-ratio.com
- **Typography**: Google Fonts (Inter), Font Pair
- **Icons**: Heroicons, Feather Icons, Phosphor Icons (focus on audio/media icons)
- **Components**: HeadlessUI, Radix UI, React Native Elements (audio components)
- **Accessibility**: WAVE, axe DevTools, NVDA/JAWS testing, Voice Control testing