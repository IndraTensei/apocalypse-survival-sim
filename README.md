# Apocalypse Survival Sim

A text-based post-apocalyptic survival simulation agent skill.

## Overview
Take on the role of a survivor in a harsh post-apocalyptic world. Make choices to gather resources, avoid threats, and reach a safe zone before your supplies run out.

## Features
- Dynamic scenario generation
- Resource tracking (health, food, water, inventory)
- Turn-based gameplay with win/lose conditions
- Replayable with varied scenarios

## How to Use
1. Load the skill into your agent runtime
2. Start the simulation by saying "Start survival simulation"
3. Respond to each scenario with your choice in natural language
4. Check your status anytime with "status"
5. Restart with "restart"

## Commands
| Command | Action |
|---------|--------|
| Natural language choice | Select action for current scenario |
| `status` | View current stats and inventory |
| `restart` | Reset simulation to initial state |

## Win/Lose Conditions
- **Win**: Reach the safe zone within 10 turns with all stats above zero
- **Lose**: Any stat drops to zero or turns exceed 10

> Part of [Agent Skill Collections](https://github.com/IndraTensei/agent-skill-collections)
