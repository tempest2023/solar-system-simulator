# 🌌 Solar System Simulator - Eclipse Predictor

An interactive solar system simulator that accurately models planetary orbits and predicts solar eclipses. Built as a single HTML file with no dependencies — runs in any browser.

## Features

- **Accurate Orbital Mechanics** — Keplerian orbital elements with Newton-Raphson solver
- **Full Solar System** — All 8 planets plus Moon with J2000 epoch parameters
- **Eclipse Prediction** — Detects partial, annular, and total solar eclipses
- **Interactive Visualization** — 2D top-down view with real-time animation
- **Time Controls** — Play/pause, speed adjustment, date picker
- **Eclipse List** — Pre-scanned eclipses from 2000–2030

## How to Use

1. Open `index.html` in any web browser
2. Click **Play** to start the simulation
3. Adjust speed with the slider (0.1 days/sec to 1250 days/sec)
4. View upcoming eclipses in the sidebar
5. Use mouse wheel to zoom, drag to pan
6. Switch between Inner/Outer/All planet views

---

## Development Story

This project was built in a single conversation with Claude Code (Claude). Below is the original prompt, the thinking process, and the implementation plan.

### User's Prompt

> Create a simulator for the solar system and predict solar eclipses.

### Claude's Thinking Process

The request required several key decisions:

1. **Technology Choice**: A single HTML file with embedded JavaScript was chosen for maximum portability — no build tools, no dependencies, runs anywhere.

2. **Orbital Mechanics**: The core challenge is calculating planet positions accurately. The solution uses:
   - **Keplerian orbital elements** (semi-major axis, eccentricity, inclination, etc.) sourced from NASA JPL
   - **Kepler's equation** solved via Newton-Raphson iteration to convert mean anomaly → eccentric anomaly → true anomaly
   - **3D rotation matrices** to transform from orbital plane to ecliptic coordinates

3. **Eclipse Detection**: Solar eclipses occur when the Moon passes between Sun and Earth. The algorithm:
   - Computes geocentric vectors to Sun and Moon
   - Calculates angular separation between them
   - Computes apparent angular radii based on physical sizes and distances
   - Classifies eclipse type by comparing apparent sizes and separation

4. **Visualization**: Canvas-based 2D rendering with:
   - Starfield background
   - Orbit paths
   - Planet bodies with glow effects
   - Sun with corona effect
   - Eclipse shadow visualization

### Implementation Plan (as designed)

```
# Solar System Simulator with Eclipse Prediction

## Context
Create an interactive solar system simulator that accurately models planetary
orbits and predicts solar eclipses. The simulator will use Keplerian orbital
mechanics to calculate celestial body positions and detect when the Moon passes
between the Sun and Earth.

## Technology Choice
Single HTML file with embedded JavaScript — runs in any browser, no dependencies.

## Architecture

### Core Components

1. **Orbital Mechanics Engine**
   - Keplerian orbital elements for all planets
   - Kepler's equation solver (Newton-Raphson method)
   - Position calculation from epoch time

2. **Solar System Model**
   - Sun, Mercury, Venus, Earth, Moon, Mars, Jupiter, Saturn, Uranus, Neptune
   - Accurate orbital parameters (J2000 epoch)

3. **Eclipse Detector**
   - Calculate apparent angular separation of Sun and Moon from Earth
   - Account for apparent sizes (angular diameter)
   - Classify eclipse type: partial, annular, total

4. **Renderer**
   - 2D top-down view of solar system
   - Real-time orbit visualization
   - Eclipse indicator with visual effects
   - Time controls (play/pause, speed adjustment, date picker)

### Eclipse Detection Algorithm

1. Calculate Sun and Moon positions in geocentric coordinates
2. Compute angular separation: θ = arccos(Sun·Moon / |Sun||Moon|)
3. Calculate apparent radii: r = arctan(R / d)
4. If θ < r_sun + r_moon: eclipse detected
5. Classify:
   - Total: r_moon > r_sun and θ < r_moon - r_sun
   - Annular: r_moon < r_sun and θ < r_sun - r_moon
   - Partial: otherwise
```

### Key Technical Details

**Orbital Elements (J2000 Epoch)**

| Planet  | Semi-Major Axis (AU) | Eccentricity | Period (days) |
|---------|---------------------|--------------|---------------|
| Mercury | 0.387               | 0.206        | 87.97         |
| Venus   | 0.723               | 0.007        | 224.70        |
| Earth   | 1.000               | 0.017        | 365.26        |
| Moon    | 0.00257             | 0.055        | 27.32         |
| Mars    | 1.524               | 0.093        | 686.98        |
| Jupiter | 5.203               | 0.048        | 4332.59       |
| Saturn  | 9.537               | 0.054        | 10759.22      |
| Uranus  | 19.189              | 0.047        | 30688.50      |
| Neptune | 30.070              | 0.009        | 60182.00      |

**Eclipse Classification**

- **Total**: Moon's apparent radius > Sun's apparent radius, and angular separation < difference
- **Annular**: Moon's apparent radius < Sun's apparent radius, and angular separation < difference
- **Partial**: Angular separation < sum of apparent radii (but not total or annular)

### Files

```
solar-system-simulator/
├── index.html    # Complete simulator (HTML + CSS + JavaScript)
└── README.md     # This file
```

## License

MIT
