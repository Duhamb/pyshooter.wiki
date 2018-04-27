# Developer Guide

## Requirements

It is necessary download the python interpreter and pygame library. See the links below: 

* [Python 3.6](https://www.python.org/)
* [Pygame 1.9.3](https://www.pygame.org)

## Libraries

Some of the features used in the game was available as libraries in [pygame.org](pygame.org). They were adapted for this project, but the original is available in the links below:

* [Mastermind](https://www.pygame.org/project/859)
* [TextBox](https://github.com/Mekire/pygame-textbox)


## Assets

The player and zombie sprites used in the game was available in [Open Game Art](https://opengameart.org) site. The download links are listed below:

* [Player sprite](https://opengameart.org/content/animated-top-down-survivor-player)
* [Zombie sprite](https://opengameart.org/content/animated-top-down-zombie)

## Classes

- **pyshooter.py:**
The main class of the game and responsible for manage the game loop. In this class all initial objects are instantiated and updated.

- **Aim.py:**
Used to keep mouse at right position. Also, is responsible to control if mouse is focused on window.

- **Animation.py:**
Load all sprites for player and zombie. 

- **Background.py:**
Keeps all information about the scenario. Control the rotation and have information about the coordinates for objects positioning. All objects has positions defined in relation to coordinates defined in this class. Also, has a group of colliders defining where player is allowed to move.

- **Bot.py:**
This class has all information about zombies and, most important, the logic to follow the player. In this moment, it has no AI and each zombie follow the nearest player.

- **Collider.py:** 
This class represents the collider of each object. Is used by Background.py and Bot.py and the difference between the collider and a rect is the coordinates. A rect is based on screen coordinates and a collider is based on image coordinate (the topleft position is (0,0)).

- **ExtendedGroup.py:**
It's a extension of sprite group. Originally, sprite group use rect and image of a sprite to draw. However, the player has two images and two rects used to draw. So, it was necessary override the draw method of sprite group making it use the custom draw method implemented on sprite inherited class.

- **Light.py:**
Create the light effect of the game. The original intention of this class was implement the [sight and light](http://ncase.me/sight-and-light/) effect, but the first tests showed a performance lost because of it. So, the light is fixed and has a circle format.

- **Menu.py:** 
Get all input of the player before the game start. It's has a bigger importance in multiplayer mode because assign the player as server or client.

- **ObjectsController.py:**
One of the most important classes implemented, is responsible for manage different behaviours between singleplayer and multiplayer mode, defining the spawn for zombies and powerups. 

- **Player.py:**
The bigger file implemented and represents a core to all other classes. The player has a fixed position on the screen, so Background is moved in relation to it.

- **Powerup.py:**
Create a powerup with the specified type in constructor parameter.

- **Projectile.py:**
Create a projectile and manage its move.

- **Sound.py:**
Load all sounds used by objects.

- **Statistics.py:**
Contains all information showed on the screen and is updated in each frame.

- **Weapon.py:**
Manage the player weapon, what includes ammo, type and sound.

- **pyshooterClient.py:**
Client Side Receive and send to server. 

- **NetworkServer.py:**
Server Side Synchronize and share information to all clients.

- **NetworkSettings.py:**
Server general configuration.

## Helpers

Two types of helpers was implemented. The first one is used in every execution of the game and is basically like a library. The helpers.py file has some crucial functions used by every object and maybe one of the most important functions in this file are the coordinates conversions between scenario, screen and image. Other helper is the constants.py file and has all settings like the colliders, colors, positions and screen size.

The other type of helpers was developed to facilitate some jobs. The first one is the visualRects.py and allows the collider definition using a graphical interface. The other is the makeTransp.py and can transform a list of images based on a center position desired.

## Problems and solutions

As was expected, some problems was found in the development and required some creativity to solve. Maybe the solutions mentioned below are not the best, but works well.

1. The sprite center of player and zombies isn't the image center and the pygame rotate function rotates the image around the center. The consequence of this is a player "sliding" around the image center, what is not desired. Two solutions for this was implemented. 

   The first one was appropriate for rifle, shotgun and all zombie sprites because the center doesn't change. Based on that, is possible measure the distance between the sprite and image center, considering this in rotation using pygame.math.Vector2. See the code [here](https://github.com/Duhamb/pyshooter/blob/5f3937ac97252cfa77dcb7d9aa71c9174a0e5a3a/Code/Bot.py#L98).

   The second solution is more brute-force. Consist in create new images that fix the center position. This is easy to do when there are few images, but is difficult when there are a lot of them. So, a auxiliary tool was developed to solve this problem. It receives some parameters and apply the changes to all images of a sprite, saving them after this process. 
 
2. The scenario used in the game has dimensions of 9863x9780px and rotates every frame. So, rotate the entire image is almost impossible because of its size. The solution implemented for this was crop the visible part of the scenario image at that moment, blit it on a small surface (600x600px) and then rotate this smaller surface. See the code [here](https://github.com/Duhamb/pyshooter/blob/5f3937ac97252cfa77dcb7d9aa71c9174a0e5a3a/Code/Background.py#L57).

3. The server code used in multiplayer mode receives all informations from objects by calling get_server_info() method of each one. However, do this for bullets in not a good idea because could overload the server. So, the only information passed to server is a flag is_shooting. The host knows that if a player is shooting, then it should draw the bullets. To scoring purposes, each bullet is assigned with the correct player name.

