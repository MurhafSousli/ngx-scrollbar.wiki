## Integrate with Material Select

```html
<mat-select>
  <ng-scrollbar matSelectViewport>
    <mat-option *ngFor="let item of items" [value]="item">
      {{ item }}
    </mat-option>
  </ng-scrollbar>
</mat-select>
```

## Integrate with CDK Scroll viewport

```html
<ng-scrollbar externalViewport cdkVirtualScrollViewport>
  <cdk-virtual-scroll-viewport itemSize="100">
    <div *cdkVirtualFor="let item of items" class="card">
      {{ item }}
    </div>
  </cdk-virtual-scroll-viewport>
</ng-scrollbar>
```

## Integrate with CDK drag & drop

```ts

```