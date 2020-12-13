# Contributing a Game

Welcome! We are excited to add your game to our growing library of student-contributed games! There are only a few requirements we have in order for your game to be compatible with our arcade cabinet. **We recommend reading this as soon as possible into game development.**

## Input

### Menu dynamic mappings

Our arcade system supports 1-2 players, has 5 buttons for each player, 8-directional input for each player, and shared single-player, two-player, enter, and escape buttons. The general layout can be seen below. 

// TODO: add image of layout

> Note: the large system has 6 buttons per player, but this is not supported by all our systems, so we do not include it here.

Since you may not be building your game **only** for the arcade system, we allow for dynamic naming of buttons in instructions. We however, **do not** dynamically map the button inputs for you in-game. The dynamic mappings are only for naming and display purposes. For example in the instructions, you can say something like "press {{btn_1}} to shoot", and we will translate that in the menu system into "press the blue button to shoot". A list of these mappings can be seen below.

// TODO: add list of mappings

### In-game static mappings

To work with our arcade system, you will need to use *only keyboard input*. Mouse input and true joystick/thumb-stick input is not supported. This does not mean your game cannot support those inputs, but any inputs our menu system does not offer will not work on the arcade cabinet. This is because each button and joystick direction is mapped to a particular keyboard input. 

> Note: Button and direction presses on the cabinet do **not** repeat when held down
> // TODO: verify this, perhaps reverse it.

A list of the keyboard mappings can be seen below

// TODO: add a list of keyboard mappings

## Required files

When submitting a game, you will need to submit your game in its own folder in this repo. You will need to include in that folder a minimum of:

* A logo image (png, jpeg)
* Any and all executables (single-player, two-player, player-count-agnostic)
* `metadata.json`

These files will be used to display and run your game from the menu. Read below for more details

## Logo

Your logo should be an image of your game, including standard gameplay.

## Multiple executables?

Yes, our system allows multiple ways to run the game. A user may run the game as single-player, two-player, or player-count-agnostic. You may, as the developer of the game, choose to make use of these, or ignore them. If you ignore them, you must support the player-count-agnostic executable, and then handle single-player/two-player selections within your game. If you use our built in support for single-player/two-player selection, you must provide the appropriate executables. Read on for more details.

### Single-player

If your game:

* Only supports single-player
* Supports single-player in addition to two-player

you can make use of our single-player start button. See the above mappings for what keystroke this is, and see the below metadata.json section for how to configure the executable.

### Two-player

If your game:

* Only supports two-player
* Supports two-player in addition to single-player

you can make use of our two-player start button. See the above mappings for what keystroke this is, and see the below metadata.json section for how to configure the executable.

### Player-count-agnostic

> Note: This functionality is supported, but not recommended. It is preferred you make use of our player-count-aware buttons.

> Warning: This **cannot** be used in conjunction with the other two options

If your game:

* Offers **both** single and two player modes, **and** handles player count selection in-game

you can make use of our fallback player-count-agnostic behavior. This means you will **only** provide a single executable, and map that executable path to both single-player and two-player buttons in the metadata.json file. You will then handle all other logic within your game. We will then simply run your executable no matter which player-start button is pressed. 

## `metadata.json`

> Note: This file is required, or your game will not show up in the menu

The metadata file informs our menu on how to display and run your game. Read above for more info on how to use our player-count-aware start buttons, and read the below table when writing your metadata file

// TODO: turn this into a table

* `name` (required): This is the name or title of your game
* `credits` (optional): This is a list of developers, authors, and contributors to your game. This is **not** how you should officially credit others, simply where you can list the main contributors during development.
* `description` (optional): Give a short description of your game story, mechanics, and goals. This is like a text-trailer of your game, **not** your official instructions
* `language` (optional): Language/engine your game was written with
* `logoPath` (required): Path to the logo you want to use in our menu system. The path should start from your game directory. (eg "assets/logo.png" will be used as "games/your-game/assets/logo.png")
* `instructions` (required): A string using our custom instruction syntax (dynamic menu mappings from above) to tell the user how to play your game.
  > This will be translated from "press {{btn_1}} to ..." into "press the blue button to ..." within our menu system
* `start1`: executable, with path from your root game folder, in order to run your game in single-player mode
  > Make sure to duplicate the executable for both `start[n]` commands if your game should run as player-count-agnostic by default
* `start2`: executable, with path from your root game folder, in order to run your game in two-player mode
  > Make sure to duplicate the executable for both `start[n]` commands if your game should run as player-count-agnostic by default

# Submitting your game

// TODO: describe PR process