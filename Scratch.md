# Keyrun - Scratch Development

## Introduction
This page provides an in-depth look at the development of Keyrun using Scratch. It details the project structure, challenges encountered, advanced techniques used, and solutions implemented.

## Project Structure
Keyrun was structured into several key components, each playing a vital role in the game's functionality and performance.

### Sprites
The project included multiple sprites, each with a specific function:
- **Player Sprite:** Managed user interactions and key press detections.
- **Cube Sprites:** Represented the cubes moving towards the player, each with its own set of costumes for animations.
- **Background Sprite:** Handled the dynamic background animations.

### Scripts
Each sprite had its own scripts, meticulously crafted to handle various game mechanics and interactions. For example:
- **Player Sprite Script:** Used to detect key presses and update the score.
- **Cube Sprite Script:** Controlled the movement and disappearance of cubes upon correct key presses.

![Script example](https://github.com/keycube/k3-Scratch/blob/main/Keyrun/explosion.png)

## Initial Challenges
### Learning Curve and Block Limitations
**Challenge:** Adapting to Scratch's block-based programming, which can be very limiting compared to traditional text-based coding.
**Solution:** Spent time learning the nuances of Scratch and experimented with different block combinations to achieve desired functionalities.

### Performance Issues
**Challenge:** Ensuring smooth performance despite Scratch's limitations with large, complex projects.
**Solution:** Optimized code by minimizing the number of operations and using variables effectively to streamline processes.

![Optimisation of the score](https://github.com/keycube/k3-Scratch/blob/main/Keyrun/scoreopti.png)
For example : 
![Optimisation of the background change](https://github.com/keycube/k3-Scratch/blob/main/Keyrun/backopti.png)
Here at the left we got the optimization of the script of the right.


## Advanced Techniques
### Simulating Video Animations
**Challenge:** Scratch does not support video playback.
**Solution:** Created frame-by-frame animations by converting video clips into individual frames and using sprite costumes to simulate continuous playback.

![video animation](https://github.com/keycube/k3-Scratch/blob/main/Keyrun/bakcground.png)

### Sound Integration
**Challenge:** Integrating sound effects and ensuring they play at the correct times.
**Solution:** Used Scratch's sound blocks to add and manage sound effects, ensuring they synchronized with the game events.

![Integration sounds](https://github.com/keycube/k3-Scratch/blob/main/Keyrun/sound.png)

## Bug Fixing
### Score Increase Bug
**Challenge:** The score increased infinitely if the correct key was held down.
**Solution:** Implemented additional conditions to check key press states and used a variable to ensure the score only increased once per key press.

### Sprite Initialization
**Challenge:** Correctly initializing sprites to prevent unexpected behaviors.
**Solution:** Established initialization routines that set the position and state of each sprite at the start of the game.

![Initialization](https://github.com/keycube/k3-Scratch/blob/main/Keyrun/fastInia.png)

## Testing and Iteration
**Challenge:** Ensuring the game was free of bugs and performed well.
**Solution:** Conducted rigorous testing by playing the game and monitoring variables to detect issues. Adjustments were made based on test results, such as tweaking the timing of animations and refining game mechanics.

## User Interface Design
### Interface Layout
**Challenge:** Designing an intuitive and visually appealing interface.
**Solution:** Used Figma to plan the interface layout, ensuring a user-friendly design. Implemented changes based on user feedback to improve the interface's usability.

![Design of the home page](https://github.com/keycube/k3-Scratch/blob/main/Keyrun/interfaceHome.png)
Before we have and other interface to choose the difficulty but this interface, after thinking about it, is useless so we have put the difficulty selection on the first interface that the player will see.
![Difficulty selection](https://github.com/keycube/k3-Scratch/blob/main/Keyrun/DifficultySelection.png)

### Addressing UI Challenges
**Challenge:** Handling space constraints and ensuring all elements were visible and accessible.
**Solution:** Iteratively refined the layout, removing unnecessary elements and optimizing the placement of buttons and indicators.

![All The sprites](https://github.com/keycube/k3-Scratch/blob/main/Keyrun/spriteFile.png)

## Sprites and Costumes
### Costume Management
**Challenge:** Managing multiple costumes for smooth animations.
**Solution:** Each sprite had multiple costumes to create fluid animations. Transitions between costumes were carefully managed to ensure they appeared seamless.

![Costume management](https://github.com/keycube/k3-Scratch/blob/main/Keyrun/cosplay.png)

## Community and Resources
**Challenge:** Leveraging community resources for better development.
**Solution:** Utilized Scratch community forums and shared projects to gather ideas and find solutions to common problems. Resources like tutorials and example projects were particularly useful.

## Conclusion
Developing Keyrun in Scratch was a challenging yet rewarding experience. By overcoming various technical and design challenges, the project showcased Scratch's potential for creating complex, visually engaging games. The experience also provided valuable insights into effective problem-solving and optimization techniques.

![Game](https://github.com/keycube/k3-Scratch/blob/main/Keyrun/game2.png)

[Back to Home](README)
