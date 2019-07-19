To use with [CDK VirtualScroll](https://material.angular.io/cdk/scrolling/overview#virtual-scrolling), just add the `scrollViewport` directive on the `<cdk-virtual-scroll-viewport>`.

**Example:**

```html
<ng-scrollbar>
  <cdk-virtual-scroll-viewport itemSize="50" scrollViewPort>
    <div *cdkVirtualFor="let item of items">{{item}}</div>
  </cdk-virtual-scroll-viewport>
</ng-scrollbar>
```
