The program starts with the creation of the Java Applet "JessMonster.java".     
JessMonster.java creates an instance of the Images class.   
The Images class holds the locations of images, and allows other classes to reference it by a name.    
This means that changing a picture's address only requires changing one place in the code.    
Jessmonster.java creates an instance of the Match class.  
The Match class creates the TextBox.   
The TextBox creates an ArrayList of TextUnits.
TextUnits hold a String and a Player.    
The TextBox displays the most recent TextUnits' Strings.     
These strings typically describe actions that have taken place in the match.         
The Match class creates two Leaders.    
The Leaders create an ArrayList of LeaderCards.  
The LeaderCard class is an abstract class for various LeaderCards to extend.    
LeaderCards represent actions that a Leader may take in a turn.    
LeaderCards are randomly drawn from a list of cards.   
A Leader may only play one card per turn.     
The Leaders create an ArrayList of Monsters.    
The Monster class's purpose is to represent a participant in the fight.    
The Monster class is an abstract class for monsters to extend.    
The Monster class creates an ArrayList of Attacks.   
The Attack Class represents actions that a monster may take.   
These actions typically mark the end of the turn.     
The Monster class creates an ArrayList of Statuses.  
The Status class is an abstract class.     
Status classes extend the Status class and represent ongoing effects that are attached to a monster.   
A Monster may be a Character.    
The Character class is an abstract class that extends the Monster Class.    
Characters have a dice rolling mechanic.     
Character attacks can be used without cost if the character has the correct dice.   
The Match runs the game loop.