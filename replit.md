# Paperman News

## Overview

Paperman News is a static news website focused on delivering clean, minimal news content. The project emphasizes a bold green and black visual identity with a focus on readability and simplicity. Currently implemented as a static HTML/CSS site with placeholder content for news articles.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Technology Choice:** Vanilla HTML and CSS

- **Rationale:** The project prioritizes simplicity and fast loading times over complex framework features
- **Approach:** Static site structure with semantic HTML5 and CSS custom properties (variables) for theming
- **Pros:** Zero build process, fast page loads, easy to understand and modify
- **Cons:** Limited interactivity, manual content updates required

**Design System:**

- CSS custom properties define the color palette (green, black, white, gray)
- Mobile-first responsive approach
- Component-based CSS organization (topbar, hero, featured, news cards)

**File Structure:**

- `index.html` - Main entry point and page content
- `styles/main.css` - All styling with CSS variables
- `assets/` - Images including logo and news imagery

### Content Structure

The page is organized into distinct sections:
1. **Header (Topbar)** - Black bar with centered logo
2. **Hero** - Green section with headline and tagline
3. **Featured Story** - Large card with overlay text
4. **News Feed** - Horizontal news cards with images

### No Backend

Currently a static site with no server-side logic, database, or API integrations. Content is hardcoded in HTML.

## External Dependencies

**None currently** - The project uses no external libraries, frameworks, CDNs, or third-party services.

**Assets:**
- Custom logo image (`PAPERman_logov2.png`)
- Placeholder news images stored locally in `assets/` directory