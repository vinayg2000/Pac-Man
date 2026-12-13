# Pac-Man 3D (OpenGL / GLUT)

A 3D Pac-Man game implemented in C++ using OpenGL and GLUT (`GL/glut.h`).

## Controls
- **Arrow Keys** (`Up`, `Down`, `Left`, `Right`): Move Pac-Man through the maze (also starts the game from the initial countdown)
- **Any Key**: Decrement the start countdown timer

## Prerequisites
- A C++ compiler (`g++`, `clang++`, or MSVC)
- OpenGL and FreeGLUT / GLUT development libraries

## Build & Run

### Linux (Ubuntu / Debian)
```bash
sudo apt-get install freeglut3-dev
g++ main.cpp -o pacman -lGL -lGLU -lglut -lm
./pacman
```

### Windows (MinGW)
```bash
g++ main.cpp -o pacman.exe -lfreeglut -lopengl32 -lglu32
pacman.exe
```

### macOS
```bash
g++ main.cpp -o pacman -framework OpenGL -framework GLUT -DGL_SILENCE_DEPRECATION
./pacman
```
