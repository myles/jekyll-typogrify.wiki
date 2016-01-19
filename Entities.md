Convert special characters (excluding HTML tags) to HTML entities.

**Input**:

```html
<p>{{ "©" | entities }} {{ site.time | date: "%Y" }} Myles Braithwaite.</p>
```

**Output**:

```html
<p>&copy; 2016 Myles Braithwaite</p>
```