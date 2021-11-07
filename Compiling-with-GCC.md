# Version 8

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

# Version 9.0 and higher

Compiling has become more difficult because version 9.0 and higher use Nana, which is a library that first has to be compiled itself and then linked to. In addition to the code in this repository, you need libnana.a (the compiled Nana library) and the nana folder with Nana's include files, and place them in the same folder as the code of this program, like this:

![image](https://user-images.githubusercontent.com/29734312/133895305-65d8abec-09e0-4008-8750-f0b0239e644b.png)

Then the program can be compiled with GCC with this command:

> g++ ExploreFractals.cpp -std=c++17 -s -static -m64 -O2 -ffast-math -fno-finite-math-only -I. -L. -lnana -lgdi32 -lcomdlg32 -D NDEBUG -o ExploreFractals.exe

The Nana files are not part of the source code of this program. To compile my program, you would have to first compile nana to get the file libnana.a. Nana's include files can be directly used after downloading the Nana source code.  I used commit e52779a of Nana, which is this commit: https://github.com/cnjinhao/nana/tree/e52779aee4cd79e1b65cb59398ae28c2a87d72d0

To compile Nana, I used CMake and GCC. Nana has configuration files for CMake. I won't write an entire guide on how to do that right now but I have made a few notes for myself here: https://github.com/DinkydauSet/ExploreFractals/issues/22#issuecomment-827239532 . It's important to use c++17 for both Nana and my program.