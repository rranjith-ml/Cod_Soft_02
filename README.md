# Cod_Soft_02
Implemented an unbeatable adversarial game-playing agent using the Minimax Algorithm. The backend engine simulates the complete game tree from any given state, scaling scoring heuristics dynamically (+10 for AI win, -10 for Human win, 0 for draw) 
# CODSOFT Artificial Intelligence Internship - Task 2: Unbeatable Tic-Tac-Toe AI

An interactive Command-Line Interface (CLI) Tic-Tac-Toe game featuring an unbeatable Artificial Intelligence opponent driven by the Minimax Decision Theory Algorithm.

## 🚀 Project Overview
This project applies classical game theory to create an AI agent that evaluates the entire tree of possible future game states. By recursively calculating scores for every potential outcome, the AI plays mathematically optimal moves, ensuring it can never be defeated by a human player (resulting in either an AI victory or a forced draw).

### Key Features
* **Minimax Algorithm Integration:** Simulates all remaining board permutations recursively to maximize AI victory odds while minimizing human scoring opportunities.
* **Dynamic Board State Evaluation:** Automatically handles game terminal nodes (Wins, Losses, and Draws).
* **Robust Input Validation:** Includes error-handling exceptions for invalid coordinate positions, out-of-bounds indices, and occupied cell conflicts.
* **Persistent Runtime Loop:** Re-renders the updated 3x3 matrix in real-time after every turn.

---

## 🧠 Algorithmic Strategy: How Minimax Works
The algorithm assigns definitive mathematical weights to terminal outcomes:
* **+10 Points:** Simulated pathways resulting in an AI (`O`) victory.
* **-10 Points:** Simulated pathways resulting in a Human (`X`) victory.
* **0 Points:** Balanced pathways resulting in a stalemate/draw.

During its turn, the AI systematically executes hypothetical placements, invokes the recursive `minimax()` engine to evaluate the board state, and selects the exact node that guarantees the maximum absolute point payout.

---

## 💻 Tech Stack & Concepts Used
* **Language:** Python 3.x
* **Core Concepts:** Adversarial Search Tree Algorithms, Minimax Decision Matrix, Recursion, Game State Logic.
* **Development Environment:** Google Colab / Local Python CLI
