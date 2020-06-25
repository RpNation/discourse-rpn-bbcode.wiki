Tokens are the workhorse of the entire extension. Simply put, they determine the HTML output that will conform to the specified [[method|Rulers:-Methods]]. Unfortunately, we're still not completely aware of what a token can and can't do, but we'll cover everything we know for certain.

But first, let us start with passing tokens, as well as relevant tag components into a function. See [[Dissection of a Tag|Rulers:-Overview#dissection-of-a-tag]] for descriptions of `tag`, `tagInfo`, and `content`.

## Method Functions
Functions can be made to process the tag, the tag arguments, and even the tag contents, providing far more flexibility than just outputting a simple HTML element + class (see [[wrap|Rulers:-Methods#wrap]]). Here are the two types of functions that can be made.
```js
method: function (token, [tagInfo, content]) { } //single token

method: function (startToken, endToken, [tagInfo, content]) { }  //double token
```
Each function requires a single `token` or the combination `startToken` and `endToken`, with the optional arguments `tagInfo` and `content`. You'll find throughout our code that we regularly switch between using `token` and `state` for single `token`'s, ignore it. We've been through a lot.

From what we have found, any method can take any function. Also, all that a function needs to do is just build the HTML into the token, without any need to return anything. Though we do have some functions doing a `return true` for some reason we're not quite sure why.

Although a function can be passed `tagInfo` and `content`, it is not necessary for there to be anything in them, and not having them doesn't mean a tag with them will not be processed. It is up to the code to determine how to process these optional arguments.

## tagInfo
As briefly touched upon in [[Dissection of a Tag|Rulers:-Overview#dissection-of-a-tag]], a tag is composed of three parts: `tag`, `tagInfo`, `content`. This comes together like so:
```
[tag tagInfo]content[/tag]
```
`tag` and `content` are self-explanatory strings (**Note:** `content` can be manipulated inside the ruler). `tagInfo` on the other hand is more interesting, as it is completely optional. `tagInfo` comes in two types, a single argument, and a multi-argument.
### Single Argument tagInfo
```
[tag=value]
```
Here, the value is stored as a string in the key `_default`, accessible via `tagInfo.attrs`. If no value is provided, `tagInfo.attrs['_default']` returns `NULL`. This happens when the tag is `[tag]` or `[tag arg1=value1 ...]`.
### Multi-Argument tagInfo
```
[tag arg1=value1 arg2=value2 ...]
```
Any number of arguments can be provided. Similar to the single argument, every value is optional, and if missing, returns a `NULL`. Each one creates a key/value pair in `tagInfo.attrs` under their respective names.  
`{arg1: "value1", arg2: "value2", ...}`  
It is up to the ruler's code to determine how to process a tag when given its arguments. The best example of this is the `[font]` tag.

It should be noted that it is illegal to create a combined tag structure `[tag=value1 arg=value2]`, as `_default` will have the value `"value1 arg=value2"`

## Token Components
With that out of the way, let us talk about tokens. The idea of a token seems to be a long series of defined HTML elements. It's a bit weird, but just think of it as a stack, and the ruler determines what to add to the stack. The method you'll be using the most will be `token.push()`.

### token.push()

### token.attrs

### token.content