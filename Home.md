# geom2d

**geom2d** is a Go library for performing computational geometry operations. It provides robust and efficient primitives and algorithms for 2D geometric shapes, including:

* [**Points**](Point.md)
* [**Line Segments**](Linesegment.md)
* [**Circles**](Circle.md)
* [**Rectangles**](Rectangle.md)
* **Polygons** (via **PolyTree**)

The library is designed for use in applications such as graphics, CAD, GIS, and game development.

## Key Features

* **Utilises Generics**: Supports multiple numeric types (`int`, `float32`, `float64`), providing flexibility
* **Precision and Robustness**: Built to handle computational geometry challenges with precision.
* **Boolean Operations**: Supports union, intersection, and subtraction for polygons.
* **Transformations**: Offers methods to scale, rotate, and reflect geometric shapes.
* **Hierarchy**: Manage complex polygons with holes and islands using a tree-based structure.

## Getting Started

Start by installing the library in your Go project:

```bash
go get github.com/mikenye/geom2d
```

## Documentation

Explore the detailed documentation for each type and operation:

* [Point](Point.md)
* [LineSegment](Linesegment.md)
* [Circle](Circle.md)
* [Rectangle](Rectangle.md)
* PolyTree

## Examples

Learn how to use `geom2d` through practical examples:

* Basic Usage
* Boolean Polygon Operations
* Transformations

## Generics Overview for the Uninitiated

This library leverages Go's generics (introduced in Go 1.18) to support multiple numeric types, providing flexibility while maintaining type safety and performance. Generics allow functions, methods, and types to operate on different data types while using a single, reusable implementation.

The `geom2d` package makes extensive use of the [`SignedNumber`](SignedNumber.md) constraint, which ensures that only signed numeric types (e.g., int, float64) can be used in geometric computations. This design enables consistent and predictable behavior across all supported types.

For a detailed explanation of the `SignedNumber` constraint and its role in the library, see the [`SignedNumber`](SignedNumber.md) page.
