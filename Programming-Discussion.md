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
The Match class creates the Player.    
The Match class creates the computer.    
The Match runs the game loop.