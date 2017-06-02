## How to execute
1.Download all the files
~~~
git clone https://github.com/ekdud014/OSS_pacman.git
~~~
2.Download Library<p>
[SDL](https://www.libsdl.org/) 1.2 (with SDL Mixer) & [OpenGL](https://www.opengl.org/)

3.Put it on your project depending on your environment
#### Windows - [Visual Studio 2017](https://www.visualstudio.com/ko-kr/productinfo/vs2017-system-requirements-vs)
---

#### MAC OS - [Xcode](https://developer.apple.com/xcode/)
---
  - Need to add OpenGL.framework, GLUT.framework, SDL_mixer and SDL in Link Binary With Libraries of Build Phases.
  - Delete the code below in main.cpp(Window.h is not available on mac)
~~~    
#include <Windows.h>

sleep(10);
~~~
  - Delete the code below in sound.h
~~~    
#include <Windows.h>
~~~
  - Modify the code below in sound.h
~~~
#include <SDL_mixer.h> -> #include "SDL_mixer.h"
~~~

## How to play
Use followed keys to move pacman for eating food and running away from the ghost!

* -w : move pacman in current direction

* -s : rotate pacman to back

* -d : rotate pacman to right

* -a : rotate pacman to left

* space : restart the game

* ESC : exit the game

The food is 1 point for each food. You'll win if you eat all the food