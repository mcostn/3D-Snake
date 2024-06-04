# 3D Snake

A simple 3D implementation of the classic Snake game.

## Requirements

- CMake
- A C compiler
- OpenGL-compatible graphics support

## Build

Clone the repository:

```bash
git clone https://github.com/mcostn/3D-Snake.git
cd 3D-Snake
```

Build the project:

```bash
./build.sh
```

Alternatively, build manually:

```bash
mkdir build
cd build
cmake ..
cmake --build .
```

## Run

After building, run the executable:

```bash
./build/bin/3d-snake
```

## Dependencies

- [GLFW](https://www.glfw.org/)
- [GLAD](https://glad.dav1d.de/)
- [cglm](https://github.com/recp/cglm)
- [stb](https://github.com/nothings/stb)

