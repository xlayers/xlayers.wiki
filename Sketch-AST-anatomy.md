# Style Parsing

At the root of the [src/app/editor/viewer](https://github.com/xlayers/xlayers/tree/develop/packages/xlayers/src/app/editor/viewer) we can find several UI components of the preview and the core project reside inside [src/app/editor/viewer/lib](https://github.com/xlayers/xlayers/tree/develop/packages/xlayers/src/app/editor/viewer/lib) which are reside different type of Sketch AST parser and optimiser.

## Sketch file anatomy

A Sketch file (*.sketch) from version 49 is an archive with the following minimum content:

```text
.
+-- pages/
|   *.json
+-- previews/
|   +--preview.png
+-- meta.json
+-- user.json
```

The `meta.json` file describes the sketch project and referencing all pages files present under the pages folder by their hash in the "pagesAndArtboards" property.

```javascript
{
  // ...
  "pagesAndArtboards": {
    "*": {
      "name": "String",
      "artboards": {}
    }
  },
  // ...
}
```

The page file include a root object defining the page information and a recursive tree of layers providing a bunch of data and properties (position, styles, dimensions...) about the actual design produced by SketchApp.

```javascript
{
  "_class": "String",
  // ...
  "frame": {
    "_class": "String",
    "constrainProportions": "Boolean",
    "height": "Number",
    "width": "Number",
    "x": "Number",
    "y": "Number"
  },
  // ...
  "style": {
    "_class": "style",
    // ...
  },
  "layers": [{
    "_class": "group",
    // ...
    "layers": [{
      // ...
    }]
  }]
  // ...
}
```

# Solid Parsing

In the context of SketchApp, all elements are shape/solid/form or based on how you name it, which contain a set of  points describing each point position and curve parameters that will be described later.

```javascript
{
  // ...
  "points": [
    // ...
    {
      "_class": "curvePoint",
      // ...
      "point": "{Number, Number}"
    },
    // ...
  ]
  // ...
}
```

Each `cuvePoint` have at least the coordinate of the current point represented as `{x, y}` in the point field. Every point will be linked sequentially by these point in order they are declared in the points array.

## Curve

In some cases, the current point can be the beginning; the end of a Bezier curve or between several curves (polybezier).
To know if the point is part of the a curve we have the fields `hasCurve(From|To)` which are simple Boolean.
And the fields `curve(From|To)` applying the respective transform on the control points of the curve.

```javascript
{
  // ...
  "points": [
    // ...
    {
      "_class": "curvePoint",
      "curveFrom": "{Number, Number}",
      "curveMode": "Number",
      "curveTo": "{Number, Number}"
     // ...
    },
    // ...
  ]
  // ...
}
```
