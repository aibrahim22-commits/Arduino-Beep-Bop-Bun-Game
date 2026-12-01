# Boop Bop Bun: Arduino Carnival Game

An interactive carnival-style game on an Arduino Uno, adapted from a Whack-A-Mole design. Boop Bop the Bunny stole the carnival tickets, and you have to whack him to win them back. Hit the lit button to take tickets from Bop, but miss, press the wrong button, or get too slow and he eats some of yours.

Built for Binghamton University's Engineering Design (EDD) Arduino project, Fall 2026.

<!-- Add a photo or short video of the finished game: ![Boop Bop Bun](images/game.jpg) -->

## How the game works

1. A storyline plays on the LCD: Bop the Bunny stole the carnival tickets and you have to win them back.
2. The start screen waits for any button press.
3. The game runs **10 rounds**. Each round, one of six LEDs lights up and you have **2.5 seconds** to press its matching button.
4. **Hit:** you win 5 tickets back from Bop.
5. **Miss** (too slow) **or wrong button:** Bop eats 3 of your tickets.
6. The LCD scoreboard shows the round, your tickets, and Bop's tickets (Bop starts with 50), plus a message with tickets gained or lost.
7. After round 10, the game ends with a result message based on your final tickets:
   - 35 or more: "The show goes on!"
   - 20 to 34: "Not bad, kid!"
   - under 20: "Bop wins this time!"

Press any button to play again.

## Hardware

| Component | Details |
|---|---|
| Board | Arduino Uno + Prototype Shield v5 |
| Display | 20x4 LCD with I2C backpack (PCF8574), address `0x27` |
| LEDs | 6, on digital pins 2-7 (each through a resistor to GND) |
| Buttons | 6 push buttons, wired to GND and read with `INPUT_PULLUP` |

**LED to button wiring**

| LED pin | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|
| Button pin | 11 | 12 | 10 | 9 | 8 | 13 |

**LCD wiring:** SDA to A4, SCL to A5, VCC to 5V, GND to GND. Pins 0 and 1 are not used (USB serial).

Build budget: $50.

## Code

The Arduino sketch is in [`boop_bop_bun/boop_bop_bun.ino`](boop_bop_bun/boop_bop_bun.ino).

Highlights:
- **No extra libraries.** The sketch includes its own small LCD driver class for the I2C display and only depends on `Wire.h`.
- **Test mode.** Hold the first button while powering on or pressing reset. Each LED lights in turn, then each button press lights its LED and shows the button number and pin on the LCD. This made wiring problems easy to find.
- **Random rounds.** The target LED and the delay before each round are random, seeded from a floating analog pin.
- **Fair scoring.** Ticket transfers are capped so neither side goes below zero.

If the LCD stays blank, change the I2C address in the sketch from `0x27` to `0x3F`.

## Design and fabrication

- Carnival-themed booth modeled in SolidWorks
- Files submitted to the Emerging Technology Studio (ETS) at Binghamton for fabrication, including 3D printing, laser cutting, and vinyl cutting

<!-- Add renders: ![Booth CAD](images/booth-cad.png) -->

## My role

I worked on this as part of a team. My parts were the Arduino code, the SolidWorks CAD for the booth, and submitting the files to ETS.

## What I learned

- Turning an existing circuit and sketch into a new game with its own rules
- Wiring LEDs, buttons, and an I2C LCD to an Arduino
- Debugging hardware with a built-in test mode
- Designing a part in CAD and getting it fabricated within a $50 budget

## Repo structure

```
Arduino-Beep-Bop-Bun-Game/
├── README.md
├── boop_bop_bun/
│   └── boop_bop_bun.ino
└── images/
    ├── game.jpg
    ├── wiring.jpg
    └── booth-cad.png
```

## Author

Aman Ibrahim, Binghamton University, Watson College of Engineering
