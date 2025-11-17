# CLAUDE.md - AI Assistant Guide for The Moving Dot

## Project Overview

**The Moving Dot** is an interactive web-based animation project that explores movement, presence, and interaction through a canvas-based dot with multiple movement modes. It's a single-page, self-contained HTML application with no external dependencies.

### Key Characteristics
- **Type**: Interactive web animation / artistic exploration
- **Tech Stack**: Vanilla HTML5, CSS3, JavaScript (ES6+)
- **Dependencies**: None (self-contained single file)
- **Deployment**: Static hosting (GitHub Pages, Netlify, etc.)
- **Browser Support**: Modern browsers with Canvas API support

---

## Repository Structure

```
theonedot/
├── .git/                 # Git repository metadata
├── index.html           # Main application (HTML, CSS, JS all-in-one)
└── CLAUDE.md            # This file
```

### File Details

#### `index.html` (474 lines)
The entire application is contained in this single file with three main sections:

1. **HTML Structure** (lines 1-175)
   - Semantic HTML5 structure
   - Canvas element for rendering
   - Controls panel with mode buttons and settings
   - Info panel for mode descriptions

2. **CSS Styling** (lines 7-173)
   - Modern gradient backgrounds
   - Glass-morphism UI effects (backdrop-filter, translucent backgrounds)
   - Responsive design with mobile breakpoints
   - Custom styled range inputs and buttons
   - Color scheme: Dark theme with purple/blue gradients

3. **JavaScript Logic** (lines 221-471)
   - Canvas rendering and animation loop
   - Six movement modes (follow, orbit, random, sine, spiral, physics)
   - Event handling (mouse tracking, clicks, resize)
   - Settings management (size, speed, trail, glow)
   - Physics simulation with gravity and friction

---

## Core Functionality

### Movement Modes

The application features six distinct animation modes:

1. **Follow Mouse** (index.html:339-343)
   - Smooth cursor following with easing
   - Uses lerp interpolation: `dot.x += (mouse.x - dot.x) * speed`

2. **Orbital Motion** (index.html:345-352)
   - Circular motion around center
   - Uses trigonometry: `Math.cos/sin(time * speed) * radius`

3. **Random Walk** (index.html:354-362)
   - Stochastic target selection
   - Smooth interpolation to random targets

4. **Sine Wave** (index.html:364-368)
   - Horizontal motion with vertical sine wave
   - Mathematical pattern visualization

5. **Spiral** (index.html:370-377)
   - Expanding/contracting circular motion
   - Dynamic radius based on time

6. **Physics Simulation** (index.html:379-408)
   - Click-to-apply forces
   - Gravity, friction, and boundary collision
   - Realistic physics with bounce effect

### Key JavaScript Objects

```javascript
// Dot state (index.html:230-239)
dot = {
    x, y,          // Current position
    vx, vy,        // Velocity (physics mode)
    size,          // Radius in pixels
    color,         // Fill color
    targetX, targetY  // Target for random walk
}

// Settings state (index.html:248-254)
settings = {
    mode,          // Current movement mode
    speed,         // Animation speed (0.01-0.5)
    trail,         // Trail effect boolean
    glow,          // Glow effect boolean
    size           // Dot size (10-100px)
}

// Mouse state (index.html:242-245)
mouse = { x, y }   // Current cursor position
```

### Rendering Pipeline

The animation loop follows this pattern:

```
animate() → updateDot() → draw() → requestAnimationFrame(animate)
```

1. **updateDot()** (index.html:335-410): Updates dot position based on current mode
2. **draw()** (index.html:413-460): Renders canvas with trail/glow effects
3. **requestAnimationFrame**: Ensures smooth 60fps animation

---

## Development Conventions

### Code Style

**JavaScript Conventions:**
- Vanilla ES6+ syntax (no frameworks)
- Function declarations for top-level functions
- Const for event listeners and DOM references
- Let for mutable state
- Arrow functions for inline callbacks
- Switch statements for mode logic
- Descriptive variable names (e.g., `centerXSpiral`, `spiralRadius`)

**CSS Conventions:**
- Mobile-first responsive design
- CSS custom properties could be added for theming
- Consistent 20px base spacing unit
- rgba() for transparency effects
- Gradient backgrounds using linear-gradient/radialGradient

**HTML Conventions:**
- Semantic element names (id="canvas", class="controls")
- Inline onclick handlers for simplicity (could be refactored to addEventListener)
- ARIA labels should be added for accessibility

### Color Palette

```css
Background: #0f0f1e → #1a1a2e (gradient)
Primary: #667eea → #764ba2 (purple-blue gradient)
Accent: #f093fb → #f5576c (pink gradient)
Text: #e0e0e0 (light gray)
Text secondary: #aaa, #bbb (grays)
UI panels: rgba(30, 30, 50, 0.85)
```

### Performance Considerations

- **Canvas clearing**: Uses semi-transparent fills for trail effect instead of clearing
- **Animation**: Uses requestAnimationFrame for optimal performance
- **Event throttling**: No throttling implemented (could be added for resize/mousemove)
- **Mobile**: Hides info panel on mobile to reduce clutter

---

## Development Workflow

### Local Development

1. **Setup**: No build process required
   ```bash
   # Simply open index.html in a browser
   open index.html
   # Or use a local server
   python -m http.server 8000
   ```

2. **Live Reload**: Use browser dev tools or a simple file watcher
   - VS Code: Live Server extension
   - Command line: `browser-sync start --server --files "*.html"`

### Git Workflow

**Current Branch**: `claude/claude-md-mi38jxclq48838r1-01BzEdhysyXNaf7z8xvS5hp4`

**Standard workflow:**
```bash
# Make changes to index.html
git add index.html
git commit -m "Descriptive commit message"
git push -u origin <branch-name>
```

**Commit Message Guidelines:**
- Use present tense: "Add feature" not "Added feature"
- Be descriptive: Reference specific modes or features changed
- Examples:
  - "Add gravity physics to physics mode"
  - "Fix responsive layout on mobile devices"
  - "Update color scheme to improve contrast"

### Testing

**Manual Testing Checklist:**
- [ ] All six modes work correctly
- [ ] Settings (size, speed, trail, glow) respond immediately
- [ ] Mouse tracking is smooth and responsive
- [ ] Physics mode responds to clicks
- [ ] Canvas resizes properly on window resize
- [ ] Mobile layout is functional (test at 768px breakpoint)
- [ ] No console errors in browser DevTools
- [ ] Performance is smooth (60fps) on target devices

**Browser Compatibility:**
- Chrome/Edge: Full support
- Firefox: Full support
- Safari: Check backdrop-filter support
- Mobile browsers: Test touch interactions

---

## Common Tasks for AI Assistants

### Adding a New Movement Mode

1. **Add button to HTML** (around line 187)
   ```html
   <button onclick="setMode('newmode')">New Mode</button>
   ```

2. **Add mode description** (around line 261)
   ```javascript
   'newmode': 'Description of the new mode behavior.'
   ```

3. **Implement mode logic** (in updateDot function, around line 335)
   ```javascript
   case 'newmode':
       // Update dot.x and dot.y
       break;
   ```

### Modifying Visual Styling

**Key style sections:**
- Overall theme: body styles (lines 14-20)
- Control panel: .controls (lines 32-43)
- Buttons: button styles (lines 66-87)
- Canvas rendering: draw() function (lines 413-460)

### Adding New Settings

1. **Add to HTML controls** (around line 193)
2. **Add to settings object** (line 248)
3. **Add event listener** (around line 293)
4. **Use in draw() or updateDot()** functions

### Performance Optimization

**If animation is slow:**
- Reduce canvas size for mobile
- Simplify trail effect (increase alpha in line 416)
- Throttle mousemove events
- Use integer coordinates (Math.round)
- Reduce glow radius multiplier

---

## Deployment

### Static Hosting

**GitHub Pages:**
```bash
# Push to main branch, enable GitHub Pages in repo settings
git push origin main
# Site available at: https://username.github.io/theonedot
```

**Netlify/Vercel:**
- Drag and drop index.html to Netlify/Vercel dashboard
- Or connect GitHub repo for automatic deployments

**CDN/S3:**
- Upload index.html to S3 bucket
- Enable static website hosting
- Set index.html as index document

### No Build Required
- No transpilation needed (modern JS only)
- No bundling required (single file)
- No dependency installation
- Works offline (no external resources)

---

## Architectural Decisions

### Why Single File?

**Benefits:**
- Maximum portability
- No build complexity
- Easy to share and deploy
- Fast initial load
- No HTTP requests for assets

**Trade-offs:**
- Harder to maintain at scale
- No code splitting
- No module system benefits

**When to refactor:**
- If file exceeds 1000 lines
- If adding multiple features/modes
- If adding external libraries
- If implementing complex state management

### Potential Improvements

**Architecture:**
- [ ] Split into separate HTML/CSS/JS files
- [ ] Use ES6 modules for mode logic
- [ ] Implement proper state management pattern
- [ ] Add TypeScript for type safety

**Features:**
- [ ] Add color picker for dot customization
- [ ] Implement preset saving (localStorage)
- [ ] Add keyboard shortcuts
- [ ] Implement touch gestures for mobile
- [ ] Add audio/music synchronization
- [ ] Screen recording capability

**Accessibility:**
- [ ] Add ARIA labels and roles
- [ ] Implement keyboard navigation
- [ ] Add reduced motion preference support
- [ ] Improve color contrast ratios
- [ ] Add screen reader descriptions

**Performance:**
- [ ] Implement event throttling
- [ ] Add WebGL rendering for complex effects
- [ ] Optimize trail rendering
- [ ] Add performance monitoring

---

## AI Assistant Guidelines

### When Making Changes

1. **Always read the file first**: Use Read tool before editing
2. **Test incrementally**: Small changes are easier to debug
3. **Preserve existing style**: Match indentation and naming conventions
4. **Consider backward compatibility**: Don't break existing modes
5. **Update this document**: Keep CLAUDE.md in sync with changes

### Code Review Checklist

- [ ] No syntax errors or typos
- [ ] Consistent indentation (4 spaces)
- [ ] Comments added for complex logic
- [ ] Variable names are descriptive
- [ ] No console.log statements left in
- [ ] Canvas bounds are respected
- [ ] Mobile responsiveness maintained
- [ ] All modes still functional

### Common Pitfalls to Avoid

1. **Canvas coordinate errors**: Remember canvas origin is top-left
2. **Performance issues**: Avoid complex operations in animation loop
3. **Mobile breakage**: Test at 768px breakpoint
4. **State mutation bugs**: Be careful with shared state
5. **Event listener leaks**: Clean up listeners if adding/removing dynamically
6. **CSS specificity issues**: Test style changes across all modes

### Communication Style

- Be concise and technical
- Reference line numbers when discussing code
- Explain trade-offs when suggesting alternatives
- Ask clarifying questions for ambiguous requests
- Provide examples for complex changes

---

## Project Philosophy

This project explores the intersection of **mathematics, art, and interaction**. The moving dot serves as a meditation on:

- **Presence**: The dot exists and moves continuously
- **Intention**: User interaction creates causality (especially in physics mode)
- **Pattern**: Mathematical functions create beauty
- **Emergence**: Simple rules create complex behaviors

When making changes, consider how they serve this exploration of movement and interaction.

---

## Resources

### Canvas API Documentation
- [MDN Canvas Tutorial](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API/Tutorial)
- [HTML5 Canvas Reference](https://www.w3schools.com/html/html5_canvas.asp)

### Animation Techniques
- [requestAnimationFrame](https://developer.mozilla.org/en-US/docs/Web/API/window/requestAnimationFrame)
- [Easing Functions](https://easings.net/)

### Physics Simulation
- [Game Physics](https://www.toptal.com/game/video-game-physics-part-i-an-introduction-to-rigid-body-dynamics)

---

## Changelog

### Version 1.0 (Current)
- Initial release with six movement modes
- Interactive controls and settings
- Responsive design
- Trail and glow effects

---

## Contact & Contributing

For questions or contributions, refer to the repository issues or pull request process.

**Last Updated**: 2025-11-17
**Document Version**: 1.0
