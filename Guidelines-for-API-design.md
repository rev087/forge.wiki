- `Output()` operations must be idempotent: regardless of how many times it is executed, the initial result must not change if no parameters have changed since.

- Filters with one input and one output should provide the convenience `public static Geometry Process(Geometry geometry)` method that receive the input as the argument and returns the output.