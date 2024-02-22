## Material Select

When integrating with Material select, it's important to note that unlike other integration examples, you can't simply wrap the control and assign an external viewport due to the nature of the dropdown menu being a CDK popup panel, which isn't directly nested within the component.

However, you can still achieve the desired functionality by wrapping the content with a scrollbar component and utilizing the `matSelectViewport` addon directive. This directive ensures that the selected item is scrolled to as soon as the dropdown opens.

Here's how you can implement it:

```html
<mat-select>
  <ng-scrollbar matSelectViewport>
    <mat-option *ngFor="let item of items" [value]="item">
      {{ item }}
    </mat-option>
  </ng-scrollbar>
</mat-select>
```

## CDK Virtual Scroll

```html
<ng-scrollbar externalViewport cdkVirtualScrollViewport>
  <cdk-virtual-scroll-viewport itemSize="100">
    <div *cdkVirtualFor="let item of items" class="card">
      {{ item }}
    </div>
  </cdk-virtual-scroll-viewport>
</ng-scrollbar>
```

## ngx-datatable table

```html
<ng-scrollbar externalViewport="datatable-body"
              externalContentWrapper="datatable-selection"
              asyncDetection>
  <ngx-datatable class="material"
                 style="height: 400px"
                 [rows]="rows"
                 [columnMode]="columnMode"
                 [rowHeight]="50"
                 [scrollbarV]="true">
    <ngx-datatable-column name="Name"/>
  </ngx-datatable>
</ng-scrollbar>
```

## Ag-grid table

```html
<ng-scrollbar externalViewport=".ag-center-cols-viewport"
              externalContentWrapper=".ag-center-cols-container"
              asyncDetection>
  <ag-grid-angular style="height: 300px;"
                   class="ag-theme-quartz"
                   [rowData]="rowData"
                   [columnDefs]="colDefs"
                   [pagination]="true"/>
</ng-scrollbar>
```

## PrimeNg Table

```html
<ng-scrollbar externalViewport=".p-scroller"
              externalContentWrapper=".p-datatable-scrollable-table"
              asyncDetection>
  <p-table [columns]="cols"
           [value]="cars"
           [scrollable]="true"
           scrollHeight="250px"
           [virtualScroll]="true"
           [virtualScrollItemSize]="46">
    <ng-template pTemplate="header"
                 let-columns>
      <tr>
        <th *ngFor="let col of columns" style="width: 25%;">
          {{ col.header }}
        </th>
      </tr>
    </ng-template>
    <ng-template pTemplate="body"
                 let-rowData
                 let-columns="columns">
      <tr style="height:46px">
        <td *ngFor="let col of columns">
          {{ rowData[col.field] }}
        </td>
      </tr>
    </ng-template>
  </p-table>
</ng-scrollbar>
```

## PrimeNg Scroller

```html
<ng-scrollbar externalViewport=".p-scroller"
              externalContentWrapper=".p-scroller-content"
              externalSpacer=".p-scroller-spacer"
              appearance="compact"
              asyncDetection>
  <p-scroller [items]="cars"
              [itemSize]="50"
              scrollHeight="200px"
              styleClass="border-1 surface-border"
              [style]="{'width': '200px', 'height': '200px'}">
    <ng-template pTemplate="item" let-item>
      <div class="item">
        {{ item.vin }}
      </div>
    </ng-template>
  </p-scroller>
</ng-scrollbar>
```