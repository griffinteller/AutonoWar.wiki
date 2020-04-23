*class* `Vector3(x, y, z)`
--------------------------
Class storing a 3D vector. Contains several utility methods.

------------
### Attributes  
| Attribute | Type | Description |
|-----------|------|-------------|
| x | `float` | X component of the vector. |
| y | `float` | Y component of the vector. |
| z | `float` | Z component of the vector. |

-----------
### Static Method Summary

### from_dict(vector_dict)
Creates vector from dictionary of components.

##### Parameters
+ vector_dict : `dict` of `str`
  + Dictionary containing keys `"x"`, `"y"`, and `"z"`

##### Returns
`Vector3`: The new vector

-------------
### Instance Method Summary

### magnitude()
Calculates the magnitude of the vector.

##### Returns  
`float`: the magnitude of the vector

### normalized()
Returns the vector scaled such that its magnitude is 1. Can be useful for calculating bearings or angles.

##### Returns
`Vector3`: the normalized vector
