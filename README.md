# Boop Bop Bun: Arduino Carnival Game

An interactive carnival-style game built on an Arduino, adapted from a Whack-A-Mole design. Boop Bop the Bunny has stolen 100 carnival tickets. Hit the lit button to win tickets back, but miss and the bunny eats more.

Built for Binghamton University's Engineering Design (EDD) Arduino project, Fall 2026.

<!-- Add a photo or short video of the finished game here, e.g. ![Boop Bop Bun](images/game.jpg) -->

## How the game works

1. The LCD asks **"Do you wish to play?"** and waits for a button press to start.
2. A short storyline plays on the LCD: Boop Bop the Bunny stole 100 tickets, and you have to win them back.
3. One level of play begins. Each round, one of six LEDs lights up and you press the matching button.
4. **Hit:** you take 5 tickets back from the bunny.
5. **Miss** (or pressing the wrong button): the bunny takes 3 tickets.
6. The LCD scoreboard shows tickets gained or lost each round.

## What I built

I worked on this as part of a team. My parts:

- **Code:** wrote and modified the Arduino program (start prompt, storyline, game logic, ticket scoring, LCD output).
- **CAD:** modeled the carnival booth in SolidWorks.
- **Fabrication:** prepared and submitted the design files to the Emerging Technology Studio (ETS) at Binghamton for manufacturing.

## Hardware

| Component | Details |
|---|---|
| Microcontroller | Arduino with prototype shield |
| LEDs | 6 (red, blue, green, yellow, white, orange), pins 2-7 |
| Buttons | 6, one per LED, pins 8-13 |
| Display | LCD with I2C backpack |
| Budget | $50 |

> Check these pin numbers against your final sketch before publishing.

## Design and fabrication

- Carnival-themed booth modeled in SolidWorks, with 3D-printed parts
- Laser-cut signs and vinyl-cut stripes
- Fabrication done through ETS

<!-- Add renders or screenshots of the SolidWorks model: ![Booth CAD](images/booth-cad.png) -->

## Code

The Arduino sketch is in [`boop_bop_bun/boop_bop_bun.ino`](boop_bop_bun/boop_bop_bun.ino).

Libraries used: `LiquidCrystal_I2C` (check your sketch for the exact include).

## Changes from the original Whack-A-Mole

- Added the LCD screen, storyline, and "Do you wish to play?" start prompt
- Added the ticket-based scoring system and per-round scoreboard
- Counted wrong-button presses as misses
- Added a carnival theme and custom-built booth

## What I learned

- Turning an existing circuit and sketch into a new game with its own rules
- Wiring LEDs, buttons, and an I2C LCD to an Arduino
- Designing a part in CAD and getting it manufactured within a $50 budget

## Repo structure

```
boop-bop-bun/
├── README.md
├── boop_bop_bun/
│   └── boop_bop_bun.ino
├── images/
│   ├── game.jpg
│   ├── wiring.jpg
│   └── booth-cad.png
└── cad/
    └── booth.SLDPRT   (optional)
```

## Author

Aman Ibrahim, Binghamton University, Watson College of Engineering
