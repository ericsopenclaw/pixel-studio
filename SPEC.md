# Pixel Studio - Specification

## Overview
**Pixel Studio** is a fun, polished pixel art editor built as a single-page web application. It features a responsive dark mode UI with smooth animations, satisfying interactions, and all the tools needed to create pixel art masterpieces.

---

## Core Features

### 1. Canvas System
- **Canvas Sizes:** 16×16, 32×32 (default), 64×64 pixels
- **Grid Overlay:** Toggleable grid lines for precise editing
- **Zoom:** Canvas auto-scales to fit the viewport while maintaining pixel-perfect rendering
- **Touch Support:** Works on mobile/tablet with touch drawing

### 2. Drawing Tools
| Tool | Icon | Description |
|------|------|-------------|
| **Pencil** | ✏️ | Draw single pixels (default tool) |
| **Eraser** | 🧹 | Clear pixels to transparent |
| **Fill Bucket** | 🪣 | Flood fill connected same-color pixels |
| **Clear Canvas** | 🗑️ | Clear entire canvas (with confirmation modal) |

### 3. Color System
- **Curated Palette:** 32 popular pixel art colors organized by hue
- **Color Picker:** Native HTML5 color input for custom colors
- **Color History:** Last 8 used colors (persisted)
- **Current Color Preview:** Large swatch showing active color

### 4. Preset Templates
- **Blank:** Empty canvas (default)
- **Sprite:** Simple character outline
- **Icon:** App icon base shape
- **Scene:** Small landscape starter

Templates display as clickable thumbnails in a collapsible panel.

### 5. History (Undo/Redo)
- **Undo:** `Ctrl/Cmd + Z` or undo button
- **Redo:** `Ctrl/Cmd + Shift + Z` or redo button
- **History Depth:** 50 states maximum
- Visual feedback when at history bounds

### 6. Export & Save
- **Export PNG:** Download canvas as transparent PNG with actual pixel size
- **Save to localStorage:** Auto-save on draw + manual save button
- **Load from localStorage:** Restore last session on page load
- **Clear Save:** Option to reset saved data

### 7. UI/UX Details
- **Dark Mode:** Beautiful dark theme with accent colors
- **Responsive:** Works on desktop, tablet, and mobile
- **Animations:**
  - Tool selection bounce
  - Color selection pulse
  - Button hover glow
  - Canvas clear fade-out effect
  - Export success confetti burst
- **Tooltips:** Helpful hints on hover
- **Keyboard Shortcuts:**
  - `P` → Pencil
  - `E` → Eraser
  - `F` → Fill
  - `G` → Toggle Grid
  - `Ctrl+Z` → Undo
  - `Ctrl+Shift+Z` → Redo
  - `Ctrl+S` → Save
  - `Ctrl+E` → Export

---

## Technical Architecture

### HTML Structure
```
body
├── header (logo, title)
├── main.app-container
│   ├── aside.toolbar (tools, sizes)
│   ├── section.canvas-area
│   │   ├── canvas#pixel-canvas
│   │   └── canvas#grid-overlay
│   └── aside.palette-panel
│       ├── .current-color
│       ├── .color-history
│       ├── .color-palette
│       └── .templates
└── footer (export, save controls)
```

### CSS Architecture
- CSS Custom Properties for theming
- Flexbox/Grid for layout
- CSS animations for micro-interactions
- Media queries for responsive breakpoints:
  - Mobile: < 640px (stacked layout)
  - Tablet: 640px - 1024px
  - Desktop: > 1024px (side-by-side panels)

### JavaScript Architecture
```javascript
const PixelStudio = {
  state: {
    canvasSize: 32,
    currentTool: 'pencil',
    currentColor: '#000000',
    colorHistory: [],
    history: [],
    historyIndex: -1,
    gridVisible: true,
    isDrawing: false
  },
  
  methods: {
    // Canvas
    initCanvas(),
    resizeCanvas(size),
    drawPixel(x, y, color),
    clearCanvas(),
    getPixelAt(x, y),
    
    // Tools
    usePencil(x, y),
    useEraser(x, y),
    useFill(x, y),
    
    // History
    saveState(),
    undo(),
    redo(),
    
    // Export/Save
    exportPNG(),
    saveToStorage(),
    loadFromStorage(),
    
    // Templates
    loadTemplate(name),
    
    // UI
    updateUI(),
    showNotification(message, type),
    playAnimation(element, animation)
  }
}
```

### Color Palette
Curated 32-color palette optimized for pixel art:
```
Blacks/Grays: #000000, #1a1a2e, #16213e, #0f3460, #4a4a4a, #7a7a7a, #b0b0b0, #ffffff
Reds/Pinks: #e94560, #f05454, #ff6b6b, #ffa8a8
Oranges/Yellows: #ff9a3c, #ffc93c, #f4e04d, #f7f7a7
Greens: #00af91, #00d9a5, #38e54d, #9aff9a
Blues: #4cc9f0, #4895ef, #3f37c9, #1b1464
Purples: #7209b7, #b5179e, #f72585, #ff6ec7
Browns/Skin: #a17c6b, #c9a690, #f0d9b5, #d6a57e
```

---

## Interaction Details

### Drawing
1. Mouse/touch down → start drawing, save state to history
2. Mouse/touch move while down → continue drawing
3. Mouse/touch up → stop drawing, finalize state

### Fill Algorithm
Flood fill using queue-based BFS for performance:
- Get target color at click point
- Skip if same as fill color
- Add all connected same-color pixels to fill color

### Canvas Rendering
- Use OffscreenCanvas for state management (or 2D array fallback)
- Render to visible canvas with pixelated scaling
- Grid overlay on separate canvas layer

### Responsiveness
- Mobile: Vertical stack with collapsible panels
- Touch: Larger hit targets for tool buttons
- Pinch-zoom disabled to prevent conflicts

---

## Persistence

### localStorage Schema
```json
{
  "pixelStudio": {
    "version": 1,
    "canvasSize": 32,
    "canvasData": "base64-encoded-png",
    "colorHistory": ["#000000", "#ffffff"],
    "gridVisible": true,
    "lastSaved": "2024-01-01T00:00:00Z"
  }
}
```

---

## Polish & Delight

### Sound Effects (Optional/Future)
- Soft click on pixel draw
- Swoosh on fill
- Success chime on export

### Visual Feedback
- Pixel cursor follows mouse
- Highlight cell on hover
- Ripple effect on tool selection
- Checkered background for transparency
- Toast notifications slide in from bottom

### Easter Eggs
- Keyboard shortcut `H` for help modal
- Rainbow mode when drawing 100+ pixels in session

---

## File Structure
```
pixel-studio/
├── index.html (single file with embedded CSS/JS)
└── SPEC.md (this file)
```

---

## Browser Support
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+
- Mobile Safari / Chrome for Android

---

*Built with ❤️ for pixel artists everywhere*
