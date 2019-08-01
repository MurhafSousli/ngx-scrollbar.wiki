The reached event is an addon feature to extend `NgScrollbar` component via `NgScrollbarReachedModule`.

Once imported, reached outputs become available to use

### Usage

Import `NgScrollbarReachedModule` in your module

```ts
import { NgScrollbarModule } from 'ngx-scrollbar';
import { NgScrollbarReachedModule } from 'ngx-scrollbar/reached-event';

@NgModule({
  imports: [
    NgScrollbarModule,
    NgScrollbarReachedModule
  ],
})
export class AppModule {
}
```
```html
<ng-scrollbar (reachedBottom)="onBottomReached()" [reachedOffset]="200">
  <div>{{scrollableContent}}</div>
</ng-scrollbar>
```
```ts
@Component({...})
export class FooComponent {
  onBottomReached() {
    console.log('Reached!');
  }
}
```

`NgScrollbarReachedModule` provides 4 directives: 

- `(reachedTop)`
- `(reachedBottom)`
- `(reachedStart)`
- `(reachedEnd)`

When using any of the above directives, `[reachedOffset]` is an input used to set the scroll offset.
