## 1. View Penalties
### 1.1 Brief Description
This Use-case allows the users to view their played games. They will see a list, with game they played and all information for the game. The list is queried from the database.

## 2. Flow of Events

### 2.1 Basic Flow

UML Diagram:

![UML][]

[Narrative](https://github.com/Marv1104/Tenniskoenig/blob/master/src/feature/calculateHighscore.feature):
```gherkin 
Feature: calculateHighscore

  As a logged-in User
  I Want to view the highscore list

  Scenario: view the highscore list
    Given I am logged in
    And I am on the hompepage
    When I click on element having id "highscoreList"
    Then I am on the higscore page
    And element having id "highscoreListTable" should be present
```

### 2.2 Mock-Up

![MUP][]
 
## 3. Special Requirements
n/a

## 4. Preconditions
User has to be logged in, in order to view their played games.
The user played games before.
 
## 5. Postconditions
n/a

## 6. Extension Points

You can find our SRS here: [Wiki-Home](https://github.com/Marv1104/Tenniskoenig/wiki)

[UML]: https://github.com/Marv1104/Tenniskoenig/blob/master/documentation/ActivityDiagram_CreateHighscore.png "UML Diagram"
[MUP]: https://github.com/Marv1104/Tenniskoenig/blob/master/documentation/use%20case%20mockups/viewHighscores/Highscore.png "Mockup"