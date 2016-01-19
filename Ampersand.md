Surrounded an ampersand (i.e. &) with a `<span>` with a styled class.

**Input**:

```html
<p>{{ "this & that" | amp }}</p>
```

**Output**:

```html
<p>This This <span class="amp">&amp;</span> That</p>
```