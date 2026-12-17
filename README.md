# CS-330 Portfolio: Lava Lamp Trophy Display

**Jesse Carles**  
Southern New Hampshire University  
CS-330: Computational Graphics and Visualization

## Project Overview

For my final project, I created a 3D display based on a reference photograph. A glowing lava lamp sits in the middle of a wooden shelf, with two gold trophies on blue pedestals and a small award plaque. I built the objects in C++ with OpenGL, then added textures, material properties, lighting, and camera controls to make the scene feel more complete.

The project includes seven image textures and three point lights. The lighting uses ambient, diffuse, and specular components of the Phong model. The scene also supports both perspective and orthographic views.

## How do I approach designing software?

I start by looking at what the finished project needs to accomplish and breaking it into smaller parts. With this scene, I studied my reference photograph and identified the basic shapes that could represent each object. I used cylinders, spheres, boxes, planes, and torus shapes, along with custom curved geometry for the lamp. I also had to think about where each piece belonged on the X, Y, and Z axes and which textures would give it the right appearance.

This project taught me to plan around reusable components instead of treating every object as a completely separate problem. That is an approach I can carry into future software projects: establish the overall structure first, then refine individual features without losing sight of the finished result.

## How do I approach developing programs?

I worked from the OpenGL framework supplied for the course and built on it through several milestones. I began with the lava lamp, added camera movement, applied textures, incorporated lighting, and finally expanded the scene with trophies and a plaque. I compiled and tested the program throughout the process instead of waiting until everything was finished.

Iteration was especially important. Some textures needed adjustment, and I had to troubleshoot an unwanted diagonal shading effect on the wall and shelf. Breaking the code into smaller functions helped me solve those problems without rewriting the entire scene. For example, `MakeLathe` creates curved shapes from profiles, `DrawTrophy` allows the same trophy geometry to be reused, and `RenderScene` organizes the drawing of the complete display. I learned that testing, debugging, and organizing code are just as important as getting an object onto the screen.

## How can computer science help me reach my goals?

I am working toward my bachelor's degree in computer science with a focus on software engineering. Computational graphics has strengthened my understanding of C++, coordinate systems, transformations, shaders, and debugging. Even if I do not work directly in game development, those skills apply to other kinds of software, including interactive applications, visualizations, and user interfaces.

This course also gave me more confidence in tackling projects that initially seem difficult. I would like to keep learning how to make realistic materials, improve reflections and transparency, and eventually animate parts of a scene. My goal is to keep building software that is both functional and thoughtfully designed.

## Camera Controls

| Input | Function |
| --- | --- |
| `W` / `S` | Move forward / backward |
| `A` / `D` | Move left / right |
| `Q` / `E` | Move up / down |
| Mouse movement | Look around (pitch and yaw) |
| Mouse wheel | Change movement speed |
| `O` | Orthographic view |
| `P` | Perspective view |
| `Tab` | Capture or release the mouse pointer |
| `Esc` | Exit |

## Portfolio Artifacts

- [3D Scene ZIP (Visual Studio project, source, textures, shaders, and EXE)](CS330_7-1_FinalProject_JesseCarles_Portfolio.zip)
- [Final Design Decisions document](CS330_7-1_Design_Decisions_JesseCarles_Final.docx)

The ZIP preserves the Visual Studio project and includes the compiled executable used to demonstrate the finished scene.
