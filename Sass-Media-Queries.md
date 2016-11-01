To use media-queries, just use the `break`-mixin:

```sass
.box {
  height: 20px;
  @include break('4') {
    height: 200px;
  }
}
```

The breakpoints are listed in the `./src/style/_setup.scss`:

```sass

// Map off all Breakpoints and Behaviors
//
// - 'Name' {string} - Breakpoint Name
//   - 'size' {Number} - The width that activate the Trigger
//   - 'visibility' {Bool} - Set it on true to activate the visibility classes
//   - 'step' {Bool} - Set the threshold for the grid-stepper mixin
//   - 'fontsize' {bool|number} - Rewrite the Basefontsize for this breakpoint
//
// @type Map
$kittn-breakpoint-map: (
  '1': (
    size: 320px,
    visibility: false,
    step: true,
    fontsize: false
  ),
  '2': (
    size: 480px,
    visibility: false,
    step: false,
    fontsize: false
  ),
  '3': (
    size: 560px,
    visibility: false,
    step: true,
    fontsize: false
  ),
  '4': (
    size: 768px,
    visibility: false,
    step: true,
    fontsize: 85
  ),
  '5': (
    size: 960px,
    visibility: false,
    step: true,
    fontsize: 90
  ),
  '6': (
    size: 1180px,
    visibility: false,
    step: true,
    fontsize: 100
  )
);
```