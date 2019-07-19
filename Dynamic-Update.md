`NgScrollbar` is optimized for performance and uses the OnPush change detection strategy to recalculates and updates the UI.

However, there are times when you are running the code outside angular zone and you want to update the scrollbar component dynamically with your custom code.

```ts
@ViewChild(NgScrollbar, { static: true }) ngScrollbar: NgScrollbar;

updateScrollbar(code: string) {
  this.ngScrollbar.update();
}
```