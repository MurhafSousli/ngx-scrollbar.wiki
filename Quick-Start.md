
<a name="installation"/>

## Installation

**NPM**

```bash
npm i -S ngx-scrollbar @angular/cdk
```

**YARN**

```bash
yarn add ngx-scrollbar @angular/cdk
```

<a name="usage"/>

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
  <!-- Your Content -->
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
| **[barClass]**             | *null*          | Add custom class to scrollbars.                                       |
| **[thumbClass]**           | *null*          | Add custom class to scrollbars' thumbnails.                           |
| **[disabled]**             | `false`         | Disable the custom scrollbars and use the native ones instead.        |
| **[scrollToDuration]**     | `400`           | The smooth scroll duration when a scrollbar is clicked.               |

