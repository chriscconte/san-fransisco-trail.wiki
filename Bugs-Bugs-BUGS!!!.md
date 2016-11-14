## Tests:
  We need to expand on our black box testing. This is expanded upon in our issues tab.


### Class GameController Boundary Conditions:
* The string "name" has a length that is too long to display properly.
  The system should not overflow displaying, instead should have ellipsis
* The player has no money left in their wallet. The game should not continue,
  instead the player should be prompted that the game is over and to submit their score
* The player name has the exact same value as another player. The system should have
  some way to differentiate these two users, so that a player can see all of their personal scores. 
* The player wants to start a phase, or do something contextual to a phase (buy, sell, hunt) while
  not currently in that phase. The system should reject the call, and log it. 

### Class InvestPhase Boundary Conditions:
* The player wants to buy stock but does not have any money. The system should not change
  the player's stock count or deduct money for their wallet, instead give some visual 
  stimulus to the user about how their purchase failed
* The player wants to sell stock but has no stock. The system should alert the player that
  the sale failed, and not modify their wallet. 
* The player wants to buy or sell stock before the round has started. 
* The player wants to buy or sell stock before the round has ended. 


## Misc:
  We need to expand on our black box testing. This is expanded upon in our issues tab.