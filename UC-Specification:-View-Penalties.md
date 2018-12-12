## 1. Create Highscore
### 1.1 Brief Description
This Use-case allows users to get a high-score-list. The list is built with the data from the played matches.

## 2. Flow of Events

### 2.1 Basic Flow

UML Diagram:

![UML][]

[Narrative](https://github.com/Marv1104/Tenniskoenig/blob/master/src/test/resources/viewPenalties.feature):
```gherkin 
Feature: viewPenalties

  As a logged-in User
  I Want to view my penalties

  Scenario: view the penalties list
    Given I am on the hompepage
    When I click on element having id "penalties"
    Then I am on the penaltie page
    And element having id "penaltyListTable" should be present
```

### 2.2 Mock-Up

![MUP][]
 
## 3. Special Requirements
n/a

## 4. Preconditions
None, every visitor can view the Highscore. 
And if there is no mathch in the DB, the table will be empty
 
## 5. Postconditions
n/a

## 6. Extension Points

You can find our SRS here: [Wiki-Home](https://github.com/Marv1104/Tenniskoenig/wiki)

[UML]: https://github.com/Marv1104/Tenniskoenig/blob/master/documentation/use-case_mockup/viewPenalty/UCPenalty.png "UML Diagram"
[MUP]:  "Mockup"