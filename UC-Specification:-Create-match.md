## 1. Enter Match
### 1.1 Brief Description
This Use-case allows users to create a new match. A match is played by minimum two players, and there have to be a final score or the match time. Only one player should insert the match, for the other players it will show up automatically.

## 2. Flow of Events

### 2.1 Basic Flow

UML Diagram:

![UML][]

### 2.2 Mock-Up

Match child vs. child

![MUP][]

Match child vs. adult

![MUPADULT][]

Match team vs. team

![MUPTEAM][]

## 3. Special Requirements
## 4. Preconditions
The main preconditions for this use case are:
   * The user is logged in
   * The user has an account on the Tenniskönig webpage and has the right to create a match
 
## 5. Postconditions
If a match has been added it must be added with the server.
## 6. Extension Points

You can find our SRS here: [Wiki-Home](https://github.com/Marv1104/Tenniskoenig/wiki)

[UML]: https://github.com/Marv1104/Tenniskoenig/blob/master/documentation/ActivityDiagram_CreateMatch.png "UML Diagram"
[MUP]: https://github.com/Marv1104/Tenniskoenig/blob/master/documentation/use%20case%20mockups/enter%20match/EnterMatch.png "Mockup"
[MUPADULT]: https://github.com/Marv1104/Tenniskoenig/blob/master/documentation/use%20case%20mockups/enter%20match/EnterMatchAdult.png "MUP"
[MUPTEAM]: https://github.com/Marv1104/Tenniskoenig/blob/master/documentation/use%20case%20mockups/enter%20match/EnterMatchDouble.png "MUP"