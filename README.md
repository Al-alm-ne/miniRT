# miniRT

`miniRT` is a small ray-tracing renderer written in C. It reads a scene description, casts rays from a movable camera, and displays spheres, planes, and cylinders in a MiniLibX window.

The renderer calculates object intersections, surface normals, ambient and point-light shading, and hard shadows. It also uses multiple samples per pixel to smooth the rendered image.

## Features

- Renders spheres, planes, and finite cylinders.
- Parses scene files with ambient lighting, a camera, a point light, and object definitions.
- Computes ray-object intersections, surface shading, and shadows.
- Lets you select and move or rotate the camera, light, and objects interactively.
- Includes example scenes in the [`scenes/`](./scenes) directory.

## Requirements

- Linux with a working X11 display.
- A C compiler (`cc`) and GNU Make.
- X11 development libraries required by MiniLibX (`X11`, `Xext`, and `zlib`).
- `curl` and `tar` for the first build if the Linux MiniLibX directory is not already present. The Makefile downloads and extracts MiniLibX automatically.

The project includes its own `libft` implementation.

## Build and Run

Build the program from the repository root:

```sh
make
```

Render one of the included scenes:

```sh
./miniRT scenes/basic_shapes.rt
```

The program accepts exactly one scene file, and the file name must end in `.rt`.

Useful Makefile targets:

```sh
make        # Build miniRT
make clean  # Remove object files
make fclean # Remove object files and generated binaries/libraries
make re     # Clean and rebuild
```

## Scene File Format

Scene files are plain text. Each non-empty line describes ambient lighting, the camera, a light, or a geometric object. Vector and color components are comma-separated.

| Identifier | Format | Description |
|---|---|---|
| `A` | `A <ambient-ratio> <R,G,B>` | Ambient light intensity (0 to 1) and color. |
| `C` | `C <x,y,z> <orientation-x,y,z> <field-of-view>` | Camera position, orientation vector, and field of view in degrees. |
| `L` | `L <x,y,z> <brightness> <R,G,B>` | Point-light position, brightness (0 to 1), and color. |
| `sp` | `sp <x,y,z> <diameter> <R,G,B>` | Sphere center, diameter, and color. |
| `pl` | `pl <x,y,z> <normal-x,y,z> <R,G,B>` | A point on a plane, its normal vector, and color. |
| `cy` | `cy <x,y,z> <axis-x,y,z> <diameter> <height> <R,G,B>` | Cylinder center, axis vector, diameter, height, and color. |

For example, a scene can define its required lighting and camera, then add objects:

```text
A 0.2 255,255,255
C 0,5,-20 0,0,1 70
L -40,50,0 0.6 255,255,255
sp 0,0,0 5 255,0,0
pl 0,-3,0 0,1,0 0,0,225
cy 10,0,20 0,1,0 5 7 10,180,255
```

See the files in [`scenes/`](./scenes) for more complete examples.

## Interactive Controls

- **Left-click an object** to select it. Clicking empty space selects the camera.
- **Tab** switches the active selection between the camera and the light.
- **Arrow keys** move the camera.
- **W / S**, **A / D**, and **Q / E** move the selected light or object along the coordinate axes.
- **R / T**, **F / G**, and **V / B** rotate the camera or selected object around the X, Y, and Z axes.
- **Esc** closes the renderer.

## Project Structure

```text
include/    Project and library headers, plus libft
scenes/     Sample .rt scene files
src/
  canvas/   Pixel rendering and image sampling
  init/     Scene initialization, validation, and parsing
  math/     Vectors, rays, normals, and object intersections
  mlx/      MiniLibX setup, colors, and input hooks
  utils/    Parsing and memory utilities
```