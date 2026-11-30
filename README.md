# MarioAI

Developing autonomous agents to navigate and complete Super Mario stages using rule-based decision-making and genetic algorithms in Java.

## Overview

This project explores evolutionary computation for autonomous gameplay in a Java-based Super Mario environment. 

<p align="center">
  <img src="gameplay1.png" width="48%" />
  <img src="gameplay2.png" width="48%" />
</p>

### Rule-Based Agents

Implemented agents with manually designed decision-making strategies for:

- Obstacle detection and avoidance
- Navigation across gaps and complex terrain
- Enemy detection and evasion
- Context-dependent movement, jumping, and fireball attacks

### Genetic Algorithm

Trained agents through evolutionary optimization, experimenting with different fitness functions and mutation strategies.

- **Fitness function design:** Incorporating distance traveled, coins collected, enemies defeated, and completion time.
- **Adaptive mutation:** Increasing the mutation rate when evolutionary progress stagnates.
- **Stage-specific optimization:** Designing fitness functions based on environmental characteristics.
- **Performance optimization:** Prioritizing stage completion before optimizing completion time.

## Key Takeaways

- Adaptive mutation can encourage exploration when evolutionary progress stagnates.
- Simpler fitness functions can outperform more complex ones.
- Evolutionary optimization can discover unconventional gameplay strategies, such as taking advantage of Mario's smaller size after receiving damage to navigate narrow passages and evade enemies.
