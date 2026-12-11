# 🚆 RailGo - Online Railway Booking System

RailGo is a web-based railway ticket booking system whose booking flow is modelled as a **Deterministic Finite Automaton (DFA)**. Every step of the booking (search, train selection, passenger details, payment, confirmation) is a state transition, and any invalid action sends the system to a reject state.

Built with HTML, CSS and JavaScript. The DFA is also modelled in **JFLAP**.

## Features

- Search trains by source, destination and journey date
- Select from available trains for the route
- Enter and validate passenger details (name, age, gender, seat preference)
- Simulated payment (UPI, Card, Net Banking)
- Ticket generation with a printable ticket
- Live **DFA Simulator** panel showing the current state, the last transition and whether the booking is accepted or rejected
- Reset button to start a new booking

## DFA Definition

**M = (Q, Σ, δ, q0, F)**

| Component | Value |
|---|---|
| States (Q) | q0, q1, q2, q3, q4, q5, qR |
| Alphabet (Σ) | SEARCH, SELECT, DETAILS, PAY, CONFIRM |
| Start state (q0) | q0 |
| Accepting state (F) | { q5 } |
| Trap / reject state | qR |

### State meanings

| State | Meaning |
|---|---|
| q0 | Initial state |
| q1 | Journey details entered |
| q2 | Train selected |
| q3 | Passenger details validated |
| q4 | Payment successful |
| q5 | Ticket confirmed (accepting) |
| qR | Rejected (invalid input) |

### Transitions (δ)

| Current state | Symbol | Next state |
|---|---|---|
| q0 | SEARCH | q1 |
| q1 | SELECT | q2 |
| q2 | DETAILS | q3 |
| q3 | PAY | q4 |
| q4 | CONFIRM | q5 |
| any state | any other symbol | qR |
| qR | any symbol | qR |

A booking is **accepted** only if the full sequence `SEARCH → SELECT → DETAILS → PAY → CONFIRM` is followed in order.

## JFLAP Model

The same DFA is modelled in JFLAP in `railgo_dfa.jff`. JFLAP reads one character per symbol, so the symbols are mapped as:

| Symbol | JFLAP letter |
|---|---|
| SEARCH | s |
| SELECT | l |
| DETAILS | d |
| PAY | p |
| CONFIRM | c |

Test strings (Input → Multiple Run):

| Input | Result |
|---|---|
| `sldpc` | Accepted |
| `sdlpc` | Rejected |
| `sldp` | Rejected |
| `ss` | Rejected |

![RailGo DFA diagram](dfa_diagram.png)

## Project Structure

```
RailGo/
├── index.html        # Page structure
├── style.css         # Styling
├── script.js         # Booking logic and DFA simulation
├── railgo_dfa.jff    # JFLAP DFA model
├── dfa_diagram.png   # DFA diagram screenshot from JFLAP
└── README.md
```

## How to Run

1. Download or clone the project folder.
2. Open `index.html` in any modern web browser.
3. Search for a route, for example Bengaluru to Chennai, and complete the booking while watching the DFA Simulator section.

To view the DFA model, open `railgo_dfa.jff` in [JFLAP](https://www.jflap.org/) (requires Java).

## Sample Routes

- Mysuru → Bengaluru
- Bengaluru → Mysuru
- Bengaluru → Chennai
- Bengaluru → Hyderabad

## Technologies

- HTML5
- CSS3
- JavaScript (ES6)
- JFLAP



