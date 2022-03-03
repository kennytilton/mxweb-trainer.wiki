In the [first mission](https://github.com/kennytilton/mxweb-trainer/wiki/It's-Just-HTML-CSS), we learned that mxWeb is just thinly wrapped HTML and CSS. Yawn. 

In this mission, we learn how to leverage the `Matrix` reactive engine to make applications dynamic. Effortlessly. No Flux-pattern required. 

Yay.

### lesson objective
> Achieving simple GUI dynamism by using simple, reactive Matrix `Cells`.

### background
This mission starter code already includes a working, reactive example: a DOM clock updating "magically" as the CLJS clock time gets reset under user control. The "magic" is just mxWeb internals piping state change:
* _from_ MX proxy DIV and SPAN objects
* _to_ the actual DOM.

mxWeb is a hefty example of wrapping non-reactive things in what we call "glue code", so those things will play well with reactive app code. We do this simply because reactive systems are so easy to build, so reliable, and so flexible; we want to use reactivity everywhere, but we need existing mechanisms to play along.

Wrapping things ourselves is straightforward, and we will do so in a later mission.

### mission requirement
Run the application and inspect the view. It will be something like this.

Modify each handler argument to `target-toggle` so that clicking a toggler changes the tree node with the same border color to be filled solid.

To complete this mission, we need to add a classic "Hello, world" example provided by reactive GUI libraries: a counter widget that simply counts when clicked, or when some button is clicked.

This mission is of the simpler kind; it does not involve more than one widget. (That comes next.)

The counter should:
* be a button;
* the button label show how many times it has been clicked...
  ** ...so it should start at zero;
* the counter should be DOM-disabled when the count gets to three;
* once disabled, the button label should show that it has maxxed out.

The source code for this mission panel is [here](https://github.com/kennytilton/mxweb-trainer/blob/main/cljs/src/main/mxweb_trainer/mission/cells_intro.cljs).

Our new code goes where we see the comment, "Your code here."

Comments in the code will help you complete this mission.