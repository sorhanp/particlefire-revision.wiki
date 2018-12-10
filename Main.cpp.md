[tictactoe]:https://en.wikipedia.org/wiki/Tic-tac-toe
[swarm]:https://github.com/sorhanp/particlefire-revision/wiki/Swarm.h-and-.cpp
[screen]:https://github.com/sorhanp/particlefire-revision/wiki/Screen.h-and-.cpp
[particle]:https://github.com/sorhanp/particlefire-revision/wiki/Particle.h-and-.cpp

Here is the main program that has the game loop of the program.
```cpp
//Include C++ system libraries
#include <ctime>

//Include local headers
#include "Swarm.h"

int main(int argc, char *args[]) {

	//Provide seed to the rand-function later used in the particle class
	srand((unsigned int)time(NULL));

	//Create object from Swarm-class with default constructor
	particlefire::Swarm swarm;

	//Use the object to call the init from inherited Screen-class to initialize SDL-window. If it fails returns 1 from main function.
	if (swarm.Init() == false) {
		return 1;
	}

	//A boolean variable to test the game loop (while) below.
	bool quit = false;

	//"Game loop" for program so that the window stays open and called methods are executed until certain event,
	//in case this program is closed by user via either esc-key or closing of the window. 
	//Game loop runs as long as quit is false.
	while (!quit) {

		//This function is used to get the number of milliseconds since the SDL library initialization.
		Uint32 elapsed(SDL_GetTicks());

		//Set color values of the particles
		swarm.SetParticleColorValue(elapsed);

		//Update position of particles
		swarm.Update(elapsed);

		//Apply blur effect to particles
		swarm.ApplyBoxBlur();

		//Update the screen to show particles
		swarm.UpdateScreen();

		//Check for events if user wants to quit
		if (swarm.ProcessEvents() == false) {
			quit = true;
		}

		//Set limit for how many times in a second this "game loop" can execute
		swarm.LimitFPS(elapsed);
	}

	return 0;
}
```
Purpose of the game loop is to keep the program running as long as it is necessary. Every game you play has a game loop, be it a simple [tic-tac-toe][tictactoe] played on a paper on pencil or multi million video game product that is sold to consumers and require some kind of device to be played on. For example tic-tac-toe game loop goes on as long as there are empty squares where player can insert their symbol (doesn’t matter if the game is a win or a draw because the game still ends), or if either of players win the game during their turn. Game loop can be also over, if one of the players decides to give up and not play the game anymore, and this is something that this particular game loop is all about. This Particle Fire Simulation program does not have winning / draw game over state like tic-tac-toe, so the point of game loop is to keep program running as long as end user decides to close it by selecting the close button on the window or pushing ESC-key on their keyboard. As can be seen, this game loop is implemented as a while loop, which runs as long as variable “quit” is false.

Before the game loop begins the object swarm is declared from [Swarm class][swam]. Since class Swarm is derived from base [Screen class][screen] it can access all the public and protected data members and methods of Screen. Swarm also has one private data member; an object derived from [Particle class][particle]. Swarm is a class that brings together graphical window initialization and pixel access of Screen class, and the position and speed alternation setting and alternation of Particle class. It could be said that Screen is an empty canvas, while Particle is an painter that decided where it wants to position the brush and where to move it while Swarm makes sure that the everything happens according the vision of the painter.

When swarm-object is declared two constructors are also executed. First the base class constructor Screen::Screen() is called.