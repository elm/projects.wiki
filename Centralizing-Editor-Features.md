A bunch of editors have Elm support: [Atom](https://atom.io/packages/language-elm), [Brackets](https://github.com/lepinay/elm-brackets), [Emacs](https://github.com/jcollard/elm-mode), [IntelliJ](https://github.com/durkiewicz/elm-plugin), [Light Table](https://github.com/rundis/elm-light), [Sublime Text](https://packagecontrol.io/packages/Elm%20Language%20Support), [Vim](https://github.com/lambdatoast/elm.vim), and [VS Code](https://github.com/sbrink/vscode-elm).

They have many overlapping features, and in many cases, they are implemented independently. It would be great to create a binary that provided as many of these features as possible. That way editor authors have an easier life and we only need to get it right once.


## Past Efforts

The [`elm-oracle`](https://github.com/ElmCast/elm-oracle) implements a core of features, but since it was written, editor plugin authors have figured out how to support a larger set of features.


## Advice

The authors of [elmjutsu](https://atom.io/packages/elmjutsu) and [elm-light](https://github.com/rundis/elm-light) are working on some documents to figure out what features overlap and what it would look like to create a single binary to support those features:

  - [elm-light features](https://gist.github.com/rundis/433d67aaf3f35eb74e66172db3e73c06)
  - [elmjutsu features](https://docs.google.com/spreadsheets/d/14uGbf6432uYtkusJ3xktWTjqHS3Wm11fCTb1yGbIj8Y)

Talk to @halohalospecial and @mrundberget on [the #gsoc channel](https://elmlang.slack.com/messages/gsoc/) to learn more about this!



## Editor Features

## Editor Features

  * 💡 🥋 - **Jump to definition**
  * 💡 🥋 - **Show doc and type annotations**
  * 💡 🥋 - **Context sensitive autocompletions**
  * 💡 🥋 - **Find symbol**
  * 💡 🥋 - **Quick import**
  * 💡 🥋 - **Linting**
  * 💡 🥋 - **Quickfixes**
  * 💡 - **Doc search**
  * 💡 - **Test support**
  * 💡 - **Interactive Module diagram**
  * 💡 - **Highlight exposeds**
  * 💡 - **Expose/unexpose**
  * 💡 - **Package doc preview**
  * 💡 - **Package manager**
  * 💡 - **Package dependency diagram**
  * 🥋 - **lint on the fly**
  * 🥋 - **diffs in lint messages**
  * 🥋 - **show inferred type annotation**
  * 🥋 - **Global Autocomplete / Auto import**
  * 🥋 - **"Type-aware Autocomplete / insert inferred type**
  * 🥋 - **Snippets**
  * 🥋 - **Autocomplete case expression**
  * 🥋 - **Insert default arguments**
  * 🥋 - **Replace type with default value**
  * 🥋 - **Define from type annotation**
  * 🥋 - **Show types in tooltip**
  * 🥋 - **Infer type of token / selected expression and expected type at cursor position**
  * 🥋 - **Surround with let**
  * 🥋 - **Lift to let**
  * 🥋 - **Lift to top-level**
  * 🥋 - **Reorder arguments**