# App06: Rock-Paper-Scissors Game     
## Description
[RPS Game Pre-Lesson Video: Explaining the Game Logic (Console Version)](https://www.youtube.com/watch?v=PK9niCjEwIc&ab_channel=DerekPeacock)    
[Help on a Windows Forms version of the RPS Game](https://github.com/BNU-CO453/ConsoleApps15/wiki/WinForms-R-P-S-Game)      
[Haroon's RPS Game in Windows Forms](https://youtu.be/r95zK4-208Y)
  
If you are unable for any reason to be able to compile and run MonoGame projects, this is an alternative application.    
This application can be:-
1. Console Application (C#/Java)
2. Windows Forms Desktop Application.
3. ASP.NET Web Forms Applications.
4. ASP.NET Web Application (MVC, Razor or Blazor)
5. Xamarin Forms Application.     
6. Java Desktop Application     
 
Rock paper scissors is a hand game usually played between two people, in which each player simultaneously forms one of three shapes with an outstretched hand. These shapes are "rock", "paper", and "scissors".

![RSP Image](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/App06/RPS_GUI.jpg)
[C# Graphical User Interface Tutorial](http://csharp.net-informations.com/gui/gui_tutorial.htm)
## Basic Features
The application should:
1. Display a suitable application heading
2. Allow the player to enter their name and how many rounds make up one game
3. Let the player select between Rock, Paper and Scissors
4. Randomly selects between Rock, Paper and Scissors
5. Update the game score at the end of each round.
## Advanced Features
6. Display who the winner is at the end of a game.
7. Ask the player at the end of a game if they want to play again.
8. Restart the game if required.
## Outstanding Features
9. High Score Table
10. Two Human Player Version 
## Game Use Case Diagram (20 Marks)
![Use Cases](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App06/Use%20cases.PNG)
## Use Case Descriptions (20 Marks)
The User starts the game and sets the last round. They select their choice between Rock, Paper or Scissors. The Computer then makes a choice using a random generator. The round is then scored depending on the choices each player of the game made. After all rounds have been played, the final scores are displayed to the user and the game finishes.
## Game Class Diagram (20 marks)
![Class Diagram](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App06/classDiagram.png)
## Game Testing
### Unit Tests
![Unit Tests](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App06/unitTests.png)
### Screenshots (20 Marks)
#### Winning the Game
![Winning the Game](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App06/screenshot2.png)
![Winning the Game](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App06/screenshot2.2.png)
#### Draw
![Drawing the Game](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App06/screenshot1.png)
![Drawing the Game](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App06/screenshot1.2.png)
#### Losing the Game
![Losing the Game](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App06/screenshot3.png)
![Losing the Game](https://github.com/sambaker149/ConsoleApps15/blob/master/ConsoleAppProject/App06/screenshot3.2.png)
### Game Walkthrough (20 Marks awarded in Testing)
*A live demonstration or video of winning the game*
*An live demonstration or video example of losing the game*
## Evaluation (20 Marks)
1. Addition of a graphic user interface
2. Add a feature for a random number of rounds
3. Allow two human players to play against each other
4. Create the ability to view score history
5. Score leaderboard