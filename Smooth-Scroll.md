Smooth scroll feature is built-in `NgScrollbar` component, but if you like to use this feature outside the `NgScrollbar` component, then use this `SmoothScrollModule` which is available as an independent module `SmoothScrollModule` and it allows you to use smooth scroll functions on any scrollable element.

**SmoothScrollModule** provides: 

- `SmoothScroll` a directive for template usage
- `SmoothScrollManager` a service for code usage


### Usage

Import `SmoothScrollModule` in your module

```ts
import { SmoothScrollModule } from 'ngx-scrollbar';

@NgModule({
  imports: [
    SmoothScrollModule
  ]
})
```

### `SmoothScroll` directive example

```html
<div smoothScroll #scrollable="smoothScroll" class="scrollable-container">
  <div>{{scrollableContent}}</div>
</div>

<button (click)="scrollable.scrollToBottom(500)">Scroll to bottom</button>
```

### `SmoothScrollManager` service example

```ts
@Component({...})
export class FooComponent {
  constructor(private el: ElementRef, private smoothScroll: SmoothScrollManager) {
  }
  scrollTop() {
    this.smoothScroll.scrollToTop(this.el.nativeElement, 800);
  }
}
```

See all [ScrollTo Functions](scrollto-functions).