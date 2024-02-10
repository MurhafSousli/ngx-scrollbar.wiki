
## Installation

Install with **npm**

```bash
npm i ngx-scrollbar @angular/cdk
```

## Usage


```js
import { NgScrollbarModule } from 'ngx-scrollbar';

@Component({
  standalone: true,
  selector: 'app-root',
  template: `
    <ng-scrollbar>
      Content goes here
    </ng-scrollbar>
  `,
  imports: [
    NgScrollbarModule
  ]
})
```


- Try it online using this [stackblitz example](https://stackblitz.com/edit/ngx-scrollbar)


The scrollable element is the component element itself.

---

Use a custom viewport element

`extendedViewport` directve allows you to select another element as the viewport, you can mark the element as a viewport using the `scrollViewport` or by passing the viewport selector using `viewportSelector` input.

If you need to get hold of the scrollable element of the component, you can add a child element and then assign it with `scrollViewport` directive

```html
<ng-scrollbar externalViewport>
  <div scrollViewport>
    <div>
       Content goes here
    </div>
  </div>
</ng-scrollbar>
```

The inner div that wraps the content is important to make the scrollbar work properly.

```html
<ng-scrollbar externalViewport>
  <div scrollViewport>
    <div>
       Content goes here
    </div>
  </div>
</ng-scrollbar>
```

## Options

> You can set global options for all scrollbars across your app, see the [global options](global-options) chapter.



### NgScrollbar options

`<ng-scrollbar>` has the following are the inputs / outputs:

| Name                           | Default value   | Description                                                         |
| ------------------------------ | --------------- | ------------------------------------------------------------------- |
| **[track]**                    | `vertical`      | Directions to track `horizontal`, `vertical`, `all`                 |
| **[position]**                 | `native`        | Invert scrollbar position `native`,`invertX`,`invertY`, `invertAll` |
| **[visibility]**               | `native`        | Scrollbar visibility `native`, `hover`, `always`                    |
| **[appearance]**               | `compact`       | Scrollbar appearance `standard`, `compact`.                         |
| **[trackClass]**               | *null*          | Add custom class to scrollbars' tracks.                             |
| **[thumbClass]**               | *null*          | Add custom class to scrollbars' thumbnails.                         |
| **[trackClickDuration]**       | 50              | The smooth scroll step duration when a scrollbar is clicked.        |
| **[minThumbSize]**             | 20              | The minimum scrollbar thumb size in px.                             |
| **[sensorDebounceTime]**       | 0               | Debounce time used for detecting changes size changes               |
| **[disableSensor]**            | false           | Whether `ResizeObserver` is disabled.                               |
| **[disablePointerEvents]**     | false           | Enable/disable the scrollbar track clicked and thumb dragged events.|
| **(onInit)**                   | -               | Output that emits when the scrollbar component is initialized.      |
| **(afterUpdate)**              | -               | Output that emits when the scrollbar component is updated.          |


### NgScrollbarExt options

`<ng-scrollbar externalViewport>` extends `<scrollbar>` with the following inputs:


| Name                           | Default value   | Description                                                         |
| ------------------------------ | --------------- | ------------------------------------------------------------------- |
| **[extendedViewport]**         | *null*          | External viewport selector                                          |
| **[externalContentWrapper]**   | *null*          | External content wrapper selector                                   |
| **[externalSpacer]**           | *null*          | External spacer selector used for calculating content dimensions only |
