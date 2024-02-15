
## Installation

To install `ngx-scrollbar`, along with its dependency `@angular/cdk`, you can use **npm**:

```bash
npm i ngx-scrollbar @angular/cdk
```

## Usage

After installation, import `NgScrollbarModule` into your component imports:

```js
import { NgScrollbarModule } from 'ngx-scrollbar';

@Component({
  standalone: true,
  selector: 'app-root',
  templateUrl: './app.html',
  imports: [
    NgScrollbarModule
  ]
})
```

Then, in your component template, you can use the `<ng-scrollbar>` to wrap your content:

```html
<ng-scrollbar>
  <!-- content goes here -->
</ng-scrollbar>
```

### NgScrollbar API

`<ng-scrollbar>` has the following are the inputs / outputs:

| Name                           | Default value   | Description                                                         |
| ------------------------------ | --------------- | ------------------------------------------------------------------- |
| **[track]**                    | `vertical`      | Directions to track `horizontal`, `vertical`, `all`.                |
| **[position]**                 | `native`        | Invert scrollbar position `native`,`invertX`,`invertY`, `invertAll`.|
| **[visibility]**               | `native`        | Scrollbar visibility `native`, `hover`, `always`.                   |
| **[appearance]**               | `standard`      | Scrollbar appearance `standard`, `compact`.                         |
| **[trackClass]**               | *null*          | Add a class to scrollbars' tracks.                                  |
| **[thumbClass]**               | *null*          | Add a class to scrollbars' thumbnails.                              |
| **[trackClickDuration]**       | 50              | The smooth scroll step duration when a scrollbar is clicked.        |
| **[minThumbSize]**             | 20              | The minimum scrollbar thumb size in px.                             |
| **[sensorThrottleTime]**       | 0               | The throttle time used for detecting changes size changes.          |
| **[disableSensor]**            | false           | Whether `ResizeObserver` is disabled.                               |
| **[disableScrollInteraction]** | false           | A flag used to disable scrollbar interaction like dragging thumb and jumping by track click.|
| **(afterInit)**                | -               | Output that emits after the scrollbar component is initialized.     |
| **(afterUpdate)**              | -               | Output that emits after the scrollbar component is updated.         |
| **scrollTo(options)**          |                 | Scroll function that returns a promise that resolves when scroll is reached. |
| **scrollToElement(target, options?)** | -        | Scroll function that returns a promise that resolves when scroll is reached. |

---

## Advanced usage: select a custom viewport element

The `externalViewport` directve allows you to select another element as the viewport, you can select an external viewport using the `scrollViewport` directive or if the element is inaccessible from the template, you can pass its selector as the directive value `[externalViewport]=".my-custom-viewport"`.


### Example of an external viewport using `scrollViewport` directive:

```html
<ng-scrollbar externalViewport>
  <div scrollViewport>
    <div>
       <!-- content goes here -->
    </div>
  </div>
</ng-scrollbar>
```

### Example of an external viewport by passing a selector to `externalViewport` directive:


```html
<ng-scrollbar externalViewport=".my-custom-viewport">
  <div class="my-custom-viewport">
    <div>
       <!-- content goes here -->
    </div>
  </div>
</ng-scrollbar>
```


The inner div that wraps the content is **crucial** for the scrollbar component to work properly. by default the first child element will be automatically assigned as the content wrapper element. however, optionally you can select a custom content wrapper using the input `[externalContentWrapper]`

```html
<ng-scrollbar externalViewport=".my-custom-viewport"
              externalContentWrapper=".my-custom-content-wrapper">
  <div class="my-custom-viewport">
    <div class="my-custom-content-wrapper">
       <!-- content goes here -->
    </div>
  </div>
</ng-scrollbar>
```

This makes it possible to integrate the scrollbar with 3rd party library where the viewport / content wrapper elements are inaccessible from the template.

## Options

> You can set global options for all scrollbars across your app, see the [global options](global-options) chapter.



### NgScrollbarExt API

`<ng-scrollbar externalViewport>` extends `<ng-scrollbar>` with the following inputs:


| Name                           | Default value   | Description                                                         |
| ------------------------------ | --------------- | ------------------------------------------------------------------- |
| **[externalViewport]**         | *null*          | External viewport selector.                                         |
| **[externalContentWrapper]**   | *null*          | External content wrapper selector.                                  |
| **[externalSpacer]**           | *null*          | External spacer selector used for calculating content dimensions instead of using the content wrapper (useful for virtual scroll libraries). |
