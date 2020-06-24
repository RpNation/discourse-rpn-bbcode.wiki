Methods determine how a tag get processed into HTML. Only certain methods works with other, and some with the proper ruler type. In general, method returns either a string of a HTML element (done in CSS naming scheme; see [[wrap|Rulers:-Methods#wrap]]) or is a function that returns a `token`. Here is a list of the ones we're aware of:
- [[wrap|Rulers:-Methods#wrap]]
- replace
- before
- after

See [[Structure of a Ruler|Rulers:-Overview#structure-of-a-ruler]] for how to make a Ruler

## Functions
For the simple way of doing methods, see [[wrap|Rulers:-Methods#wrap]]. Anyway, function allow for `tagInfo` and `content` processing. Here is an example:
```js
  ruler.push("ooc", {
    tag: "ooc",
    replace: function (state, tagInfo, content) {

      let token = state.push("div_open", "div", 1);
      token.attrs = [["class", "bbcode-ooc"]];

      state.push("div_open", "div", 1);

      token = state.push("text", "", 0);
      token.content = "OOC";

      state.push("div_close", "div", -1);

      token = state.push("text", "", 0);
      token.content = content;

      state.push("div_close", "div", -1);

      return true;
    }
  });
```

## Wrap
`wrap` is the simplest method. Here is an example:
```js
  md.inline.bbcode.ruler.push("highlight", {
    tag: "highlight",
    wrap: "span.bbcodeHighlight"
  });
```
Here `[highlight]text[/highlight]` becomes `<span class="bbcodeHighlight">text</span>`.

`wrap` in this use case is extremely simple, but not very useful. Here is a use case where it take an argument.
```js
sfadsf
```