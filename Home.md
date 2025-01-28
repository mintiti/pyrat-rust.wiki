Welcome to pyrat-rust, a Rust implementation of the [PyRat](https://github.com/BastienPasdeloup/PyRat) game engine - originally developed for IMT Atlantique's AI course.

# What is PyRat?
PyRat is a two-player maze game where players compete to collect cheese while navigating through walls and mud tiles. The game features:

- Simultaneous Moves: Both players make decisions without knowing their opponent's choice
- Delayed Actions: Some moves take multiple turns to complete due to mud tiles
- Symmetric/Asymmetric Mazes: Support for both balanced and varied game layouts

# Repository Contents
## 🚀 Rust Engine

- Core game logic implementation
- 10 millions+ moves/second
- Efficient make/unmake move system for tree search

## 🐍 Python Integration

- High-level PyRat class for easy game manipulation
- Move undo/redo system for game tree exploration
- Complete game state observation including:

  - Player positions and scores
  - Cheese locations
  - Mud tile effects
  - Valid movement maps

- Support for custom maze generation

## 🤝 AI Framework Support

- [PettingZoo](https://pettingzoo.farama.org/) Parallel API implementation. Ready for multi-agent learning experiments

# Getting Started
Check out our [installation guide](https://github.com/mintiti/pyrat-rust/wiki/Installation-guide) to begin using the engine in your projects.
(UNDER CONSTRUCTION).