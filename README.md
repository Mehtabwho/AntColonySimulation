# Ant Colony Simulation Using Pygame

## Overview

This project is an implementation of an **Ant Colony Simulation** developed using Python and the Pygame library. The simulation models the behavior of ants searching for food, collecting resources, depositing pheromone trails, and returning food to the anthill. The project demonstrates concepts of **agent-based modeling**, **emergent behavior**, and **spatial partitioning** commonly studied in Simulation and Modeling courses.

## Objectives

* Simulate the foraging behavior of an ant colony.
* Demonstrate indirect communication through pheromone trails.
* Analyze collective behavior emerging from simple individual rules.
* Improve simulation performance using spatial partitioning techniques.

## Features

* Multiple autonomous ants with independent movement.
* Randomized exploration behavior.
* Food detection and collection mechanism.
* Pheromone trail generation and decay.
* Ants follow pheromone trails to locate food sources.
* Central anthill for food storage.
* Mouse-click food spawning.
* Spatial partitioning system for efficient object searching.
* Real-time visualization using Pygame.

## Technologies Used

* Python 3.x
* Pygame
* Math Module
* Collections (Deque)

## Simulation Components

### Ant Agent

Each ant:

* Moves randomly while searching for food.
* Detects nearby food sources.
* Collects food when within range.
* Returns to the anthill after collecting food.
* Deposits pheromone trails while carrying food.

### Food

* Food is distributed across the environment.
* Ants can detect and collect food within a specified range.
* Additional food can be spawned by clicking anywhere on the screen.

### Pheromones

* Created by ants carrying food.
* Guide other ants toward food sources.
* Gradually decay over time.

### Anthill

* Located at the center of the environment.
* Serves as the starting point and destination for ants carrying food.

## Simulation Parameters

| Parameter             | Value      |
| --------------------- | ---------- |
| Number of Ants        | 100        |
| Ant Speed             | 1          |
| Screen Width          | 960        |
| Screen Height         | 1080       |
| Food Detection Range  | 100 pixels |
| Food Collection Range | 10 pixels  |
| Pheromone Strength    | 100        |
| Pheromone Cooldown    | 30 frames  |

## Spatial Partitioning

To improve performance, the simulation divides the environment into a grid system. Objects such as food and pheromones are stored in grid cells, allowing ants to search nearby regions instead of scanning the entire environment.

Benefits:

* Reduced computational complexity.
* Faster object lookup.
* Better scalability for large numbers of ants and resources.

## Installation

### Clone the Repository

```bash
git clone <repository-link>
cd ant-colony-simulation
```

### Install Dependencies

```bash
pip install pygame
```

## Running the Simulation

Execute the following command:

```bash
python ant_simulation.py
```

## Controls

| Action           | Description                                |
| ---------------- | ------------------------------------------ |
| Left Mouse Click | Spawn additional food near cursor location |
| Close Window     | Exit simulation                            |

## Expected Behavior

1. Ants start from the anthill.
2. Ants move randomly in search of food.
3. Once food is detected, ants move toward it.
4. Ants collect food and return to the anthill.
5. While returning, ants deposit pheromone trails.
6. Other ants follow pheromone trails to locate food more efficiently.
7. Pheromone trails gradually disappear over time.

## Concepts Demonstrated

* Agent-Based Simulation
* Emergent Intelligence
* Swarm Behavior
* Pheromone-Based Communication
* Resource Collection Models
* Spatial Partitioning Optimization
* Artificial Life Simulation

## Course Information

**Course:** Simulation and Modeling Lab

**Project Title:** Ant Colony Simulation Using Pygame

**Language:** Python

## Future Improvements

* Obstacle avoidance.
* Multiple ant colonies.
* Dynamic food regeneration.
* Adjustable simulation parameters through a GUI.
* Statistics dashboard for colony performance analysis.
* Enhanced ant pathfinding algorithms.

## Conclusion

This project successfully demonstrates how complex colony behavior can emerge from simple local interactions among individual agents. Through pheromone-based communication and decentralized decision-making, the simulation models key aspects of real-world ant foraging behavior while illustrating important concepts in simulation and modeling.
