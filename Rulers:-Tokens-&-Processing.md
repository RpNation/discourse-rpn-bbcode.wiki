Tokens are the workhorse of the entire extension. Simply put, they determine the HTML output that will conform to the specified [[method|Rulers:-Methods]]. Unfortunately, we're still not completely aware of what a token can and can't do, but we'll cover everything we know for certain.

But first, let us start with passing tokens, as well as relevant tag components into a function. See [[Dissection of a Tag|Rulers%3A-Overview#dissection-of-a-tag]] for descriptions of `tag`, `tagInfo`, and `content`.

## Method Functions
Functions can be made to process the tag, the tag arguments, and even the tag contents, providing far more flexibility than just outputting a simple HTML element + class (see [[wrap|Rulers%3A-Methods#wrap]]). Here are the two types of functions that can be made.
```js
    method: function (token,[tagInfo, content]) {
    ...
    }
or
    method: function (startToken, endToken,[tagInfo, content]) {
    ...
    }
```
Each function 