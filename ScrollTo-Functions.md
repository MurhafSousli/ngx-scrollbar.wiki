All of the "scrollTo" functions return a promise that resolves when scrolling reaches its target.

## Scroll to position

```ts
scrollRef.scrollTo(options: SmoothScrollToOptions)
```

- Options:
  - **Left:** x position.
  - **Top:** y position.
  - **Duration:** time to reach the position in milliseconds, default null.
  - **EaseFunc:** the easing function for the smooth scroll.

## Scroll to element

```ts
scrollRef.scrollToElement(element: HTMLElement, offset?: number, duration?: number, easeFunc?: Function)
```

- **Element:** target element reference.
- **Offset:** Set scroll offset, default 0.
- **Duration:** time to reach the position in milliseconds, default null.
- **EaseFunc:** the easing function for the smooth scroll.

## Scroll to selector

```ts
scrollRef.scrollToSelector(selector: string, offset?: number, duration?: number, easeFunc?: Function)
```

- **Selector:** target element selector.
- **Offset:** Set scroll offset, default 0.
- **Duration:** time to reach the position in milliseconds, default null.
- **EaseFunc:** the easing function for the smooth scroll.

## Scroll to a direction

#### Scroll to top

```ts
scrollRef.scrollToTop(duration?: number, easeFunc?: Function)
```

#### Scroll to bottom

```ts
scrollRef.scrollToBottom(duration?: number, easeFunc?: Function)
```

#### Scroll to left

```ts
scrollRef.scrollToLeft(duration?: number, easeFunc?: Function)
```

#### Scroll to right

```ts
scrollRef.scrollToRight(duration?: number, easeFunc?: Function)
```

- **Duration:** time to reach the position in milliseconds, default null.
- **EaseFunc:** the easing function for the smooth scroll.

## Scrolling examples

### Scroll to top directly from the template

```html
<ng-scrollbar #scrollbarRef>
  <!-- Content -->
</ng-scrollbar>

<button (click)="scrollbarRef.scrollToTop()">Go to top</button>
```

### Scroll to a specific element by a selector

```html
<ng-scrollbar #scrollbarRef>
  <div id="..."></div>
  <div id="..."></div>
  <div id="..."></div>
  <div id="usage"></div>
  <div id="..."></div>
</ng-scrollbar>

<button (click)="scrollbarRef.scrollToSelector('#usage')">Usage Section</button>
```

### Scroll to a specific element by element reference

```html
<ng-scrollbar #scrollbarRef>
  <div #intro></div>
  <div #title></div>
  <div #body></div>
  <div #comments></div>
  <div #author></div>
</ng-scrollbar>

<button (click)="scrollbarRef.scrollToElement(comments)">Usage Section</button>
```

The same can be done from component code using the `@ViewChild` decorator

```ts
@ViewChild(NgScrollbar, { static: true }) scrollbarRef: NgScrollbar;
@ViewChild('comments', { static: true }) commentsSectionRef: ElementRef;

scrollToUsageSection() {
  this.scrollbarRef.scrollToElement(this.commentsSectionRef.nativeElement);
}
```


### Scroll to top on route change

If you wrap the `<router-outlet>` inside `<ng-scrollbar>`, you can scroll to top on route changes, like the following example:
The following example scrolls to top whenever the user navigate to another page.

```html
<ng-scrollbar>
  <router-outlet></router-outlet>
</ng-scrollbar>
```
```ts
export class AppComponent {

  @ViewChild(NgScrollbar, { static: true }) scrollbarRef: NgScrollbar;

  constructor(router: Router) {
    router.events.pipe(
      filter(event => event instanceof NavigationEnd)),
      filter(() => !!this.scrollRef)),
      tap((event: NavigationEnd) => this.scrollbarRef.scrollToTop())
    ).subscribe();
  }
}
```