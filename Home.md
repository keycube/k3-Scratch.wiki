### Home Page (README.md)
```markdown
# Keyrun - Advanced Scratch Project

Welcome to the Keyrun project Wiki! This repository contains all the information about my internship project, Keyrun, a typing game designed to push the limits of Scratch. The game utilizes the Keycube, a cube-shaped keyboard with five faces designed by Damien Brun. This wiki details the project's objectives, challenges, methodology, and results.

## Table of Contents
- [Introduction](#introduction)
- [Objectives](#objectives)
- [Methodology](#methodology)
- [Project Structure](#project-structure)
  - [Game Overview](#game-overview)
  - [Technical Details](#technical-details)
  - [Development Tools](#development-tools)
- [Challenges and Solutions](#challenges-and-solutions)
- [Results and Learnings](#results-and-learnings)
- [Conclusion](#conclusion)
- [References](#references)

## Introduction
During my internship, I aimed to push the limits of Scratch by creating Keyrun, a complex typing game that integrates the innovative Keycube keyboard. This game features retrowave aesthetics and challenging gameplay mechanics.

## Objectives
The primary objectives of this internship were:
- To explore and utilize advanced features of Scratch.
- To create a game that showcases the versatility and potential of Scratch.
- To document the process and findings comprehensively.

## Methodology
My approach involved:
1. Researching advanced Scratch techniques.
2. Designing and developing the game using the Keycube.
3. Testing and refining the game to ensure functionality and engagement.
4. Documenting each step of the process.

## Project Structure
### Game Overview
Keyrun is a typing game with a retrowave style where players must type letters to make cubes disappear before losing their three lives. The game gets progressively faster, challenging the player's typing speed and accuracy.

### Technical Details
- **Keycube Integration:** Each line in the game corresponds to a face of the Keycube.
- **Optimization:** Utilized numerous variables to replace initial numbers in blocks, reducing operations and improving performance.
- **Workarounds for Scratch Limitations:** Created animations and videos by dividing them into images and using sprite costumes.

### Development Tools
- **Scratch:** For game development and animation.
- **Blender:** For creating the 3D retrowave background and cubes.
- **Figma:** For designing the game model.

## Challenges and Solutions
- **Learning Curve:** Overcame the steep learning curve of Scratch and its interface through rigorous practice and study.
- **Block Constraints:** Managed constraints by optimizing code and using creative workarounds for features not supported by Scratch.
- **Bugs and Performance Issues:** Addressed numerous bugs, including the score increase issue and sprite initialization.

## Results and Learnings
The project successfully demonstrated the potential of Scratch for creating complex applications, incorporating 3D elements and video-like animations. Despite remaining bugs, the game is a testament to the power and versatility of Scratch.

## Conclusion
This internship was a valuable experience, allowing me to explore the advanced capabilities of Scratch and develop a unique and challenging game. The documentation provided here aims to inspire others to push the boundaries of Scratch.

## References
- [Scratch Documentation](https://scratch.mit.edu/educators/#resources)
- [Scratch Wiki](https://en.scratch-wiki.info/)
- [Keycube Speedrun on Figma](https://www.figma.com/file/ITSrusvluyXAS0s8secNZ8/Keycube-Speedrun?type=design&node-id=0-1&mode=design&t=nwXXF9gxRl2Eb16a-0)
```

### Page for Scratch Details (Scratch.md)
```markdown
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
```

### Page for Blender Details (Blender.md)
```markdown
# Keyrun - Blender Development

## Introduction
This page details the use of Blender in the development of Keyrun, focusing on the creation of 3D models and animations.

## Role of Blender
Blender was used to create the retrowave background and the five cubes that approach the camera in the game.

## Challenges Faced
### Learning Blender
As a novice in Blender, I relied heavily on YouTube tutorials to learn the basics and advanced techniques required for the project.

### Alignment and Camera Issues
Aligning the 3D models and setting up the camera correctly posed significant challenges, requiring multiple iterations and a complete redo of the project to ensure consistency.

## Integration with Scratch
3D models were converted into videos and then into 120 images to be used in Scratch. This process allowed the integration of complex 3D animations into a 2D environment.

## Process
1. **Modeling:** Created the retrowave background and cubes in Blender.
2. **Rendering:** Exported the models without the background for integration with Scratch.
3. **Optimization:** Adjusted camera settings and alignment for seamless integration.

## Images and Process Documentation
(Include various images of the process from Blender modeling to integration with Scratch.)

[Back to Home](README.md)
```

### Challenges and Solutions Page (Challenges.md)
```markdown
# Keyrun - Challenges and Solutions

## Introduction
This page details the challenges encountered during the development of Keyrun and the solutions implemented to overcome them.

## Learning Scratch
- **Challenge:** Steep learning curve and block limitations.
- **Solution:** Extensive practice and optimization through careful planning and use of variables.

## Technical Issues
### Bug Fixes
- **Score Increase Bug:** Addressed by adding conditions and using a variable to ensure the score only increases once per key press.
- **Sprite Initialization:** Ensured each sprite was initialized correctly at the start of the game.

### Performance Optimization
- **Challenge:** Scratch's limitations for large projects.
- **Solution:** Reduced image sizes and used efficient coding practices to minimize latency and bugs.

## Design Changes
- **Meetings:** Regular meetings to discuss design improvements and changes.
- **Feedback Implementation:** Adjusted game design based on feedback from weekly meetings.

## Unresolved Issues
- **Red Cube Bug:** Persistent issues likely due to Scratch's performance limitations.
- **Score Bug at 10k:** Unable to resolve due to theoretical infinite game design but practical limitations.

[Back to Home](README.md)
```

### Results and Learnings Page (Results.md)
```markdown
# Keyrun - Results and Learnings

## Overview
This page summarizes the overall results and key learnings from the Keyrun project.

## Key Achievements
- Successfully integrated 3D elements and video-like animations into Scratch.
- Demonstrated the potential of Scratch for complex applications.

## Learnings
### Technical Skills
- **Advanced Scratch Techniques:** Gained expertise in optimizing Scratch projects and using creative workarounds.
- **Blender Integration:** Learned to create and integrate 3D models and animations.

### Soft Skills
- **Project Management:** Managed a complex project with multiple components.
- **Problem-Solving:** Developed strategies for overcoming technical limitations and bugs.

## Conclusion
Keyrun successfully pushed the boundaries of what is possible with Scratch, showcasing its potential for more advanced projects. The experience provided valuable insights and skills applicable to future projects.

[Back to Home](README.md)
```

### Conclusion Page (Conclusion.md)
```markdown
# Keyrun - Conclusion

## Summary
The Keyrun project successfully demonstrated the advanced capabilities of Scratch through the integration of 3D elements and video animations. Despite some unresolved issues, the project achieved its main objective of pushing Scratch to its limits.

## Future Work
Potential future improvements include:
- Implementing the second game mode with words instead of letters.
- Adding a functional pause button.

## Acknowledgments
I would like to thank my supervisor and the Keycube community for their support and feedback throughout this project.

[Back to Home](README.md)
```

### References Page (References.md)
```markdown
# Keyrun - References

## Resources
- [Scratch Documentation](https://scratch.mit.edu/educators/#resources)
- [Scratch Wiki](https://en.scratch-wiki.info/)
- [Keycube Speedrun on Figma](https://www.figma.com/file/ITSrusvluyXAS0s8secNZ8/Keycube-Speedrun?type=design&node-id=0-1&mode=design&t=nwXXF9gxRl2Eb16a-0)
- [

Blender Tutorials on YouTube](https://www.youtube.com/)
- [3D Models on Sketchfab](https://sketchfab.com/)

## Tools Used
- **Scratch:** For game development.
- **Blender:** For 3D modeling and animation.
- **Figma:** For game design and modeling.

[Back to Home](README.md)
```

### Adding Images
For each section where you want to include images, you can use the following markdown syntax to embed images:

```markdown
![Image Description](image_url)
```

Replace `image_url` with the actual URL of your image. If the images are stored in the repository, use relative paths.

This structure should cover all aspects of your project comprehensively. Let me know if there are any additional details or sections you would like to include!