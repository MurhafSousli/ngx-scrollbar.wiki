## Installation

**NPM**

```bash
npm i -S ngx-scrollbar @angular/cdk
```

**YARN**

```bash
yarn add ngx-scrollbar @angular/cdk
```

## Usage

Import `NgScrollbarModule` in your module

```js
import { NgScrollbarModule } from 'ngx-scrollbar';

@NgModule({
  imports: [
    NgScrollbarModule
  ]
})
```

In your template

```html
<ng-scrollbar>
  <!-- content -->
</ng-scrollbar>
```

Here is a [stackblitz](https://stackblitz.com/edit/ngx-scrollbar)

## Options

| Name                       | Default value   | Description                                                           |
| -------------------------- | --------------- | --------------------------------------------------------------------- |
| **[track]**                | `vertical`      | Directions to track `horizontal`, `vertical`, `all`                   |
| **[position]**             | `native`        | Invert scrollbar position `native`,`invertX`,`invertY`, `invertAll`   |
| **[visibility]**           | `native`        | Invert Vertical scrollbar position `native`, `hover`, `always`        |
| **[appearance]**           | `standard`      | Scrollbar appearance `standard`, `compact`.                           |
| **[viewClass]**            | *null*          | Add custom class to the view.                                         |
| **[trackClass]**           | *null*          | Add custom class to scrollbars' tracks.                               |
| **[thumbClass]**           | *null*          | Add custom class to scrollbars' thumbnails.                           |
| **[disabled]**             | `false`         | Disable the custom scrollbars and use the native ones instead.        |
| **[scrollToDuration]**     | `400`           | The smooth scroll duration when a scrollbar is clicked.               |
| **[minThumbSize]**         | 20              | The minimum scrollbar thumb size in px.                               |
| **[disableThumbDrag]**     | false           | A flag used to enable/disable the scrollbar thumb dragged event.      |
| **[disableTrackClicks]**   | false           | A flag used to enable/disable the scrollbar track clicked event.      |

