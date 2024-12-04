# Point

## Overview

The `Point` type in the `geom2d` library represents a single location in a two-dimensional plane. It is a versatile and fundamental data type used extensively in computational geometry operations, from defining line segments and polygons to performing transformations and measurements.

The `Point` type serves as the foundation for more complex geometric primitives and operations.

**Common Use Cases**

 - Defining vertices for line segments, polygons, and other geometric primitives.
 - Performing vector math for geometric calculations like intersections and projections.
 - Transforming geometry through rotation, reflection, and scaling.
 - Serving as the foundation for higher-level computational geometry operations.

## Creation

### `NewPoint`

```go
func NewPoint[T SignedNumber](x, y T) Point[T]
```

`NewPoint` creates and returns a new `Point` with the specified `x` and `y` coordinates.

This function is a generic constructor for `Point`, allowing the `x` and `y` values to be of any signed numeric type.

#### Parameters:

 - `x`: The x-coordinate of the new point.
 - `y`: The y-coordinate of the new point.

#### Returns:

 - `Point[T]`: A new Point instance with the specified coordinates.

#### Example

```go
pInt := NewPoint(3, 4)       // Creates a Point with integer coordinates (3, 4)
pFloat := NewPoint(3.1, 4.2) // Creates a Point with float64 coordinates (3.1, 4.2)
```

---

### `NewPointFromImagePoint`

```go
func NewPointFromImagePoint(q image.Point) Point[int]
```

`NewPointFromImagePoint` creates and returns a new `Point` with integer `x` and `y` coordinates based on an [`image.Point`](https://pkg.go.dev/image#Point).

This function is useful for converting between graphics and computational geometry representations of points.

#### Parameters
 - `q`: An [`image.Point`](https://pkg.go.dev/image#Point) representing the source coordinates for the new point.

#### Returns
 - `Point[int]`: A new Point with coordinates corresponding to the `x` and `y` values of the provided [`image.Point`](https://pkg.go.dev/image#Point).

#### Example

```go
imgPoint := image.Pt(1, 2)
p := geom2d.NewPointFromImagePoint(imgPoint) // result is a Point with coordinates (1, 2)
```

---

## Accessors

### `X`

```go
func (p Point[T]) X() T
```

`X` returns the x-coordinate of the `Point` `p`. This accessor provides read-only access to the x-coordinate.

#### Returns

 - `T`: The x-coordinate of the `Point`.

#### Example

```go
p := geom2d.NewPoint(3, 4)
x := p.X() // x is 3
```

---

### `Y`

```go
func (p Point[T]) Y() T
```

`Y` returns the y-coordinate of the `Point` `p`. This accessor provides read-only access to the y-coordinate.

#### Returns

 - `T`: The y-coordinate of the `Point`.

#### Example

```go
p := geom2d.NewPoint(3, 4)
y := p.Y() // y is 4
```

---

### `String`

```go
func (p Point[T]) String() string
```

`String` returns a `string` representation of the `Point` `p` in the format `Point[(x, y)]`. This provides a readable format for the point’s coordinates, useful for debugging and displaying points in logs or output.

#### Returns

- `string`: A `string` representation of the `Point` in the format `Point[(x, y)]`.

#### Example

```go
p := NewPoint(3, 4)
str := p.String() // str is "Point[(3, 4)]"
```

---

## Transformation

### `Add`

```go
func (p Point[T]) Add(q Point[T]) Point[T]
```

`Add` returns a new `Point` that represents the sum of the calling `Point` `p` and another `Point` `q`. Each coordinate of the result is the sum of the corresponding coordinates of `p` and `q`.

#### Parameters

 - `q`: The `Point` to add to the calling `Point`.

#### Returns

 - `Point[T]`: A new `Point` where the `x` and `y` coordinates are the sums of the `x` and `y` coordinates of `p` and `q`.

#### Example

```go
p1 := NewPoint(3, 4)
p2 := NewPoint(1, 2)
result := p1.Add(p2) // result is a Point with coordinates (4, 6)
```

---

### `Div`

```go
func (p Point[T]) Div(k T, opts ...Option) Point[float64]
```

`Div` returns a new `Point` that scales the calling `Point` `p` by dividing each of its coordinates by a scalar value `k`. This method performs division and returns a `Point` of type `Point[float64]` to preserve any fractional values, making it suitable for applications where precise scaling is required.

#### Parameters

 - `k`: The scalar value by which to divide the `x` and `y` coordinates of `Point` `p`.
 - `opts`: A variadic slice of `Option` functions to customize the behavior of the division.
   - `WithEpsilon(epsilon float64)`: Adjusts the result by snapping small floating-point deviations to cleaner values based on the specified epsilon threshold.

#### Returns

 - `Point[float64]`: A new `Point` with `x` and `y` coordinates scaled by the division, as floating-point values.

#### Example

```go
p := geom2d.NewPoint(10, 20)
scaledPoint := p.Div(2) // scaledPoint is a Point[float64] with coordinates (5.0, 10.0)
```

---

### `Reflect`

```go
func (p Point[float64]) Reflect(axis ReflectionAxis, line ...LineSegment[float64]) Point[float64]
```

`Reflect` reflects the point across the specified axis or custom line.

#### Parameters

 - `axis`: Axis - The axis of reflection (`ReflectAcrossXAxis`, `ReflectAcrossYAxis`, or `ReflectAcrossCustomLine`).
 - `line`: Optional [`LineSegment[T]`](Linesegment.md) - The line for `ReflectAcrossCustomLine` reflection.

#### Returns

 - `Point[float64]` - A new `Point` representing the reflection of the original `Point`.

#### Example

```go
p := geom2d.NewPoint(3, 4)
reflectedX := p.Reflect(geom2d.ReflectAcrossXAxis) // Reflect across x-axis: (3, -4)
customLine := geom2d.NewLineSegment(geom2d.NewPoint(0, 0), geom2d.NewPoint(1, 1))
reflected := p.Reflect(geom2d.ReflectAcrossCustomLine, customLine) // Reflect across customLine: (4, 3)
```

---

### `Rotate`

```go
func (p Point[T]) Rotate(pivot Point[T], radians float64, opts ...Option) Point[float64]
```

`Rotate` rotates the `Point` by a specified angle (in radians) around a given origin `Point`.

#### Parameters

 - `origin`: `Point[T]` - The origin `Point` around which to rotate.
 - `radians`: `float64` - The rotation angle in radians.
 - `opts`: `...Option` - Functional options for customizing the rotation behavior.
   - `WithEpsilon(epsilon float64)`: Specifies a tolerance for rounding small floating-point deviations to cleaner values (e.g., snapping near-zero values to zero).

#### Returns

 - `Point[float64]` - A new point representing the rotated position.

#### Example

```go
pivot := geom2d.NewPoint(1.0, 1.0)
circle := geom2d.NewCircle(geom2d.NewPoint(3.0, 3.0), 5.0)

// Rotates the circle 90 degrees around (1.0, 1.0)
rotatedCircle := circle.Rotate(pivot, math.Pi/2, geom2d.WithEpsilon(1e-10))

// rotatedCircle = Circle[center=(-1, 3), radius=5]
```

---

### `Scale`

```go
func (p Point[T]) Scale(k T) Point[T]
```

`Scale` returns a new `Point` that scales the calling `Point` `p` by a scalar value `k`. Both the `x` and `y` coordinates of p are multiplied by the scalar, producing a `Point` that is scaled proportionally in both dimensions.

#### Parameters

 - `k`: The scalar value by which to multiply the `x` and `y` coordinates of `Point` `p`.

#### Returns

 - `Point[T]`: A new `Point` where each coordinate is the result of scaling by `k`.

#### Example

```go
p := geom2d.NewPoint(3, 4)
scaledPoint := p.Scale(2) // scaledPoint is a Point with coordinates (6, 8)
```

---

### `ScaleFrom`

```go
func (p Point[float64]) ScaleFrom(ref Point[float64], k float64) Point[float64]
```

`ScaleFrom` scales the `Point` by a factor `k` relative to a reference point `ref`.

#### Parameters

 - `ref`: `Point[float64]` - The reference `Point` from which scaling originates.
 - `k`: `float64` - The scaling factor.

#### Returns

 - `Point[float64]` - A new `Point` scaled relative to the reference `Point`.

#### Example

```go
p := geom2d.NewPoint(3, 4)
ref := geom2d.NewPoint(1, 1)
scaled := p.ScaleFrom(ref, 2) // scaled is now (5, 7), relative to ref.
```

---

### `Sub`

```go
func (p Point[T]) Sub(q Point[T]) Point[T]
```

`Sub` returns a new `Point` representing the vector from the calling `Point` `p` to another `Point` `q`. This is equivalent to subtracting the coordinates of `q` from those of `p`, resulting in a vector (as a `Point`) that points from `q` to `p`.

#### Parameters

 - `q`: The `Point` to subtract from the calling `Point`.

#### Returns

 - `Point[T]`: A new `Point` representing the vector from `p` to `q`, with coordinates equal to `p - q`.

#### Example

```go
p := geom2d.NewPoint(5, 7)
q := geom2d.NewPoint(3, 2)
vector := p.Sub(q) // vector is a Point with coordinates (2, 5), representing the vector from q to p
```

---

## Type Conversion

### `AsFloat`

```go
func (p Point[T]) AsFloat() Point[float64]
```

`AsFloat` converts the `Point`'s `x` and `y` coordinates to the `float64` type, returning a new `Point[float64]`.

This method is useful when higher precision or floating-point arithmetic is needed on the coordinates.

#### Returns

- `Point[float64]`: A new `Point` with `x` and `y` coordinates converted to `float64`.

#### Example

```go
p := NewPoint(3, 4)
floatPoint := p.AsFloat() // floatPoint is a Point[float64] with coordinates (3.0, 4.0)
```

---

### `AsInt`

```go
func (p Point[T]) AsInt() Point[int]
```

`AsInt` converts the `Point`'s `x` and `y` coordinates to the `int` type by truncating any decimal values. This method is useful when integer coordinates are needed for operations that require whole numbers, such as pixel-based calculations.

#### Returns

 - `Point[int]`: A new `Point` with `x` and `y` coordinates converted to `int` by truncating any decimal portion.

#### Example

```go
p := NewPoint(3.7, 4.9)
intPoint := p.AsInt() // intPoint is a Point[int] with coordinates (3, 4)
```

---

### `AsIntRounded`

```go
func (p Point[T]) AsIntRounded() Point[int]
```

`AsIntRounded` converts the `Point`'s `x` and `y` coordinates to the `int` type by rounding to the nearest integer. This method is useful when integer coordinates are required and rounding provides more accurate results compared to truncation.

#### Returns

 - Point[int]: A new `Point` with `x` and `y` coordinates converted to `int` by rounding to the nearest integer.

#### Example

```go
p := NewPoint(3.7, 4.2)
roundedPoint := p.AsIntRounded() // roundedPoint is a Point[int] with coordinates (4, 4)
```

---

## Relationships to Other Types

### `CrossProduct`

```go
func (p Point[T]) CrossProduct(q Point[T]) T
```

`CrossProduct` calculates the cross product of the vector from the origin to Point `p` and the vector from the origin to Point `q`. The result is useful in determining the relative orientation of two vectors:

 - A positive result indicates a counterclockwise turn (left turn),
 - A negative result indicates a clockwise turn (right turn),
 - A result of zero indicates that the points are collinear.

#### Parameters

 - `q`: The `Point` with which to compute the cross product relative to the calling `Point`.

#### Returns

 - `T`: The cross product of the vectors from the origin to `p` and `q`, indicating their relative orientation.

#### Example

```go
p := NewPoint(1, 2)
q := NewPoint(3, 4)
cross := p.CrossProduct(q) // cross = -2
```

---

### `DistanceToLineSegment`

```go
func (p Point[T]) DistanceToLineSegment(l LineSegment[T], opts ...Option) float64
```

`DistanceToLineSegment` calculates the orthogonal distance from the `Point` `p` to the specified [`LineSegment`](Linesegment.md) `l`. This distance is determined by projecting the `Point` `p` onto the [`LineSegment`](Linesegment.md) and measuring the distance from `p` to the projected `Point`.

The function first computes the projection of `p` onto the [`LineSegment`](Linesegment.md) defined by the endpoints of `l`. It then converts the original `Point` `p` to a `Point[float64]` to ensure accurate distance calculation, as the `DistanceToPoint` function operates on `float64` points.

#### Parameters

 - `l`: The [`LineSegment`](Linesegment.md) to which the distance is calculated.
 - `opts`: A variadic slice of `Option` functions to customize the calculation behavior.
   - `WithEpsilon(epsilon float64)`: Adjusts the result by snapping small floating-point deviations to cleaner values based on the specified epsilon threshold.

#### Returns

 - The distance as a `float64`.

#### Example

```go
 l := geom2d.NewLineSegment(geom2d.NewPoint(0, 0), geom2d.NewPoint(5, 5))
 p := geom2d.NewPoint(5, 0)
 d := p.DistanceToLineSegment(l) // d = 3.5355339059327378
```

---

### `DistanceToPoint`

```go
func (p Point[T]) DistanceToPoint(q Point[T], opts ...Option) float64
```

`DistanceToPoint` calculates the Euclidean (straight-line) distance between `Point` `p` and another `Point` `q`. This method returns the distance as a `float64`, allowing for precise measurement of the straight-line separation between two points.

#### Parameters

 - `q`: The `Point` to which the distance is calculated from the calling `Point`.
 - `opts`: A variadic slice of `Option` functions to customize the behavior of the calculation.
   - `WithEpsilon(epsilon float64)`: Adjusts the result by snapping near-zero distances (or distances close to clean values like integers) to a more precise value based on the specified epsilon threshold.

#### Returns

 - `float64`: The Euclidean distance between `p` and `q`.

#### Example

```go
p := NewPoint(3, 4)
q := NewPoint(6, 8)
d := p.DistanceToPoint(q) // d = 5
```

---

### `DistanceSquaredToPoint`

```go
func (p Point[T]) DistanceSquaredToPoint(q Point[T]) T
```

`DistanceSquaredToPoint` calculates the squared Euclidean distance between `Point` `p` and another `Point` `q`. This method returns the squared distance, which avoids the computational cost of a square root calculation and is useful in cases where only distance comparisons are needed.

#### Parameters

 - `q`: The `Point` to which the squared distance is calculated from the calling `Point`.

#### Returns

 - `T`: The squared Euclidean distance between `p` and `q`.

#### Example

```go
p := geom2d.NewPoint(3, 4)
q := geom2d.NewPoint(6, 8)
dSq := p.DistanceSquaredToPoint(q) // dSq = 25
```

---

### `DotProduct`

```go
func (p Point[T]) DotProduct(q Point[T]) T
```

`DotProduct` calculates the dot product of the vector represented by `Point` `p` with the vector represented by `Point` `q`. The dot product is defined as `p.x*q.x + p.y*q.y` and is widely used in geometry for angle calculations, projection operations, and determining the relationship between two vectors.

#### Parameters

 - `q`: The `Point` with which to calculate the dot product relative to the calling `Point`.

#### Returns

 - `T`: The dot product of the vectors represented by `p` and `q`.

#### Example

```go
	p := geom2d.NewPoint(1, 2)
	q := geom2d.NewPoint(3, 4)
	dot := p.DotProduct(q)  // dot = 11
```

---

### `Eq`

```go
func (p Point[T]) Eq(q Point[T], opts ...Option) bool
```

`Eq` determines whether the calling `Point` `p` is equal to another `Point` `q`.

Equality can be evaluated either exactly (default) or approximately using an epsilon threshold.

#### Parameters

 - `q`: The `Point` to compare with the calling `Point`.
 - `opts`: A variadic slice of `Option` functions to customize the equality check.
   - `WithEpsilon(epsilon float64)`: Specifies a tolerance for comparing the coordinates of `p` and `q`. If the absolute difference between the coordinates of `p` and `q` is less than epsilon, they are considered equal.

#### Behavior

 - By default, the function performs an exact equality check, returning true only if the `x` and `y` coordinates of `p` and `q` are identical.
 - If the `WithEpsilon` option is provided, the function performs an approximate equality check, considering `p` and `q` equal if their coordinate differences are within the specified epsilon threshold.

#### Returns

 - `bool`: `true` if `p` and `q` are equal based on the specified comparison mode; otherwise, `false`.

#### Example

```go
 p := geom2d.NewPoint(3.0, 4.0)
 q := geom2d.NewPoint(3.0, 4.0)

 // Exact equality
 isEqual := p.Eq(q) // isEqual is true

 // Approximate equality with epsilon
 r := geom2d.NewPoint(3.000001, 4.000001)
 isApproximatelyEqual := p.Eq(r, geom2d.WithEpsilon(1e-5)) // isApproximatelyEqual is true
```

#### Notes

 - Approximate equality is particularly useful when comparing points with floating-point coordinates, where small precision errors may result in slightly different values.

---

### `IsOnLineSegment`

```go
func (p Point[T]) IsOnLineSegment(l LineSegment[T]) bool
```

`IsOnLineSegment` determines whether a `Point` lies on a given [`LineSegment`](Linesegment.md).

This method first checks if the `Point` is collinear with the endpoints of the [`LineSegment`](Linesegment.md) using an orientation check. If the `Point` is not collinear, it cannot be on the segment. If the point is collinear, the function then verifies if the point lies within the bounding box defined by the segment's endpoints.

#### Parameters

 - `l`: [`LineSegment[T]`](Linesegment.md), the [`LineSegment`](Linesegment.md) against which the Point's position is tested.

#### Returns

 - `bool`: `true` if the `Point` lies on the [`LineSegment`](Linesegment.md), `false` otherwise.

#### Example

```go
p := NewPoint[float64](1, 1)
segment := NewLineSegment(NewPoint[float64](0, 0), NewPoint[float64](2, 2))
onSegment := p.IsOnLineSegment(segment)  // true as p lies on segment
```

---

### `ProjectOntoLineSegment`

```go
func (p Point[T]) ProjectOntoLineSegment(l LineSegment[T]) Point[float64]
```

`ProjectOntoLineSegment` projects the `Point` `p` onto a given [`LineSegment`](Linesegment.md) `l`. The function calculates the closest point on the [`LineSegment`](Linesegment.md) defined by the endpoints `l.Start()` and `l.End()` to the `Point` `p`. It utilizes vector mathematics to determine the projection of `Point` `p` onto the infinite line represented by the [`LineSegment`](Linesegment.md). If the projected point falls beyond the ends of the [`LineSegment`](Linesegment.md), the function returns the closest endpoint of the segment.

#### Parameters

 - `l`: The [`LineSegment`](Linesegment.md) onto which the `Point` is projected. It consists of two endpoints: `Start()` and `End()`.

#### Returns

 - A `Point[float64]` representing the coordinates of the projected point. 

If the [`LineSegment`](Linesegment.md) is degenerate (both endpoints are the same), the function returns the coordinates of the `Start()` Point of the [`LineSegment`](Linesegment.md).

## Utility Functions

### `ConvexHull`

```go
func ConvexHull[T SignedNumber](points []Point[T]) []Point[T]
```

`ConvexHull` computes the [convex hull](https://en.wikipedia.org/wiki/Convex_hull) of a finite set of Points using the [Graham Scan](https://en.wikipedia.org/wiki/Graham_scan) algorithm.

The convex hull is the smallest convex polygon that encloses all points in the input set. This function is particularly useful in computational geometry applications where the outer boundary of a set of points is needed.

This implementation finds the `Point` with the lowest y-coordinate to serve as a reference for sorting points by their angle relative to this point. Starting from this reference, it orders the points counterclockwise, removing any points that cause a clockwise turn to ensure a convex boundary.

#### Parameters

 - `points`: A variable number of `Point[T]` instances representing the set of points for which the convex hull is to be computed.

If the `points` parameter is empty or has fewer than three points, the function returns the input points unchanged, as a convex hull cannot be formed.

#### Returns

 - `[]Point[T]`: A slice of points representing the vertices of the convex hull in counterclockwise order. The returned slice includes only the points that form the outer boundary of the input set.

#### Example

```go
pointCloud := []geom2d.Point[int]{
    geom2d.NewPoint(6, 11),
    geom2d.NewPoint(-3, 10),
    geom2d.NewPoint(-6, 8),
    geom2d.NewPoint(0, 8),
    geom2d.NewPoint(7, 7),
    geom2d.NewPoint(10, 4),
    geom2d.NewPoint(-10, 3),
    geom2d.NewPoint(-3, 3),
    geom2d.NewPoint(2, 3),
    geom2d.NewPoint(5, 3),
    geom2d.NewPoint(-6, 2),
    geom2d.NewPoint(6, -2),
    geom2d.NewPoint(-3, -3),
    geom2d.NewPoint(3, -6),
}
convexHull := geom2d.ConvexHull(pointCloud)
fmt.Println(convexHull)
```

##### Returns

```text
[Point[(3, -6)] Point[(6, -2)] Point[(10, 4)] Point[(6, 11)] Point[(-3, 10)] Point[(-6, 8)] Point[(-10, 3)] Point[(-3, -3)]]
```

##### Shown Visually

###### Input

![A visual representation of the example input data; a cloud of points.](img/Point.ConvexHull.Example.input.png "ConvexHull Example Input")

###### Output

![A visual representation of the example output data; a cloud of points.](img/Point.ConvexHull.Example.output.png "ConvexHull Example Output")

Note, the points inside the convex hull are **NOT** included in the output slice, as can be seen from the textual output.

---

### `EnsureClockwise`

```go
func EnsureClockwise[T SignedNumber](points []Point[T])
```

`EnsureClockwise` ensures that a slice of points representing a polygon is ordered in a clockwise direction.

This function checks the orientation of the points based on the signed area of the polygon created by the slice of points.

If the signed area is positive, indicating a counterclockwise orientation, the function reverses the order of the points (in-place) to make them clockwise. If the points are already clockwise, no changes are made.

The [`slices.Reverse`](https://pkg.go.dev/slices#Reverse) function is used to reverse the order of the points.

#### Parameters

 - `points`: `[]Point[T]` - A slice of points representing the vertices of a polygon. The points are assumed to form a closed loop or define a valid polygon.

#### Behavior

 - Calculates the signed area of the polygon using `SignedArea2X`.
 - If the signed area is positive (counterclockwise orientation), reverses the order of the points.
 - If the signed area is negative or zero (already clockwise or degenerate polygon), does nothing.

#### Notes

 - This function modifies the input slice of points in place.
 - A zero area polygon is considered already clockwise and is left unchanged.

#### Example

```go
points := []geom2d.Point[int]{
    geom2d.NewPoint(0, 0),
    geom2d.NewPoint(4, 0),
    geom2d.NewPoint(4, 4),
    geom2d.NewPoint(0, 4),
} // Points are given in counter-clockwise order
geom2d.EnsureClockwise(points)
// Points are now ordered in a clockwise direction.
```

##### Returns

```text
[Point[(0, 4)] Point[(4, 4)] Point[(4, 0)] Point[(0, 0)]]
```

---

### `EnsureCounterClockwise`

```go
func EnsureCounterClockwise[T SignedNumber](points []Point[T])
```

`EnsureCounterClockwise` ensures that a slice of points representing a polygon is ordered in a counterclockwise direction.

This function checks the orientation of the points based on the signed area of the polygon.

If the signed area is negative, indicating a clockwise orientation, the function reverses the order of the points (in-place) to make them counterclockwise. If the points are already counterclockwise, no changes are made.

The [`slices.Reverse`](https://pkg.go.dev/slices#Reverse) function is used to reverse the order of the points.

#### Parameters

 - `points`: `[]Point[T]` - A slice of points representing the vertices of a polygon. The points are assumed to form a closed loop or define a valid polygon.

#### Behavior

 - Calculates the signed area of the polygon using `SignedArea2X`.
 - If the signed area is negative (clockwise orientation), reverses the order of the points.
 - If the signed area is positive or zero (already counterclockwise or degenerate polygon), does nothing.

#### Notes

 - This function modifies the input slice of points in place.
 - A zero area polygon is considered already counterclockwise and is left unchanged.

#### Example

```go
points := []geom2d.Point[int]{
geom2d.NewPoint(0, 0),
geom2d.NewPoint(0, 4),
geom2d.NewPoint(4, 4),
geom2d.NewPoint(4, 0),
} // Points are given in clockwise order
geom2d.EnsureCounterClockwise(points)
// Points are now ordered in a counter-clockwise direction.
fmt.Println(points)
```

##### Returns

```text
[Point[(4, 0)] Point[(4, 4)] Point[(0, 4)] Point[(0, 0)]]
```

---

### `Orientation`

```go
func Orientation[T SignedNumber](p0, p1, p2 Point[T]) PointOrientation
```

`Orientation` determines the relative orientation of three points: p0, p1, and p2.

It calculates the signed area of the triangle formed by these points to determine if the points make a counterclockwise turn, a clockwise turn, or are collinear. This method is widely used in computational geometry to classify point arrangements in polygon and convex hull algorithms.

#### Parameters
 - `p0`, `p1`, `p2`: The three points for which the orientation is determined.

#### Returns

 - `PointOrientation`: A constant indicating the relative orientation of the points:
   - `PointsCounterClockwise` if the points form a counterclockwise turn,
   - `PointsClockwise` if the points form a clockwise turn,
   - `PointsCollinear` if the points are collinear (lie on a single line).

#### Example

```go
package main

import (
	"fmt"
	"geom2d"
)

func strPointOrientation(o geom2d.PointOrientation) string {
	switch o {
	case geom2d.PointsClockwise:
		return "clockwise"
	case geom2d.PointsCollinear:
		return "collinear"
	case geom2d.PointsCounterClockwise:
		return "counter-clockwise"
	default:
		panic("impossible")
	}
}

func main() {
	p0 := geom2d.NewPoint(0, 0)
	p1 := geom2d.NewPoint(4, 0)
	p2 := geom2d.NewPoint(4, 4)
	p3 := geom2d.NewPoint(8, 8)
	
	fmt.Println(strPointOrientation(geom2d.Orientation(p0, p1, p2))) // counter-clockwise
	fmt.Println(strPointOrientation(geom2d.Orientation(p0, p2, p1))) // clockwise
	fmt.Println(strPointOrientation(geom2d.Orientation(p0, p2, p3))) // collinear
}
```

---

### `RelativeAngle`

```go
func RelativeAngle[T SignedNumber](A, B Point[T], O ...Point[T]) (radians float64)
```

`RelativeAngle` calculates the angle in radians between two points, `A` and `B`, relative to an optional origin `Point` `O`.

This angle is measured from the origin to the line segments connecting `A` and `B`.

If no origin is provided, the function defaults to using the point `(0, 0)` as the origin.

#### Parameters

 - `A`: The first `Point` forming one side of the angle.
 - `B`: The second `Point` forming the other side of the angle.
 - `O`: An optional origin `Point`. If not provided, the origin defaults to `(0, 0)`.

#### Returns

 - `radians`: `float64` - The angle between points `A` and `B` relative to the origin, in radians.

#### Example

```go
A := NewPoint(1, 0)
B := NewPoint(0, 1)
radians := RelativeAngle(A, End) // radians is π/2 (90 degrees) for a right angle
```

---

### `RelativeCosineOfAngle`

```go
func RelativeCosineOfAngle[T SignedNumber](A, B Point[T], O ...Point[T]) float64
```

`RelativeCosineOfAngle` calculates the cosine of the angle between two points, `A` and `B`, relative to an optional origin `Point` `O`.

This function returns the cosine of the angle directly, avoiding the computationally costly [`math.Acos`](https://pkg.go.dev/math#Acos) calculation, which can improve performance in applications where only the cosine value is needed.

#### Parameters

 - `A`: The first `Point` forming one side of the angle.
 - `B`: The second `Point` forming the other side of the angle.
 - `O`: An optional origin `Point`.
   - If not provided, the origin defaults to `(0, 0)`.

#### Returns

 - `float64`: The cosine of the angle between points `A` and `B` relative to the origin.

#### Example

```go
A := NewPoint(1, 0)
B := NewPoint(0, 1)
cosine := RelativeCosineOfAngle(A, B) // cosine is 0 for a 90-degree angle
```

#### Note

 - This function does not currently handle division by zero errors. If either vector OA or OB has zero length, division by zero could occur. Consider adding validation if needed in such cases.

#### Why Would Anyone Just Need The Cosine?

By using the cosine of the angle, you can determine not just the relative angle but also its directionality and magnitude in terms of alignment. Here's why someone might want this:

1. Efficient Angle Comparison

   Instead of calculating the actual angle using trigonometric functions (which are computationally expensive), you can compare the cosine of angles directly. Since the cosine function is monotonic between 0 and π, you can use the cosine values to determine:
    - If the vectors are pointing in the same direction (cos(θ) ≈ 1).
    - If the vectors are orthogonal (cos(θ) ≈ 0).
    - If the vectors are pointing in opposite directions (cos(θ) ≈ -1).

2. Avoiding Floating-Point Inaccuracies

   Computing the cosine of the angle avoids potential inaccuracies associated with computing the angle itself (e.g., due to limited precision when converting radians to degrees or vice versa).

3. Applications in Sorting

   If you are sorting points or vectors relative to a reference direction, you can use `RelativeCosineOfAngle` to order them based on their angular relationship. This is particularly useful in computational geometry tasks like:
    - Constructing a convex hull.
    - Ordering vertices for polygon operations.

4. Determining Vector Orientation

   You can use the cosine value to determine the degree of alignment between two vectors, which is helpful in:
    - Physics simulations (e.g., checking if a force vector aligns with a velocity vector).
    - Rendering graphics (e.g., checking the alignment of a surface normal with a light source).

5. Geometric Insight

   In geometry, understanding the relative cosine helps in:
    - Classifying angles (acute, obtuse, or right) without explicitly calculating them.
    - Performing dot product-based calculations indirectly, as cos(θ) is derived from the dot product normalized by the vectors' magnitudes.

---

### `SignedArea2X`

```go
func SignedArea2X[T SignedNumber](points []Point[T]) T
```

`SignedArea2X` computes twice the signed area of a polygon defined by the given points.

The function calculates the signed area of the polygon using the [Shoelace Formula](https://en.wikipedia.org/wiki/Shoelace_formula), adapted to sum the areas of triangles formed by consecutive points. The result is twice the actual signed area, which avoids introducing fractional values, avoids a costly call to [`math.Sqrt`](https://pkg.go.dev/math#Sqrt), and simplifies calculations with integer-based coordinate types.

A positive signed area indicates that the points are ordered counterclockwise, while a negative signed area indicates clockwise order. This function is commonly used to determine the orientation of a polygon or to compute its area efficiently.

#### Parameters

 - `points`: A slice of `Point` values representing the vertices of the polygon in order. The polygon is assumed to be closed, meaning the first point connects to the last point.

#### Returns

 - The signed area multiplied by 2 (hence "2X").
 - Returns 0 if the number of points is fewer than 3, as a valid polygon cannot be formed.

#### Example

```go
points := []geom2d.Point[int]{
    geom2d.NewPoint(0, 0),
    geom2d.NewPoint(4, 0),
    geom2d.NewPoint(4, 3),
}
signedArea := geom2d.SignedArea2X(points)
fmt.Println(signedArea) // Output: 12 (twice the signed area)
```

#### Notes

 - The function assumes the input points form a simple polygon (no self-intersections).
 - If the points are not in order, the result may not represent the true orientation or area of the intended polygon.
