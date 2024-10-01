# Description
Refactor how a user joins a game, using a visually appealing form. The user can join the game with a name different than its user name.

# Visual Design
* [High-Level Design Impacts - Miro Link](https://www.figma.com/design/RSUJ5xslufP2NuONRVkUCB/Trivia?node-id=2-22&t=URijzLA5Wq3y8quW-1)
* (coming soon) Code Impacts
* (coming soon) Use Cases & Interactions Impacts

# Rules
1. R1 - the player name cannot be blank
2. R2 - the player name cannot be a duplicate of an existing player name

# Scenarios & Examples
1. Happy case 1: The user joins a game successfully without changing its name
2. Happy case 2: The user joins a game successfully with a different name
3. Alt Flow 1: Clicking on reset resets the form field
4. Alt Flow 2: Clicking on cancel or outside the form saves the inputted value
5. R1 - Error case 1: The player name is empty
6. Error case 2: An error occured on the server side
7. R2 - the player name cannot be a duplicate of an existing player name

# Code Design

[high-level](https://miro.com/app/board/uXjVMplWo4k=/)

# Tests
* Precondition: The default player name input is the user name
* Happy case 1: The user joins a game successfully without changing its name
* Happy case 2: The user joins a game successfully with a different name
* Alt Flow 1 - reset form input - TBD
* Alt Flow 2 - save form input - TBD
* Error case 1: The player name is empty
* Error case 2: An error occured on the server side
* R2: Duplicate Player Name

# Questions
* In what cases exactly do we want to save or reset the input value, if at all ? 
* Do we save the name entered for a given game, or for all games ?
* Verify a same player cannot join a same game with 2 different names on the backend