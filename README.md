# Rehoboth Beach Mayor

A SimCity-style city management game set in the real town of **Rehoboth Beach, Delaware**.

Manage funds, tourists, beach quality, roads, parking, aura, and more. The map uses real streets and real places (Funland, Dolle’s, Dogfish Head, City Hall, Bandstand, Grove Park Farmers Market, etc.).

## Features

- Real Rehoboth Beach layout (Ocean → Beach → Boardwalk → numbered streets)
- Landmark buildings with data and actions
- City health meters (Aura, Beach, Roads, Water, Parking, Traffic, Pollution, Crime)
- Demand system (Residential / Tourism / Municipal)
- Taxes, parking rates, ordinances
- Quick Projects and Build mode (Homes / Shops / Park)
- Advisor messages (SimCity-style)
- Monthly simulation with seasonal effects
- Save / Load
- Mobile-friendly + PWA-ready (installable on iOS/Android)
- Optimized for iOS Safari

## How to run

1. Clone the repo
2. Serve the folder with any static server (important for local images and PWA):

```bash
npx serve .
# or
python3 -m http.server 8000
```

3. Open in browser. On iPhone: Share → Add to Home Screen for native feel.

## Project structure

```
rehoboth-beach-mayor/
├── index.html          # Full game (HTML + CSS + JS)
├── manifest.json       # PWA manifest
├── buildings/          # Isometric building sprites
└── README.md
```

## Current status & roadmap toward SimCity 3000 density

**Done**
- Accurate geography and real places
- Isometric-style landmark sprites
- Dense residential/commercial fill
- No buildings in the ocean
- Build mode + Advisors
- iOS stability fixes
- PWA basics

**Next (true SC3000-level detail)**
1. Move map rendering to Canvas / PixiJS / Phaser isometric tile system
2. Large set of small modular building sprites (1×1, 2×2, 3×3)
3. Proper depth sorting and continuous urban fabric
4. Animated traffic / pedestrians
5. Day/night and seasonal visuals

## Credits

Real places and street layout based on the City of Rehoboth Beach.  
Game design & code by Grok + jose038.

## License

MIT (feel free to fork and improve)
