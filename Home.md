# What is xLayers?

In application development, especially in web development. We tend to create a design prototype to get an idea of what a feature would look like before the dev team starts implementing it. The goal of xLayers.app is to enable designers easily share their sketches with developers who can then benefit from the code generation feature of xlayers.app.

# How does xlayers.app work?

The core project features reside inside [src/app/editor/viewer/lib/](https://github.com/xlayers/xlayers/tree/develop/src/app/editor/viewer/lib).

At the root of the library we can find several UI components such as `SketchDropZone`, `SketchSettingContainer`, `SketchEditorContainer`, `SketchContainer` and `SketchTreeView`... These are simple components that compose the final editor UI.
