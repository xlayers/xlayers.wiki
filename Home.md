# What is xLayers?

In development, particularly in web application or agile project management. We tend to create an evolutive design  in time to get an idea of how it would look like before the dev team starts implementing it in code. The goal of xLayers.app is to help designers to easily integrate and experiment their Sketchs against the real working application without relying on developers every-time by using xlayers.app's code generation feature.

# How does xlayers.app work?

xlayers.app have three separate components:

- Parser: responsible for the translation of the Sketch file into web readable CSS;
- Preview: a preview of the real world component using the parser output;
- CodeGen: consuming the same source as the preview but outputting code.

# For which frameworks xLayers generate code?

Currently xLayers generates code for following frameworks:
- [Angular](https://angular.io)
- [Vue](https://vuejs.org)
- [React](https://reactjs.org)
- [Web Components](https://www.webcomponents.org/introduction)
- [Stencil](https://stenciljs.com/)
- [LitElement](https://lit-element.polymer-project.org/)
- [Xamarin.Forms](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/)

We also have some open issues to add new framework support, which you may be willing to contribute :) :
- [add svelte code generation support](https://github.com/xlayers/xlayers/issues/89) 
- [add flutter code generation support](https://github.com/xlayers/xlayers/issues/244)
- [add Angular Element support](https://github.com/xlayers/xlayers/issues/244)

