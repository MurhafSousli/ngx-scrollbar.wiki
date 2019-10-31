To set global options for all scrollbar components, provide the token `NG_SCROLLBAR_OPTIONS` with a value

```ts
import { NgScrollbarModule, NG_SCROLLBAR_OPTIONS } from 'ngx-scrollbar';

@NgModule({
  imports: [
    NgScrollbarModule
  ],
  providers: [
    { 
       provide: NG_SCROLLBAR_OPTIONS,
       useValue: {
          // ... options
       }
    }
  ]
})
```

Here is the API for setting the default options for scrollbar components across the app

| Name                          | Default value   | Description                                                          |
| ----------------------------- | --------------- | -------------------------------------------------------------------- |
| **[track]**                   | `vertical`      | Directions to track `horizontal`, `vertical`, `all`                  |
| **[position]**                | `native`        | Invert scrollbar position `native`,`invertX`,`invertY`, `invertAll`  |
| **[visibility]**              | `native`        | Scrollbar visibility `native`, `hover`, `always`                     |
| **[appearance]**              | `compact`       | Scrollbar appearance `standard`, `compact`.                          |
| **[viewClass]**               | *null*          | Add custom class to the view.                                        |
| **[trackClass]**              | *null*          | Add custom class to scrollbars' tracks.                              |
| **[thumbClass]**              | *null*          | Add custom class to scrollbars' thumbnails.                          |
| **[disabled]**                | false           | Disable the custom scrollbars and use the native ones instead.       |
| **[trackClickScrollDuration]**| 300             | The smooth scroll duration when a scrollbar is clicked.              |
| **[minThumbSize]**            | 20              | The minimum scrollbar thumb size in px.                              |
| ~**[thumbDragDisabled]**~     | false           | A flag used to enable/disable the scrollbar thumb dragged event.     |
| ~**[trackClickDisabled]**~    | false           | A flag used to enable/disable the scrollbar track clicked event.     |
| **[windowResizeDebounce]**    | 0               | Debounce interval for detecting changes via window.resize event.     |
| **[sensorDebounce]**          | 0               | Debounce interval for detecting changes via `ResizeObserver`.        |
| **[sensorDisabled]**          | false           | Whether `ResizeObserver` is disabled.                                |
| * **[pointerEventsMethod]**     | `viewport`      | The method used to detect the scrollbar pointer-events, [read more](https://github.com/MurhafSousli/ngx-scrollbar/wiki/pointer-events). |
| * **[pointerEventsDisabled]**   | false           | Enable/disable the scrollbar track clicked and thumb dragged events. |

> - ( * ) is new option in v7
> - ~over-line~ means deprecated