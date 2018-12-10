[tictactoe]:https://en.wikipedia.org/wiki/Tic-tac-toe
[srand]:http://www.cplusplus.com/reference/cstdlib/srand/
[rand]:http://www.cplusplus.com/reference/cstdlib/rand/
[time]:http://www.cplusplus.com/reference/ctime/time/
[swarm]:https://github.com/sorhanp/particlefire-revision/wiki/Swarm.h-and-.cpp
[screen]:https://github.com/sorhanp/particlefire-revision/wiki/Screen.h-and-.cpp
[particle]:https://github.com/sorhanp/particlefire-revision/wiki/Particle.h-and-.cpp
[screen_constructor]:https://github.com/sorhanp/particlefire-revision/wiki/Screen.h-and-.cpp#constructor
[screen_readconfig]:https://github.com/sorhanp/particlefire-revision/wiki/Screen.h-and-.cpp#readconfig
[swarm_constructor]:https://github.com/sorhanp/particlefire-revision/wiki/Swarm.h-and-.cpp#constructor
[swarm_readsettings]:https://github.com/sorhanp/particlefire-revision/wiki/Swarm.h-and-.cpp#readsettings
[particle_constructor]:https://github.com/sorhanp/particlefire-revision/wiki/Particle.h-and-.cpp#constructor
[particle_init]:https://github.com/sorhanp/particlefire-revision/wiki/Particle.h-and-.cpp#init
[particle_position_movement]:https://github.com/sorhanp/particlefire-revision/wiki/Position-and-movement

### Overview and game loop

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
Purpose of the game loop is to keep the program running as long as it is necessary. Every game you play has a game loop, be it a simple [tic-tac-toe][tictactoe] played on a paper on pencil or multi million video game product that is sold to consumers and require some kind of device to be played on. For example tic-tac-toe game loop goes on as long as there are empty squares where player can insert their symbol (doesn’t matter if the game is a win or a draw because the game still ends), or if either of players win the game during their turn. Game loop can be also over, if one of the players decides to give up and not play the game anymore, and this is something that this particular game loop is all about. This Particle Fire Simulation program does not have winning / draw game over state like tic-tac-toe, so the point of game loop is to keep program running as long as end user decides to close it by selecting the close button on the window or pushing ESC-key on their keyboard. As can be seen, this game loop is implemented as a while loop, which runs as long as variable “quit” is false. Finally on this section I will address the [srand-function][srand] call. C++ doesn’t have “true” random number generator, which means when using [rand-function][rand], one only gets pseudo-random number generated. Meaning that even that number are in random order they are **always** the same number in the same “random” order. In this program it would mean that every time user starts up the program particles would be in the same place and traverse the same axis without fail. To change this to more random srand-function can be used to provide a *seed* that changes the random numbers. However if the value would be something like “15742” the rand-function would work the same as before except the string of numbers would be different, meaning that something different is needed to input to function every time the program is run. Usual way to make numbers **random enough** is to provide the result of [time-function][time] to srand. Time provides number in seconds since 00:00 hours, Jan 1, 1970 so every time the program is run, new different seed is provided.

### Swarm-object

Before the game loop begins the object swarm is declared from [Swarm class][swarm]. Since class Swarm is derived from base [Screen class][screen] it can access all the public and protected data members and methods of Screen. Swarm also has one private data member; an object derived from [Particle class][particle]. Swarm is a class that brings together graphical window initialization and pixel access of Screen class, and the position and speed alternation setting and alternation of Particle class. It could be said that Screen is an empty canvas, while Particle is an painter that decided where it wants to position the brush and where to move it while Swarm makes sure that the everything happens according the vision of the painter.

When swarm-object is declared two constructors are also executed. First the base class [constructor Screen::Screen()][screen_constructor] is called. This constructor is used to initialize Screen-classes data members m_window, m_renderer, m_texture, and m_buffer to NULL value and also calling [ReadConfig()][screen_readconfig] data method for setting screen resolution and framerate from a configuration file. Finally, after loading the screen resolution settings from a file, or if file is missing, using default values, constructor also sets m_buffer to point at to an array saved to heap memory with new-syntax. Arrays size is value in variable screen_width times value in variable screen_height so one element for each pixel on the screen. Second constructor is the [constructor Swarm::Swarm()][swarm_constructor] which is also used to call [ReadSettings()][swarm_readsettings] data method for reading a another configuration file where user can set number of particles on the screen and how fast the color of particles change. Swarm constructor is also used to initialize two data members,  m_particles-pointer and m_lastTime-variable, of Swarm class. Pointer is is initialized with an array of Particle-objects saved to heap memory with new-syntax. Size of an array is nparticles_ -variable that is either loaded from file or default value stored in the code. m_lastTime is initialized to value zero. New-keyword is needed here on both constructor to because both pointers are needed throughout the program so that they need larger scope than local, without needing to use global variables. It should be also noted when array of Particle-objects is created each object calls [constructor Particle::Particle()][particle_constructor], which in turn calls Particle-class’s data method [Init()][particle_init]. This method is used to determine each particle created it’s position, direction and travelling speed. Each particle has it own since speed and direction are randomly using following algorithms:
```cpp
m_direction = (2 * M_PI * rand()) / RAND_MAX;//Direction in radians where 2 * PI is 360 degrees
m_speed = (0.0004 * rand()) / RAND_MAX;
```

To understand the mathematics behind this check out [Position and movement][particle_position_movement] on concepts explanation pages. After constructors have been called the program moves to call init of Screen class using swarm object.

### Setting particles and elapsed-variable
When the game loop begins 