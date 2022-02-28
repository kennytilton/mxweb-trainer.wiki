
### Background
ReactJS fell down on making state available to pure components.

Then they conceived Flux, which led to Redux, Vuex, and others. 

That worked, but was cumbersome and verbose.

Matrix embraces the idea that complex GUI applications are deeply interdependent, and allows derived state to use arbitrary other state without restriction. Well, cycles throw an exception, but we could work on that, if needed.

In the "Hello, Cells" intro, we deliberately stuck to one property of one widget, so no navigation to other widgets was needed.

To accomplish this Mission, you will use Matrix search utilities to find the state you need for one widget amongst the state of other widgets.