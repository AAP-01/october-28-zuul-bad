Project: zuul-bad
Authors: Michael Kölling and David J. Barnes

This project is part of the material for the book

   Objects First with Java - A Practical Introduction using BlueJ
   Seventh edition
   David J. Barnes and Michael Kölling

This project is a simple framework for an adventure game. In this version,
it has a few rooms and the ability for a player to walk between these rooms.
That's all.

To start this application, create an instance of class "Game" and call its
"play" method.

This version of the game contains some very bad class design. It should NOT
be used as a basis for extending the project without fixing these design
problems. It serves as an example to discuss good and bad design (chapter 8
of the book).

Chapter 8 of the book contains a detailed description of the problems in this
project, and how to fix them.

The project 'zuul-better' contains a version of this project with better
designed class structure. It includes the fixes discussed in the book.

Lab I:
1. It's a text-based game where you input valid words to perform an action. It only accepts 
"go (cardinal direction)" commands. Inputting that command moves the character to a room. 
There are 4 rooms; the lecture theater the computing lab, the computing admin office, and 
the campus hub.

2.
Game: It sets the game's foundation and uses other class' code
Command: It sets the command system
Room: It sets the rooms and directions
CommandWords: It verifies the user's input validity
Parser: It sets up the user input system

3. x
4. x

5.
    private void printLocationInfo()
    {
        System.out.println("You are " + currentRoom.getDescription());
        System.out.print("Exits: ");
        if(currentRoom.northExit != null) {
            System.out.print("north ");
        }
        if(currentRoom.eastExit != null) {
            System.out.print("east ");
        }
        if(currentRoom.southExit != null) {
            System.out.print("south ");
        }
        if(currentRoom.westExit != null) {
            System.out.print("west ");
        }
        System.out.println();
    }
    
I just copied this code from printWelcome() to this method and deleted the one in the former. 
In goRoom(), I deleted the duplicate code and replaced it with a call for this method.

6.
    public Room getExit(String direction)
    {
        if(direction.equals("north"))
        {
            return northExit;
        }
        if(direction.equals("east"))
        {
            return northExit;
        }
        if(direction.equals("south"))
        {
            return northExit;
        }
        if(direction.equals("west"))
        {
            return northExit;
        }
        return null;
    }
    
This is the new method added in Room. This just checks what way the user is taking.

    private void goRoom(Command command) 
    {
        if(!command.hasSecondWord()) {
            // if there is no second word, we don't know where to go...
            System.out.println("Go where?");
            return;
        }

        String direction = command.getSecondWord();

        // Try to leave current room.
        Room nextRoom = currentRoom.getExit(direction);
        
        if (nextRoom == null) {
            System.out.println("There is no door!");
        }
        else {
            currentRoom = nextRoom;
            printLocationInfo(command);
        }
    }
    
I've replaced all the if statements with Room nextRoom = currentRoom.getExit(direction);. 
However, I don't know if works due to an error in play() I can't seem to fix.