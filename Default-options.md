To set global options for all scrollbar components across the app, provide the token `NG_SCROLLBAR_OPTIONS` with your custom options like in the following example:

```ts
import { ApplicationConfig } from '@angular/core';
import { NG_SCROLLBAR_OPTIONS, NgScrollbarOptions} from 'ngx-scrollbar';

export const appConfig: ApplicationConfig = {
  providers: [
    {
      provide: NG_SCROLLBAR_OPTIONS,
      useValue: {
        appearance: 'compact',
        visibility: 'hover'
      } as NgScrollbarOptions
    }
  ]
};
```

### NgScrollbarOptions API


| Name                        | Default value   | Description                                                          |
| --------------------------- | --------------- | -------------------------------------------------------------------- |
| **track**                   | `all`           | Directions to track `horizontal`, `vertical`, `all`.                 |
| **position**                | `native`        | Invert scrollbar position `native`,`invertX`,`invertY`, `invertAll`. |
| **visibility**              | `native`        | Scrollbar visibility `native`, `hover`, `always`.                    |
| **appearance**              | `standard`      | Scrollbar appearance `standard`, `compact`.                          |
| **trackClass**              | *null*          | Add a class to scrollbar track elements.                             |
| **thumbClass**              | *null*          | Add a class to scrollbar thumbnail elements.                         |
| **trackClickDuration**      | 50              | The smooth scroll step duration when a scrollbar is clicked.         |
| **minThumbSize**            | 20              | The minimum scrollbar thumb size in px.                              |
| **sensorThrottleTime**      | 0               | The throttle time used for detecting changes size changes.           |
| **disableSensor**           | false           | Whether `ResizeObserver` is disabled.                                |
| **disablePointerEvents**    | false           | Disable scrollbar track / thumb click and drag actions.              |
| **scrollTimelinePolyfill**  | _link to script_ | Path to [scroll timeline polyfill](https://github.com/flackr/scroll-timeline) script. |

