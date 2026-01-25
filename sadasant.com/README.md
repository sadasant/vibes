# sadasant.com

Personal portfolio site for Daniel Rodriguez featuring a WebGL fluid simulation with scroll-driven content reveals.

## Design Direction

- **Aesthetic**: Cinematic, dark but professional, organic/atmospheric
- **Typography**: Space Grotesk (Google Fonts) - geometric, modern
- **Color Palette**:
  - Primary: Black (`#000`, `#0a0a0a`)
  - Accent: Red (`#ff2d3c`)
  - Neutral: Steel/grey (`#333`, `#777`)

## Scroll-Driven Phases

The site uses a scroll-driven phase system that controls both content visibility and WebGL effects:

### Phase A (0-2% scroll): Bio Screen
- Full-screen bio with centered gravatar
- Name, handle (@sadasant), and bio text
- Animated entrance (avatar emerges with scale/blur, text reveals sequentially)
- Pulsing "Scroll" hint at bottom
- **Entity Stir** effect: When feeds load, a vast red presence stirs from below

### Phase B (2-25% scroll): Liquid Pour
- Bio screen fades out
- Liquid "pours" across the screen (pourProgress: 0 → 1)
- Red light begins emerging (0 → 0.5 intensity)

### Phase C (25-35% scroll): Triptych Emergence
- Three-column layout emerges with staggered animations
- Left column slides from left
- Center column rises from below
- Right column slides from right
- Red light continues building (0.5 → 1.0 intensity)
- Sticky avatar appears in top-left corner

### Phase D (35%+ scroll): Full Experience
- Triptych fully visible and interactive
- **Searchlight** effect fully active
- Piano-note hover/click effects on columns

### Scroll Behavior
- Smooth scrolling, not snap
- Fully reversible - scroll up reverses everything
- Organic fade-out when scrolling up (slow interpolation rate)

## WebGL Fluid Simulation

Full-screen fixed canvas behind all content. Built with vanilla WebGL.

### Fragment Shader Features

- **Fractal Brownian Motion (fbm)**: 5-octave noise for organic fluid texture
- **Curl Noise**: Derivative-based flow field for swirling motion
- **Surface Lighting**: Normal-based shading with directional light
- **Height Gradient**: Top-lit effect creating depth
- **Film Grain**: Subtle texture overlay
- **Topographic-to-Liquid Transition**: Initial dim grey evolves to full liquid with scroll

### Two Red Light Effects

1. **Entity Stir** (`u_entityStir`)
   - Triggered when feeds load (Medium, Goodreads, GitHub)
   - Vast diffuse presence that rises from below the screen
   - Very slow, glacial movement (8 second cycle)
   - Queued heartbeat system - stirs release slowly even if feeds load fast
   - Only active in Phase A (cancels when user scrolls)

2. **Searchlight** (`u_redLightActive`, `u_lightIntensity`)
   - Wandering spotlight with autonomous behavior
   - State machine: absent → entering → searching → investigating → leaving → withdrawing
   - Responds to mouse movement (detectionLevel)
   - Pulse effect when investigating mouse position
   - Active in Phase C/D only
   - Organic fade-out when scrolling back up (withdrawing state)

### Calm Factor

- Tracks when all three feeds have loaded
- When synced, fluid becomes calmer (slower movement, less turbulence)
- Smooth transition to calm state

## Content Structure

### Triptych Layout

Three-column grid (collapses to single column on mobile):

**Left Column: Connect + About**
- Social links: X, GitHub, LinkedIn, Medium, SoundCloud, Berserk, $dr, Email
- Extended bio with work history

**Center Column: Writing + Reading**
- Latest 3 Medium posts (via RSS)
- Latest 3 Goodreads updates with book covers (metallic silver filter)

**Right Column: Code + Misc**
- Top 12 GitHub repos by recent commit activity (compact 2-column grid)
- Etymology of "sadasant" handle

### Dynamic Content Loading

All feeds loaded asynchronously:

- **Medium**: `rss2json.com` API → latest 3 posts with excerpts
- **Goodreads**: RSS feed → book title, author, cover image
- **GitHub**: Search API for commits by author → aggregates top repos by commit count

Each feed load triggers an Entity Stir animation (queued).

## Interactive Elements

### Sticky Avatar
- Appears when scrolled past bio screen
- Fixed position top-left
- Red accent border with glow

### Toggle Mode Button
- Fixed position top-right
- Switches between WebGL and Default mode
- Allows users to disable effects for performance

### Piano Note Effect
- Triptych columns darken on hover
- Click triggers "struck" state with fast attack, slow decay
- Disabled on touch devices to prevent sticky hover states

### Link Hover Effects
- Social links: Background fill with accent color, slight lift
- Card links: Border color change, slide right transform

## Responsive Design

### Breakpoints

- **> 1024px**: Full 3-column triptych
- **768-1024px**: 2-column grid (third column spans both)
- **< 768px**: Single column, natural scroll flow

### Mobile Optimizations

- Triptych becomes `position: relative` for natural scrolling
- Social links compress to 2-column grid
- WebGL canvas scaled to 60% for performance
- Reduced blur effects
- Touch device: hover effects disabled
- Safe area insets for notched devices

### iOS Safari

- `100dvh` support with fallback to `100vh`
- `viewport-fit=cover` for edge-to-edge compatibility
- Safe area padding for notched devices

## Default Mode

Fallback mode when WebGL is unavailable or toggled off:

- Canvas hidden
- Bio screen becomes relative positioned
- All entrance animations disabled (elements start visible)
- Triptych always visible with natural scroll flow
- No sticky avatar

## Build Process

```bash
./build.sh
```

Compresses `index.html` → `index.php` using html-minifier-terser:
- Collapses whitespace
- Removes comments
- Minifies inline CSS and JS
- Falls back to sed/tr if npm not available

## Technical Details

### Performance

- Mobile canvas scale: 60%
- Animation pauses when tab hidden (`visibilitychange`)
- Smooth interpolation rates:
  - Fast attack: 0.06 (responsive to scroll)
  - Slow decay: 0.008 (organic fade-out)

### State Machine (Searchlight)

```
absent (8-15s) → entering (5-8s) → searching (15-25s) → leaving (5-8s) → absent
                                         ↓
                               investigating (8-15s)
                                    (if mouse detected)
```

### Email Obfuscation

Email address assembled from parts at runtime to prevent scraping:
```javascript
parts[0] + '@' + parts[1] + '.' + parts[2]
```

### External Dependencies

- Google Fonts: Space Grotesk
- rss2json.com: RSS feed proxy
- GitHub API: Commit search
- Gravatar: Profile images
