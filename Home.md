## Guitar Zero (ECE 287: Final Project)
### DE1-SoC FPGA | Digital Systems Design  
### Authors: Ashton Geoit and Naveen Gnanavelan

## Table of Contents
1. [Problem Description](#problem-description)
2. [Background Information](#background-information)
3. [Hardware Description](#hardware-description)
4. [Verilog Architecture](#verilog-architecture)
5. [Gameplay Logic](#gameplay-logic)
6. [Results](#results)
7. [Conclusion](#conclusion)
8. [Media Documentation](#media-documentation)
9. [Citations & Inspirations](#citations--inspirations)

---

## Problem Description
The objective of this project was to design and implement a fully-hardware driven rhythm game on the DE1-SoC FGPA using purely Verilog. Unlike software-driven game engines, this system performs all of its rendering, timing, movement, collision detecting, scoring, difficulty scaling, and state control entirely in digital circuitry/hardware *without* a processor, any firmware, or stored program execution.

The primary goal was to develop a **640×480 @ 60 Hz VGA video stream** and compute the proper gameplay updates at **60 Hz frame rate**, while rendering the pixels at 25 MHz. The game incorporates four note lanes, falling notes generated pseudo-randomly, hit-window detection (Perfect/Good/OK/Miss), a scoring and deduction system, dynamic difficulty, combo multipliers, and a 3-minute countdown timer. The player must reach **255 points (8-bit max)** before the time runs out in order to win.

This design portrays the capabilities that pure hardware has, requiring careful partitioning between the **pixel rate (25 MHz)** operations and frame-rate (60 Hz) logic updates. The system needs to run glitch-free for the entirety of the 180-second game cycle with no timing violations, making it a very difficult exercise in terms of hardware timing, FGPA-based real-time systems, and digital graphics display.

---

## Background Information
This project integrates multiple foundational concepts from ECE 287: digital systems design, including VGA timing, procedural graphics generation, synchronous logic updates, object pooling, finite-state machines, and debounced input processing.

### VGA Timing
A ~25 MHz pixel clock is derived from the 50 MHz DE1-SoC oscillator to satisfy VGA 640×480 @ 60 Hz timing. The controller implements:
- Horizontal counter: **0–799**
- Vertical counter: **0–524**
- Active video region: **640×480**
- HSYNC and VSYNC pulses per VESA standard

Every pixel is calculated procedurally in real time. No framebuffer is used because a full 640×480×8-bit buffer would require ~300 kB, exceeding on-chip memory. Instead, pixel colors are determined solely from the VGA beam coordinates and current game state.

### Frame-Tick Timing
Gameplay updates must occur exactly once per frame. A **frame tick** is generated whenever:


This tick updates:
- All note Y-positions  
- Spawn timing  
- Difficulty level  
- Scoring & scoring bar  
- Combo multiplier  
- 3-minute timer  
- End-of-game condition  

This ensures deterministic gameplay independent of rendering logic.

### Note Object Pool
The system maintains a fixed object pool of **16 simultaneous note objects**, each containing:
- `active` flag  
- `lane` index  
- `y_position`  
- `velocity` based on difficulty  

Notes spawn at pseudo-random intervals using counter hashing/LFSR-style behavior.

### Input Processing
Pushbuttons (KEY0–KEY3) exhibit mechanical bounce, therefore each is:
- Synchronized to the 50 MHz domain  
- Edge-detected  
- Registered as a **single** press  

### Scoring Metrics
Timing windows based on pixel error:

| Zone    | Range  | Score | Visual |
|---------|--------|--------|--------|
| Perfect | ±3 px  | +2     | Purple |
| Good    | ±6 px  | +1     | Light Blue |
| OK      | ±10 px | 0      | Green |
| Miss    | Elsewhere | −2  | Gray |

Additional metrics:
- Score stored as 8-bit register (0–255)
- Combo multiplier thresholds:
  - ≥10 hits → ×1.1  
  - ≥20 hits → ×1.2  
- Difficulty scaling:
  - <33% (score) → slow  
  - 33–66% (score) → medium  
  - >66% (score) → fast  

---

## Hardware Description

### Board
DE1-SoC FPGA development board  
50 MHz system clock  

### Inputs
- KEY0–KEY3: gameplay buttons | [Push Buttons Video](https://youtu.be/YEFdc6mo91c)  
- SW9: reset (flip on/off) | [Reset Switch Video](https://youtu.be/oMPk7HyJsf4)

### Outputs
- VGA: R, G, B, HSYNC, VSYNC, BLANK, SYNC, CLOCK  
- LEDR: button visualizer  
- PFM: Removed due to audio timing issues  

### Physical Gameplay Interface
The game uses the four physical pushbuttons for input and outputs to any VGA monitor for real-time gameplay visualization.

---

## Verilog Architecture

All logic is implemented inside a single file:  
`top.v`

### VGA Timing Block
- Generates sync pulses  
- Divides 50 MHz clock to ~25 MHz  
- Tracks pixel coordinates  

### Frame Update FSM
- Executes game logic once per frame  
- Updates score, notes, timer, difficulty, and spawn logic  

### Note Pool Manager
- Stores up to 16 active notes  
- Spawns, updates, and deletes notes  
- Performs hit detection  

### Combo System
- Tracks consecutive hits  
- Applies multipliers:  
  - 10 hits → 1.1×  
  - 20 hits → 1.2×  

### Rendering Engine
Draws:
- Four lanes  
- Falling notes  
- Score bar (right)  
- Combo bar (left)  
- 100% target line  
- Timer bar (top)  
- “END” screen  

---

## Gameplay Logic

### Timing Zones
- Perfect (WHITE)
- Good (YELLOW)
- OK (DARK BLUE)
- Miss (anywhere else)

### Scoring
Base scoring:
- Perfect = +2  
- Good = +1  
- OK = 0  
- Miss = −2  

Combo multiplier | [Video of Combo Meter](https://youtu.be/R4a2Av4orGw):
- ≥10 hits → ×1.1  
- ≥20 hits → ×1.2  

### Difficulty
- <33% score → slow  
- 33–66% → medium  
- >66% → fast  

### Win Condition
Reach **255 points** before the 3-minute timer expires.

### Lose Condition
Timer hits zero before score bar reaches max.

### End Screen
- [Green (win)](https://youtu.be/DeFnAsoOzzY)  
- [Red (lose)](https://youtu.be/gykItCjRe9s)

---

## Results

### Display Output
- Stable 640×480@60 Hz output  
- Clean rendering of notes, lanes, timer, and scoring bars  

### Gameplay
- Smooth note motion with pseudo-random generation  
- Difficulty progression is functional  
- Hit detection visually corresponds to button timing  

### Performance
- No timing violations during compilation or 3-minute runtime  
- Logic operates fully in hardware with no stalling  

### Achievements
- Real-time VGA rendering  
- Procedural graphics pipeline  
- Hardware-only game engine  
- Combo system  
- Complete start-to-end game cycle  

---

## Conclusion
This ECE 287 final project demonstrates a fully hardware-driven rhythm game based entirely in Verilog. All game mechanics including rendering, logic, movement, hit and input detection, scoring, and difficulty are purely controlled through digital logic. The architecture for our code also allows for a plethora of future expansions or add-ons, including:

- Audio playback  
- Hold notes  
- Menu interface  
- Custom song support  
- Difficulty presets  

The project displays an understanding of *implementing VGA*, a comprehension of Verilog given the *600+ lines of code*, and shows the real-time applications for digital systems design by demonstrating (to some degree) a *mainstream video game*.

---

## Media Documentation

### Full Gameplay Demo  
[ECE 287: Guitar Zero Full Gameplay](https://youtu.be/rTtvYkgnA-M)

### Pictures  
See project repository for specific images and build documentation otherwise refer to the hyperlinks for visuals.

---

## Citations & Inspirations

### Lane/Note Concept  
Inspired by rhythm games including Guitar Hero and Piano Tiles.

### Code Assistance  
Heavy assistance and incorporation from ChatGPT: Artificial Intelligence.
[(https://chatgpt.com/)](https://chatgpt.com/)
