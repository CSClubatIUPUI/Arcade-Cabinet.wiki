# Development Guide

What follows is a introduction to the menu system, its architecture, and contribution practices.

## Architecture

The menu, through all its iterations has worked in a very similar mannar. The basic flow is: 

  * Have a collection of games, written with certain requirements for execution and metadata to work with our menu
  * Iterate through those games and display them in the menu using required image and metadata files
  * Have a standard for executing the game, in single player, two player, or player-count-agnostic ways
  * On game-exit, show the menu again for the user to pick another game

All other mechanics of leaderboards, menu systems, character creation, credits, etc, are up to the individual games and their developers.

## Contribution

To contribute to this menu system, discuss the features you want to add, or bugs you want to address. This way you can know if your work will be wanted by the group. If you are going to go ahead and make the changes, fork the repo to your own github, make your changes with whatever workflow you prefer, then submit a PR from your fork to this main repo. The group can then look it over, discuss and test the changes, and if wanted, merge it in.

