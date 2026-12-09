# 3D Solar System Simulation using OpenGL

A real-time 3D solar system simulation developed using C++ and OpenGL. The project visualizes planetary motion around the Sun, orbital paths, Saturn's rings, and a starfield background, with interactive camera controls.

## Features

- Real-time 3D solar system visualization.
- Animated planetary orbits around the Sun.
- Different planetary sizes and colors.
- Visible orbital paths.
- Saturn's ring system.
- Starfield background.
- Interactive camera rotation and navigation.
- Zoom in and zoom out controls.
- Shader-based graphics rendering.

## Technologies Used

- C++
- OpenGL
- GLSL
- GLEW
- FreeGLUT
- Visual Studio

## Application Preview

### Solar System Overview

A perspective view of the solar system showing the planets, orbital paths, Saturn's rings, and the surrounding starfield.

![Solar System Overview](./solar-system-overview.png)

### Top View

An overhead view of the solar system demonstrating the orbital layout and interactive camera navigation.

![Solar System Top View](./solar-system-top-view.png)

## Keyboard Controls

| Key | Action |
|---|---|
| W | Increase camera elevation |
| S | Decrease camera elevation |
| A | Rotate camera left |
| D | Rotate camera right |
| + | Zoom in |
| - | Zoom out |
| Esc | Exit the application |

## Main Project Files

| File | Description |
|---|---|
| `Source.cpp` | Main simulation and rendering logic |
| `Sphere.cpp` | Sphere geometry implementation |
| `Sphere.h` | Sphere class declarations |
| `InitShader.cpp` | Shader initialization |
| `vshader.glsl` | Vertex shader |
| `fshader.glsl` | Fragment shader |
| `Lab4.sln` | Visual Studio solution |
| `Lab4.vcxproj` | Visual Studio project configuration |
| `lib/` | Library dependencies |
| `solar-system-overview.png` | Perspective view screenshot |
| `solar-system-top-view.png` | Top view screenshot |

## Getting Started

### Requirements

- Windows
- Visual Studio with the C++ development workload
- OpenGL
- GLEW
- FreeGLUT

### Installation and Execution

1. Clone the repository:

```bash
git clone https://github.com/Belalzz20/solar-system-opengl.git
```

2. Open `Lab4.sln` in Visual Studio.
3. Configure the required OpenGL library and include paths if necessary.
4. Build the solution.
5. Run the application using `Ctrl + F5`.

## Learning Objectives

This project was developed to practice fundamental computer graphics concepts, including:

- 3D graphics rendering.
- Geometric transformations.
- Orbital animation.
- Camera manipulation.
- Vertex and fragment shaders.
- Interactive graphics programming using OpenGL.

## Limitations

The simulation is designed as an educational computer graphics project rather than a scientifically accurate astronomical model. Planetary sizes, orbital distances, and movement are simplified for visualization purposes.
