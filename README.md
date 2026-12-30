![UHN](/resources/logo.pan-ouranos.jpg)

# universal-hyperball-navigator
A Navigation Display for traversing the Closed-bound Universe

## This project aims to produce a Graphical User Interface for projecting a course of crossing through the Universe, modeled as a Closed-Bounded Hyper-ball - an unbounded volume.

- Three spatial coordinates represent a "flat" infinite volumetric space

- Four spatial coordinates represent a "curved" closed volumetric space

A good analogy is using two spatial coordinates to navigate an unbounded, infinite plane, whereas with three spatial coordinates, for example, the Earth-Centered Earth-Fixed (ECEF) Coordinate System, one is able navigate a closed global sphere.

## Dedications

This project is firstly dedicated to ***Bernhard Riemann***, who came up with the Riemann Sphere and giving meaning to "the point at infinity"

Secondly, this project is dedicated to ***Srinivasa Ramanujan***, another genius mathematician who came up with solutions esteemed mathematicians of his day could scarcely comprehend.

Thirdly, the project is dedicated to ***Christopher O'Donoghue***, my New Zealand cousin, my favorite anarchist and computer technology scientist and the one who inspired me on this journey.

## A Reference Grid

From this point onward I'll refer to the ***Closed Bound Universe*** as the **Hyperball**.

The reference grid for the **Hyperball** has the following characteristics

* **X, Y, Z, A** the four independent variables
* **6 Principal Axes**
* **8 Reference Points**
* **16 Reference Volumes** (Each a "Curved Tetrahedron" with orthogonal box corners)
* **24 Reference Segments** between each **Reference Point**
* **32 Reference Sectors** forming the Faces for the **Reference Volumes**
* **4 Reference Meridians** each partitioning the **Hyperball** into two halves

This project serves to visualize the **Reference Grid**

The **Meridian Pupil** serves as the Primary Flight Display (PFD) into the Reference Grid.

The 8 Reference Points are local Euclidian coordinate system origins. Coordinates at each Reference Point are as follows:

|Point|X, Y, Z, A|
|-----|----------|
|1.|0, 0, 0, 1
|2.|0, 0, 0, -1
|3.|1, 0, 0, 0
|4.|-1, 0, 0, 0
|5.|0, 1, 0, 0
|6.|0, -1, 0, 0
|7.|0, 0, 1, 0
|8.|0, 0, -1, 0

Global position within the Hyperball specified by the 4-vector **(x, y, z, a)** subject to the normalization constraint:

x^2 + y^2 + z^2 + a^2 = 1

This says the Hyperball is a 4-Space Coordinate System with 3 Degrees of Freedom. 4 spatial coordinates locate any position within the Hyperball, though the local geometry is always Euclidian 3-Space.

