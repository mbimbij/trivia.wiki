# Description
Refactor how a user joins a game, using a visually appealing form. The user can join the game with a name different than its user name.

# Visual Design
* [High-Level Design Impacts - Miro](https://miro.com/app/board/uXjVLT_VD1c=/)
* [Low-Level Design & Collaborations - Miro - Same as Create Game](https://miro.com/app/board/uXjVLWl16cw=/)
  * (follow-up) Make it its own dedicated page

# Rules
1. R1 - the player name cannot be blank
2. R2 - the player name cannot be a duplicate of an existing player name

# Scenarios & Examples
1. Precondition: The default player name input is the user name
2. Happy case 1: The user joins a game successfully without changing its name
2. Happy case 2: The user joins a game successfully with a different name
3. Alt Flow 1: Clicking on reset resets the form field
4. Alt Flow 2: Clicking on cancel or outside the form saves the inputted value
5. R1 - Error case 1: The player name is empty
6. Error case 2: An error occured on the server side
7. R2 - the player name cannot be a duplicate of an existing player name



# Code Design

[high-level](https://miro.com/app/board/uXjVMplWo4k=/)

# Tests
1. e2e tests
2. frontend unit tests (to be defined)

# Questions
* In what cases exactly do we want to save or reset the input value, if at all ? 
* Do we save the name entered for a given game, or for all games ?
* Verify a same player cannot join a same game with 2 different names on the backend