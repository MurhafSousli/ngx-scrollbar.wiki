<p align="center">
  <img height="200px" width="200px" style="text-align: center;" src="https://cdn.rawgit.com/MurhafSousli/ngx-scrollbar/ee4c0ba4/src/assets/logo.svg">
  <h1 align="center">Angular Custom Scrollbar</h1>
</p>

[![npm](https://img.shields.io/badge/demo-online-ed1c46.svg)](https://ngx-scrollbar.netlify.com/)
[![npm](https://img.shields.io/badge/stackblitz-online-orange.svg)](https://stackblitz.com/edit/ngx-scrollbar)
[![Backers on Open Collective](https://opencollective.com/ngx-scrollbar/tiers/backers/badge.svg?label=Backers&color=brightgreen)](#backers)
[![Sponsor on OpenCollective](https://opencollective.com/ngx-scrollbar/tiers/sponsors/badge.svg?label=Sponsors&color=brightgreen)](#sponsors)
[![npm](https://img.shields.io/npm/v/ngx-scrollbar.svg?maxAge=2592000?style=plastic)](https://www.npmjs.com/package/ngx-scrollbar)
[![Build Status](https://travis-ci.org/MurhafSousli/ngx-scrollbar.svg?branch=master)](https://www.npmjs.com/package/ngx-scrollbar)
[![npm](https://img.shields.io/npm/dt/ngx-scrollbar.svg?maxAge=2592000?style=plastic)](https://www.npmjs.com/package/ngx-scrollbar)
[![npm](https://img.shields.io/npm/dm/ngx-scrollbar.svg)](https://www.npmjs.com/package/ngx-scrollbar)
[![npm](https://img.shields.io/npm/l/express.svg?maxAge=2592000)](/LICENSE)

Custom overlay-scrollbars with native scrolling mechanism for Angular.

 > **NOTE:** This package doesn't support IE11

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
| **[visibility]**               | `native`        | Scrollbar visibility `native`, `hover`, `always`                    |
| **[appearance]**               | `compact`       | Scrollbar appearance `standard`, `compact`.                         |
| **[viewClass]**                | *null*          | Add custom class to the viewport.                                   |
| **[trackClass]**               | *null*          | Add custom class to scrollbars' tracks.                             |
| **[thumbClass]**               | *null*          | Add custom class to scrollbars' thumbnails.                         |
| **[disabled]**                 | `false`         | Disable the custom scrollbars and use the native ones instead.      |
| **[trackClickScrollDuration]** | 300             | The smooth scroll duration when a scrollbar is clicked.             |
| **[minThumbSize]**             | 20              | The minimum scrollbar thumb size in px.                             |
| **[sensorDebounce]**           | 0               | Debounce interval for detecting changes via `ResizeObserver`.       |
| **[sensorDisabled]**           | false           | Whether `ResizeObserver` is disabled.                               |
| **[pointerEventsMethod]**     | `viewport`      | The method used to detect scrollbar pointer-events, [read more](https://github.com/MurhafSousli/ngx-scrollbar/wiki/pointer-events). |
| **[pointerEventsDisabled]**   | false           | Enable/disable the scrollbar track clicked and thumb dragged events. |
| **(updated)**                  | -               | Output that emits when the scrollbar component is updated.          |
