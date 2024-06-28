# Keyrun - Challenges and Solutions

## Introduction
This page details the various challenges encountered during the development of Keyrun and the innovative solutions implemented to overcome them.

## Learning Scratch
### Challenge: Steep Learning Curve and Block Limitations
Learning to use Scratch effectively was initially challenging due to its block-based programming approach. Scratch does not allow the creation of new blocks, which required working within the constraints of existing blocks.

### Solution: Rigorous Practice and Optimization
To overcome this, I spent significant time practicing and familiarizing myself with Scratch's interface. I optimized the code by using numerous variables to replace hardcoded values, reducing the number of operations and improving performance.

![Scratch interface](https://media.discordapp.net/attachments/1249786468722020383/1255962779169587230/image.png?ex=667f09fd&is=667db87d&hm=4335d68ba5750e9100954230017256e3dc41eff5b07de8c10a55453069273f50&=&format=webp&quality=lossless&width=605&height=278)

## Technical Issues
### Bug Fixes
#### Score Increase Bug
**Challenge:** The score increased infinitely if the correct key was held down.
**Solution:** Added multiple conditions to verify if the key was pressed and used a variable that changed upon key press, ensuring the score increased only once per key press.

### Sprite Initialization
**Challenge:** Ensuring each sprite was correctly initialized with specific parameters like position and state.
**Solution:** Implemented thorough initialization routines for each sprite at the start of the game.

![Initialization](https://media.discordapp.net/attachments/1249786468722020383/1255962253476233377/image.png?ex=667f097f&is=667db7ff&hm=4db7d73ff2a20b2923a4f99237275cd70df99893157a548fb2d258c804a1269e&=&format=webp&quality=lossless&width=761&height=507)

## Optimizations and Performance Enhancements
### Performance Optimization
**Challenge:** Scratch is not designed for large, complex projects, leading to performance issues.
**Solution:** Optimized the game by reducing image sizes, managing sprites efficiently, and using variables to minimize operations.

![Optimization of the background](https://media.discordapp.net/attachments/1249786468722020383/1255949005440155658/image.png?ex=667efd29&is=667daba9&hm=cb89c28a4dc99f28736b6903c2eca272556723f903d23799b3f065b5fdbd4f85&=&format=webp&quality=lossless&width=1259&height=591)

### Variable Optimization
**Challenge:** Managing numerous variables to handle game complexity.
**Solution:** Used variables extensively to streamline operations and improve performance.

![Sprites repartition](https://media.discordapp.net/attachments/1249786468722020383/1255950691902689310/image.png?ex=667efebb&is=667dad3b&hm=b4788b6e95e9e4ceaf2430fd8afbeba38871e287dac729d0e4a442c19a36140f&=&format=webp&quality=lossless&width=361&height=419)

## Design and Development Process
### Iterative Design and Testing
**Challenge:** Ensuring the game design was effective and engaging.
**Solution:** Followed an iterative design process with regular testing and refinements based on feedback from weekly meetings.

![Figma design](https://media.discordapp.net/attachments/1249786468722020383/1255961590130278431/image.png?ex=667f08e1&is=667db761&hm=0240d3d4846b99484928805fedb8f3fa9fe9d54523d60d2ede6675cf47374f36&=&format=webp&quality=lossless&width=532&height=409)

### Collaboration and Feedback
**Challenge:** Incorporating feedback effectively to improve the game.
**Solution:** Held regular meetings to discuss improvements and design changes, ensuring the project stayed on track and met its objectives.

## Creative Problem-Solving
### Simulated Background Animations
**Challenge:** Scratch does not support video playback or 3D animations.
**Solution:** Created simulated video and 3D animations by breaking them into individual frames and using sprite costumes to mimic continuous animation.

[Retrowave Background](https://www.youtube.com/watch?v=yvv4aJtCKfA)

### Handling Large Projects
**Challenge:** Managing the complexity of the game within Scratch's limitations.
**Solution:** Broke down the project into smaller, manageable components and optimized each part individually.

## Blender Integration
### Role of Blender in Keyrun
Blender played a crucial role in creating the 3D elements and animations for Keyrun. This section details the challenges faced and solutions implemented in using Blender for the project.

### Learning Blender
**Challenge:** As a novice to Blender, learning the tool and creating complex 3D models was challenging.
**Solution:** Utilized YouTube tutorials and extensive practice to learn the basics and advanced techniques required for 3D modeling.

![Blender tuto](https://i.redd.it/v8z18fy3pzq91.jpg)

### Creating 3D Models
**Challenge:** Designing and rendering the retrowave background and the cubes in Blender.
**Solution:** Spent considerable time designing the background and cubes, ensuring they matched the game's aesthetic. Rendered these models without backgrounds for seamless integration into Scratch.

![3D Models](https://media.discordapp.net/attachments/1249786468722020383/1255959885653213224/untitled.png?ex=667f074b&is=667db5cb&hm=fbaa0325632ac3c45b5fa5f28dc6920ac420cb9261a96bacd607ab22f19985de&=&format=webp&quality=lossless&width=528&height=396)

### Alignment and Camera Issues
**Challenge:** Aligning 3D models correctly and setting up the camera was complex and required multiple iterations.
**Solution:** Repeatedly adjusted the camera settings and alignment, eventually redoing the entire project to ensure consistency and accuracy.

![Camera Issues](https://media.discordapp.net/attachments/1249786468722020383/1255959734683566286/Screenshot_2024-04-15_021128.png?ex=667f0727&is=667db5a7&hm=e1d6aa1622753741fc02569a249ed1cf09f247129a27b8aa006b9830d42eb17c&=&format=webp&quality=lossless&width=1158&height=651)

### Integration with Scratch
**Challenge:** Converting Blender models into a format usable in Scratch.
**Solution:** Rendered the 3D models as videos and then split these videos into individual frames, creating sprites for each frame to simulate continuous animation in Scratch.

![Integration](https://media.discordapp.net/attachments/1249786468722020383/1255959642094178385/image.png?ex=667f0711&is=667db591&hm=3e2e2ad2bcd8b3cacb7144f2443176d6f5cfc0d1c761095d82bf9ccc17bf9e3f&=&format=webp&quality=lossless&width=916&height=651)

### Continued Optimization
**Challenge:** Handling even larger and more complex projects.
**Solution:** Ongoing efforts to optimize game performance, focusing on reducing latency and improving efficiency.

## Unresolved Issues
- **Red Cube Bug:** Persistent issues likely due to Scratch's performance limitations.
![Red cube bug](https://media.discordapp.net/attachments/1218012946886557777/1253699575357636780/image.png?ex=667eb737&is=667d65b7&hm=81f77aacc8a0f46a95724d4d2e53ef3b98f6c7caed69c7f1a1d20da65d5c53a9&=&format=webp&quality=lossless&width=1259&height=542)

- **Score Bug at 10k:** Unable to resolve due to theoretical infinite game design but practical limitations, the cube stop to appear. With my better computer I was able to go to a score of more than 15k without the bug. 
![10k bug](https://media.discordapp.net/attachments/1249786468722020383/1255957530438406164/image.png?ex=667f0519&is=667db399&hm=d22b89fa2694cdd1ee9716ad2e4bee2c5e18139700b0bc36180baea2ed04d2f7&=&format=webp&quality=lossless&width=512&height=385)

[Back to Home](README.md)