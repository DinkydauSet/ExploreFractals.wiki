The program can be compiled with GCC 10.3.0 and MinGW-w64 with the following command.

> g++ ExploreFractals.cpp -std=c++17 -s -static -m64 -O2 -ffast-math -lgdi32 -lcomdlg32 -D NDEBUG -o ExploreFractals.exe

Reasons for the parameters:
|   parameter   | reason |
| -- | -- |
| -std=c++17 | c++ standard version 17, needed because I use a constexpr lambda |
| -s | removes unnecessary things from the executable such as function names. It reduces file size by a lot. |
| -static | includes every function in the executable so that it doesn't need DLLs |
| -m64 | make it a 64-bit executable |
| -O2 | optimize for speed (O2 gives a better result than O3 with my program) |
| -ffast-math | make calculations faster at the cost of compliance with some floating point standards. Those standards don't matter for fractals because the exact bits are not important. |
| -lgdi and -lcomdlg32 | libraries that should be linked to for the windows api functions used |
| -D NDEBUG | compile as if `#define NDEBUG` is inserted as the first line. This disables debug mode. Debug mode performs many checks and gives more text output which reduces the speed of the program. |

### how to execute the command

A portable and already compiled version of GCC and MinGW-w64 can be downloaded here: http://winlibs.com/

Unpack the archive somewhere. There's a folder with g++.exe. That's the c++ compiler. To use it if you have the folder open in windows explorer, press alt+d to highlight the address bar, type `powershell` and press enter. A powershell window will open where you can enter the command.

Even better is to add the folder containing g++ to the PATH environment variable so you can call g++ from everywhere. How to change environment variables: https://superuser.com/questions/949560/how-do-i-set-system-environment-variables-in-windows-10

### make the program faster

Tip: add the parameter `-march=native` for some extra speed if you don't need the program to work on older CPUs than the one you're currently using. With this parameter, GCC will freely use every instruction that your CPU has without any regard for compatibility with other CPUs. This is great for personal use.