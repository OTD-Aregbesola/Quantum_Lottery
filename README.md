# Schrödinger’s Jackpot 🎲⚛️

## Description

A **quantum-inspired lottery paradox** built on the **Stacks blockchain**, where tickets exist in **superposition** until observed.
Players can buy quantum tickets, entangle them, observe to trigger wave-function collapse, and even trigger paradox events that split reality and multiply jackpots.

## Installation / Deployment

```sh
clarinet check
clarinet deploy
```

## Features

* **Quantum Lottery Rounds** → Superposition tickets with dynamic entropy and collapse conditions
* **Superposition Tickets** → Exist in multiple states until observed
* **Entanglement** → Pair tickets to boost amplitudes & earn entanglement bonuses
* **Observation & Collapse** → Observers collapse the wave-function when threshold reached
* **Paradox Events** → High entropy can trigger paradoxes that multiply jackpots
* **Probability Tokens** → Fungible token minted with each ticket purchase
* **Winner Tickets (NFTs)** → Collapsed winning tickets minted as NFTs
* **Decoherence** → Force decoherence if rounds run too long without collapse

## Usage

### Lottery Rounds

* `initialize-round(ticket-price)` → Start a new quantum lottery round
* `advance-round()` → Advance to next round (owner only)

### Tickets

* `buy-quantum-ticket(numbers)` → Purchase a quantum superposition ticket
* `entangle-tickets(ticket-a, ticket-b)` → Entangle two owned tickets for bonus
* `observe-ticket(ticket-id)` → Observe ticket (may trigger collapse)
* `claim-quantum-jackpot(ticket-id)` → Claim winnings after collapse
* `force-decoherence(round)` → Force decoherence after timeout

### Paradox Mechanics

* `trigger-paradox()` → Trigger paradox if entropy is high enough

### Admin Controls

* `set-observation-threshold(new-threshold)` → Adjust collapse threshold
* `advance-round()` → Move to next round and reset counters

### Read-Only Functions

* `get-round-info(round)` → Get round details
* `get-ticket(round, ticket-id)` → Ticket details
* `get-user-state(user, round)` → User quantum state
* `calculate-probability(ticket-id, round)` → Probability amplitude
* `is-entangled(round, ticket-a, ticket-b)` → Check entanglement status

---

🌀 **Schrödinger’s Jackpot: Where winning only happens once you look.**
