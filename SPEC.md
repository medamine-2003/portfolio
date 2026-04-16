# IT Portfolio Website Template — SPEC.md

## 1. Concept & Vision

A sophisticated, dark-themed portfolio template that exudes technical excellence and creative flair. The design draws inspiration from developer tools and IDE aesthetics—think VS Code meets a premium creative agency. It should feel like stepping into a developer's carefully crafted workspace: polished, intentional, and memorable.

## 2. Design Language

### Aesthetic Direction
Dark mode with vibrant accent colors, glass-morphism effects, and subtle gradients. Inspired by modern code editors and developer tools, but elevated with artistic typography and spatial design.

### Color Palette
- **Background Primary**: `#0a0a0f` (deep space black)
- **Background Secondary**: `#12121a` (elevated surfaces)
- **Background Tertiary**: `#1a1a24` (cards, sections)
- **Accent Primary**: `#6366f1` (indigo - main accent)
- **Accent Secondary**: `#22d3ee` (cyan - highlights)
- **Accent Gradient**: `linear-gradient(135deg, #6366f1 0%, #8b5cf6 50%, #22d3ee 100%)`
- **Text Primary**: `#f8fafc` (bright white)
- **Text Secondary**: `#94a3b8` (muted slate)
- **Text Tertiary**: `#64748b` (subtle)
- **Border**: `rgba(255, 255, 255, 0.08)`
- **Glow**: `rgba(99, 102, 241, 0.4)`

### Typography
- **Headings**: "Space Grotesk" (bold, geometric, modern)
- **Body**: "Inter" (clean, readable)
- **Code/Mono**: "JetBrains Mono" (for code snippets and tech details)

### Spatial System
- Base unit: 8px
- Section padding: 120px vertical
- Container max-width: 1200px
- Card border-radius: 16px
- Button border-radius: 8px

### Motion Philosophy
- Smooth entrance animations on scroll (fade-up with stagger)
- Subtle hover lifts and glows on interactive elements
- Gradient text shimmer effects on key headings
- Parallax-style floating elements in hero
- Typewriter effect for role titles

### Visual Assets
- Lucide Icons for all iconography
- Abstract gradient orbs as decorative background elements
- Custom grid pattern overlay for texture
- Animated code snippets in hero section

## 3. Layout & Structure

### Page Flow
1. **Navigation** — Fixed, glass-morphism navbar with smooth scroll links
2. **Hero** — Full viewport height, animated intro with floating code snippets
3. **About** — Personal introduction with skills visualization
4. **Experience** — Timeline-style work history
5. **Projects** — Filterable grid of project cards
6. **Skills** — Interactive skill bars with categories
7. **Contact** — Clean contact form with social links
8. **Footer** — Minimal footer with copyright

### Responsive Strategy
- Desktop: Full layout with all animations
- Tablet: Adjusted grid (2 columns)
- Mobile: Single column, simplified animations

## 4. Features & Interactions

### Navigation
- Smooth scroll to sections on click
- Active section highlighting
- Mobile hamburger menu with slide-in panel
- Subtle backdrop blur effect

### Hero Section
- Animated typing effect for role titles
- Floating abstract code blocks
- Gradient orb decorations
- CTA buttons with hover glow
- Scroll indicator animation

### Projects Section
- Filter buttons by technology/category
- Card hover: scale up, border glow, reveal overlay
- Click expands to show more details (or links out)
- Lazy loading animation on scroll

### Skills Section
- Animated progress bars that fill on scroll into view
- Categorized: Frontend, Backend, Tools, Soft Skills
- Percentage labels with smooth count-up

### Contact Form
- Floating label inputs
- Validation feedback
- Submit button with loading state
- Success/error message display

## 5. Component Inventory

### Navbar
- States: default (transparent), scrolled (glass background)
- Logo/name on left, links on right
- Mobile: hamburger icon → slide-in menu

### Hero
- Large heading with gradient text
- Animated subtitle (typewriter)
- Two CTA buttons: Primary (filled), Secondary (outlined)
- Floating decorative elements

### Section Headers
- Large serif-style heading
- Subtle line decoration
- Consistent padding

### Project Card
- Thumbnail/preview area
- Title and description
- Tech stack tags
- Hover: border glow, slight lift
- Links: live demo, source code

### Skill Bar
- Skill name with icon
- Progress bar with gradient fill
- Percentage display

### Timeline Item
- Date badge
- Company/role title
- Description
- Connecting line between items

### Contact Form Input
- Floating label
- Focus: accent border glow
- Error state: red border, message

### Social Link Button
- Icon with hover tooltip
- Scale and glow on hover

## 6. Technical Approach

- **Framework**: Vanilla HTML, CSS, JavaScript (for maximum portability)
- **CSS**: Custom properties for theming, CSS Grid/Flexbox for layout
- **Animations**: CSS animations + Intersection Observer for scroll triggers
- **Icons**: Lucide Icons via CDN
- **Fonts**: Google Fonts (Space Grotesk, Inter, JetBrains Mono)
- **No build step**: Can be opened directly in browser or deployed as-is
