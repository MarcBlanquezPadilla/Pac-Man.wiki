# Narrative structure
The narrative structure of Pac-Man's background storyline is elegantly simple, yet it sets the stage for the game's timeless gameplay and enduring appeal.

In the vibrant world of Pac-Man, players are introduced to a whimsical yet perilous realm a maze filled with dots and inhabited by our protagonist, Pac-Man, and a colorful cast of ghosts.

Pac-Man, a jovial yellow circle with an insatiable appetite, finds himself in a labyrinthine environment teeming with dots that serve as his sustenance. His mission is clear: to traverse the maze, consuming as many dots as possible while evading the relentless pursuit of the ghosts Blinky, Pinky, Inky, and Clyde.

## Characters

* **Pac-Man:** At first glance, Pac-Man is a yellow, circular character with a triangular wedge cut out, resembling a mouth. His design is minimalist yet instantly recognizable, making him one of the most iconic characters in video game history.
Despite his simple appearance, Pac-Man has a distinct personality. He exudes cheerfulness and determination as he navigates through maze-like levels, munching on dots and avoiding the colorful ghosts that populate his world.

* **Blinky (Red):** Also known as Shadow, Blinky is the leader of the ghost pack. He is aggressive and relentless in his pursuit of Pac-Man, often taking the most direct path towards him. Blinky's behavior adds a sense of urgency to the game, as players must constantly be aware of his movements to avoid being caught.

* **Pinky (Pink):** Known as Speedy, Pinky exhibits a more strategic approach compared to Blinky. She also chases Pac-Man but tends to position herself ahead of Pac-Man's anticipated path. This means that Pinky often tries to ambush Pac-Man by cutting him off at intersections or attempting to flank him from unexpected angles.

* **Inky (Cyan):** Also called Bashful, Inky adds an element of unpredictability to the game. Inky's movements can be erratic, and he may sometimes team up with Blinky in their pursuit of Pac-Man. However, Inky's behavior can also be influenced by the position of Pac-Man and Pinky, making him less predictable than the other ghosts.

* **Clyde (Orange):** Referred to as Pokey, Clyde is the most unpredictable of the ghosts. While he generally joins the chase like the others, he occasionally exhibits moments of hesitation and randomness in his movements. Clyde's behavior can catch players off guard, adding an element of surprise to the gameplay.

![Pac-Man Characters](https://nickcassway.com/designblog/wp-content/uploads/2019/01/SB00.jpg)

# Analysis of each level

The original Pac-Man arcade game released in 1980 features a total of 256 levels. However, due to a programming limitation, only 255 levels are actually playable. This is because of an integer overflow issue in the game's code, which occurs after completing level 255.

![Pac-Man Levels](https://hackaday.com/wp-content/uploads/2017/09/level256.png?w=400)

The differences between levels, while subtle, contribute to the game's progressive challenge and variety. Here are the key distinctions between levels in the original Pac-Man:

* **Maze Layout:** Each level features a unique maze layout with varying patterns of corridors, intersections, and dots. While the overall structure remains similar, slight modifications in maze design can impact gameplay strategies.

* **Number and Arrangement of Dots:** The number and arrangement of dots (or "pac-dots") vary from one level to another. Some levels may have more dots than others, and their placement can influence the player's route and timing in clearing the maze.

* **Introduction of Power Pellets:** Power pellets, which grant Pac-Man temporary invincibility and turn ghosts blue, are strategically placed throughout the maze. The introduction and placement of power pellets may differ between levels, affecting the player's ability to clear paths and eat ghosts.

![Pac-Man Bug](https://hips.hearstapps.com/hmg-prod/images/pacmanmazes-1603133061.jpg?crop=0.888888888888889xw:1xh;center,top&resize=1200:*)

* **Ghosts' Behavior and Speed:** While the basic behavior patterns of Blinky, Pinky, Inky, and Clyde remain consistent, the ghosts' speed and aggressiveness may increase as players progress through levels. Ghosts may become faster or exhibit more unpredictable movements, adding complexity and challenge.

* **Fruit Appearance:** Bonus fruit occasionally appears in the maze, providing additional points when collected by Pac-Man. The type of fruit and its timing vary between levels, offering opportunities for extra points and strategic decisions.

![Pac-Man Fruits](https://www.pngitem.com/pimgs/m/15-154688_pacman-fruit-png-pac-man-fruit-transparent-png.png)

* **Difficulty Scaling:** Overall difficulty tends to increase gradually as players advance through levels. Challenges may intensify with more intricate maze layouts, faster ghost speeds, and higher point requirements for extra lives.

* **Intermission Screens:** In-between certain levels, Pac-Man features humorous intermission screens that provide brief animations or insights into the game's characters and story. These intermissions offer breaks between gameplay segments and add charm to the overall experience.

# Gameplay
In Pac-Man, the gameplay mechanics are relatively simple yet engaging, making it a timeless classic in the world of video games. Here's a breakdown of how the player interacts with the game and the key elements involved:

## Characters:
1. Pac-Man:
* Description: Controlled by the player, Pac-Man navigates the maze and consumes dots.
* Events: Player inputs (arrow keys, joystick movements) control Pac-Man's movements.
* Actions: Pac-Man moves in four directions (up, down, left, right), eating dots and avoiding ghosts.

2. Ghosts (Blinky, Pinky, Inky, Clyde):
* Description: Controlled by AI, ghosts chase Pac-Man and attempt to capture him.
* Events: Ghost AI determines their movements based on Pac-Man's position and predefined patterns.
* Actions: Ghosts move through the maze, changing directions and chasing Pac-Man strategically.

## Room Objects:
1. Maze Walls:
* Description: Form the boundaries of the maze and obstruct Pac-Man and ghosts.
* Events: Maze walls block movement for Pac-Man and ghosts, influencing their navigation.
* Actions: Pac-Man changes direction upon colliding with maze walls, while ghosts adjust their paths to avoid walls.

2. Dots:
* Description: Small pellets scattered throughout the maze for Pac-Man to eat.
* Events: Pac-Man consumes dots upon contact, incrementing the score.
* Actions: Eating dots reduces the number remaining in the maze and contributes to the player's score.

3. Power Pellets:
* Description: Larger pellets that grant Pac-Man temporary invincibility and the ability to eat ghosts.
* Events: Pac-Man collects power pellets upon contact, triggering a temporary power-up state.
* Actions: Eating power pellets turns ghosts vulnerable, allowing Pac-Man to eat them for extra points.

## Game Flow:
Level Progression:
* Description: Pac-Man progresses through levels by eating dots and avoiding ghosts.
* Events: Level completion occurs when all dots are eaten or when Pac-Man loses all lives.
* Actions: Transition to the next level upon completing objectives or handle game over conditions.

# Controls
In the original arcade version of Pac-Man, players typically used a joystick and a single button for controls:

Joystick: The joystick is used to control Pac-Man's movement throughout the maze. Players can push the joystick in four directions: up, down, left, and right. Pac-Man moves in the direction corresponding to the movement of the joystick.

Button: The button, often located on the control panel next to the joystick, is used to start the game at the beginning or to insert credits to continue playing after losing a life.

These simple controls allow players to navigate Pac-Man through the maze, avoiding ghosts and eating dots to progress through the game. The intuitive joystick movement and single-button interface make the game accessible to players of all ages and skill levels.

![Pac-Man Controls](https://www.libertygames.co.uk/images/gallery/6091/12478-pacman-couchcade-front-and-back.jpg)