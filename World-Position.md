### Description

Gives you the world position of the point in front of the camera at the selected coordinates.

> Note: (0, 0) is the top left corner, (1, 1) is the bottom right corner.

> Category: _Scene > Camera_
---

### Inputs

> **Camera**  
>- The camera from which to calculate. Can be used together with _Active Camera_.

> **Screen X**  
>- The X position on the screen from 0 to 1.

> **Screen Y**  
>- The Y position on the screen from 0 to 1.

> **Depth**  
>- The max distance at which a point can be detected.
---

### Outputs

> **World Position**  
>- The world position of the detected point as a `Vector(x, y, z)`.