# 1-D Table Tennis

A two-player table tennis game built from 74-series logic on three breadboards. The ball is a single lit LED that runs along an 8-LED track, and each player has one button to hit it back. There is no microcontroller: the rules, the rally speed and the scoring are all done with gates, flip-flops, counters and shift registers.

Built by a team of three for a Digital Logic Design lab.

![The breadboard build: LED track and clock on the left, zone logic at the top right, buttons at the bottom right](docs/images/breadboard.jpg)

## How it plays

- **Serve** puts the ball on the fourth LED, and it starts moving toward one of the players.
- **Return** the ball by pressing your button while it is on one of the last two LEDs at your end. It reverses and speeds up.
- **Miss** it, or press while it is anywhere else on the track (a foul), and your opponent scores.
- Holding the button does nothing. Only a new press counts.
- The next serve goes toward the player who lost the point.
- Scores run from 0 to 9 and then wrap around. Reset clears both.

## How it works

```mermaid
flowchart LR
    CLK["Clock"] --> DIV["Divider<br/>74LS93"]
    DIV -- "÷2 ÷4 ÷8 ÷16" --> MUX["Speed MUX<br/>74LS153"]
    MUX -- "ball clock" --> REG["Ball register<br/>2× 74LS194"]
    REG --> LEDS["Track<br/>8 LEDs"]
    REG --> ZONE["Zone logic<br/>74LS32"]
    BTN["Player buttons<br/>74HC14 debounce"] --> JUDGE["Hit and foul flip-flops<br/>2× 74LS74"]
    ZONE -- "where the ball is" --> JUDGE
    JUDGE -- "hit" --> SPEED["Return counter<br/>74LS90"]
    SPEED -- "select" --> MUX
    JUDGE -- "hit or foul" --> DIR["Direction flip-flop<br/>74LS74"]
    DIR -- "shift left or right" --> REG
    JUDGE -- "foul clears the ball" --> REG
    DIR --> SCORE["Score logic and counters<br/>74LS32, 2× 74LS90"]
    ZONE -- "ball present" --> SCORE
    JUDGE -- "foul" --> SCORE
```

**The ball is a shift register.** Two 74LS194s form an 8-bit register that holds a single 1. Serving loads the 1 at position 4, the direction flip-flop selects shift left or shift right, and a foul clears the register. Both open ends are tied low, so a missed ball simply shifts out and no separate miss detector is needed.

**Each press is judged once.** A press clocks two flip-flops: one records a hit if the ball is in that player's zone, the other records a foul if the ball is in play anywhere else. They respond to the edge of the press, which is why holding the button has no effect.

**Rallies get faster.** A 74LS90 counts returns and picks the ball clock from four divider taps: ÷16, ÷8, ÷4 and ÷2. Every serve resets it to the slowest, and it also wraps back to the slowest after the fourth return.

**The direction decides who scores.** When the ball disappears, the stored direction shows which player it was heading for, and the other player's counter advances. A foul forces the direction toward the player who fouled, so the same rule covers both cases.

The controller is a Moore machine with two state bits:

| State | Ball in play | Direction | Meaning |
| :---: | :---: | :---: | --- |
| s0 | 0 | 0 | Waiting. P2 scores on entry, and the next serve goes toward P1 |
| s1 | 0 | 1 | Waiting. P1 scores on entry, and the next serve goes toward P2 |
| s2 | 1 | 0 | Ball moving toward P1 |
| s3 | 1 | 1 | Ball moving toward P2 |

The state table, K-maps and equations are worked through in [docs/design-explained.md](docs/design-explained.md).

## Parts

| Qty | Part | Used for |
| :---: | --- | --- |
| 2 | 74LS194 4-bit shift register | Ball position |
| 3 | 74LS74 dual D flip-flop | Direction, ball present, hits and fouls |
| 3 | 74LS90 decade counter | Two scores and the return count |
| 1 | 74LS93 4-bit counter | Clock divider |
| 1 | 74LS153 dual 4:1 multiplexer | Speed select |
| 4 | 74LS32 quad OR | Zone, mode and score logic (all 16 gates used) |
| 1 | 74LS00 quad NAND | Ball clear and inverters (all 4 gates used) |
| 1 | 74HC14 hex Schmitt inverter | Button debounce |
| 1 | 555 timer | Clock |

The design also uses 16 LEDs with 1 kΩ resistors (8 for the track, 4 for each score), 4 push buttons with 10 kΩ pull-ups and 1 µF capacitors, a 100 nF capacitor for each chip, and a 5 V supply.

## Repository

| Path | Contents |
| --- | --- |
| [docs/design-scratchpad.excalidraw](docs/design-scratchpad.excalidraw) | Design board: block diagram, state diagram, state and excitation tables, K-maps, logic diagram, breadboard layout and wire list. Opens in [Excalidraw](https://excalidraw.com). |
| [docs/design-explained.md](docs/design-explained.md) | Walkthrough of the board and the reasoning behind it. It follows an earlier revision, so it calls the state bits B and D where the board has Q1 and Q0, and it does not cover sections 2b and 3a. |
| [schematic/table-tennis.CKT](schematic/table-tennis.CKT) | Full schematic for CircuitMaker 2000. |
| [simulation/breadboard-simulation.html](simulation/breadboard-simulation.html) | Interactive simulation of the breadboard wiring. |

## Running the simulation

Download [breadboard-simulation.html](simulation/breadboard-simulation.html) and open it in a browser. There is nothing to install. It models every chip and jumper in the wire list, so the game runs on the wiring it draws.

Press Reset first, because the chips power up in a random state, and then Serve.

| Key | Action |
| :---: | --- |
| <kbd>A</kbd> | Player 1 hit |
| <kbd>L</kbd> | Player 2 hit |
| <kbd>Space</kbd> | Serve |
| <kbd>R</kbd> | Reset |

The build slider removes the wiring step by step, which makes it possible to check a partly built board against what it should be doing.

## Build notes

- **Take pin numbers from the wire list, not the schematic.** CircuitMaker draws the NAND gates as a 4011, and two of its four gates have a different pinout from the 74LS00.
- **Mount the track LEDs in the order L1 L2 L3 L4 L8 L7 L6 L5.** That is the order the ball moves in.
- **The 74LS90 and 74LS93 take power on pins 5 (+5 V) and 10 (GND)**, not on 14 and 7.
- **Leave out U10 and U11.** They only slow down CircuitMaker's pulser. On a breadboard, use the 555 or a function generator with a TTL output.
