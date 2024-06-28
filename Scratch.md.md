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

![Script example](https://media.discordapp.net/attachments/1249786468722020383/1256010277275828256/image.png?ex=667f3639&is=667de4b9&hm=1f06c0b59c09ccaa0212b5fbcf95f4fcc0ba71003448871bb02d390588a1b2bf&=&format=webp&quality=lossless&width=605&height=286)

## Initial Challenges
### Learning Curve and Block Limitations
**Challenge:** Adapting to Scratch's block-based programming, which can be very limiting compared to traditional text-based coding.
**Solution:** Spent time learning the nuances of Scratch and experimented with different block combinations to achieve desired functionalities.

### Performance Issues
**Challenge:** Ensuring smooth performance despite Scratch's limitations with large, complex projects.
**Solution:** Optimized code by minimizing the number of operations and using variables effectively to streamline processes.

![Optimisation of the score](https://media.discordapp.net/attachments/1249786468722020383/1256010821511938149/image.png?ex=667f36bb&is=667de53b&hm=b8b4c3de4066fcf7a25e551a796cf86030316541b49587081b477d94444aeb50&=&format=webp&quality=lossless&width=823&height=651)
For example : 
![Optimisation of the background change](https://media.discordapp.net/attachments/1249786468722020383/1256011446333214830/image.png?ex=667f3750&is=667de5d0&hm=f7a6a3f87d54a01ebb304796f9aba83e7b2261f449dc4de8c58be624f51766eb&=&format=webp&quality=lossless&width=503&height=385)
Here at the left we got the optimization of the script of the right.


## Advanced Techniques
### Simulating Video Animations
**Challenge:** Scratch does not support video playback.
**Solution:** Created frame-by-frame animations by converting video clips into individual frames and using sprite costumes to simulate continuous playback.

![video animation](https://media.discordapp.net/attachments/1249786468722020383/1256011479547777175/image.png?ex=667f3758&is=667de5d8&hm=28dcf2c6cb3c50bec30b0202c90fbee1bbadcaa60e1385afb41e50b8ebb39162&=&format=webp&quality=lossless&width=258&height=380)

### Sound Integration
**Challenge:** Integrating sound effects and ensuring they play at the correct times.
**Solution:** Used Scratch's sound blocks to add and manage sound effects, ensuring they synchronized with the game events.

![Integration sounds](https://media.discordapp.net/attachments/1249786468722020383/1256011934881288302/image.png?ex=667f37c4&is=667de644&hm=b50639569b1d2005d71febbe47abcc3b8af13efb2dc3416492ee8a1146b9abf3&=&format=webp&quality=lossless&width=1259&height=521)

## Bug Fixing
### Score Increase Bug
**Challenge:** The score increased infinitely if the correct key was held down.
**Solution:** Implemented additional conditions to check key press states and used a variable to ensure the score only increased once per key press.

### Sprite Initialization
**Challenge:** Correctly initializing sprites to prevent unexpected behaviors.
**Solution:** Established initialization routines that set the position and state of each sprite at the start of the game.

![Initialization](https://media.discordapp.net/attachments/1249786468722020383/1256012124833058826/image.png?ex=667f37f2&is=667de672&hm=df7c5fdeb483bb978a25de8dd512b907b2994b039600e3b2ba7dd1870e1afefa&=&format=webp&quality=lossless&width=578&height=445)

## Testing and Iteration
**Challenge:** Ensuring the game was free of bugs and performed well.
**Solution:** Conducted rigorous testing by playing the game and monitoring variables to detect issues. Adjustments were made based on test results, such as tweaking the timing of animations and refining game mechanics.

## User Interface Design
### Interface Layout
**Challenge:** Designing an intuitive and visually appealing interface.
**Solution:** Used Figma to plan the interface layout, ensuring a user-friendly design. Implemented changes based on user feedback to improve the interface's usability.

![Design of the home page](https://media.discordapp.net/attachments/1249786468722020383/1255955714078281890/image.png?ex=667f0368&is=667db1e8&hm=3e0105f1e3514be0bf8388bacf91a3dfacd019e68694134b61d39f44ec49b063&=&format=webp&quality=lossless&width=869&height=651)
Before we have and other interface to choose the difficulty but this interface, after thinking about it, is useless so we have put the difficulty selection on the first interface that the player will see.
![Difficulty selection](https://media.discordapp.net/attachments/1249786468722020383/1256012450403454976/DifficultySelection.png?ex=667f383f&is=667de6bf&hm=86ddf0620709eb5df95eb1ada955456de80f97497f3c05a9c37cb4b15a915a0f&=&format=webp&quality=lossless&width=1139&height=651)

### Addressing UI Challenges
**Challenge:** Handling space constraints and ensuring all elements were visible and accessible.
**Solution:** Iteratively refined the layout, removing unnecessary elements and optimizing the placement of buttons and indicators.

![All The sprites](https://media.discordapp.net/attachments/1249786468722020383/1255950691902689310/image.png?ex=667efebb&is=667dad3b&hm=b4788b6e95e9e4ceaf2430fd8afbeba38871e287dac729d0e4a442c19a36140f&=&format=webp&quality=lossless&width=361&height=419)

## Sprites and Costumes
### Costume Management
**Challenge:** Managing multiple costumes for smooth animations.
**Solution:** Each sprite had multiple costumes to create fluid animations. Transitions between costumes were carefully managed to ensure they appeared seamless.

![Costume management](https://media.discordapp.net/attachments/1249786468722020383/1256013274814742628/image.png?ex=667f3904&is=667de784&hm=78377d79aa95a6d3164532540f5ddc53a7aae8161ae869dd3bc4a12da09d3716&=&format=webp&quality=lossless&width=605&height=344)

## Community and Resources
**Challenge:** Leveraging community resources for better development.
**Solution:** Utilized Scratch community forums and shared projects to gather ideas and find solutions to common problems. Resources like tutorials and example projects were particularly useful.

## Conclusion
Developing Keyrun in Scratch was a challenging yet rewarding experience. By overcoming various technical and design challenges, the project showcased Scratch's potential for creating complex, visually engaging games. The experience also provided valuable insights into effective problem-solving and optimization techniques.

![Game](https://media.discordapp.net/attachments/1249786468722020383/1255928172537712650/image.png?ex=667ee9c2&is=667d9842&hm=72100dadc65d1fca932cb6a2817cce4fedc30059149c36e596d6c71b6532d0ce&=&format=webp&quality=lossless&width=825&height=651)

[Back to Home](README.md)
