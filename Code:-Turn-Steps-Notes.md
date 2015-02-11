# Turn Steps  
## Update beginning of turn (updateBOT() in Leader)  
Clear cards.  
Get new cards.  
For each monster, lower health to be no greater than max health.  
For each monster, if health is 0 or less, remove from monster list.  
     If this leaves no monsters, set hasMon=false.  
     Else if there is no active monster (from health less than zero removal), set TradeOk.  
If the player has no monster, end the game.  
Else execute the monster's passive ability.  
## Turn  
if (cardOK) //player able to use cards, turn begins cardOK = true  
    Player may select a card from their hand to make the active card.  
    Player may select active card to use it, setting cardOK = false. (no more card actions may be played)  
While (tradeOK) //turn begins !tradeOK  
    Player may select non-active Monster to become the active monster.  
While (!tradeOK)  
    Player may select own monster to become viewing monster.  
    Player may select the switch button, setting tradeOK = true at the cost of energy.  
While (rollNum < 3) //less than three rolls  
    Player may select die roll button to roll dice.  
    While player has rolled dice, he may select a die to remove from die list(and be rerolled next die roll)  
While (player has six dice)  
    Player may select the roll button to finalize the roll. This will distribute die stats and set die rolls = 4  
At any time  
    Player may select an opponent's monster to be viewed in place of the active monster.  
    Player may activate a monster's attack, ending the turn.  
    Player may activate the rest button, ending the turn.  
## Update end of turn  
Check status lists for statuses that have a saving roll. Check for success, else trigger status.
Clear all dice and temporary die variables.  
For each monster, lower health to be no greater than max health.  
## Activate other player's turn  