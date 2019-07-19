To use with virtual scroll, just add the `scrollbarView` directive on the `<cdk-virtual-scroll-viewport>`.

**Example:**

```html
<ng-scrollbar>
  <cdk-virtual-scroll-viewport scrollView itemSize="50">
    <div *cdkVirtualFor="let item of items">{{item}}</div>
  </cdk-virtual-scroll-viewport>
</ng-scrollbar>
```
