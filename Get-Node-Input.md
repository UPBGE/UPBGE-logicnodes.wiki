### Description

Get the input of a node in a shader tree that is applied to an object. The node name refers to the unique name, not the label.

_Note: This will return the input object, not the value of the input. This is intended to be stored to access that input more quickly when reading/writing frequently._

> Category: _Materials_
---

### Inputs

> **Node**
>- The node object from which to get the input.

> **Input**
>- Index of the input. From the top they start at 0 counting upwards.

---

### Outputs

> **Input**  
>- The input object. This can be stored in a property or global value.