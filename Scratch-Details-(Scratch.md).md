# Keyrun - Scratch Development

## Introduction
This page details the development of Keyrun in Scratch, including the challenges faced and the solutions implemented.

## Learning and Interface Challenges
The main challenge was optimizing the game to avoid latency and bugs. Scratch's block-based programming required careful planning and optimization to handle the game's complexity.

## Project Structure
The project is divided into several key parts:
1. **Sprites:** Contains all the code and animations.
2. **Scene:** Manages the background changes.
3. **Costumes:** Used for creating animations.
4. **Sound:** Handles the game's audio elements.

## Bugs and Resolutions
### Major Bugs
- **Red Cube Bug:** The red cube had the same code as other cubes but still encountered numerous bugs, likely due to Scratch's performance limitations.
- **Score Bug at 10k:** The game theoretically should be infinite, but cubes stopped appearing beyond a score of 10k.

### Initializations
Each sprite is initialized with specific parameters like position and state to ensure consistent behavior across the game.

## Animations and Backgrounds
Animations were created with 120 frames to simulate continuous movement. Backgrounds were optimized by converting them into a series of images, reducing their size significantly.

## Optimizations
The game's resolution was adjusted to 480x360, significantly reducing the size of each image and improving performance.

[Back to Home](README.md)