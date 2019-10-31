In version 7, we brought back the functionality from v4

In a nutshell, here are the pros and cons of each method:


<table>
  <thead>
    <tr>
      <th><br></th>
      <th>viewport</th>
      <th>scrollbar</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Standard</td>
      <td>
        <ul>
          <li>If both scrollbars appear, the content may overlap under the scrollbar</li>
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
      <td>compact</td>
      <td>
        <ul>
          <li>Content overlaps as under the scrollbar as intended</li>
          <li>Scrolling over scrollbar works</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>The content overlaps as under the scrollbar as intended</li>
          <li>Scrolling over scrollbar doesn't work</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>