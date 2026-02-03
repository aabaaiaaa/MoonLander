# Moon Lander

A realistic 2D lunar landing simulation game where you pilot the Apollo Lunar Module through a complete mission: de-orbit, land on the Moon, and return to dock with the Command Module in orbit.

## Getting Started

When you launch the game, you'll see a **Stage Select** screen with four options:
- **Landing Phase**: Start in orbit and land on the Moon
- **Surface Operations (Landed)**: Start on the surface, ready to take off
- **Return to Orbit**: Start 100m above surface with upward velocity
- **Docking with Command Module**: Start in orbit near the Command Module for docking practice

## Mission Overview

The complete mission has four phases:

1. **Landing Phase**: Safely land the Lunar Module on the Moon's surface
2. **Surface Operations**: Maintain control on the surface (flag is planted automatically)
3. **Return Phase**: Launch from the surface and return to stable orbit
4. **Docking Phase**: Rendezvous and dock with the Command Module

## Controls

### Basic Controls
- **Up Arrow**: Increase thrust (2% increments)
- **Down Arrow**: Decrease thrust (2% increments)
- **Left Arrow**: Rotate counter-clockwise
- **Right Arrow**: Rotate clockwise
- **Space Bar**: Restart mission (after crash or completion)

### Advanced Controls
- **Hold Shift**: Activate fine control mode (10x slower adjustments for precision docking)
- **Left Ctrl**: Toggle RCS thrusters (for precision translation during docking)

## How to Play

### Landing Phase

Your first objective is to safely land on the lunar surface. This requires:

**Landing Requirements:**
- Vertical speed < 5 m/s
- Horizontal speed < 5 m/s
- Relatively upright orientation (within reasonable angle)
- Landing on the legs (not the body)

**Tips for Landing:**
1. Start by reducing horizontal velocity while still at high altitude
2. Use retrograde burns (thrust opposite to your velocity direction)
3. The velocity arrow shows your current trajectory
4. Monitor your altitude on the right-side scale
5. Watch the G-force indicator - high G-forces make control difficult
6. Ground effects from your thrusters appear below 30 meters
7. Mountains are only visible in the final 250 meters

**What Happens if You Crash:**
- The Lunar Module breaks into 11 pieces
- Debris tumbles and bounces across the lunar surface
- A crater is left at the impact site
- Press Space to restart

### Surface Operations

Once landed successfully:
- The American flag is automatically planted at your landing site
- You maintain full control of the Lunar Module
- Take off when ready by increasing thrust

### Return to Orbit

To complete the return phase, you must:
- Reach an altitude of 10,000 meters or higher
- Achieve horizontal velocity of at least 1666 m/s (orbital speed)

**Tips for Return:**
1. Launch straight up initially to clear the surface
2. Gradually pitch over to build horizontal velocity
3. Time your gravity turn to efficiently reach orbital speed
4. The Command Module will appear once you achieve orbit

### Docking Phase

Once in orbit, the Command Module appears ahead of you. The Lunar Module automatically rotates 90° to present its docking port for docking.

**Docking Requirements:**
- **Distance**: Less than 2 meters between docking ports
- **Relative velocity**: Less than 0.5 m/s
- **Orientation**: Lunar Module must be 180° opposite to Command Module (within ~17 degrees tolerance)

**Understanding Top-to-Top Docking:**
Both craft have docking ports on their "tops" (when upright). For the ports to meet:
- The Command Module remains upright with its docking port pointing upward
- The Lunar Module must flip upside down (180° rotation) so its docking port points downward
- When properly aligned, both docking ports face each other and can connect

**Docking Displays (shown within the canvas):**
- **Distance indicator** (top center): Shows range between docking ports in meters
- **Relative speed**: Your velocity relative to Command Module (when close)
- **Alignment indicator**: Shows angular offset from perfect 180° alignment
  - Green: Well aligned (ready to dock)
  - Red: Needs adjustment
- **Docking port colors**:
  - Green: Ready to dock (aligned, slow, close)
  - Yellow: Approaching or aligned but not close enough
  - Red: Not ready
- **Dotted cyan line**: Connects both docking ports when aligned or close (< 20m)

**Tips for Docking:**
1. Use SHIFT for fine control during final approach
2. Use LEFT CTRL to enable RCS thrusters for precise translation
3. Match the Command Module's velocity first (1666 m/s horizontal)
4. Rotate the Lunar Module upside down (180°) to align docking ports
5. Watch the alignment indicator - it should show close to 0° offset
6. The dotted line will appear when properly aligned, showing port positions
7. Slowly close the distance while keeping relative velocity very low (<0.5 m/s)
8. Make small, precise adjustments in the final meters
9. Patience is key - rushing causes collisions

**Docking Hazards:**
- Approaching too fast (>2 m/s) at close range will cause a collision
- Both craft will be destroyed and break into debris
- Medium speeds (0.5-2 m/s) at close range will cause a bounce

## Game Physics

This simulation uses realistic lunar physics:
- **Moon gravity**: 1.62 m/s² (about 1/6 of Earth's gravity)
- **No atmosphere**: No drag, no air resistance
- **Orbital mechanics**: Centrifugal force maintains stable orbit at ~1666 m/s horizontal velocity
- **Unlimited fuel**: Focus on piloting skill, not resource management

## Display Elements

### Main View
All information is displayed within the simulation canvas:
- **Lunar Module**: Always centered on screen (world moves around you)
- **Command Module**: Triangular spacecraft visible in orbit (when in docking phase)
- **Stars**: Background star field (moves at 10% speed for parallax effect)
- **Mountains**: Foreground and background mountains (visible below 250m)
- **Ground**: Lunar surface with realistic gray regolith
- **Velocity Arrow**: Blue arrow showing your trajectory
- **Ground Effects**: Thruster plumes interacting with surface (below 30m)
- **RCS Plumes**: Small gas puffs when RCS thrusters are active

### On-Screen Indicators
- **Altitude Scale** (right side): Dynamic scale showing your height
- **G-force Display**: Current acceleration in lunar G's (appears when significant)
- **Mission Messages**: Status updates and phase information
- **Docking Information**: Distance, alignment, and relative speed (when near Command Module)

### Surface Features
- **Landing craters**: Mark where you've crashed
- **American flag**: Planted at successful landing sites
- **Command Module**: Triangular spacecraft with docking port at apex

### Docking Visual Aids
- **Docking port ring**: Extends from top of Lunar Module when within 10m of Command Module
- **Docking port indicator**: Color-coded circle on Command Module showing docking readiness
- **Dotted line**: Connects docking ports when aligned or close
- **Direction arrow**: Points toward Command Module when off-screen

## Mission Success

Complete all four phases to achieve mission success:
1. Land safely without crashing
2. Maintain control on surface
3. Return to stable orbit (10km altitude, 1666+ m/s)
4. Successfully dock with Command Module (ports connected, continuing orbital trajectory)

When docked successfully, both craft remain visibly separate, connected only at their docking ports, and continue moving through space together!

Good luck, astronaut!
