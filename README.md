# CS 330 Computational Graphics and Visualization Portfolio

Jonathan Clayton, Southern New Hampshire University

This repository has my CS 330 final project, a 3D scene of a white nightstand with an adjustable desk lamp, a stack of books, and a plant in a green vase, built in C++ with OpenGL.

## Files

| File | What it is |
|---|---|
| `Clayton_CS330_FinalProject.zip` | The Visual Studio project, source code, textures, and the EXE (in the Debug folder) |
| `Clayton_CS330_DesignDecisions.docx` | My design decisions document for the project |

## Controls

| Input | Action |
|---|---|
| W / S | Move forward and back |
| A / D | Move left and right |
| Q / E | Move down and up |
| Mouse | Look around |
| Scroll wheel | Change movement speed |
| P / O | Perspective or orthographic view |
| Esc | Close the window |

## Reflection

### How do I approach designing software?

This project taught me to break a real object down into simple pieces before I write any code. In Milestone One I picked a photo and listed which basic shapes each object would need, and that plan carried me through the whole course. I also learned the hard way that the design has to match what the client actually gave you. My first lamp was a plain table lamp, and after feedback I rebuilt it as the adjustable lamp from the photo, with the arm angles worked out so each joint lined up. My process was to plan the shapes, build one object at a time, check it against the photo, and only then add textures and lighting. I can use that same approach on any bigger project by splitting it into small parts and checking each one before moving on.

### How do I approach developing programs?

The biggest strategy I picked up was splitting the scene into small functions, so each object has its own render function and repeated parts like the lamp joints and the plant leaves come from one helper that gets called several times. I also started writing comments that explain why a number is what it is, like how each joint position comes from the arm length and angle. Iteration was a big part of it. Every milestone built on the last one, and I ran the scene after every change because things broke in ways I didn't expect, like the top of the wall going almost black once lighting was added or a mirrored texture looking like inkblots. Over the milestones my code went from one long draw function to organized pieces, and I learned to check that the EXE was actually in my ZIP before turning it in.

### How can computer science help me in reaching my goals?

For school, this course gave me a lot more practice with math in code, like positions, rotations, and coordinates, which will help in the rest of my bachelor's degree. Professionally, I work on a robot production line and I'm finishing my degree so I can move into a software role. Robotics depends on knowing exactly where every part is and how it's rotated, which is the same kind of thinking this class made me do. Even if I don't end up doing graphics full time, I can see myself using these skills to build my own tools and visualize data instead of paying someone else to do it.
