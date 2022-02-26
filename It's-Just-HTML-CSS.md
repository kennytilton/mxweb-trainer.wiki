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

Note that the function `helper/find-and-set` is not itself the onclick event handler. Instead, it _returns_ a function, the event handler.

So how can you complete this mission? As we said ^^^, you need to add a button right here.

The syntax for all mxWeb "tag" functions parallels that of HTML. Where HTML has: <tag attributes*>content</tag> mxWeb has: (tag {optional CLJS attributes map} content*). So to add a SPAN after +;;; --- your code here ----+, we might insert the code:

(span "Hi, Mom")
...or...
(span {:style "color:red;font-size:2em"
       :onclick (fn [e] (prn "onclick sees:" e))} "Hi, Mom!")

 