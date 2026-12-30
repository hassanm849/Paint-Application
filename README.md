# Paint Application

### Object-Oriented Drawing Application Using C++ and OpenCV

![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![OOP](https://img.shields.io/badge/Paradigm-Object_Oriented-blue)

## Overview

Paint Application is an interactive desktop drawing
program developed using C++ and OpenCV.

The application allows users to draw geometric shapes
and freehand illustrations on a digital canvas,
customize drawing properties, and export their artwork.

The project emphasizes object-oriented software design
by representing different drawing tools through
individual classes and a common shape abstraction.

## Features

- Interactive mouse-based drawing.
- Straight line drawing.
- Freehand drawing.
- Rectangles.
- Circles.
- Arrow lines.
- Adjustable RGB colors.
- Adjustable drawing thickness.
- Real-time shape previews.
- Canvas clearing.
- PNG image export.
- Keyboard-based tool selection.

## Object-Oriented Architecture

```mermaid
classDiagram
    shape <|-- ln
    shape <|-- freeln
    shape <|-- rec
    shape <|-- crc
    shape <|-- arrowln
    paint --> shape : manages shapes

    class shape {
        Shape properties
        Drawing behavior
    }

    class paint {
        Canvas
        Mouse event handling
        Drawing tools
        Image export
    }
```

The diagram illustrates the conceptual relationship
between the drawing application and its shape classes.

## OOP Concepts

| Concept | Application |
| --- | --- |
| Encapsulation | Shape properties and drawing behavior |
| Inheritance | Specialized drawing classes |
| Polymorphism | Common drawing interface for multiple shapes |
| Abstraction | Generalized representation of drawing objects |
| Composition | Canvas and drawing object management |

This structure supports the addition of new drawing
tools without redesigning the entire application.

## Controls

### Drawing Tools

| Key | Action |
| --- | --- |
| 1 | Straight line |
| 2 | Freehand drawing |
| 3 | Rectangle |
| 4 | Circle |
| 5 | Arrow line |
| Left mouse button | Start drawing |
| Mouse drag | Adjust the current shape |

### Color and Thickness

| Key | Action |
| --- | --- |
| r / R | Decrease / increase red |
| g / G | Decrease / increase green |
| b / B | Decrease / increase blue |
| t / T | Decrease / increase thickness |

RGB color values are adjusted in increments of 10.
Drawing thickness can be adjusted between 1 and 5.

### Canvas Operations

| Key | Action |
| --- | --- |
| S | Save canvas as paint.png |
| C | Clear canvas |
| Esc | Exit application |

## Technologies Used

- C++
- OpenCV
- Object-Oriented Programming
- OpenCV HighGUI
- Event-driven programming

## Repository Structure

```text
Paint-Application/
├── bscs23115_main.cpp
├── bscs23115_paint.cpp
├── bscs23115_paint.h
├── bscs23115_shape.cpp
├── bscs23115_shape.h
├── bscs23115_allshapes.h
├── bscs23115_ln.cpp
├── bscs23115_ln.h
├── bscs23115_freeln.cpp
├── bscs23115_freeln.h
├── bscs23115_rec.cpp
├── bscs23115_rec.h
├── bscs23115_crc.cpp
├── bscs23115_crc.h
├── bscs23115_arrowln.cpp
├── bscs23115_arrowln.h
└── README.md
```

## Application Workflow

```mermaid
flowchart TD
    A[Initialize Canvas] --> B[Select Drawing Tool]
    B --> C[Handle Mouse Input]
    C --> D[Create Shape Object]
    D --> E[Render Shape Preview]
    E --> F[Finalize Drawing]
    F --> G[Update Canvas]
    G --> B
    G --> H[Export PNG]
```

## Getting Started

### Prerequisites

- C++ compiler
- OpenCV C++ development libraries
- Visual Studio or another compatible C++ development
  environment

### Clone the repository

```bash
git clone https://github.com/hassanm849/Paint-Application.git
cd Paint-Application
```

### Build and Run

1. Create a C++ project in your preferred IDE.
2. Add the source and header files.
3. Configure the OpenCV include and library directories.
4. Link the required OpenCV libraries.
5. Build and execute the application.

The program initializes a drawing canvas of
500 × 500 pixels.

Saved artwork is exported as paint.png in the
working directory.

## Learning Outcomes

- Designing extensible object-oriented applications.
- Implementing inheritance and polymorphism.
- Working with graphical libraries.
- Handling mouse and keyboard events.
- Managing graphical objects and their lifetimes.
- Rendering geometric shapes.
- Exporting image data.

## Future Improvements

- Graphical toolbar.
- Interactive color picker.
- Undo and redo functionality.
- Eraser tool.
- Image loading and editing.
- Multiple canvas sizes.
- Layer-based drawing.
- Cross-platform build configuration.

## Project Status

Academic Object-Oriented Programming project
demonstrating practical C++ application development
and interactive computer graphics.
