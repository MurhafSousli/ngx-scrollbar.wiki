## Basic (No Sensor)

```html
<ng-scrollbar>
   <!-- content -->
</ng-scrollbar>
```

Good choice if your content does not change dynamically

## Content Sensor

The `ContentSensor` directive observes content changes via the **MutationObserver API**

```html
<ng-scrollbar contentSensor>
   <!-- content -->
</ng-scrollbar>
```

> `ContentSensor` observes only content changes, it won't detect the changes caused by the CSS


## Resize Sensor

The `ResizeSensor` directive observes content dimensions changes caused by content changes and CSS.

 > Since the **ResizeObserver API** is not fully supported in all browsers, we are using [this library](https://github.com/juggle/resize-observer) which polyfills the ResizeObserver API 

To use this directive, you will need to install the polyfill first.

```
npm i @juggle/resize-observer
```

```html
<ng-scrollbar resizeSensor>
   <!-- content -->
</ng-scrollbar>
```
