All snippets will correspond to the shortest prefix possible for easier memorization. Typically, a snippet will be the first keyword without the bracket.

Due to Atom's advanced fuzzy search, you won't even have to finish typing the full snippet prefix, just a few characters that match will typically be enough to display the snippet/suggested results menu and then you can just select and hit enter to autocomplete.

![](https://media.giphy.com/media/3ov9jNzlhauq0P4etO/giphy.gif)

Cursors will be positioned appropriately for added convenience.

## Snippets inside attributes/quotes
When trying to run a snippet inside of an html attribute or quotes, the auto-complete package in Atom runs a bit differently. You will have to hit tab to complete the snippet instead of hitting enter from the suggested results menu.

## Available snippets
* [Channel Entries](https://github.com/mindpixel-labs/atom-expressionengine/wiki)

* [Conditionals](https://github.com/mindpixel-labs/atom-expressionengine/wiki/Channel-Entries)

* [Global Variables](https://github.com/mindpixel-labs/atom-expressionengine/wiki/Global-Variables)

* [Layout](https://github.com/mindpixel-labs/atom-expressionengine/wiki/Layout)

* [Paginatin](https://github.com/mindpixel-labs/atom-expressionengine/wiki/Pagination)

## Future notes
### v2.0.0
- In version 2.0.0 of this package, variables that can be used as a parameter or condition will not be automatically wrapped in curly braces. This will make the autocompletions and snippets more flexible and ultimately useful for developers. Atom will autocomplete curly braces after you have typed the first opening one and then inside you will have the autocompletions available.

#### Example
The keyword **entry_id** can be used as a parameter for the channel entries tag or as a variable. If we wrapped it in curly braces then the autocompletion would not be compatible with the channel entries tag.