
  * **Jump to definition** - top-level is easy, local is hard

  * **Types on hover**
    * only for top-level stuff
    * for any expression - like [this](https://raw.githubusercontent.com/halohalospecial/atom-elmjutsu/master/images/show-types-in-tooltip.gif)

  * **Autocompletions**
    * Based on names - what is in scope, or [top-level names in any dep][import]
    * Based on types - like [default values][] and [values in scope][]
    * Based on structure - like [let][] and [case][]

[import]: https://raw.githubusercontent.com/halohalospecial/atom-elmjutsu/master/images/auto-import.gif
[let]: https://raw.githubusercontent.com/halohalospecial/atom-elmjutsu/master/images/construct-basic.gif
[case]: https://raw.githubusercontent.com/halohalospecial/atom-elmjutsu/master/images/construct-case-of.gif
[default values]: https://raw.githubusercontent.com/halohalospecial/atom-elmjutsu/master/images/construct-default-arguments.gif
[values in scope]: https://raw.githubusercontent.com/halohalospecial/atom-elmjutsu/master/images/type-aware-autocomplete.gif

  * **Inline Errors**
    * streaming errors
    * colorful errors

  * **Refactoring**
    * reliable rename
    * [lift to new let](https://raw.githubusercontent.com/halohalospecial/atom-elmjutsu/master/images/surround-with-let-in.gif)
    * [lift to existing let](https://raw.githubusercontent.com/halohalospecial/atom-elmjutsu/master/images/lift-to-let.gif)
    * [lift to top-level](https://raw.githubusercontent.com/halohalospecial/atom-elmjutsu/master/images/lift-to-top-level.gif)
