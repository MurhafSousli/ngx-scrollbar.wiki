## Installation

**NPM**

```bash
npm i ngx-scrollbar @angular/cdk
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

| Name                           | Default value   | Description                                                         |
| ------------------------------ | --------------- | ------------------------------------------------------------------- |
| **[track]**                    | `vertical`      | Directions to track `horizontal`, `vertical`, `all`                 |
| **[position]**                 | `native`        | Invert scrollbar position `native`,`invertX`,`invertY`, `invertAll` |
| **[visibility]**               | `native`        | Invert Vertical scrollbar position `native`, `hover`, `always`      |
| **[appearance]**               | `compact`       | Scrollbar appearance `standard`, `compact`.                         |
| **[viewClass]**                | *null*          | Add custom class to the view.                                       |
| **[trackClass]**               | *null*          | Add custom class to scrollbars' tracks.                             |
| **[thumbClass]**               | *null*          | Add custom class to scrollbars' thumbnails.                         |
| **[disabled]**                 | `false`         | Disable the custom scrollbars and use the native ones instead.      |
| **[trackClickScrollDuration]** | 300             | The smooth scroll duration when a scrollbar is clicked.             |
| **[minThumbSize]**             | 20              | The minimum scrollbar thumb size in px.                             |
| **[thumbDragDisabled]**        | false           | A flag used to enable/disable the scrollbar thumb dragged event.    |
| **[trackClickDisabled]**       | false           | A flag used to enable/disable the scrollbar track clicked event.    |
| **[sensorDebounce]**           | 0               | Debounce interval for detecting changes via `ResizeObserver`.       |
| **[sensorDisabled]**           | false           | Whether `ResizeObserver` is disabled.                               |

