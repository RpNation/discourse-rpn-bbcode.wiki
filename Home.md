Welcome to the discourse-rpn-bbcode wiki!

Here is the documentation relevant to this plugin's code, and the collective knowledge gained through working on this plugin. Blood (hopefully not), sweat (probably), and tears (definitely) was put into this plugin, and in the more than likely event that we must revisit this project, this wiki shall serve as a guide to the knowledge of what may be forgotten. May those who read this know, this was made in **June 2020**, so that thou shall not waste time in working with outdated code.

To those who stumble upon this plugin, please note that this plugin is no where near finished, and only half of it is currently working. Not to worry though, as this wiki will only document what does work.

Websites and documentation of *some* use include:
* [markdown-it architecture](https://github.com/markdown-it/markdown-it/blob/master/docs/architecture.md)
* [markdown-it api docs](https://markdown-it.github.io/markdown-it/)
* [Discourse's markdown-it extension dev guide](https://meta.discourse.org/t/developers-guide-to-markdown-extensions/66023)
* [Discourse's BBCode Plugin](https://meta.discourse.org/t/discourse-bbcode/65425)
* [Discourse's markdown-it engine repos](https://github.com/discourse/discourse/tree/79c64eaeff185b931f146dd01c3bee1ae022e6b9/app/assets/javascripts/pretty-text/addon/engines/discourse-markdown)

### To-do List
note: needs reorganization.
- [ ] Rulers
  - [ ] Block Level
  - [ ] Inline Level
  - [ ] Order
  - [x] tagInfo Explanation
  - [x] Structure
  - [x] Methods
    - [x] Wrap
    - [x] Replace
    - [x] Before & After
  - [ ] Parsing & Processing
  - [ ] Token
    - [x] token.attrs
    - [x] token.push
    - [ ] token.content
    - [ ] wrap() function
- [ ] Whitelist
  - [ ] Simple
  - [ ] Regex
- [ ] Stylesheets
- [ ] End User Javascript Functions
  - [ ] In Ruler
  - [ ] In Whitelist

Authors of this wiki: @Alteras1