Here is the API for setting the default options for scrollbar components across the app

| Name                          | Default value   | Description                                                          |
| ----------------------------- | --------------- | -------------------------------------------------------------------- |
| **[track]**                   | `vertical`      | Directions to track `horizontal`, `vertical`, `all`                  |
| **[position]**                | `native`        | Invert scrollbar position `native`,`invertX`,`invertY`, `invertAll`  |
| **[visibility]**              | `native`        | Invert Vertical scrollbar position `native`, `hover`, `always`       |
| **[appearance]**              | `compact`       | Scrollbar appearance `standard`, `compact`.                          |
| **[viewClass]**               | *null*          | Add custom class to the view.                                        |
| **[trackClass]**              | *null*          | Add custom class to scrollbars' tracks.                              |
| **[thumbClass]**              | *null*          | Add custom class to scrollbars' thumbnails.                          |
| **[disabled]**                | false           | Disable the custom scrollbars and use the native ones instead.       |
| **[scrollToDuration]**        | 400             | The smooth scroll duration when a scrollbar is clicked.              |
| **[minThumbSize]**            | 20              | The minimum scrollbar thumb size in px.                              |
| **[disableThumbDrag]**        | false           | A flag used to enable/disable the scrollbar thumb dragged event.     |
| **[disableTrackClicks]**      | false           | A flag used to enable/disable the scrollbar track clicked event.     |
| **[windowResizeDebounce]**    | 200             | Debounce interval for detecting changes via window.resize event.     |
| **[contentObserverDebounce]** | 0               | Debounce interval for detecting changes via content observer.        |
| **[resizeObserverDebounce]**  | 0               | The smooth scroll duration when a scrollbar is clicked.              |
