A bunch of editors have Elm support:

  * [Atom](https://atom.io/packages/language-elm)
  * [Brackets](https://github.com/lepinay/elm-brackets)
  * [Emacs](https://github.com/jcollard/elm-mode)
  * [IntelliJ](https://github.com/durkiewicz/elm-plugin)
  * [Light Table](https://github.com/rundis/elm-light)
  * [Sublime Text](https://packagecontrol.io/packages/Elm%20Language%20Support)
  * [Vim](https://github.com/lambdatoast/elm.vim)
  * [VS Code](https://github.com/sbrink/vscode-elm)

They have many overlapping features, and in many cases, they are implemented independently. It would be great to create a binary that provided as many of these features as possible. That way editor authors have an easier life and we only need to get it right once.


## Past Efforts

The [`elm-oracle`](https://github.com/ElmCast/elm-oracle) implements a core of features, but since it was written, editor plugin authors have figured out how to support a larger set of features.


## Advice

Coordinate with @halohalospecial and @mrundberget on [the #gsoc channel](https://elmlang.slack.com/messages/gsoc/) to figure out what a modernized version of this might look like. They work on [elmjutsu](https://atom.io/packages/elmjutsu) and [elm-light](https://github.com/rundis/elm-light) respectively.