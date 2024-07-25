
## Whether to use an object or the attriube to store the offsets data?
In principle, the attribute can store `FLOAT_VECTOR` data, like the offset. But if the offsets is change in the animation, that we need to store a `nframe x natoms x 3` array, then we need to use the object approach, and store the offsets as positions.