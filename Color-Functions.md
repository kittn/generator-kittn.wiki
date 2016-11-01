Kittn provides a color-map located under `./src/style/_setup.scss`:

```sass
// Color Definition Map. This is a collection from all used Colors. Use only use HEX Colors,
// when you enter a Opacity Value (between 0 to 1), Sass convert it to RGBA with a Fallback for old Browsers.
//
// - 'Colorname' {*} - Name for the Colorstyle, quoted
//    - 'color' {Color} - Color
//    - 'opacity' {Bool|Number} - Opacity Value
//    - 'type' {*} - 'bc': background & textcolor, 'c': textcolor, 'b': background-color
//
// @type Map
$kittn-color-map: (
  'primary': (
    color: #f29300,
    opacity: false,
    type: false
  ),
  'black': (
    color: #3c3c3c,
    opacity: false,
    type: false
  ),
  'gray': (
    color: #636363,
    opacity: false,
    type: false
  ),
  'darkwhite': (
    color: #eeeeee,
    opacity: false,
    type: false
  ),
  'white': (
    color: #fff,
    opacity: false,
    type: false
  ),
  'body': (
    color: #f8f8f8,
    opacity: false,
    type: false
  ),
  'alert': (
    color: #ef462a,
    opacity: false,
    type: false
  ),
  'success': (
    color: #38cc3b,
    opacity: false,
    type: false
  ),
  'warning': (
    color: #f5a11c,
    opacity: false,
    type: false
  ),
  'hightlight': (
    color: #f8e64b,
    opacity: false,
    type: false
  )
);
```

To get one of these colors, use the `c()`-function from `./src/framework/core/functions/_colors.scss`:

```sass
p {
  color: c('primary');
}
```