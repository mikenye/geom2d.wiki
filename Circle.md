# Circle

## Overview

The `Circle` type in the `geom2d` library represents a two-dimensional circle, defined by a center point and a radius. It is a versatile geometric primitive that supports a variety of computations and operations, including containment checks, intersections, and transformations.

**Common Use Cases**

 - Determining whether a point or a set of points lie within a given circular region. 
 - Detecting intersections between circles and other geometric primitives (e.g., line segments).
 - Calculating circle properties (e.g., area, circumference) for analysis or display.

## Creation

### `NewCircle`

```go
func NewCircle[T SignedNumber](center Point[T], radius T) Circle[T]
```

`NewCircle` creates a new `Circle` with the specified center point and radius.

#### Parameters

 - `center`: The center point of the circle, of type [`Point[T]`](Point.md).
 - `radius`: The radius of the circle, of generic type `T`, which must satisfy the [`SignedNumber`](SignedNumber.md) constraint.

#### Returns

 - `Circle[T]`: A new `Circle` with the specified center and radius.

#### Example

```go
 center := geom2d.NewPoint(3, 4)
 radius := 5
 circle := geom2d.NewCircle(center, radius) // Creates a Circle with center (3, 4) and radius 5
```

---

## Accessors

### `Area`

```go
func (c Circle[T]) Area() float64
```

`Area` calculates the area of the circle.

`Returns`

 - `float64`: The area of the circle, computed as `πr²`.

---

### `Center`

```go
func (c Circle[T]) Center() Point[T]
```

`Center` returns the center point of the `Circle`.

#### Returns

 - `Point[T]`: The center [`Point`](Point.md) of the `Circle`.

---

### `Circumference`

```go
func (c Circle[T]) Circumference() float64
```

`Circumference` calculates the circumference of the circle.

#### Returns

 - `float64`: The circumference of the circle, computed as `2πr`.

---

### `Radius`

```go
func (c Circle[T]) Radius() T
```

`Radius` returns the radius of the `Circle`.

#### Returns

 - `T`: The radius of the `Circle`.

---

### `String`

`String` returns a string representation of the `Circle`, including its center coordinates and radius.

This is useful for debugging and logging.

#### Returns

 - `string`: A string representation of the Circle in the format `Circle[center=(x, y), radius=r]`.

#### Example

```go
 c := geom2d.NewCircle(geom2d.NewPoint(3, 4), 5)
 fmt.Println(c.String()) // Output: "Circle[center=(3, 4), radius=5]"
```
---

## Transformation

### `Add`

```go
func (c Circle[T]) Add(v Point[T]) Circle[T]
```

`Add` translates the circle's center by adding a vector (as a [`Point`](Point.md).

#### Parameters

 - `v`: [`Point[T]`](Point.md) - The vector to add to the circle's center.

#### Returns

 - `Circle[T]`: A new circle with the center moved by the specified vector.

---

### `Div`

```go
func (c Circle[T]) Div(divisor T, opts ...Option) Circle[float64]
```

`Div` scales down the radius of the circle by dividing by a scalar factor. Optionally, an epsilon threshold can be applied to adjust the precision of the resulting radius.

#### Parameters

 - `divisor`: `T` - The factor by which to divide the radius.
 - `opts`: A variadic slice of Option functions to customize the behavior of the division.
   - `WithEpsilon(epsilon float64)`: Specifies a tolerance for snapping the resulting radius to cleaner values, improving robustness in floating-point calculations.

#### Returns

 - `Circle[float64]`: A new circle with the radius scaled down by the specified factor.

---

### `Rotate`

```go
func (c Circle[T]) Rotate(pivot Point[T], radians float64, opts ...Option) Circle[float64]
```

`Rotate` rotates the Circle's center around a specified pivot point by a given angle in radians, while keeping the radius unchanged. Optionally, an epsilon threshold can be applied to adjust the precision of the resulting coordinates.

#### Parameters

 - `pivot`: The [`Point`](Point.md) around which to rotate the circle's center.
 - `radians`: The rotation angle in radians.
 - `opts`: A variadic slice of `Option` functions to customize the behavior of the rotation. 
   - `WithEpsilon(epsilon float64)`: Specifies a tolerance for snapping the resulting center coordinates to cleaner values, improving robustness in floating-point calculations.

#### Returns

 - `Circle[float64]`: A new `Circle` with the center rotated around the pivot point by the specified angle, and with the radius unchanged.

#### Behavior

 - The function rotates the circle's center point around the given pivot by the specified angle using the [`Point.Rotate`](Point.md#rotate) method.
 - The radius remains unchanged in the resulting Circle.
   - If `WithEpsilon` is provided, epsilon adjustments are applied to the rotated coordinates to handle floating-point precision errors.

#### Example

```go
 pivot := geom2d.NewPoint(1.0, 1.0)
 circle := geom2d.NewCircle(geom2d.NewPoint(3.0, 3.0), 5.0)
 angle := math.Pi / 2 // Rotate 90 degrees

 // Default behavior (no epsilon adjustment)
 rotatedCircle := circle.Rotate(pivot, angle)
 // rotatedCircle: Circle[center=(-0.9999999999999998, 3), radius=5]

 // With epsilon adjustment
 rotatedCircleWithEpsilon := circle.Rotate(pivot, angle, geom2d.WithEpsilon(1e-10))
 // rotatedCircleWithEpsilon: Circle[center=(-1, 3), radius=5]
```

#### Notes

 - Epsilon adjustment is particularly useful when the rotation involves floating-point calculations that could result in minor inaccuracies.
 - The returned `Circle` always has a center with `float64` coordinates, ensuring precision regardless of the coordinate type of the original `Circle`.

---

### `Scale`

```go
func (c Circle[T]) Scale(factor T) Circle[float64]
```

`Scale` scales the radius of the circle by a scalar factor.

#### Parameters

 - `factor`: `T` - The factor by which to scale the radius.

#### Returns

 - `Circle[float64]`: A new circle with the radius scaled by the specified factor.

---

### `Sub`

```go
func (c Circle[T]) Sub(v Point[T]) Circle[T]
```

`Sub` translates the circle's center by subtracting a vector.

#### Parameters
 - `v`: [`Point[T]`](Point.md) - The vector to subtract from the circle's center.

#### Returns

 - `Circle[T]`: A new circle with the center moved by the specified vector.

---

## Type Conversion

### `AsFloat`

```go
func (c Circle[T]) AsFloat() Circle[float64]
```

`AsFloat` converts the Circle's center coordinates and radius to the `float64` type, returning a new `Circle[float64]`.

This method is useful for cases where higher precision or floating-point arithmetic is required.

#### Returns

 - `Circle[float64]`: A new `Circle` with the center coordinates and radius converted to `float64`.

---

### `AsInt`

```go
func (c Circle[T]) AsInt() Circle[int]
```

`AsInt` converts the Circle's center coordinates and radius to the `int` type by truncating any decimal values.

This method is useful when integer values are needed, such as for pixel-based or grid-based calculations.

#### Returns

 - `Circle[int]`: A new `Circle` with center coordinates and radius converted to int by truncating any decimal portion.

#### Example

```go
c := geom2d.NewCircle(geom2d.NewPoint(3.7, 4.9), 5.6)
intCircle := c.AsInt() // intCircle is a Circle[int] with center (3, 4) and radius 5
```

---

### `AsIntRounded`

```go
func (c Circle[T]) AsIntRounded() Circle[int]
```

`AsIntRounded` converts the Circle's center coordinates and radius to the int type by rounding to the nearest integer.

This method is useful when integer values are needed and rounding provides a more accurate representation compared to truncation.

#### Returns

 - `Circle[int]`: A new `Circle` with center coordinates and radius converted to int by rounding to the nearest integer.

#### Example

```go
c := geom2d.NewCircle(geom2d.NewPoint(3.7, 4.2), 5.6)
roundedCircle := c.AsIntRounded() // roundedCircle is a Circle[int] with center (4, 4) and radius 6
```

---

## Relationships to Other Types

### `Eq`

```go
func (c Circle[T]) Eq(c2 Circle[T], opts ...Option) bool
```

`Eq` determines whether the calling `Circle` is equal to another `Circle`, either exactly (default) or approximately using an epsilon threshold.

#### Parameters

 - `c2`: The `Circle` to compare with the calling `Circle`.
 - `opts`: A variadic slice of `Option` functions to customize the equality check.
   - `WithEpsilon(epsilon float64)`: Specifies a tolerance for comparing the center coordinates and radii of the circles, allowing for robust handling of floating-point precision errors.

#### Behavior

 - The function checks whether the center points of the two circles are equal (using the [`Point.Eq`](Point.md#eq) method) and whether their radii are equal.
 - If `WithEpsilon` is provided, the comparison allows for small differences in the radius values and center coordinates within the epsilon threshold.

#### Returns

 - `bool`: `true` if the center coordinates and radius of the two circles are equal (or approximately equal within epsilon); otherwise, `false`.

#### Example

```go
 c1 := geom2d.NewCircle(geom2d.NewPoint(3.0, 4.0), 5.0)
 c2 := geom2d.NewCircle(geom2d.NewPoint(3.0, 4.0), 5.0)

 // Default behavior (exact equality)
 isEqual := c1.Eq(c2) // isEqual is true

 // Approximate equality with epsilon
 c3 := geom2d.NewCircle(geom2d.NewPoint(3.0001, 4.0001), 5.0001)
 isApproximatelyEqual := c1.Eq(c3, geom2d.WithEpsilon(1e-3)) // isApproximatelyEqual is true
```

#### Notes

 - Approximate equality is particularly useful when comparing circles with floating-point coordinates or radii, where small precision errors might otherwise cause inequality.

---

### `RelationshipToLineSegment`

```go
func (c Circle[T]) RelationshipToLineSegment(AB LineSegment[T], opts ...Option) CircleLineSegmentRelationship
```

`RelationshipToLineSegment` determines the spatial relationship of a [`LineSegment`](Linesegment.md) to the `Circle`. It returns one of several possible relationships, such as whether the segment is inside, outside, tangent to, or intersects the Circle.

#### Parameters

 - `AB`: The [`LineSegment`](Linesegment.md) to analyze.
 - `opts`: A variadic slice of `Option` functions to customize the behavior of the relationship check.
   - `WithEpsilon(epsilon float64)`: Specifies a tolerance for comparing distances to the circle's radius, improving robustness against floating-point precision errors.

#### Returns

 - `CircleLineSegmentRelationship`: An enum value indicating the relationship.

#### Possible Relationships

 - `CLROutside`: The segment lies entirely outside the circle.
 - `CLRInside`: The segment lies entirely within the circle.
 - `CLRIntersecting`: The segment intersects the circle at two points.
 - `CLRTangent`: The segment is tangent to the circle, touching it at exactly one point.
 - `CLROneEndOnCircumferenceOutside`: One endpoint is on the circle's boundary, and the other is outside.
 - `CLROneEndOnCircumferenceInside`: One endpoint is on the circle's boundary, and the other is inside.
 - `CLRBothEndsOnCircumference`: Both endpoints lie on the circle's boundary.

#### Example

```go
 c := geom2d.NewCircle(geom2d.NewPoint(0, 0), 5)
 segment := geom2d.NewLineSegment(geom2d.NewPoint(0, -6), geom2d.NewPoint(0, 6))

 // Default behavior (no epsilon adjustment)
 relationship := c.RelationshipToLineSegment(segment) // relationship = CLRIntersecting
```

#### Notes
 - Epsilon adjustment is particularly useful for floating-point coordinates, where small precision errors might otherwise cause incorrect classifications.

---

### `RelationshipToPoint`

```go
func (c Circle[T]) RelationshipToPoint(p Point[T], opts ...Option) PointCircleRelationship
```

`RelationshipToPoint` determines the relationship of a given [`Point`](Point.md) to the `Circle`.

It returns whether the point is outside, on the circumference, or inside the circle.

#### Parameters

 - `p`: The point to check, of type [`Point[T]`](Point.md).
 - `opts`: A variadic slice of `Option` functions to customize the behavior of the relationship check.
   - `WithEpsilon(epsilon float64)`: Specifies a tolerance for comparing the distance of the point to the circle's radius, improving robustness against floating-point precision errors.

#### Returns

 - `PointCircleRelationship`: The relationship of the point to the circle, indicating whether it is outside, on the circumference, or inside the circle.

#### Behavior

 - The function calculates the Euclidean distance between the point `p` and the circle's center.
 - It compares this distance to the circle's radius:
   - `PCRInside`: The point lies inside the circle (distance < radius).
   - `PCROnCircumference`: The point lies on the circumference of the circle (distance ≈ radius).
   - `PCROutside`: The point lies outside the circle (distance > radius).
 - If `WithEpsilon` is provided, epsilon adjustments are applied to the comparison with the radius.

#### Example

```go
 c := geom2d.NewCircle(geom2d.NewPoint(0.0, 0.0), 5.0)
 point := geom2d.NewPoint(2.0, 2.0)

 // Default behavior (no epsilon adjustment)
 relationship := c.RelationshipToPoint(point)
 // Returns PCRInside since (2, 2) is within radius 5

 // With epsilon adjustment
 point2 := geom2d.NewPoint(5.000001, 0.0)
 relationshipWithEpsilon := c.RelationshipToPoint(point2, geom2d.WithEpsilon(1e-4))
 // Returns PCROnCircumference because (5.000001, 0.0) is close enough (with epsilon) to the circumference.
```

#### Notes
 - Epsilon adjustment is particularly useful when working with floating-point coordinates, where small precision errors might otherwise cause incorrect classifications.

---

## Utility Functions

