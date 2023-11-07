
### Boolean attribute
Boolean attribute is supported by mesh, but not supported by `bmesh`. Thus, one can not read the data in the `Edit` mode. Thus, for the moment, we use the `Int` type, e.g. for the `show`.
Check this https://blender.community/c/rightclickselect/mEZ0/?category=scripting&sorting=hot

### String attribute
A string socket of the `GroupInput` can only be a single string, and can not use the string attributes. That's why we use `species_index` and compare it with an integer.