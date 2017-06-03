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
  1) How to set in Windows (C:)  
   - Save the **Glut32.dll** file to the 
~~~
C:\Windows\System32 
~~~
   - If you have the C:\Windows\SysWOW64 file, save the **Glut32.dll** file to the 
~~~
C:\Windows\SysWOW64
~~~
  - Save the **Glut.h** file to the 
~~~
C:\Program Files\Microsoft Visual Studio\2017\VC\include
~~~
  - Save the **Glut32.lib** file to the 
~~~
C:\Program Files\Microsoft Visual Studio\2017\VC\lib
~~~
  - Save the **SDL_mixer.dll** and **SDL.dll** files to the 
~~~
C:\Windows\System32
~~~
  - If you have the C:\Windows\SysWOW64 file, save the **SDL_mixer.dll** file and the **SDL.dll** file to the 
~~~
C:\Windows\SysWOW64
~~~
 2) How to set in Visual Studio
  - Add **C:\SDL\include** to the
~~~ 
Project -> Properties -> VC++ Directory -> Include Directory
~~~
  - Add **C:\SDL\lib** to the
~~~ 
Project -> Properties -> VC++ Directory -> Library Directory
~~~
  - Add **SDL.lib**, **SDL_mixer.lib**, and **SDLmain.lib** to the
~~~ 
Project -> Properties -> Linker -> Input -> Additional Dependencies
~~~
#### MAC OS - [Xcode](https://developer.apple.com/xcode/)
---
  - Need to add OpenGL.framework, GLUT.framework, SDL_mixer and SDL in Link Binary With Libraries of Build Phases.(You should download SDL_mixer & SDL. Others are supported.)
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