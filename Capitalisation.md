Surrounded two or more consecutive capital letters, perhaps with interspersed digits and/or periods, in a `<span>` with a styled class.

**Input**:

```html
<p>Today I went {{ "SCUBA" | caps }} driving with my friend from {{ "I.B.M" | caps }}.</p>
```

**Output**:

```html
<p>Today I went <span class="caps">SCUBA</span> driving with my friend from <span class="caps">I.B.M.</span>.</p>
```

**Example CSS**:

```css
.caps {
    font-size: .9rem;
    text-transform: uppercase;
}
```
