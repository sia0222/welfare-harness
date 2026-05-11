# GPT Smartcare Design System

## Inspired by Kraken Purple, Adapted for Welfare Services

## 1. Visual Theme & Atmosphere

GPT Smartcare is a welfare service platform where users can explore welfare information, policy benefits, welfare maps, local service status, and participation programs in one place. The system keeps the trust and clarity of a purple-led brand inspired by Kraken, but adapts it for a public welfare context with generous whitespace, rounded cards, yellow highlights, lavender backgrounds, and friendly flat illustrations.

The main page should feel warm, visual, and easy to explore. Sub pages should feel quieter and more administrative, optimized for scanning, searching, and reading structured information.

### Key Characteristics

- Purple-first brand system with welfare-friendly lavender surfaces
- White, lavender, and deep purple page rhythm
- Yellow highlight behind key headings
- Friendly flat illustrations for welfare, care, donation, region, and community themes
- Rounded service cards and list rows
- Quiet shadows and soft gray dividers
- Shared header, footer, and floating AI assistant across pages

## 2. Color Palette & Roles

### Brand

- **Welfare Purple** (`#7132f5`): Primary CTA, active states, brand accent, links
- **Purple Dark** (`#5741d8`): Outlined buttons, active border, secondary brand accent
- **Purple Deep** (`#241344`): Footer background, active tab, deep contrast surface
- **Lavender Panel** (`#8058d8`): Main hero/service panel background
- **Soft Lavender** (`#f2eaff`): Middle section background
- **Purple Subtle** (`rgba(133,91,251,0.16)`): Subtle button or badge background

### Highlight

- **Yellow Highlight** (`#ffe84d`): Heading marker and important visual emphasis
- **Yellow Text Accent** (`#ffd93b`): Footer policy link and small accent text

### Neutral

- **Near Black** (`#101114`): Primary text
- **Body Black** (`#18191f`): Body and list title text
- **Cool Gray** (`#686b82`): Breadcrumb, metadata, inactive text
- **Silver Blue** (`#9497a9`): Secondary and muted text
- **Border Gray** (`#dedee5`): Divider and input border
- **List Background** (`#f5f5f6`): Sub page row card background
- **White** (`#ffffff`): Primary surface

### Semantic / Service Accent

- **Green Campaign** (`#0b9f5a`): Campaign card and positive local welfare content
- **Green** (`#149e61`): Success and positive state
- **Green Dark** (`#026b3f`): Success badge text
- **Orange Facility Icon** (`#ff9b74`): Facility list icon and warm service accent

## 3. Typography Rules

### Font Families

- **Display / Heading**: `Pretendard`, `Kraken-Brand`, `IBM Plex Sans`, `Helvetica`, `Arial`
- **UI / Body**: `Pretendard`, `Kraken-Product`, `Helvetica Neue`, `Helvetica`, `Arial`

### Typography Notes

- Avoid overly tight negative tracking, especially for Korean text.
- Display headings may use subtle tracking from `-0.2px` to `-0.5px`.
- Body text, buttons, tabs, and list rows should use `letter-spacing: 0`.
- Sub pages should prioritize clear hierarchy over decorative typography.

| Role | Size | Weight | Line Height | Letter Spacing | Usage |
|------|------|--------|-------------|----------------|-------|
| Main Hero | 36-44px | 700 | 1.2 | -0.2px to -0.5px | Primary main page message |
| Page Title | 38-44px | 700 | 1.25 | -0.2px to -0.5px | Sub page title |
| Section Heading | 28-32px | 700 | 1.25 | -0.2px | Welfare map and participation sections |
| Sub-heading | 24-28px | 700 | 1.3 | -0.2px | Section-level heading |
| Card Title | 18-22px | 600-700 | 1.35 | 0 | Notice and welfare cards |
| List Title | 18px | 600 | 1.45 | 0 | Sub page list row title |
| Body | 15-16px | 400 | 1.5 | 0 | General body text |
| Button / Tab | 15-16px | 500-700 | 1.4 | 0 | Buttons and tabs |
| Meta | 14px | 400 | 1.4 | 0 | Date, location, view count |
| Small | 12px | 400-600 | 1.33 | 0 | Supporting information |

## 4. Layout Principles

### Global Header

- Background: `#ffffff`
- Content max width: approximately 1400px
- Height: at least 80px
- Logo: left aligned, 24-28px, 700, `#101114`
- Navigation: center aligned, 16px, 500-600
- Utility icon: right aligned 4-dot grid icon
- Keep the header position and proportions consistent across main and sub pages.

### Main Page

- Keep generous white breathing space at the top of the hero area.
- Use a purple panel for the primary welfare policy exploration area.
- Visually connect category cards and illustrations inside the same purple panel.
- Place the map area inside a large rounded white container.
- Use a soft lavender background for the participation section to separate it from the main exploration area.
- Switch the notice section back to a white background for better readability.

### Sub Page

- Use a quiet white background for information-heavy browsing.
- Place a small breadcrumb above the page title.
- Keep the page title large with generous surrounding whitespace.
- Tabs may be placed on the right side of the title area.
- Only the active tab should use a deep purple filled style.
- Use thin borders for content separation.
- Place the search input on the upper-right side of the list toolbar.
- Use full-width rounded row cards for content lists.

### Spacing Scale

- Base spacing: `4px`, `8px`, `12px`, `16px`, `20px`, `24px`, `32px`, `40px`, `48px`, `64px`, `80px`
- Fine tuning spacing: `1px`, `2px`, `3px`, `5px`, `6px`, `10px`, `13px`, `15px`, `25px`

### Border Radius

- Small controls: `6px`, `8px`
- Buttons: `12px`
- Small cards: `12px` to `16px`
- Large section containers: `24px` to `48px`
- Tabs and badges: `9999px` allowed
- Avatar/icon circle: `50%`

## 5. Components

### Buttons

#### Primary Purple

- Background: `#7132f5`
- Text: `#ffffff`
- Padding: `13px 16px`
- Radius: `12px`
- Font: 16px, 600

#### Purple Outlined

- Background: `#ffffff`
- Text: `#5741d8`
- Border: `1px solid #5741d8`
- Radius: `12px`

#### Purple Subtle

- Background: `rgba(133,91,251,0.16)`
- Text: `#7132f5`
- Padding: `8px`
- Radius: `12px`

#### Secondary Gray

- Background: `rgba(148,151,169,0.08)`
- Text: `#101114`
- Radius: `12px`

#### White Button

- Background: `#ffffff`
- Text: `#101114`
- Radius: `10px`
- Shadow: `rgba(0,0,0,0.03) 0px 4px 24px`

### Badges

- Success: `rgba(20,158,97,0.16)` background, `#026b3f` text, `6px` radius
- Neutral: `rgba(104,107,130,0.12)` background, `#484b5e` text, `8px` radius
- Tabs may use `9999px` radius because they function as segmented navigation, not primary CTA buttons.

### Welfare Category Card

- Background: `#ffffff`
- Radius: `12px` to `16px`
- Size: stable square or near-square tile
- Icon: 28px line icon, purple/gray stroke
- Label: 14px, 500-600, `#101114`
- Shadow: `rgba(0,0,0,0.04) 0px 2px 12px`
- Desktop grid: 4 columns x 2 rows
- Mobile grid: 2 columns

### Map / Facility Panel

- Container background: `#ffffff`
- Outer radius: `40px` to `48px` for large curved panel
- Map color: lavender/purple region fill
- Region labels: deep purple capsules with white or light text
- Facility filter chips: active purple, inactive light gray
- Facility rows: icon left, title and address right
- List should support vertical scrolling when content exceeds panel height.

### Participation Cards

- Use 2-3 cards per row on desktop.
- Campaign card can use `#0b9f5a` with yellow line icons.
- Donation or sharing card may use real photography with rounded corners.
- Interest form card uses white surface with purple CTA.
- Keep card radius between `12px` and `16px`.

### Notice Cards

- Background: `#ffffff`
- Radius: `12px`
- Shadow: `rgba(16,24,40,0.04) 0px 1px 4px`
- Title: 16-18px, 600-700
- Metadata: 13-14px, gray text with small icons
- Desktop grid: 3 columns
- Mobile grid: 1 column

## 6. Sub Page Components

### Breadcrumb

- Font size: 13px
- Color: `#686b82`
- Icon size: 14px
- Separator: `>`
- Placement: left aligned above the page title

### Page Title

- Font: Display / Heading
- Size: 40px
- Weight: 700
- Color: `#101114`
- Margin bottom: 48-64px

### Tab Navigation

- Container: transparent
- Item padding: `12px 22px`
- Radius: `9999px`
- Active background: `#241344`
- Active text: `#ffffff`
- Inactive text: `#686b82`
- Inactive background: transparent
- Font size: 16px
- Weight: 600

### Search Input

- Width: 240px
- Height: 44px
- Border: `1px solid #dedee5`
- Radius: `8px`
- Background: `#ffffff`
- Icon: search icon, 20px, `#101114`
- Placement: right side of the list toolbar

### List Row Card

- Background: `#f5f5f6`
- Radius: `8px`
- Padding: `22px 24px`
- Minimum height: 64px
- Title: 18px, 600, `#101114`
- Meta/date: 14px, `#686b82`
- Layout: title left, date right
- Hover: `#efeff3`
- Avoid heavy shadows on list rows.

### Pagination

- Arrow buttons: `44px x 44px`
- Radius: `8px`
- Border: `1px solid #dedee5`
- Background: `#ffffff`
- Icon color: `#101114`
- Current page selector: `88px x 44px`
- Active number color: `#7132f5`
- Total count text: `#686b82`

## 7. Illustration & Imagery

- Use flat vector illustration with rounded human characters.
- Primary illustration colors: purple, pink, yellow, green, and warm skin tones.
- Illustrations should communicate care, welfare, donation, health, housing, education, region, and community.
- Avoid crypto, trading, finance-dashboard, or dark exchange-like imagery.
- Photography may be used for donation or community content, but it should feel warm, local, and human.
- Avoid dark, blurred, cropped, or overly stock-like images when the user needs to understand the service.

## 8. Footer

- Background: `#21113f`
- Height: at least 220px
- Text primary: `rgba(255,255,255,0.64)`
- Text muted: `rgba(255,255,255,0.38)`
- Accent link: `#ffd93b`
- Logo text: `rgba(255,255,255,0.38)`
- Social icons: white
- Keep the footer height, color, and information structure consistent across all pages.

## 9. Floating AI Assistant Button

- Position: fixed, right 40px, bottom 72px
- Desktop size: `88px x 88px`
- Mobile size: `64px x 64px`
- Background: `linear-gradient(135deg, #7132f5, #d000ff)`
- Radius: `24px`
- Text: 12px, 700, white
- Icon: robot face illustration
- Shadow: `rgba(113,50,245,0.24) 0px 8px 24px`
- Mobile placement: right 20px, bottom 24px

## 10. Depth & Elevation

- Subtle: `rgba(0,0,0,0.03) 0px 4px 24px`
- Micro: `rgba(16,24,40,0.04) 0px 1px 4px`
- AI button: `rgba(113,50,245,0.24) 0px 8px 24px`
- List rows should rely on background contrast instead of heavy shadows.
- Public-service pages should feel clean and stable, not glossy or overly dimensional.

## 11. Responsive Behavior

### Breakpoints

- 375px
- 425px
- 640px
- 768px
- 1024px
- 1280px
- 1536px

### Desktop

- Content max width: 1400px
- Main visual sections can use wide horizontal layouts.
- Sub page list uses title/date two-column row.
- Header navigation remains center aligned.

### Tablet

- Navigation spacing is reduced.
- Map/list and participation cards stack into 1-2 columns.
- Search input remains right aligned if space allows.
- Large rounded section containers should keep generous padding.

### Mobile

- Header navigation collapses into menu.
- Main category grid becomes 2 columns.
- Map and facility list stack vertically.
- Sub page tabs become horizontal scroll.
- Search input becomes full width.
- List row date moves below title.
- Floating AI button reduces to mobile size.

## 12. Do's and Don'ts

### Do

- Use purple as the primary brand and interaction color.
- Use yellow highlight behind important headings.
- Keep sub pages quieter and more information-focused than the main page.
- Use rounded list rows and cards for an approachable public-service tone.
- Maintain the same header, footer, and floating AI assistant across pages.
- Use white and lavender surfaces to create a calm page rhythm.

### Don't

- Don't make every section purple.
- Don't use crypto, trading, or dark exchange UI patterns.
- Don't overuse negative letter spacing.
- Don't use heavy shadows on public information lists.
- Don't make primary CTA buttons overly pill-shaped.
- Don't introduce new purple values outside the defined brand scale without a clear reason.

## 13. Agent Prompt Guide

### Quick Color Reference

- Brand: `#7132f5`
- Dark Purple: `#5741d8`
- Deep Purple / Footer: `#241344`, `#21113f`
- Soft Lavender: `#f2eaff`
- Highlight Yellow: `#ffe84d`
- Text: `#101114`
- Secondary Text: `#9497a9`
- Background: `#ffffff`

### Example Prompts

- "Create a GPT Smartcare main hero with white top spacing, a large purple welfare policy panel, rounded category cards, yellow heading highlight, and friendly flat welfare illustration."
- "Create a welfare notice sub page with white background, breadcrumb, 40px bold page title, right-aligned pill tabs, search input, rounded gray list rows, pagination, and shared deep purple footer."
- "Create a floating AI assistant button fixed to the lower right with purple-magenta gradient, rounded 24px corner, robot illustration, and compact white label."

