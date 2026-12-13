# Deutsch-Jozsa Algorithm Simulator

An interactive, single-page simulator of the Deutsch-Jozsa algorithm.

**Live demo:** https://myhlow.github.io/deutsch-jozsa-simulator/

## What it does

- Choose 1 to 4 input qubits (n = 1 is Deutsch's algorithm).
- Play the guessing game: a hidden mystery oracle lets you check up to half the inputs, then guess constant or balanced. Your guess is marked, the quantum circuit answers with one query, and a scoreboard tracks you against the circuit.
- Or pick an oracle directly: constant 0, constant 1, a balanced parity function, a random balanced function, or a custom truth table you edit by tapping cells.
- Query the oracle classically and see how many queries a guaranteed answer needs (worst case 2^(n-1) + 1).
- Step through the quantum circuit state by state, with the amplitudes drawn as a signed bar chart, then measure once or run 1,000 shots.

The quantum part is an exact state-vector calculation. After the final Hadamard layer the all-zeros amplitude is

```
amp(00...0) = (1 / 2^n) * sum over x of (-1)^f(x)
```

which is +1 or -1 for a constant oracle and exactly 0 for a balanced one, so a single query decides the answer.

## Run locally

It is one HTML file with no dependencies. Open `index.html` in any browser.

## Learn the theory

- [How to Play the Deutsch-Jozsa Simulator](https://malcolmlow.com/2026/12/13/deutsch-jozsa-simulator-constant-balanced-oracle-game/) (game guide and three experiments)
- [Deutsch's Algorithm: 4 Oracle Cases & Circuit Diagrams](https://malcolmlow.com/2025/12/09/deutschs-algorithm-in-quantum-computing-the-4-cases/)
- [Deutsch Algorithm in Qiskit: Classical vs Quantum Code](https://malcolmlow.com/2025/12/20/deutsch-algorithm-revisited-quantum-vs-classical-implementation-in-qiskit/)
- [Deutsch-Jozsa in Qiskit: 4 Constant & Balanced Oracle Examples](https://malcolmlow.com/2026/09/26/deutsch-jozsa-algorithm-quantum-vs-classical-complexity-qiskit/)
- [Quantum Computing: A Complete Learning Path](https://malcolmlow.com/2026/06/26/quantum-computing-a-complete-learning-path/)

## Related simulators

- [CHSH Game Simulator](https://myhlow.github.io/chsh-game-simulator/)
- [Bloch Sphere Simulator](https://myhlow.github.io/bloch-sphere-simulator/)

Built by [Malcolm Low](https://malcolmlow.com/), Singapore Institute of Technology.
