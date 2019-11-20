In version 7, we introduced 2 ways of detecting pointer-events such as track clicked and thumb drag events.

```html
<ng-scrollbar pointerEventsMethod="viewport || scrollbar">
```

- `pointerEventsMethod="viewport"`, will detect pointer events using viewport's `mousemove`, `mousedown` and `mouseleave` events.

- `pointerEventsMethod="scrollbar"`, will detect pointer events using scrollbar `mousedown` event.

### In a nutshell, here are the pros and cons of each method:


<table>
  <thead>
    <tr>
      <th>Appearance ↓</th>
      <th>viewport</th>
      <th>scrollbar</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Standard</b></td>
      <td>
        <ul>
          <li><u>Only if both scrollbars appear</u>, the content may overlap under the scrollbar</li>
          <li>Scrolling over scrollbar works</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>The content never overlap under the scrollbars</li>
          <li>Scrolling over scrollbar doesn't work</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><b>Compact</b></td>
      <td>
        <ul>
          <li>Content overlaps under the scrollbar as intended</li>
          <li>Scrolling over scrollbar works</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>The content overlaps under the scrollbar as intended</li>
          <li>Scrolling over scrollbar doesn't work</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

#### My recommendation: If scrolling over scrollbar isn't important to you, then go with `pointerEventsMethod="scrollbar"`.