* As a player, I want a deal button that when hit I get four unique cards with every click until the deck runs out.

* As a developer I want to display a deck and deal button to the user so that when they hit the deal button four cards are pulled off the deck stack. The cards should be dealt out one to each of the piles. The size of the pile or what is under the dealt card should not matter to this part of the program.
* * Editable fields should only include each of the four stacks, the deck and deal should be restricted. 
* * The data must be stateless so that it can be passed around the MVC correctly

* Testcases:
* * Check that upon initial deal one card is placed on each of the four spaces.
* * Card Count: Verify that the deck has exactly 52 cards, press the deal button 13 times, verify the deck is empty.
* * Card Uniqueness: Verify that once all 52 cards are placed that each card is unique. 
* * Placement: Try multiple games and stack sizes, verify that one card is always placed in each pile when deal is hit. 

 
