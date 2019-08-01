## Basic (No Sensor)

```html
<ng-scrollbar>
   <!-- content -->
</ng-scrollbar>
```

Good choice if your content does not change dynamically

## Content Sensor

```ts
import { NgScrollbarModule } from 'ngx-scrollbar';
import { NgScrollbarContentSensorModule } from 'ngx-scrollbar/content-sensor';

@NgModule({
  imports: [
    NgScrollbarModule,
    NgScrollbarContentSensorModule
  ],
})
export class AppModule {
}
```

The `ContentSensor` directive observes content changes via the **MutationObserver API**

```html
<ng-scrollbar contentSensor>
   <!-- content -->
</ng-scrollbar>
```

> `ContentSensor` observes only content changes, it won't detect the changes caused by the CSS


## Resize Sensor

```ts
import { NgScrollbarModule } from 'ngx-scrollbar';
import { NgScrollbarResizeSensorModule } from 'ngx-scrollbar/resize-sensor';

@NgModule({
  imports: [
    NgScrollbarModule,
    NgScrollbarResizeSensorModule
  ],
})
export class AppModule {
}
```

The `ResizeSensor` directive observes content dimensions changes caused by content changes and CSS.

 > Since the **ResizeObserver API** is not fully supported in all browsers, we are using [this library](https://github.com/que-etc/resize-observer-polyfill) which polyfills the ResizeObserver API 

To use this directive, you will need to install the polyfill first.

```
npm i resize-observer-polyfill
```

```html
<ng-scrollbar resizeSensor>
   <!-- content -->
</ng-scrollbar>
```
