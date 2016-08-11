
### NOTES

## NOTE 01

ES6 classes do not autobind methods like components created with the older React.createClass syntax
Another solution is to use @autbind from core-decorators
See https://github.com/yannickcr/eslint-plugin-react/blob/master/docs/rules/jsx-no-bind.md

Refs :

- [SearchField.jsx#L11](https://github.com/JiDai/marvel-comics-explorer/blob/a114332fbce18ccc5af89083e3975bbae8bf2ca9/src/components/SearchField.jsx#L11)
- [Explorer.js#L22](https://github.com/JiDai/marvel-comics-explorer/blob/33e33856e9d20505e53f5b1fbc131f521c30e96e/src/containers/Explorer.js#L22)

## NOTE 02

Why path is state.reducer.dashboard.xxxx and not just state.xxxx ?

Refs :

- [Dashboard.js#L35](https://github.com/JiDai/marvel-comics-explorer/blob/9eb45f094b35bf227f743971085a89aa9d3cb64c/src/containers/Dashboard.js#L35)

## NOTE 03

Why specify proptypes, What is the gain ?

Refs :

- [Explorer.js#L82](https://github.com/JiDai/marvel-comics-explorer/blob/33e33856e9d20505e53f5b1fbc131f521c30e96e/src/containers/Explorer.js#L82)