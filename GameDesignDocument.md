## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design

#### Objective
[explain the goal of the game]
1. Maze With Friends is a game where a player is able to construct a maze and then challenge their friends to solve it. In order to ensure fairness the player must be able to solve their own maze before uploading it. When solving a maze, the player controls a [hero-sprite] and has to successfully move it through the maze to the exit.
2. Maze With Friends is a free-to-play game that offers in-app purchases for separate cosmetic items, such as texture packs, skins, and potential future expansions.

#### Gameplay Mechanics
[detail the game mechanics, do not include anything about theme/artwork]
   * Maze-Building
      * When building a maze the player will be given an option initially of how large they want the grid they are building 
        the maze in to be.
         * Potentially options of 50x50, 100x100 250x250 500x500 and even 1000x1000 grids to build mazes in.
            * Might add functionality of if the person decides the grid they started with is too small, they can expand it.
      * Doing this would allow the program to check if a piece has any neighbors when the player clicks on a grid space and 
        then put the correct piece there to avoid having to deal with Z-scaling issues.
   * Maze-Solving
      * When solving the maze, the player takes control of a ‘hero’ sprite, and attempts to move them through the maze 
        until it is either solved or they give up. 
      * There is an idea to have the ‘hero sprite’ to leave behind a string or something to a. answer the question of how 
        the hero escapes and b. ensure the player doesn’t get too confused/lost and knows if they’ve been in a certain 
        direction
         * Perhaps give the maze-creator player the option of turning this on or off? OR maybe give the player solving the 
           maze of turning this function on or off - if it is off they get a special ribbon or something next to the maze 
           name.


#### Level Design
[describe what a typical level or puzzle would look like]
   * Level design isn’t really a factor in this game. Because of the way the game functions, it is up to the players 
     themselves to create interesting and difficult levels! 
      * Potentially could come up with some mazes myself and have a challenge mode with extra rewards etc. 
      * Could come up with a short campaign in a dungeon where each time the player beats a level they move down a level?
      * The game essentially has an eternally self-propagating level creation system as long as it has players. 



[Back to top ^](#)

---

### Technical

#### Scenes
* [list the different scenes/screens used in the game]
  * Loading Screen
  * Main Menu
    * Friends List submenu
    * Present List submenu 
    * Announcements/notifications submenu 
    * In-app purchases submenu
  * Build a Maze
  * Solve a Maze




#### Controls/Input
[describe the control scheme used in the game]
   1. Maze Building
      * When a player is building a maze they will click on the squares of the grid map to turn a wall on or off. Their is 
        a much higher chance that the player is building a wall than anything else so having the default piece that is 
        placed be a wall makes sense. 
      * I have though of two ways of having the player place other pieces
         * One ways is for the player to hold their finger down on a spot which would then have a little pop-up menu with 
           other pieces they can place there.
         * The other way, which I think is stronger is to have a tool-box button that if pressed opens a toolbox that has 
           the pieces organized nicely. 
      * Clickable buttons
         * [Backspace button]  - If a player makes a mistake there should be a back button that goes back one move.
         * [Eraser button] - There should also be an eraser button that allows players to change what their click does to 
           just erase anything on the space. 
         * [Reset map button] - There should be an option for players wanting to reset their map, but the button shouldn’t 
           be near anything else and additionally have a pop-up asking the player if they are sure they want to delete all 
           their work (don’t want players accidentally clicking this and getting frustrated that all their work was 
           erased).
         * [Save button] - Could be tied into the [Play and Upload button], just a button that saves the map, and gives the 
           maze an ID - could have a pop-up asking if the player wants to solve their maze and upload it. 
         * [Settings button] - button that goes into a small settings menu with things like volume control etc. 
      * While building the maze, it should be default zoomed in a bit close, maybe in a 10x10 square - but if the player 
        does a zoom out movement it should zoom the maze out. Same with a swipe movement in any direction - make it easy 
        for the player to move about and see how their maze is coming along, or move to a new area. 
   2. Maze Solving
      * When solving the maze, the objective of the player will be to control a ‘hero sprite’ and attempt to move them 
        through the maze until it is solved or they give up. 
      * I see four options for controls
         * [Option 1 - Swipe movement]
            * Swipe movement essentially just swiping in a direction and having the ‘hero sprite’ move in that direction 
              this method has several problems.
               * If each swipe is one space of movement it might get monotonous for the player
               * Alternatively if a swipe just moves the ‘hero sprite’ in a specific direction until told to stop it might 
                 make it difficult for the player to maneuver around a maze where the corridors 10x10 and so is the ‘hero 
                 sprite’
         * [Option 2 - Gamepad]
            * This is a simple idea, just put a gamepad somewhere and have the player use this to move. It eats screen 
              real-estate though, and doesn’t really play to any of the strengths of a smart-phone. 
         
         * [Option 3 - Click to move]
            * Thirdly since when solving the maze, it’ll be pretty zoomed in on the ‘hero sprite’ the player could 
              potentially just click on which grid space they want the ‘hero sprite’ to move to - this is less interactive 
              than the top two but would yield more control in the specific location the player wants the ‘hero sprite’ to 
              move to.
               * This has some issues though, the player could just click on the exit and it solves it for them.
               * In order to remedy this could have it limited to clicking on a space 5 spaces away at maximum, and have 
                 the AI be pretty dumb. 
         * [Option 4 - Augmented, invisible gamepad]
            * What I mean by this is essentially the player just presses and holds in a direction near the mouse and the 
              'hero sprite' moves in that direction, I think this would be a strong option, because it gives the control of 
              a gamepad - but also doesn’t eat any screen real-estate. 
      * Clickable buttons
         * [Save button]
            * A button to save where you are on the map and leave, maybe come back to the map at a different time?
         * [Settings button]
            * This is much like the previous settings button, but could also function as a way for the players to pause the 
              timer.
         * [Surrender button]
            * A button to give up on solving the maze! 










#### Classes/SKS
* Classes
  * [list classes needed and some basic information about required implementation]
  * GameScene
  * Main menu 

* SKS
  * [list SKS files you will need to create]
    * Loading Screen 
      * Pretty basic loading screen, first screen the player encounters when launching the game - has a play button
    * Main Menu
      * This is the hub where the player will default to when they aren't playing the game - from this hub they will have 
        access to pretty much every other scene
    * Building a maze
    * Solving a maze
    * ‘Hero Sprite’


[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planing your game_
* [goals for the week]
  * Finish Game Design Document
  * Finish wire-framing prototype using Balsamiq
  * Finish schedule


#### Week 2
_finishing a playable build_
* [goals for the week, should be finishing a playable game]
  * Build a prototype of the build a maze function of the game, and give the player the ability to solve their own mazes.
  * If work is fast, begin to work on other scenes - like the loading screen and the mainMenu.


#### Week 3
* [goals for the week]

#### Week 4
* [goals for the week, should be finishing all core gameplay]
   * Finish game functionality - toolBox/extra tiles etc. 
   * Work on camera and implement actual movement for the mouseHero(pending assets)
   * Implement a way to save a maze as a specific name/give it a #?
   * Spruce up main menu a bit, thinking to make it somewhat 
   * Begin to implement user functionality with fireBase

#### Week 5
_starting the polish_
* [goals for the week]

#### Week 6
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]

[Back to top ^](#) 
Maze with Friends Game Design Document
 
 
