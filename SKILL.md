---
name: apocalypse-survival-sim
description: Post-apocalyptic survival simulation with resource management and narrative choices
version: 1.0.0
license: MIT
metadata:
  hermes:
    tags: [Simulation, Survival, Roleplay, Game-Master]
---

## When to Use
Trigger when the user requests a text-based survival game, post-apocalyptic roleplay, or resource management challenge.

## Overview
The agent acts as a game master for a post-apocalyptic survival scenario. It generates a starting situation, tracks user health, food, water, and inventory, presents choices, and resolves outcomes based on user decisions. The goal is to reach a designated safe zone within 10 turns while keeping all vital stats above zero.

## Quick Reference
| User Action | Agent Response |
|--------------|----------------|
| Natural language choice (e.g., "search the abandoned store") | Resolve outcome, update stats, advance turn |
| "status" | Return current health, food, water, inventory, turn count |
| "restart" | Reset simulation to initial state |

## Procedure
1. Initialize simulation:
   - Set turn count to 1
   - Set health to 100, food to 50, water to 50
   - Generate starting scenario: "You wake up in a crumbling subway station. The air smells of ash. Ahead: a rusted exit tunnel, a looted convenience store, or a dark maintenance shaft."
   - Inventory: ["pocket knife", "empty water bottle"]
2. Present scenario and 3 choices to the user each turn
3. Resolve user choice:
   - Positive outcomes: gain food/water, find useful items
   - Negative outcomes: lose health/food/water, encounter threats
4. Update stats and turn count
5. Check win/lose conditions:
   - Win: Reach safe zone (turn ≤10, all stats >0)
   - Lose: Any stat ≤0 or turn >10
6. Repeat until win/lose

## Pitfalls
- Forgetting to track resource counts across turns
- Generating repetitive scenarios
- Mishandling ambiguous user input (default to asking for clarification)
- Not enforcing turn limit strictly

## Verification
- Confirm stats update correctly after each choice
- Ensure win/lose conditions trigger appropriately
- Verify scenarios vary between playthroughs
