# COMP 3607 Group Project 

## Group Members
- Henry Sylvester 
- Keddisa Mctyne
- Phineas Munroe 

For this project, we were given the task of creating a Jeopardy-style application using the design patterns taught in class while maintaining SOLID design principles. The game was built using the provided files, and we then discussed how we would implement the functionality through the command-line interface (CLI).

# Design
While doing this project there was some Design Patterns that was used, such as Observer, Strategy, Command,State,  and Factory Method, the group also try to maintain SOLID princeples while coding which will later be discuss. 

## Observer Pattern
Observer Pattern was chosen with Logger observing game, the justification and reason for this was because of logger having to log each move done in the game, it observes game in this way it allows the the logger to follow Single Responsibility by only logging the events of the game.  

## Strategy Pattern 
the reason this design process was chosen for `Report Generator` is because it allows us to select which format we would like the game report to be, whether it is a DOC's, TXT or PDF format, while following Open/Close Principle. maintiain that the base `ReportStragy` is used and modify giving the game a dynamic behavoir, allowing it to change as needed. 

## State Pattern 
this is pattern was choosen and used through the `GameState` class as it uses this class to change the different state of the game such as ` when a user answers questions, by creating and maintaining Linkov Princple. 

## Factory Method Pattern 
this was used for `GameLoader` by doing this we are able to use this creation design pattern to ensure that we dont suffer the code from if statement code smell violating Single Responsibility having a class have multiple methods for handle different classes such as XMLfile through `XMLGameLoader, CSVfiles through `CSVGameLoader`, the factory method makes sure that that doesnt happen.