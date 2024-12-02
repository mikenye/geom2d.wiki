# LineSegment

## Overview

The `LineSegment` type in the `geom2d` library represents a straight line segment between two points in a two-dimensional plane. It is a fundamental geometric primitive that serves as a building block for many higher-level operations, including intersection detection, distance calculations, and transformations.

The `LineSegment` type includes a variety of methods and utilities to simplify working with line segments. These methods are designed with a focus on precision, flexibility, and adherence to mathematical principles, supporting both generic types and robust computational geometry operations.

**Common Use Cases**

 - Checking geometric relationships between line segments (e.g., collinear, intersecting).
 - Performing transformations such as scaling or reflection.
 - Computing distances or projections for point-to-line relationships.
 - Building higher-order geometric structures like polygons and polytrees.

## Creation

### `NewLineSegment`

```go
func NewLineSegment[T SignedNumber](start, end Point[T]) LineSegment[T]
```

`NewLineSegment` creates a new line segment from a `start` [`Point`](Point.md) and an `end` [`Point`](Point.md).

This constructor function initializes a `LineSegment` with the specified starting and ending points. The generic type parameter `T` must satisfy the `SignedNumber` constraint, allowing various numeric types (such as `int` or `float64`) to be used for the segment’s coordinates.

#### Parameters

 - `start`: `Point[T]` - The starting [`Point`](Point.md) of the line segment.
 - `end`: `Point[T]` - The ending [`Point`](Point.md) of the line segment.

#### Returns

 - `LineSegment[T]` - A new line segment defined by the `start` and `end` points.

#### Example

```go
// Create a line segment with generic type parameter int, from (0,0) to (3,4)
segment := geom2d.NewLineSegment(geom2d.NewPoint(0, 0), geom2d.NewPoint(3, 4))

fmt.Println(segment)
// Outputs: "LineSegment[(0, 0) -> (3, 4)]"
```

---

## Accessors

### `End`

```go
func (AB LineSegment[T]) End() Point[T]
```

`End` returns the ending [`Point`](Point.md) of the `LineSegment`.

This function provides access to the ending [`Point`](Point.md) of the `LineSegment` `AB`, typically representing the endpoint of the segment.

---

### `Length`

`Length` calculates the length of the line segment.

This function computes the distance between the starting point and the ending point of the line segment `AB`, using the Euclidean distance formula.

#### Returns

 - `float64`: The length of the line segment.

---

### `Midpoint`

```go
func (AB LineSegment[T]) Midpoint() Point[float64]
```

`Midpoint` calculates the midpoint of the line segment.

This function finds the midpoint by averaging the `x` and `y` coordinates of the start and end points. The result is returned as a [`Point[float64]`](Point.md), regardless of the segment’s original coordinate type, ensuring precision.

#### Returns

 - [`Point[float64]`](Point.md): The midpoint of the line segment as a point with floating-point coordinates.

---

### `Points`

```go
func (AB LineSegment[T]) Points() []Point[T]
```

`Points` returns the two endpoints of the line segment as a slice of Points. The order of the points is `[start, end]`.

#### Returns

 - `[]Point[T]`: A slice containing the start and end points of the line segment.

---

### `Start`

```go
func (AB LineSegment[T]) Start() Point[T]
```

`Start` returns the starting point of the `LineSegment`.

This function provides access to the starting point of the line segment `AB`, typically representing the beginning of the segment.

---

### `String`

```go
func (AB LineSegment[T]) String() string
```

`String` returns a formatted string representation of the line segment for debugging and logging purposes.

The string representation includes the coordinates of the `start` and `end` points in the format: `LineSegment[(x1, y1) -> (x2, y2)]`, where `(x1, y1)` are the coordinates of the `start` point, and `(x2, y2)` are the coordinates of the `end` point.

#### Returns

 - string - A string representing the line segment's `start` and `end` coordinates.

#### Example

```go
segment := geom2d.NewLineSegment(geom2d.NewPoint(1, 1), geom2d.NewPoint(4, 5))
fmt.Println(segment)
// Output: "LineSegment[(1, 1) -> (4, 5)]"
```

---

## Transformation

### `Reflect`

```go
func (AB LineSegment[float64]) Reflect(axis ReflectionAxis, line ...LineSegment[float64]) LineSegment[float64]
```

`Reflect` reflects the line segment across the specified axis or custom line.

#### Parameters

 - `axis`: `ReflectionAxis` - The axis or line to reflect across (`ReflectAcrossXAxis`, `ReflectAcrossYAxis`, or `ReflectAcrossCustomLine`).
 - `line`: Optional `LineSegment[float64]` - The line segment for `ReflectAcrossCustomLine` reflection.

#### Returns

 - `LineSegment[float64]` - A new line segment where both endpoints are reflected accordingly.

#### Examples

##### `ReflectAcrossXAxis`

```go
// Create the line segment to reflect
AB := geom2d.NewLineSegment(
    geom2d.NewPoint[float64](2, 3),
    geom2d.NewPoint[float64](5, 7),
)

// Reflect across the x-axis
reflected := AB.Reflect(geom2d.ReflectAcrossXAxis)

// Reflected Line Segment: LineSegment[(2, -3) -> (5, -7)]
```

##### `ReflectAcrossCustomLine`

```go
// Create the line segment to reflect
AB := geom2d.NewLineSegment(
    geom2d.NewPoint[float64](2, 3),
    geom2d.NewPoint[float64](5, 7),
)

// Define the custom reflection axis as a diagonal line y = x
customAxis := geom2d.NewLineSegment(
    geom2d.NewPoint[float64](0, 0),
    geom2d.NewPoint[float64](1, 1),
)

// Reflect across the custom line
reflected := AB.Reflect(geom2d.ReflectAcrossCustomLine, customAxis)

// Reflected Line Segment: LineSegment[(3, 2) -> (7, 5)]
```

---

### `Rotate`

```go
func (AB LineSegment[T]) Rotate(pivot Point[T], radians float64) LineSegment[float64]
```

`Rotate` rotates the `LineSegment` around a given pivot point by a specified angle in radians.

#### Parameters

- `pivot`: [`Point[T]`](Point.md) - The point around which to rotate the line segment.
 - `radians`: `float64` - The rotation angle in radians.

#### Returns

 - `LineSegment[float64]` - A new line segment representing the rotated position.

---

### `Scale`

```go
func (AB LineSegment[T]) Scale(origin ScaleOrigin, factor float64) LineSegment[float64]
```

`Scale` scales the line segment by a given factor from a specified origin point.

#### Parameters

 - `origin`: `ScaleOrigin` - The point from which to scale (`ScaleFromStart`, `ScaleFromEnd`, or `ScaleFromMidpoint`).
 - `factor`: `float64` - The scaling factor.

#### Returns
 - `LineSegment[float64]` - A new line segment scaled relative to the specified origin.

---

## Type Conversion

### `AsFloat`

```go
func (AB LineSegment[T]) AsFloat() LineSegment[float64]
```

`AsFloat` converts the line segment to a `LineSegment[float64]` type.

This function converts both endpoints of the line segment `AB` to [`Point[float64]`](Point.md) values, creating a new line segment with floating-point coordinates. It is useful for precise calculations where floating-point accuracy is needed.

#### Returns

 - `LineSegment[float64]` - The line segment with both endpoints converted to `float64`.

---

### `AsInt`

```go
func (AB LineSegment[T]) AsInt() LineSegment[int]
```

`AsInt` converts the line segment to a `LineSegment[int]` type.

This function converts both endpoints of the line segment `AB` to [`Point[int]`](Point.md) by truncating any decimal places. It is useful for converting a floating-point line segment to integer coordinates without rounding.

#### Returns

 - `LineSegment[int]` - The line segment with both endpoints converted to integer coordinates by truncation.

---

### `AsIntRounded`

```go
func (AB LineSegment[T]) AsIntRounded() LineSegment[int]
```

`AsIntRounded` converts the line segment to a `LineSegment[int]` type with rounded coordinates.

This function converts both endpoints of the line segment `AB` to [`Point[int]`](Point.md) by rounding each coordinate to the nearest integer. It is useful when you need to approximate the segment’s position with integer coordinates while minimizing the rounding error.

#### Returns

 - `LineSegment[int]` - The line segment with both endpoints converted to integer coordinates by rounding.

---

## Relationships to Other Types

### `AddLineSegment`

```go
func (AB LineSegment[T]) AddLineSegment(CD LineSegment[T]) LineSegment[T]
```

`AddLineSegment` adds the start and end points of another line segment to this one.

This method performs an element-wise addition, where the `start` and `end` points of the `other` line segment are added to the corresponding `start` and `end` points of the current line segment.

#### Parameters

 - `CD`: `LineSegment[T]` - The line segment to add to the current one.

#### Returns

 - `LineSegment[T]` - A new line segment where each endpoint is the sum of the corresponding endpoints.

#### Example

```go
segment1 := geom2d.NewLineSegment(geom2d.NewPoint(1, 1), geom2d.NewPoint(4, 5))
segment2 := geom2d.NewLineSegment(geom2d.NewPoint(2, 3), geom2d.NewPoint(1, 2))
result := segment1.AddLineSegment(segment2) // `result` will be a new segment from (3, 4) to (5, 7)
```

---

### `AddVector`

`AddVector` translates the `LineSegment` by adding a given vector (as a [`Point`](Point.md)) to both the start and end points.

This method moves the line segment by the specified vector, effectively shifting both endpoints by the vector’s coordinates. It’s useful for translating the entire segment in a given direction.

#### Parameters

 - `v`: [`Point[T]`](Point.md) - The vector to add to both endpoints of the segment.

#### Returns

 - `LineSegment[T]` - A new line segment translated by the given vector.

#### Example

```go
segment := geom2d.NewLineSegment(geom2d.NewPoint(1, 1), geom2d.NewPoint(4, 5))
translated := segment.AddVector(geom2d.NewPoint(2, 3)) // `translated` will be a new segment from (3, 4) to (6, 8)
```

---

### `DistanceToLineSegment`

```go
func (AB LineSegment[T]) DistanceToLineSegment(CD LineSegment[T]) float64
```

`DistanceToLineSegment` calculates the minimum distance between two line segments, `AB` and `CD`.

If the segments intersect or touch at any point, the function returns `0`, as the distance is effectively zero. Otherwise, it calculates the shortest distance by considering distances between segment endpoints and the perpendicular projections of each endpoint onto the opposite segment.

#### Parameters

 - `CD`: `LineSegment[T]` - The line segment to compare with `AB`.

#### Returns

 - `float64`: The minimum distance between the two segments. If the segments intersect or touch, this value is `0`.

The function converts the segments to `float64` for precise calculations, checks the intersection status, and computes distances in three main parts:

 1. Direct distances between endpoints of `AB` and `CD`.
 2. Perpendicular projections of each endpoint onto the opposite segment.
 3. Tracks the minimum distance among all calculations and returns this value.

#### Example

```go
segmentAB := geom2d.NewLineSegment(geom2d.NewPoint(0, 0), geom2d.NewPoint(2, 2))
segmentCD := geom2d.NewLineSegment(geom2d.NewPoint(3, 3), geom2d.NewPoint(5, 5))
distance := segmentAB.DistanceToLineSegment(segmentCD) // `distance` ≈ 1.4142135623730951
```

---

### `DistanceToPoint`

```go
func (AB LineSegment[T]) DistanceToPoint(p Point[T]) float64
```

`DistanceToPoint` calculates the orthogonal distance from the specified Point `p` to the LineSegment `AB`. This distance is determined by projecting the [`Point`](Point.md) `p` onto the `LineSegment` and measuring the distance from `p` to the projected [`Point`](Point.md).

Returns the distance as a `float64`.

The function first computes the projection of `p` onto the line segment defined by the endpoints of `l`. It then converts the original point `p` to a [`Point[float64]`](Point.md) to ensure accurate distance calculation, as the DistanceToPoint function operates on float64 points.

---

### `Eq`

```go
func (AB LineSegment[T]) Eq(CD LineSegment[T]) bool
```

`Eq` checks if two LineSegments are equal by comparing their start and end [`Points`](Point.md).

This method returns true if both the `start` and `end` points of the current line segment (`AB`) are equal to the corresponding `start` and `end` points of the `CD` line segment.

Equality is determined based on the [`Eq` method of the `Point`](Point.md#eq) type.

#### Parameters

 - `CD`: `LineSegment[T]` - The `LineSegment` to compare with the current `LineSegment`.

#### Returns

 - `bool` - Returns `true` if both line segments have identical start and end points, and `false` otherwise.

#### Example

```go
segment1 := geom2d.NewLineSegment(geom2d.NewPoint(1, 1), geom2d.NewPoint(4, 5))
segment2 := geom2d.NewLineSegment(geom2d.NewPoint(1, 1), geom2d.NewPoint(4, 5))
equal := segment1.Eq(segment2) // equal is true
```

---

### `IntersectsLineSegment`

```go
func (AB LineSegment[T]) IntersectsLineSegment(CD LineSegment[T]) bool
```

`IntersectsLineSegment` checks whether there is any intersection or overlap between `LineSegment` `AB` and LineSegment `CD`.

This function returns true if segments `AB` and `CD` have an intersecting spatial relationship, such as intersection, overlap, containment, or endpoint coincidence. It leverages the `RelationshipToLineSegment` function to determine if the relationship value is greater than `LSRMiss`, indicating that the segments are not fully disjoint.

#### Parameters

 - `CD`: `LineSegment[T]` - The line segment to compare with `AB`.

#### Returns

 - `bool` - Returns `true` if `AB` and `CD` intersect, overlap, or share any form of intersecting relationship, and `false` if they are completely disjoint.

#### Example

```go
segmentAB := geom2d.NewLineSegment(geom2d.NewPoint(0, 0), geom2d.NewPoint(2, 2))
segmentCD := geom2d.NewLineSegment(geom2d.NewPoint(1, 1), geom2d.NewPoint(3, 3))
intersects := segmentAB.IntersectsLineSegment(segmentCD) // intersects is true
```

---

### `IntersectionPoint`

```go
func (AB LineSegment[T]) IntersectionPoint(CD LineSegment[T]) (Point[float64], bool)
```

`IntersectionPoint` calculates the intersection point between two line segments, if one exists.

This method checks if the `LineSegment` `AB` and LineSegment `CD` intersect within their boundaries and, if so, calculates and returns the intersection point. If the segments do not intersect or are parallel, it returns a zero-value [`Point`](Point.md) and `false`.

It uses the parametric form of the line segments to solve for intersection parameters `t` and `u`. If `t` and `u` are both in the range of 0 to 1, the intersection point lies within the bounds of both segments.

#### Parameters

 - `CD`: `LineSegment[T]` - The second line segment to check for an intersection.

#### Returns

 - [`Point[T]`](Point.md): The intersection point.
 - `bool`:
   - If `true`, the first element is the intersection point.
   - If `false`, there is no intersection within the segments’ bounds or the segments are parallel.

#### Example

```go
// Create two line segments
AB := geom2d.NewLineSegment(
    geom2d.NewPoint[float64](1, 1),
    geom2d.NewPoint[float64](4, 4),
)
CD := geom2d.NewLineSegment(
    geom2d.NewPoint[float64](1, 4),
    geom2d.NewPoint[float64](4, 1),
)

// Find the intersection point
intersection, intersects := AB.IntersectionPoint(CD)

// intersects is true
// intersection is Point[(2.5, 2.5)]
```

---

### `RelationshipToLineSegment`

```go
func (AB LineSegment[T]) RelationshipToLineSegment(CD LineSegment[T]) LineSegmentsRelationship
```

`RelationshipToLineSegment` determines the spatial relationship between two line segments, `AB` and `CD`.

This function evaluates the relationship between two line segments, `AB` and `CD`, by checking for endpoint coincidences, intersections, collinear relationships, and containment. It returns a `LineSegmentsRelationship` constant that describes the exact relationship between the segments, such as intersection, partial overlap, or full containment.

#### Parameters

 - `CD`: `LineSegment[T]` - The line segment to compare with `AB`.

#### Returns

 - `LineSegmentsRelationship` - A constant that describes the relationship between segments `AB` and `CD`. Possible return values:
   - `LSRCollinearDisjoint`: The segments are collinear but do not overlap or touch at any point.
   - `LSRMiss`: The segments are not collinear, disjoint, and do not intersect, overlap, or touch at any point.
   - `LSRIntersects`: The segments intersect at a unique point that is not an endpoint.
   - `LSRAeqC`, `LSRAeqD`, `LSRBeqC`, `LSRBeqD`: An endpoint of `AB` coincides with an endpoint of `CD`. For example, `LSRAeqC` indicates that point `A` of `AB` coincides with point `C` of `CD`.
   - `LSRAonCD`, `LSRBonCD`, `LSRConAB`, `LSRDonAB`: One endpoint of one segment lies on the other segment without the segments being collinear. For example, `LSRAonCD` indicates that point `A` of `AB` lies on segment `CD`.
   - `LSRCollinearAonCD`, `LSRCollinearBonCD`: The segments are collinear with partial overlap where one endpoint of one segment lies on the other. For example, `LSRCollinearAonCD` means point `A` of `AB` lies on `CD` with collinearity.
   - `LSRCollinearABinCD`: The entire segment `AB` is contained within segment `CD`.
   - `LSRCollinearCDinAB`: The entire segment `CD` is contained within segment `AB`. 
   - `LSRCollinearEqual`: The segments `AB` and `CD` are exactly equal, sharing both endpoints in the same locations.

#### Interpreting `LineSegmentsRelationship`

The `LineSegmentsRelationship` enum is designed to categorise the geometric relationship between two line segments. Each possible relationship is assigned a distinct value, and these values are structured to allow simple checks for common scenarios.

##### Numeric Values

 - **Non-Intersection Cases**: Any relationship where the segments do not intersect (e.g., `LSRCollinearDisjoint` or `LSRMiss`) are assigned a value of 0 or less.
 - **Intersection Cases**: Any relationship where the segments intersect, overlap, or share endpoints is assigned a value of greater than 0.

##### Practical Usage

You can use this numeric structure for quick checks without needing to compare against specific enum values:

###### Testing for Intersection:

```go
if relationship > 0 {
    fmt.Println("The segments intersect or overlap.")
}
```

###### Testing for Disjointedness:

```go
if relationship <= 0 {
    fmt.Println("The segments are disjoint and do not intersect.")
}
```

This approach simplifies the logic for common use cases, while still allowing detailed handling of specific relationships if needed.

The term disjointedness (or simply disjoint) refers to segments that do not intersect, overlap, or touch at any point. See the detailed enum definitions for a breakdown of specific relationships.

#### Examples

##### Intersecting Line Segments

```go
// Define two intersecting line segments
AB := geom2d.NewLineSegment(
    geom2d.NewPoint[float64](1, 1),
    geom2d.NewPoint[float64](4, 4),
)
CD := geom2d.NewLineSegment(
    geom2d.NewPoint[float64](1, 4),
    geom2d.NewPoint[float64](4, 1),
)

// Determine their relationship
relationship := AB.RelationshipToLineSegment(CD)

// relationship = LSRIntersects
```

##### Parallel Line Segments

```go
AB := geom2d.NewLineSegment(
    geom2d.NewPoint[float64](0, 0),
    geom2d.NewPoint[float64](4, 4),
)
CD := geom2d.NewLineSegment(
    geom2d.NewPoint[float64](0, 1),
    geom2d.NewPoint[float64](4, 5),
)

// Determine their relationship
relationship := AB.RelationshipToLineSegment(CD)

// relationship = LSRMiss
```

##### Overlapping Line Segments

```go
AB := geom2d.NewLineSegment(
    geom2d.NewPoint[float64](1, 1),
    geom2d.NewPoint[float64](4, 4),
)
CD := geom2d.NewLineSegment(
    geom2d.NewPoint[float64](2, 2),
    geom2d.NewPoint[float64](3, 3),
)

// Determine their relationship
relationship := AB.RelationshipToLineSegment(CD)

// relationship = LSRCollinearCDinAB
```

---

### `SubLineSegment`

```go
func (AB LineSegment[T]) SubLineSegment(CD LineSegment[T]) LineSegment[T]
```

`SubLineSegment` subtracts the start and end points of another `LineSegment` from this one.

This function performs an element-wise subtraction, where the `start` and `end` points of the `other` line segment are subtracted from the corresponding `start` and `end` points of the current line segment.

#### Parameters

 - `CD`: `LineSegment[T]` - The line segment to subtract from the current one.

#### Returns

 - `LineSegment[T]` - A new line segment where each endpoint is the result of the element-wise subtraction.

---

### `SubVector`

```go
func (AB LineSegment[T]) SubVector(v Point[T]) LineSegment[T]
```

`SubVector` translates the `LineSegment` by subtracting a given vector from both the start and end points.

This function moves the line segment by the inverse of the vector, effectively shifting both endpoints in the opposite direction of the vector.

#### Parameters

 - `v`: [`Point[T]`](Point.md) - The vector to subtract from both endpoints of the segment.

#### Returns

 - `LineSegment[T]` - A new line segment translated by the inverse of the given vector.

---
