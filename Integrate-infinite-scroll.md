Here is an example to integrate with [ngx-infinite-scroll](https://github.com/orizens/ngx-infinite-scroll).

```html
<ng-scrollbar>
  <mat-list infiniteScroll [scrollWindow]="false" scrollViewport>
    <mat-list-item class="example-item" *ngFor="let i of array">
      {{ i }}
    </mat-list-item>
  </mat-list>
</ng-scrollbar>
```