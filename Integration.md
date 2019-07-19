The `scrollViewport` directive allows you to set use custom viewport element in your template.

 > Note: `scrollViewport` directive must be used on a direct child of `<ng-scrollbar>`
 
### Basic usage

```html
<ng-scrollbar>
  <div scrollViewport class="custom-viewport">
    <div class="content-wrapper">
       <!-- content -->
    </div>
  </div>
</ng-scrollbar>
```

It is highly recommended to use an inner child wrapper under the custom viewport like `.content-wrapper` element, to make it possible for the resize sensor to observe the content changes and update the UI.

### Integrate with [CDK VirtualScroll](https://material.angular.io/cdk/scrolling/overview#virtual-scrolling).

```html
<ng-scrollbar>
  <cdk-virtual-scroll-viewport itemSize="50" scrollViewPort>
    <div *cdkVirtualFor="let item of items">{{item}}</div>
  </cdk-virtual-scroll-viewport>
</ng-scrollbar>
```

### Integrate with [ngx-infinite-scroll](https://github.com/orizens/ngx-infinite-scroll).

```html
<ng-scrollbar>
  <mat-list infiniteScroll [scrollWindow]="false" scrollViewport>
    <mat-list-item class="example-item" *ngFor="let i of array">
      {{ i }}
    </mat-list-item>
  </mat-list>
</ng-scrollbar>
```