# Project Outline  

![UHN](/resources/eigth-logo.pan-ouranos.jpg)

## Purpose

This is a tool for visualizing navigation across the closed-bounded Universe modeled as a **Hyperball**

## Primary Flight Display

Support 5 Presentations in an Over-Under **Meridian Pupil** format

 - Free-flight Ownship in Universe-Centered, Universe-Fixed Space

 - Three Ownship-Centered, Universe-Rolling or Universe-Non-Rolling Space
    - Ownship facing Left
    - Ownship facing Up
    - Ownship facing Forward

 - Free-Pointing Ownship, Ownship Centered, Universe-Non-Rolling Space

 ## Meridian Pupil

**Meridian Pupil** is a Sphere-Bounded Volume ("Ball") comprised of Eight **Reference Volumes**, where each Reference Volume is a "Curved Tetrahedron with box corners" as described here:

 ```
Sample Reference Volume (One of Eight in Lower Meridian Pupil)

Four vertices of a Reference Volume

Each Vertex forms a Local Origin in (x, y, z, a)

          a
          |
          +---y   .
       . / (0, 0, 1, 0) .
        x .                  
                            .
    .     .
          z                  z
          |                  |
   .      +---y .  .  .  .   +---a
         / (0, 0, 0, -1)    / (0, 1, 0, 0)
        x                  x
  .                         .
      .                   .
  z                    .
  | .            .
  +---y  
 / (1, 0, 0, 0)
a
```
The entire **Reference Grid** for whole **Hyperball** fits intertestingly enough within Two Meridian Pupils, each placed in an Over-Under format in the **Primary Flight Display** for a comprehensive situational view of the Hyperball.
