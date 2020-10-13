# Description

Look for an object in the children of another object using the name of the target. This is using a recursive strategy, meaning you can find objects further down in the hierarchy as well.

This node is especially useful when a tree is attached to an instanced object, as it can be used together with **Get Owner** to reference only one object.

> Category: _Objects_

---

## Inputs

---

> **Parent**  
>- Parent object, this can also be the root of a deeper relationship tree.

> **Name**  
>- Name of the target object. _Note: This uses the object name, not the mesh name!_

---

## Outputs

---

> **Child**
>- The target object, `None` if no object with this name is in the relationship tree.