- `Output()` operations must be idempotent: regardless of how many times it is executed, the initial result must not change if no parameters have changed since.

- Filters with one input and one output should implement the convenience `public static Geometry Process(Geometry geometry)` method that receive the input as the argument and returns the output, using default parameters (if applicable).

- 2D primitives such as `Square` and `Circle` should provide a `public boolean Filled` parameter that defaults to false. This makes more sense given their names, while still maintaining the ability to create filled primitives without additional operations.