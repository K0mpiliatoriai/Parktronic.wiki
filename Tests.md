`Tests` - testing different parts of game scenes and trying to find if there are any bugs.

| No. | Action      | Inputs   | Expected Output | Actual Output | Test Result |
| --- | ----------- | -------- | --------------- | ------------- | ----------- |
| 1   | Launching the application | - | The game should launch into the home screen| The game started successfully | + | 
| 2   | Pressing "Play" button | - | "Level select" screen should load | "Level select" menu opens successfully | + | 
| 3   | Pressing "Options" button | - | "Options" screen should load | "Options" menu opens successfully  | + | 
| 4   | Pressing "Quit" button | - | The game should close | The game successfully closes | + |
| 5   | The application shouldn't quit or crash when pressing random keys or key combinations while in home screen | Various keys and/or key combinations apart from "Windows" shortcuts | The game shouldn't close or crash | The game closed only for the "Windows" shortcuts | + |
| 6   | "LevelSelectorMenu" Back button test | Mouse left click | After pressing the button, game returns to the main menu | After pressing the button, the application returns to the main menu | + |      
| 7   | "LevelSelectorMenu" pressing random keys on keyboard | Random keys on keyboard | Nothing happens | Nothing happens | + |
| 8   | "LevelSelectorMenu" level selection buttons test | Mouse left click | After pressing the button the game goes to the level numbered with the chosen number | Jumps to level numbered with chosen number | + |
| 9   | "LevelSelectorMenu" pressing right click on buttons | Mouse right click | Nothing happens | Nothing happens | + |
| 10   | "Pause menu" pressing right click on buttons | Mouse right click | Nothing happens | Nothing happens | + |
| 11   | "Pause menu" pressing middle click on buttons and some keyboard buttons | Mouse middle click, keyboard buttons | Nothing happens | Nothing happens | + |
| 12   | "Options menu" continuously pressing full-screen button  | Mouse left click | Game screen mode changes | Game screen mode changes | + |
| 13   | "Options menu" pressing various clicks on buttons while holding `ctrl` keyboard button | Various mouse clicks | Nothing happens | Nothing happens | + | 
| 14   | "Pause menu" crashing the car object and pausing the game with pause button | Keyboard buttons and left mouse click | Visuals pause whenever I crash | Visuals pause whenever I crash | + |  
| 15   | "Level 1-6 environment" trying to drive backwards while already driving frontwards | While pressing w button press the s button | Nothing happens | Nothing happens | + |  
| 16   | "Level 1-6 environment" trying to drive frontwards while already driving backwards | While pressing s button press the w button | Nothing happens | Nothing happens | + |  
| 17   | "Level 1-6 environment" trying to drive frontwards and trying to turn left and right at the same time | While pressing the w button press the a and d buttons | car drives forwards without turning | car drives forwards without turning | + | 
| 18   | "Level 1-6 environment" trying to drive backwards and trying to turn left and right at the same time | While pressing the s button press the a and d buttons | car drives backwards without turning | car drives backwards without turning | + |  
| 19   | "Level 1-6 environment" trying to turn  left while driving, while already turning right | While pressing the w button press the d button and then the a button | car turns right, not taking in the left input | car turns right, not taking in the left input | + |
| 20   | "Level 1-6 environment" trying to turn  right while driving, while already turning left | While pressing the w button press the a button and then the d button | car turns left, not taking in the right input | car turns left, not taking in the right input | + | 
| 21   | "Level 2, 4 environment" trying to get the coin counter to increase by more than one when collecting a coin | Various key and key combinations at the moment of collecting the coin | The coin counter should increase by only one | No matter the input, coin counter increases only by one | + | 
| 22   | "Level 1-6 environment" trying to get outside the map bounds | Trying many key combinations while at the corners of the map | The car object should stay in the map bounds and not go out of them | The car object never goes outside the map boundaries | + | 
| 23   | "Level 1-6 environment" gently touching other car objects to see if the health bar goes down | - | The health bar should start going down and turning red indicating amount of lives left | When cars collide the health bar decreases as it should | + | 
| 24   | "Level 1-6 environment" trying to get the health bar to go lower than it should  | - | When the health bar runs out the level should fail | After hitting obstacles a certain amount of times the game prompt's level failed screen | + | 
| 25   | "Level 1-6 environment" trying to get the car object to move after health bar has run out | - | The car shouldn't drive after the health bar has run out | After the health bar runs out, the game goes into level failed screen, the car freezes and only the Retry button works | + | 
| 26   | "Level 2, 4 environment" trying to see if all collectables need to be collected in order to complete a level | - | The user should be able to complete a level disregarding the amount of coins collected | The level is successfully completed after collecting 0 out of 3 collectables | + | 
| 27  | "Level 1-6 environment" trying to see blue areas outside the map bounds | Trying many key combinations while at the corners of the map | The camera should not show blue areas around the map | When map bounds are reached no blue areas are seen | + |
| 28   |  |  |  |  |  | 
| 29   |  |  |  |  |  | 