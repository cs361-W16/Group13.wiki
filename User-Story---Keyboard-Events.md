For reference: https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent

* As a player I want to be able to hit keys to interact with each column of the game

* Dev: As a developer want to program the keys 1-4 to interact with the piles so I can pipe the commands to the model

1. Keys 1, 2, 3, 4 should correspond to each column of the game field respectively
2. Selecting a card should highlight or give some indication of selection
3. Hitting the same key again should unselect the selected card/column
4. Selecting a card and then an empty column should move the card to the empty slot
5. Selecting a card and then another should compare the two and determine if a card should be removed

Workflow:
* Hit a key (1-4)
* Hit another key
* The correct logic should occur between the two column/cards selected

Testcases:
* Compare two columns/cards that will not remove a card when matched - verify nothing occurs 
* Compare two cards that do match, verify both piles are unselected and the correct card is removed
* Verify that moving a card to an empty pile works and that the pile is un-highlighted 


