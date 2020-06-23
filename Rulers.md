Rulers in the markdown-it extension are split into two general types: Inline and Block level. The order of parsing is Block Level > Inline Level. This leaves the engine with the annoying quirks of not being able to put block level tags inside inline level.

## Structure of a Ruler
Here is an example of a tag and its ruler, specifically a block level ruler with `replace`:
```
[print=line]
text
[/print]
```  
```js
  md.block.bbcode.ruler.push("print", {
    tag: "print",
    replace: function (state, tagInfo, content) {
      let printOption = tagInfo.attrs['_default'];

      let token = state.push("div_open", "div", 1);
      if (!printOption) {
        token.attrs = [["class", "bbcode-print"]];
      } else {
        token.attrs = [["class", "bbcode-print-" + printOption]];
      }

      token = state.push("inline", "", 0);
      token.content = content;
      token.children = [];

      state.push("div_close", "div", -1);

      return true;
    }
  });
```
It defines the name of the tag, in this case `[print]`, and picks up it's components, the `tagInfo` and the `content`.  
`tagInfo` is the arguments given inside the tag, creating a dictionary. In this case `[print=line] -> {_default: "line"}`.  
Tags with multiple arguments will return something like `[font name=fontname color=red] -> {name: "fontname", color: "red"}`