Wrap some words that can look like other words if letter spacing is off.

**Input**:

```html
<p>{{ "There’s more to love with every click." | letter_spacing }}</p>
```

**Output**:

```html
<p>There’s more to love with every <span class="fix-letter-spacing">click</span>.</p>
```

**Example CSS**:

```css
.fix-letter-spacing {
   letter-spacing: 0.3em;
}
```