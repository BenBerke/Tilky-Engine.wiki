# Vectors

This page is out of date. `Vector2`, `Vector3` and `Vector4` are now described on the [Vector](Vector) page.

Scripts are written in [Luau](Luau) now: a `Vector3` is an immutable value, so `v.x = 5` on a variable is an error. Make a new one instead: `v = Vector3(5, v.y, v.z)`.
