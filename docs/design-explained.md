# 2-Player 1-D Table Tennis — Scratchpad Explained

Nov 8, 2026

This guide walks through the [design scratchpad](design-scratchpad.excalidraw) section by section, in canvas order, saying what each part shows and why it was designed that way.

## Notation used throughout

- **+** = OR, **·** = AND, **′** = NOT (so DIR′ is "not DIR").
- **↑** = rising edge (0→1) and **↓** = falling edge (1→0). P1↑ means "the moment Player 1 presses", not "while held".
- **P1 / P2** = Player 1 (left, button V3) and Player 2 (right, button V6).
- **Active-low pins** (MR′, S′, R′) act when they are 0.
- **X** = a combination that can never occur, so the design is free to treat it as 0 or 1.

## Title, How to play and Requirements

**How to play.** The two rows of diamonds are the 8-LED track, with Player 1 on the left and Player 2 on the right.

- **Row 1:** SERVE places the ball on LED 4 (counting from Player 1's side). It then moves toward one player.
- **Row 2:** the bracket marks the last two LEDs on Player 2's side, which is that player's hitting zone. Player 1's zone is the first two LEDs.
- **Rules:**
  - Press while the ball is in your zone and it reverses and speeds up.
  - If the ball runs off your end, your opponent scores.
  - If you press while the ball is in play but outside your zone (a foul), the ball disappears and your opponent scores.
  - Holding the button does nothing; only a new press counts.
  - RESET sets both scores to 0. Scores run 0–9 and then wrap.

**Requirements.** The parts list: 16 OR gates (four 74LS32s, fully used), 4 NAND gates (one 74LS00, fully used), the flip-flops, counters, shift registers, MUX, 555, debouncer, 16 LEDs and 4 buttons. There are no separate AND or NOT chips, because the NAND gates cover those jobs.

## System Block Diagram

The whole machine has four subsystems.

**Timing and speed (blue):**

- **Clock (555 / Pulser).** The heartbeat. In CircuitMaker it is the Pulser plus U10 and U11 dividing by 256. On the breadboard, a slow 555 replaces all three.
- **Divider, 74LS93 (U1).** Its outputs Q0–Q3 are the clock ÷2, ÷4, ÷8 and ÷16: four possible ball speeds.
- **Speed MUX, 74LS153 (U3).** Picks one of the four speeds. Its output is the **ball clock**, and each rising edge moves the ball one LED.
- **Speed level, 74LS90 (U2).** Counts returns. Its Q1 Q0 select the MUX input, so more returns make the ball faster.

**Ball movement (yellow):**

- **Ball register, 2× 74LS194 (U4, U5).** An 8-bit register in which exactly one bit is 1; that bit is the ball. The register can shift left, shift right, load (serve) or clear (foul).
- **Mode logic (U8B, U8C).** Produces S1 and S0, which choose between shifting left, shifting right and loading.
- **Track LEDs.** Driven directly by the register.

**Player input and decisions (green):**

- **Hit flip-flops (U20).** Record "a valid press inside your zone".
- **Foul flip-flops (U19).** Record "a press while the ball is outside your zone".
- **Direction flip-flop (U6-1).** Stores DIR: 1 means toward P2, 0 toward P1.
- **Zone logic (OR gates).** Reads the LEDs and produces ZA, ZB, DA, DB and BALL.

**Scoring (red):**

- **Ball-sync flip-flop (U6-2).** A glitch-free copy of "ball present", called BALLs.
- **Score logic (ORs).** Decides which score counter gets a clock pulse.
- **Score counters, 74LS90 (U12, U13).** Count each player's points 0–9.
- **Score LEDs.** Show each score in binary.

**In one sentence:** the clock moves the ball; the zone logic watches where it is; each button press is judged as a hit or a foul; that judgment sets the direction or kills the ball; and when the ball disappears, the direction says who gets the point.

## 1. State Diagram

**What the states are.** The control logic is fully described by two stored bits:

- **B**, ball in play, held in the BALLs flip-flop (U6-2).
- **D**, direction, held in the DIR flip-flop (U6-1): 0 = toward P1, 1 = toward P2.

Two bits give four states, named by their binary value like the course's counter example:

| State | B D | Meaning | Position on the drawing |
| --- | --- | --- | --- |
| s0 | 00 | Waiting, the next serve goes toward P1 | Top |
| s1 | 01 | Waiting, the next serve goes toward P2 | Bottom |
| s2 | 10 | Ball moving toward P1 | Left |
| s3 | 11 | Ball moving toward P2 | Right |

**The label inside each state.** It uses Moore notation, B D / CLK1 CLK2:

- **CLK1** is the clock line of P1's score counter (U12) and **CLK2** that of P2's (U13).
- A 74LS90 counts when its clock **falls to 0**. So a 0 in a state's output means "this player's counter just ticked, because we entered this state".

| State | Label | Effect |
| --- | --- | --- |
| s0 | 00 / 10 | CLK2 = 0, so entering s0 gives P2 a point |
| s1 | 01 / 01 | CLK1 = 0, so entering s1 gives P1 a point |
| s2, s3 | 10 / 11 and 11 / 11 | Both clocks high, nothing counts during a rally |

**The arrows** carry only input conditions:

- **Green, SV (serve):** s0 → s2 and s1 → s3. A ball is loaded; DIR is unchanged, so it leaves in the direction already stored.
- **Blue, HA and HB (returns):** s2 → s3 when P1 returns, s3 → s2 when P2 returns.
- **Red (the point ends):**
  - **s2 → s0, "MS or FA":** the ball ran off P1's end, or P1 fouled.
  - **s3 → s1, "MS or FB":** the ball ran off P2's end, or P2 fouled.
  - **s3 → s0, "FA":** P1 fouled while the ball was heading to P2. The foul forces DIR to 0.
  - **s2 → s1, "FB":** P2 fouled while the ball was heading to P1. The foul forces DIR to 1.

There are no self-loops drawn. The legend says that with no input the machine stays put; while moving, each ball-clock tick shifts the ball one LED without changing state. The small circles labelled s0–s3 are the state tags, as in the course drawing.

**A nice property.** DIR is kept while waiting, so the next serve always goes toward the player who just lost the point.

## 2. State Table

The table has the course's shape, with five column groups.

**Present (B D)** is the current state.

**Inputs** (one event at a time, all others 0):

| Input | Meaning |
| --- | --- |
| SV | SERVE pressed |
| HA | P1 pressed inside their zone (P1↑·ZA); the hit A flip-flop goes high |
| HB | P2↑·ZB |
| FA | P1 foul (P1↑·DA) |
| FB | P2 foul (P2↑·DB) |
| MS | The ball leaves the track (a miss) |

**Next (B+ D+)** is the state after the event.

**What the hardware does** plays the role of the course's D2 D1 D0 flip-flop input columns:

- **DIR flip-flop column:**
  - "–" means it holds.
  - "CP↑ D=1, speed+1" means a return clocked it and it loaded D = ZA. The same HIT signal bumps the speed counter.
  - "R′ = 0" or "S′ = 0" means a foul forced it.
- **Ball register column:** load L4, shift left or right, clear (MR′ = 0), or the ball falls off an end.

**Output (CLK1 CLK2)** depends only on the **present** state: 10 in every s0 row, 01 in every s1 row, 11 elsewhere. That's what makes it Moore.

**Reading the rows:**

- **s0 and s1 rows (2 each):** only SV matters. HA through MS are X, because with no ball nobody can hit, foul or miss.
- **s2 rows (5):** no event means the ball keeps moving. Then: HA goes to s3, FA to s0, FB to s1, and MS to s0.
- **s3 rows (5):** the mirror image of s2.

**The notes under the table:**

- **B+ isn't built from gates.** It's simply whether the 194s still hold a ball. The ball is a datapath, the shift register; the FSM controls it.
- **D+ comes from the DIR flip-flop:** its D input on a return (K-map 1), and S′/R′ on a foul.
- **The output depends only on the present state,** and a point is scored by the output of the state the machine moves into.

## 3. K-maps and simplified expressions

Each map has the output name as a title, a grey line saying what it's for, the row and column variables in the corner, Gray-code ordering (00 01 11 10), groups circled, and the result in green.

### Map 1: D input of the DIR flip-flop → D = ZA

This is the value DIR must take at the moment of a HIT edge, with rows ZA and columns ZB.

| ZA ZB | Value | Why |
| --- | --- | --- |
| 1 0 | 1 | P1 returned it, so send it toward P2 |
| 0 1 | 0 | P2 returned it, so send it toward P1 |
| 0 0 | X | A HIT edge can't happen without the ball in a zone; the hit flip-flops are held clear |
| 1 1 | X | The ball can't be in both zones |

Circling the ZA = 1 row gives D = ZA. This is the same kind of result as the course's D1 = Q1′: don't-cares collapse the map to a single variable. It's also why DIR isn't a toggle. A toggle would reverse on a double press; loading ZA always sets the correct direction.

### Map 2: S1 (194 mode) → S1 = SERVE + DIR′

Rows SERVE, columns DIR. S1 must be 1 for shift left (S1 S0 = 10, when DIR = 0) and for load (11, when SERVE = 1). It's 0 only for shift right. Two groups, the SERVE row and the DIR = 0 column, give one OR gate (U8C).

### Map 3: S0 (194 mode) → S0 = SERVE + DIR

The mirror image of Map 2: 1 for shift right (DIR = 1) or load. One OR gate (U8B).

### Map 4: MR′, the 194 clear (active-low) → MR′ = foulA′ · foulB′

Rows foulA, columns foulB. MR′ must be 1 (keep the ball) only when neither player has fouled. The single 1 cell gives foulA′·foulB′. The foul flip-flops already provide foulA′ and foulB′ on their Q̄ pins. The AND is built from two NANDs: U22C computes NAND(foulA′, foulB′), and U22D, a NAND used as an inverter, flips it back. Using the spare NANDs avoids an AND chip.

### Map 5: DA, the D input of the foul A flip-flop → DA = C + M + ZB

"Ball in play but not in P1's zone."

- **Variables.** Instead of 8 LED variables, the map uses the four LED pairs: ZA (L1+L2), C (L3+L4), M (L7+L8) and ZB (L5+L6). Rows are ZA C and columns are M ZB.
- **Values.** DA = 1 if the ball is in C, M or ZB. It's 0 when there's no ball (0000) or the ball is in ZA (ZA only).
- **Don't-cares.** Only one LED is ever lit, so any cell with two or more pairs = 1 is impossible and marked X. This holds because a serve loads exactly one 1, shifting moves that single bit, and a clear removes it.
- **Groups.** C (rows 01 and 11), M (columns 11 and 10) and ZB (columns 01 and 11), giving DA = C + M + ZB.

### Map 6: DB, the D input of the foul B flip-flop → DB = ZA + C + M

The same idea for P2. The 0s are no ball and "ball in ZB only". The groups are ZA, C and M.

The note beside Map 6 shows how DA, DB and BALL share gates, using the two intermediate terms from the circuit:

- X = ZB + M (U15B) and Y = C + ZA (U14C)
- DA = X + C (U8D) and DB = Y + M (U21A)
- BALL = DA + ZA (U21B)

With the four pair gates, the entire zone logic costs 9 OR gates.

### Map 7: clock of P1's score (U12) → CLK1 = foulA + DIR′ + BALLs

Rows foulA, columns DIR BALLs.

- **Values.** U12 must count (clock = 0) only when there's no ball (BALLs = 0), the ball was going toward P2 (DIR = 1), and P1 did not foul. So the single 0 is at foulA = 0, DIR = 1, BALLs = 0, and every other cell is 1.
- **Groups.** The foulA = 1 row, the DIR = 0 columns (00, 01) and the BALLs = 1 columns (01, 11), giving the three-term OR. It's built with two OR gates: U21C (foulA + BALLs), then U15D (+ DIR′).
- **Why the foulA term exists.** When P1 fouls, DIR switches to 0 and the ball vanishes at nearly the same moment. Without the term, CLK1 could dip for an instant and give P1 an undeserved point. foulA goes high first and stays latched until the serve, holding CLK1 high.

### Map 8: clock of P2's score (U13) → CLK2 = foulB + DIR + BALLs

The mirror image of Map 7: the single 0 is at foulB = 0, DIR = 0, BALLs = 0. Built with U21D and U15C.

## 4. Remaining equations (no simplification needed)

These have nothing to minimize, so they are listed rather than mapped.

**Zone pairs:**

- ZA = L1 + L2, ZB = L5 + L6, C = L3 + L4, M = L7 + L8
- BALL = DA + ZA, which equals L1 + … + L8

**Returns and speed:**

- HIT = hitA + hitB
- U2 is clocked by HIT and reset by SERVE
- MUX select = U2 Q1 Q0

**Flip-flop connections:**

- **DIR:** CP = HIT, D = ZA, S′ = foulB′, R′ = foulA′.
- **BALLs:** CP = ballclk′, D = BALL. It samples on the falling edge of the ball clock, halfway between ball moves, so a momentary all-off flicker during a move can't fake a point.
- **hitA / hitB:** CP = the player's button, D = 1, R′ = ZA or ZB. While the ball is outside the zone, R′ holds the flip-flop at 0. A fresh press inside the zone sets it. Holding the button as the ball arrives gives no edge, so nothing happens.
- **foulA / foulB:** CP = the player's button, D = DA or DB, R′ = SERVE′. A press records whether the ball was in play outside the zone. A foul stays latched until the next serve.

**Inverters:** SERVE′ (U22A) and ballclk′ (U22B), each a NAND with both inputs tied together.

**Total:** 16 OR gates (4× 74LS32) and 4 NAND gates (1× 74LS00).

## Supporting tables (bottom of the canvas)

**Ball track mapping.** Why the LED names run L1 L2 L3 L4 L8 L7 L6 L5 along the track:

- U4 holds positions 1–4, with outputs Q0–Q3 driving L1–L4.
- U5 holds positions 5–8, with outputs Q0–Q3 driving L8, L7, L6, L5. The names just come from placement order in CircuitMaker.
- **Shifting right:** U4 Q3 feeds U5's serial-right input, so the ball crosses from position 4 to position 5.
- **Shifting left:** U5 Q0 feeds U4's serial-left input, so the ball crosses back.
- Positions 1–2 = ZA, 7–8 = ZB, and 4 = the serve position.

**74LS194 mode control.**

- **SERVE = 1:** S1 S0 = 11, which loads the register. Only U4's D3 input is tied to 1, so the ball appears at L4.
- **DIR = 0:** 10, shift left, toward P1.
- **DIR = 1:** 01, shift right, toward P2.
- **MR′ = 0:** clears the register, removing the ball.
- **Open ends:** U4's DSR and U5's DSL are tied to 0, so a ball at either end shifts out and vanishes. That is the whole miss mechanism; no separate miss detector is needed.

**Speed selection.**

| U2 Q1 Q0 | U1 tap | Ball speed |
| --- | --- | --- |
| 00 | Q3 | clock ÷16 (slowest) |
| 01 | Q2 | clock ÷8 |
| 10 | Q1 | clock ÷4 |
| 11 | Q0 | clock ÷2 (fastest) |

U2 counts on HIT falling, which happens just after a return, when the ball leaves the zone. It resets on every serve. After the 4th return the speed wraps back to the slowest.

**Flip-flop connections (74LS74).** All six flip-flops pin by pin, the same as the list in section 4 but as a table.

**Direction FF behaviour.**

| Event | DIR next |
| --- | --- |
| HIT↑ with ZA = 1 | 1 |
| HIT↑ with ZA = 0 | 0 |
| Foul A | 0, immediately (asynchronous) |
| Foul B | 1, immediately (asynchronous) |
| Otherwise | Holds |

**Required ICs.** Qty, part, function and use for every chip. The 555 and 74HC14 are marked breadboard-only. The Pulser plus U10 and U11 exist only in CircuitMaker.

## Design Q&A

**"Is it Moore or Mealy?"** Moore. The CLK1 and CLK2 columns are identical in every row with the same present state, whatever the inputs are. One honest addition: S1 and S0 use the SERVE input directly. They are control signals to the shift register, not FSM outputs, so the classification stands.

**"Where's the K-map for B+?"** B isn't produced by gates. It's whether the shift registers still hold a ball, sampled by the BALLs flip-flop. The ball's movement is a datapath that the FSM controls.

**"Why are the don't-cares in the DA/DB maps legitimate?"** The register can only ever hold one 1: a serve loads exactly one, shifting moves it, and a clear removes it. Two lit pairs at once can never occur.

**"Why edge-triggered flip-flops for presses instead of gates?"** Gates see the button level. A player could then hold the button for automatic returns, and holding after a return would count as a foul. Flip-flops see only the instant of the press.

**"Why D = ZA instead of toggling?"** A toggle would send the ball back on a double press. Loading ZA sets the correct direction no matter how many presses happen.

**"How is a miss detected?"** It isn't detected separately. The ball shifts off the end, BALL becomes 0, and DIR already says who it was heading toward. The FSM moves to s0 or s1, and the right counter ticks.

**"Is this a synchronous design like the course examples?"** Not entirely. The course's counters run every flip-flop from one clock. Here, DIR is clocked by HIT and forced by the fouls, and BALLs is clocked by the inverted ball clock. The method is the same (state diagram → table → K-maps → equations), but each flip-flop is clocked by the event it records. That gives instant response to presses and needs fewer gates.

**"Least number of components?"** All logic fits in 16 ORs and 4 NANDs, with no inverter or AND chip. Sharing X and Y across DA, DB and BALL saves gates, and the NAND gates double as inverters.
