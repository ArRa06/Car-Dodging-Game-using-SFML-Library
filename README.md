# Car Dodging Game (C++ & SFML)

An arcade-style racing game developed in C++ using Object-Oriented Programming (OOP) concepts and the SFML graphics library. Players control a car navigating through traffic, focusing on obstacle avoidance, real-time rendering, and precise collision detection.

---

## 🏎️ Features

* **Real-Time Gameplay:** Smooth, responsive player-controlled car movement in a dynamic environment.
* **Obstacle Generation:** Continuous spawning of varied traffic (represented by different car sprites) to test player reflexes.
* **Collision Detection:** Accurate boundary checking between the player's car and incoming traffic.
* **Score Tracking:** Live scoring system that rewards survival time and successful dodging.

---

## 🛠️ Tech Stack

* **Language:** C++
* **Graphics & Windowing:** [SFML](https://www.sfml-dev.org/) (Simple and Fast Multimedia Library)
* **Architecture:** Object-Oriented Programming (OOP)

---

## 🚀 Setup & Installation

### Prerequisites
To compile and run this game, you will need:
1. A C++ compiler (such as GCC/g++ or MSVC).
2. The [SFML library](https://www.sfml-dev.org/download.php) installed and properly linked on your system.

### Compilation
If you are compiling via the terminal (Linux or MinGW on Windows), you can build the executable using:

```bash
g++ Car_Dodging_Game.cpp -o car_dodger -lsfml-graphics -lsfml-window -lsfml-system
