
### Background
ReactJS introduced the world to declarative GUIs, but went awry by fussing over purity.

The simple fact is that powerful GUIs mean sharing state, because different widgets often reflect the same state; a "delete" button will be disabled or not even visible if nothing to delete has been selected.

React "props" were great for customizing reusable widgets, but not for passing around changing information as the user worked.

So they conceived Flux, which led to Redux, Vuex, and others. That worked, but was cumbersome and verbose.

### Omniscience
Matrix embraces the idea that complex applications are deeply interdependent, especially GUI applications. Matrix allows derived state to use arbitrary other state without restriction. 

> Well, cycles throw an exception, but we could work around that, if needed. We just have not needed it yet.

In the "Hello, Cells" intro, we deliberately stuck to one property of one widget, so no navigation to other widgets was needed.

To accomplish this Mission, you will use Matrix search utilities to find the state you need for one widget amongst the state of other widgets.