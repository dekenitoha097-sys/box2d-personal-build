# Box2D - User Guide

This document explains how to use Box2D in your project.

## File Structure

```
dist/
├── include/          # Header files
│   ├── base.h
│   ├── box2d.h
│   ├── collision.h
│   ├── id.h
│   ├── math_functions.h
│   └── types.h
└── lib/
    └── box2d.dll     # Dynamic library
```

## Integration in a Project

### 1. Include Configuration

Add the header path to your project:

**For GCC/MinGW:**
```bash
-I./box2d/dist/include
```

**For MSVC:**
```
Project Properties > C/C++ > General > Additional Include Directories
./box2d/dist/include
```

### 2. Library Linking

**For GCC/MinGW:**
```bash
-L./box2d/dist/lib -lbox2d
```

**For MSVC:**
```
Project Properties > Linker > General > Additional Library Directories
./box2d/dist/lib

Project Properties > Linker > Input > Additional Dependencies
box2d.lib
```

### 3. Runtime Configuration

Copy `box2d.dll` to your executable's folder or add the `dist/lib` path to the PATH environment variable.

## Code Example

```c
#include <box2d/box2d.h>
#include <stdio.h>

int main() {
    // Create world with gravity (downward)
    b2Vec2 gravity = {0.0f, -9.81f};
    b2WorldId world = b2CreateWorld(&gravity);

    // Create a dynamic body
    b2BodyDef bodyDef = b2DefaultBodyDef();
    bodyDef.position = (b2Vec2){0.0f, 10.0f};
    b2BodyId body = b2CreateBody(bodyDef);

    // Create a box shape
    b2Polygon box = b2MakeBox(1.0f, 1.0f);
    b2ShapeDef shapeDef = b2DefaultShapeDef();
    b2CreatePolygonShape(body, &shapeDef, &box);

    // Simulate for 60 seconds at 60 Hz
    float timeStep = 1.0f / 60.0f;
    int velocityIterations = 6;
    int positionIterations = 2;

    for (int i = 0; i < 3600; i++) {
        b2WorldStep(world, timeStep, velocityIterations, positionIterations);
    }

    // Get final position
    b2Vec2 position = b2BodyGetPosition(body);
    printf("Final position: (%f, %f)\n", position.x, position.y);

    // Cleanup
    b2DestroyBody(body);
    b2DestroyWorld(world);

    return 0;
}
```

## Compilation

**With GCC/MinGW:**
```bash
gcc -o my_program.exe main.c -I include -L lib -lbox2d
```

**Or with explicit dynamic linking (LoadLibrary):**
```bash
gcc -o my_program.exe main.c -I include
```

## Important Notes

- Box2D uses the metric system (meters-kilograms-seconds)
- Do not use excessively large values for objects (avoid pixel-sized dimensions)
- For best results, work with objects between 0.1 and 10 meters
- Default gravity is -9.81 m/s² (downward)

## For More Information

See the official documentation: https://box2d.org/documentation/
