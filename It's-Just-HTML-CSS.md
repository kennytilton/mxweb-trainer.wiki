# Mission Instructions
### lesson objective
> `mxWeb` is just thinly wrapped HTML\CSS.

### background
`mxWeb` syntax parallels HTML syntax.

* HTML tags such as `DIV` and `SPAN` are mxWeb functions `div` and `span`;
* HTML tag syntax mirrors mxWeb function signatures:
  * HTML: <_tag_ _attributes_\*> _content_* </_tag_>
  * mxWeb: (_tag_ {_HTML-attributes\*_} {_custom-attributes*_} _content_*)

### mission requirement
To complete this mission, we need to add one button to the "It's Just HTML" mission panel, with an `onclick` handler which will be provided.

The source code for this mission panel is [here](https://github.com/kennytilton/mxweb-trainer/blob/main/cljs/src/main/mxweb_trainer/mission/just_html.cljs).

Our new code goes where we see the comment, "Your code here."

> You will see a lot of extra code just to show off a bit, including snazzy reactive code, none of which will make a lot of sense yet. Please ignore, or explore if interested in where we are headed with reactive programming.

### writing the button code
Some hints. In HTML, we would write the pseudo-code:

```
<button onclick=helper/find-and-set("dum-dum", "success", true)()>
   Accomplish Mission
</button>
```

Note that the function `helper/find-and-set` is not itself the `onclick` event handler. Instead, it _returns_ the needed event handler, so we have to call it.

> We have to call `helper/find-and-set`!

Another hint. A "hello, world" exercise might be to add a simpler bit of mxWeb DOM. Find "Your buttin code here" in the [source](https://github.com/kennytilton/mxweb-trainer/blob/main/cljs/src/main/mxweb_trainer/mission/just_html.cljs) and add:

```
(span "Hi, Mom")
```

A second warm-up exercise:
```
(span {:style "color:red;font-size:2em"
       :onclick (fn [e] (prn "onclick sees:" e))} "Hi, Mom!")
```

So now just translate the HTML in the first hint based on the examples in the second hint, and accomplish your first mission.

### Tech notes for the reactive cognoscenti
1. The mxWeb programmer does not need to think about so-called "view functions", or dividing their view hierarchies up into reasonable sized chunks; mxWeb manages each DOM element separately. Even where we see a `(div ...)` with many children, behind the scenes mxWeb maintains each DOM node separately, so a change, say, to the `disabled` attribute of a child element in a large tree never requires any more code than directly altering that attribute of that DOM element.
2. Put differently, mxWeb does not involve VDOM. Long-lived _proxy_ CLJS or JS objects are created and stay around to manage their DOM counterparts.
