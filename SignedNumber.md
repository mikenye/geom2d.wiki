# `SignedNumber`

`SignedNumber` is a type constraint for flexibility and precision.

The `SignedNumber` constraint is a foundational aspect of the `geom2d` library, enabling flexibility and precision by allowing geometric operations to work seamlessly with both integer and floating-point numeric types.

## What is a Type Constraint?

In Go, type constraints are used to restrict the types that can be used with a generic type parameter. This ensures that only compatible types are allowed, enabling type-safe operations without sacrificing flexibility.

## The `SignedNumber` Constraint

The `SignedNumber` constraint is a union of numeric types that support signed arithmetic, meaning both positive and negative values. It is defined as:

```go
type SignedNumber interface {
	int | int32 | int64 | float32 | float64
}
```

The constraint ensures that your code works with both integer and floating-point numbers, enabling a wide range of use cases, from high-precision geometric calculations to performance-optimized integer operations.

## Supported Types

As shown above, the `SignedNumber` constraint includes the following numeric types:

 - Integer Types:
   - `int`
   - `int32`
   - `int64`
 - Floating-Point Types:
   - `float32`
   - `float64`

These types allow you to choose the appropriate numeric representation for your application, depending on your precision and performance requirements.

## Why Use `SignedNumber`?

The `SignedNumber` constraint brings several benefits to the `geom2d` library:

### Flexibility

You can use the same geometric primitives (e.g., [`Point`](Point.md), [`LineSegment`](Linesegment.md), etc) with integers for grid-based applications or with floating-point numbers for precise calculations.

### Type Safety

The constraint ensures that only valid signed numeric types are used, reducing the likelihood of runtime errors.

### Simplified API

With `SignedNumber`, you can write generic code that works seamlessly across multiple numeric types, eliminating the need for type-specific implementations.

### Type Inference

When the type parameter is not explicitly specified, the Go compiler infers the type based on the arguments passed to the function.

In this example, since both 3 and 5 are untyped constants, the compiler infers the default integer type `int`, which satisfies the `SignedNumber` constraint and accurately represents the data:

```go
point := geom2d.NewPoint(3, 5)
fmt.Println(point) // Output: (3, 5)
```

## Understanding Generic Function Signatures

You’ll often encounter functions in this library that use a generic type parameter `T` constrained by the `SignedNumber` interface. For example:

```go
func NewLineSegment[T SignedNumber](start, end Point[T]) LineSegment[T]
````

In this function:

 - `T` represents the numeric type used for the coordinates of the `LineSegment`, constrained to the supported types of `SignedNumber`.
 - The function takes two arguments, `start` and `end`, which are `Points` of the same type, `T`.
 - The resulting `LineSegment` will also use the same type `T`.

This design ensures type consistency: the `LineSegment` and its endpoints always share the same numeric type. It also provides flexibility, allowing you to choose the numeric type that best suits your application’s requirements.

For example:

 - If you use `NewLineSegment[int]`, the line segment will use integer coordinates.
 - If you use `NewLineSegment[float64]`, the line segment will use floating-point coordinates for greater precision.
 - If you omit the type parameter, Go will use type inference to determine `T`, provided that all input arguments (`start` and `end`) have the same type.

This approach combines precision, flexibility, and type safety, making the library robust and versatile.

## Default Return of `float64` in Certain Functions

While this library supports any signed numeric type for input (via `T`), some functions return results as `float64` by design. This is particularly relevant for functions that involve calculations which are inherently decimal, such as distances or geometric intersections.

For example, the [`Point[T].ProjectOntoLineSegment`](Point.md#projectontolinesegment) function calculates the orthogonal projection of a `Point` onto a `LineSegment`. The result of this operation is returned as a `Point[float64]`:

```go
func (p Point[T]) DistanceToLineSegment(l LineSegment[T]) float64
```

Even if the input types are integers, the projection’s coordinates are likely to include decimal components. Returning a `Point[float64]` ensures precision and avoids truncation during such calculations.

### Why `float64` is Used

- **Precision**: Calculations like distance or intersection often require fractional precision to be meaningful. Using `float64` avoids rounding errors or truncation.
- **Simplicity**: Returning `float64` avoids forcing users to handle type conversions for commonly expected results, especially in mathematical contexts.

### Handling the Result

If you need the result in integer form, the library provides helper functions for type conversion:

- _type_`.AsInt()`: Truncates the decimal component of each coordinate.
- _type_`.AsIntRounded()`: Rounds each coordinate to the nearest integer.

### Consistency Across Functions

This design is applied consistently across functions that return results with inherent decimal precision.

By defaulting to `float64`, the library ensures precision is preserved while leaving you in control of how to handle the result in your application.

## Examples

### Example 1: Points with Integers

```go
point := geom2d.NewPoint[int](3, 5)
fmt.Println(point) // Output: (3, 5)
```

or

```go
point := geom2d.NewPoint(3, 5)
fmt.Println(point) // Output: (3, 5)
```

### Example 2: Points with Floating-Point Numbers

```go
point := geom2d.NewPoint[float64](3.5, 5.2)
fmt.Println(point) // Output: (3.5, 5.2)
```

or

```go
point := geom2d.NewPoint(3.5, 5.2)
fmt.Println(point) // Output: (3.5, 5.2)
```

### Example 3: Return of `float64` in Certain Functions

```go
p := geom2d.NewPoint[int](3, 4)
l := geom2d.NewLineSegment[int](geom2d.NewPoint(0, 0), geom2d.NewPoint(10, 0))

projection := p.ProjectOntoLineSegment(l) // Returns a Point[float64]
fmt.Println("Projection as Point[float64]:", projection)

projectionAsInt := projection.AsInt()               // Truncated
projectionAsIntRounded := projection.AsIntRounded() // Rounded

fmt.Println("Projection as Point[int] (truncated):", projectionAsInt)
fmt.Println("Projection as Point[int] (rounded):", projectionAsIntRounded)
```

#### Output

```text
Projection as Point[float64]: Point[(3, 0)]
Projection as Point[int] (truncated): Point[(3, 0)]
Projection as Point[int] (rounded): Point[(3, 0)]
```
