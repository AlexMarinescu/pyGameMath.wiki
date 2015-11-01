## Vector Class features breakdown:

***

### Operators: 
* Adding (Addition of two vectors)
* Subtracting (Subtraction of two vectors)
* Multiplication (scalar only)
* Division (scalar only)
* Negation (Negates every value inside the vector)
* Equal boolean test (==)

### Special cases:
* cross (Cross product for 3D vectors only)
* reflect (reflect a 3D vector)
* refract (refract a 3D vector)

### Functions:
* Clone (Returns exact copy of a vector)
* One (Returns a vector with all its components 1)
* Zero (Returns a vector with all its components 0)
* negate (Negates a vector)
* maxV (Returns the max vector between two vectors)
* maxS (Returns the max component between two vectors)
* minV (Returns the min vector between two vectors)
* minS (Returns the min component between two vectors)
* magnitude (Returns magnitude of a vector)
* clamp (Clamps a vector)
* normalize (Normalized the vector)
* dot (dot product of two vectors)
* isInSameDirection
* isInOppositeDirection
* barycentric (Get a coordinates with respect to a triangle)
* transform (matrix multiplication for transformation)

### Swizzling
This is similar to GLSL and will work with 3D or 4D vectors. Returns a 2D or 3D vector depends on the case.
* xy
* yz
* xz
* xw
* yw
* zw
* xyw
* yzw
* xzw
* xyw

### Identities
These are only for 3D vectors.
* right
* left
* front
* back
* up
* down
