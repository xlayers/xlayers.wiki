# Style Parsing

At the root of the [src/app/editor/viewer](https://github.com/xlayers/xlayers/tree/develop/packages/xlayers/src/app/editor/viewer) we can find several UI components of the preview and the core project reside inside [src/app/editor/viewer/lib](https://github.com/xlayers/xlayers/tree/develop/packages/xlayers/src/app/editor/viewer/lib) which are the style Sketch AST to CSS parser.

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

**TODO(shikanime): Doc work in progress**

In SketchApp context every element are "shape/solid/form". Every "curvePoint" will have the coordinate of a point as "{x, y}" and parameters about the curve.

## Curve

The curve is based on Bezier Curves which contain 4 points:

```javascript
{
  // ...
  "points": [{
    "_class": "curvePoint",
    "cornerRadius": 0,
    "curveFrom": "{0.77614237490000004, 1}",
    "curveMode": 2,
    "curveTo": "{0.22385762510000001, 1}",
    "hasCurveFrom": true,
    "hasCurveTo": true,
    "point": "{0.5, 1}"
  }, {
    "_class": "curvePoint",
    "cornerRadius": 0,
    "curveFrom": "{0.77614237490000004, 1}",
    "curveMode": 2,
    "curveTo": "{0.22385762510000001, 1}",
    "hasCurveFrom": true,
    "hasCurveTo": true,
    "point": "{0.5, 1}"
  }]
  // ...
}
```
