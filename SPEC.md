# Escape From Creepy Pete - Game Specification

## 1. Project Overview

**Project Name:** Escape From Creepy Pete  
**Type:** Browser-based 2D arcade game  
**Core Functionality:** A chase game where the player must navigate a map to reach a safe zone while avoiding Creepy Pete  
**Target Users:** Casual gamers looking for a quick, tense survival experience

---

## 2. UI/UX Specification

### Layout Structure

- **Canvas Area:** Full viewport game canvas (100vw x 100vh)
- **HUD Overlay:** Top-left corner for game stats
- **Start Screen:** Centered modal with title and start button
- **Game Over Screen:** Centered modal with result and restart button
- **Responsive:** Canvas scales to fit viewport while maintaining aspect ratio

### Visual Design

#### Color Palette
- **Background (Map):** `#1a1a2e` (deep navy)
- **Walls/Obstacles:** `#16213e` (dark blue) with `#0f3460` (medium blue) border
- **Floor tiles:** `#1a1a2e` with subtle `#252545` grid lines
- **Player:** `#00d9ff` (cyan glow)
- **Creepy Pete:** `#ff6b6b` (coral red) with `#ffd93d` (yellow) glasses
- **Safe Zone:** `#4ade80` (green) with pulsing glow animation
- **UI Text:** `#ffffff` (white)
- **UI Accent:** `#fbbf24` (amber)
- **Danger indicator:** `#ef4444` (red)

#### Typography
- **Primary Font:** "Courier Prime", monospace (retro game feel)
- **Title:** 48px, bold, `#fbbf24`
- **HUD:** 18px, `#ffffff`
- **Buttons:** 20px, bold

#### Spacing
- HUD padding: 20px from edges
- Modal padding: 40px
- Button padding: 15px 40px

#### Visual Effects
- Player has subtle cyan glow/shadow
- Creepy Pete has red pulsing aura when close (danger indicator)
- Safe zone has animated green pulse
- Screen shake on collision
- Smooth character movement

### Components

#### Player Character
- Shape: Circle with directional indicator (triangle showing facing)
- Size: 20px radius
- Color: Cyan (`#00d9ff`)
- Movement: 8-directional using WASD or Arrow keys
- Speed: 4 pixels per frame

#### Creepy Pete
- Shape: Circle with glasses and backpack visual details
- Size: 25px radius
- Color: Red body (`#ff6b6b`)
- Glasses: Two yellow rectangles (`#ffd93d`)
- Backpack: Dark rectangle on back (`#8b4513`)
- AI: Follows player with slightly slower speed than player (3.5 pixels per frame)
- Behavior: Starts at random corner, pathfinds toward player

#### Safe Zone
- Shape: Rounded rectangle
- Size: 120px x 80px
- Location: Random position on right side of map
- Color: Green (`#4ade80`) with pulsing glow
- Animation: Opacity pulse 0.6 to 1.0 over 1 second

#### Map/Obstacles
- Grid-based tile map (20x15 tiles for 800x600 game area)
- Walls: Rectangular blocks that block movement
- Obstacles placed strategically to create chase dynamics
- Maze-like structure encouraging strategic movement

#### HUD Elements
- Timer: Shows elapsed survival time
- Status: "RUN!" or "PETE IS CLOSE!" warning
- Distance to safe zone indicator

#### Start Screen
- Game title "ESCAPE FROM CREEPY PETE"
- Subtitle: "He just wants to hang out... FOREVER"
- "START GAME" button
- Controls hint: "WASD or Arrow Keys to move"

#### Game Over Screen (Win)
- "YOU ESCAPED!" message in green
- Final time display
- "PLAY AGAIN" button

#### Game Over Screen (Lose)
- "CAUGHT!" message in red
- Creepy Pete ascii art
- "TRY AGAIN" button

---

## 3. Functionality Specification

### Core Features

1. **Player Movement**
   - WASD or Arrow key controls
   - 8-directional movement (diagonal allowed)
   - Collision detection with walls
   - Smooth movement at 60fps

2. **Creepy Pete AI**
   - Follows player position
   - Basic pathfinding (direct line with obstacle avoidance)
   - Speed: 3.5 pixels/frame (slightly slower than player)
   - Gets faster as game progresses (difficulty scaling)

3. **Collision Detection**
   - Player-Wall: Prevent movement through walls
   - Player-Pete: Trigger game over
   - Player-SafeZone: Trigger win condition

4. **Timer System**
   - Starts when game begins
   - Runs until win or lose
   - Displayed in HUD
   - Shows final time on game over

5. **Win Condition**
   - Player reaches safe zone
   - Display victory screen with time

6. **Lose Condition**
   - Pete catches player (collision)
   - Display game over screen

### User Interactions
- Keyboard input for movement
- Click to start/restart game
- Responsive to window resize

### Edge Cases
- Prevent player from leaving map bounds
- Pete cannot get stuck on obstacles
- Handle simultaneous key presses
- Pause game when tab not focused

---

## 4. Acceptance Criteria

1. ✅ Game loads and displays start screen
2. ✅ Player moves smoothly with WASD/Arrow keys
3. ✅ Player cannot pass through walls
4. ✅ Creepy Pete actively chases player
5. ✅ Collision with Pete triggers lose state
6. ✅ Reaching safe zone triggers win state
7. ✅ Timer displays and updates correctly
8. ✅ Game can be restarted after win/lose
9. ✅ Visual design matches color palette
10. ✅ All animations are smooth (60fps target)
