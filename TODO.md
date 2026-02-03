# Moon Lander - TODO List

## Known Issues

### High Priority

No open high priority issues at this time.

---

## Future Enhancements

### Medium Priority

#### Add fuel limitation system
**Status:** Planned
**Priority:** Medium

Add a fuel system to increase difficulty and realism:
- Starting fuel amount (e.g., 1000kg)
- Fuel consumption based on thrust percentage
- Fuel gauge in HUD
- Warning when fuel is low
- Game over if fuel runs out before completing mission

See TECHNICAL_DOC.md "Adding Fuel Limitation" section for implementation details.

---

#### Add trajectory prediction
**Status:** Planned
**Priority:** Medium

Display predicted flight path to help with landing and docking:
- Show dotted line of predicted trajectory for next 10-30 seconds
- Account for current velocity and gravity
- Don't account for future thrust (show unpowered trajectory)
- Helps player understand orbital mechanics
- Particularly useful for docking approach

See TECHNICAL_DOC.md "Trajectory Prediction" section for implementation details.

---

#### Add sound effects
**Status:** Planned
**Priority:** Low

Add audio feedback for:
- Thruster sound (looping, volume based on thrust %)
- Landing success sound
- Crash sound
- Docking success sound
- Warning beeps when in danger zone
- Background space ambience

See TECHNICAL_DOC.md "Adding Sound Effects" section for implementation details.

---

#### Add multiple landing sites
**Status:** Idea
**Priority:** Low

Add bonus objectives with multiple landing sites:
- Different coordinates on lunar surface
- Varying difficulty (terrain, distance from orbit)
- Bonus points/achievements for landing at specific sites
- Could include historical Apollo landing sites

---

## Completed

### v1.7 - 2025-12-07
- ✅ Implemented proper top-to-top docking system requiring 180° alignment
- ✅ Added Stage Select system with four starting options (Landing, Surface, Return, Docking)
- ✅ Implemented RCS (Reaction Control System) for precision translation (Left Ctrl key)
- ✅ Fixed docking port distance calculations to use proper meter units (was off by ~30m)
- ✅ Added debris center-of-mass camera tracking for crash sequences
- ✅ Removed external UI indicators - all info now displayed within canvas
- ✅ Fixed collision detection thresholds (reduced to 3m for more accurate crashes)
- ✅ Implemented proper angle wrapping for 0°/360° boundary handling
- ✅ Added direction arrows and distance indicators for Command Module location
- ✅ Fixed docked craft positioning to maintain separate visual appearance
- ✅ Ensured docked craft continue trajectory instead of freezing
- ✅ Updated README.md with comprehensive docking instructions and stage select info
- ✅ Updated TECHNICAL_DOC.md with detailed docking system documentation

### v1.6 - 2025-12-06
- ✅ Fixed takeoff issue - Lunar Module now responds to thrust after landing
- ✅ Created README.md with gameplay documentation
- ✅ Created TECHNICAL_DOC.md with technical documentation
- ✅ Organized files into MoonLander folder

### v1.5 - Previous
- ✅ Multi-phase mission system (landing → landed → return → docking → complete)
- ✅ Command Module docking mechanics
- ✅ Fine control mode with Shift key

### v1.4 - Previous
- ✅ Crash physics with debris system
- ✅ Flag planting on successful landing
- ✅ Mission briefing screen

### v1.3 - Previous
- ✅ Background mountains with smooth rendering
- ✅ Ground effects from thrusters
- ✅ Leg-based collision detection

### v1.2 - Previous
- ✅ Camera system with parallax scrolling
- ✅ Altitude scale with danger zone indicator

### v1.1 - Previous
- ✅ Orbital mechanics with centrifugal force
- ✅ Stable orbit at 1663 m/s

### v1.0 - Previous
- ✅ Basic landing mechanics
- ✅ Physics simulation (gravity, thrust)
- ✅ Landing/crash detection
- ✅ Keyboard controls

---

## Development Guidelines

When adding new features or fixing bugs:

1. **Read the code first** - Always read relevant sections before modifying
2. **Update documentation** - Keep README.md and TECHNICAL_DOC.md in sync with code changes
3. **Test thoroughly** - Test all mission phases after changes
4. **Maintain code style** - Follow existing patterns and conventions
5. **Add comments** - Document complex logic or physics calculations
6. **Update this TODO** - Move completed items to the Completed section with version number

## File References

- `moon-lander.html` - Main game file (all code)
- `README.md` - Player-facing gameplay documentation
- `TECHNICAL_DOC.md` - Developer technical documentation
- `TODO.md` - This file, tracking issues and future work
