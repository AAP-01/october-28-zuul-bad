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