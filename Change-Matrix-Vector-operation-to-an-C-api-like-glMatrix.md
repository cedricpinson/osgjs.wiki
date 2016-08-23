A discussion is open https://github.com/cedricpinson/osgjs/issues/648, this document is just the current state.

- Use glMatrix but implement a different default ARRAY_TYPE for Vec and Matrix
- Adds custom constructors Mat4.createFloat64 Mat4.createFloat32, Vec3.createFloat64 Vec3.createFloat32
- Same things for fromValuesFloat64, fromValuesFloat32
