> Category: _Objects_

### Description

Get the owner of the logic tree. Any object with the tree attached is considered an "owner". This node can be used to access instanced objects separately.  
This works more universally than the _Get Object_ node, because it does not look for objects by their name, but gets the owner object by accessing it through the attached logic bricks, which are unique for each object.

> Note: If you plan on using logic nodes on instanced objects, USE **THIS** AND THE **GET CHILD BY NAME** NODE instead of _Get Object_ or object selectors. 

> Example:  
    There's 2 instances of the same object with a logic tree attached in your scene.
    Each instance is running the logic tree, so for each instance, the result of _Get Owner_ will be a different object.

---

### Inputs
_This node has no inputs._  

---

### Outputs

> **Owner Object**  
>- The object currently executing the tree.