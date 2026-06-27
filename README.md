# nagishli-cdn

Static host for the [NagishLi](http://www.nagish.li) v3.0b accessibility widget,
served to the Lokit Shopify theme via jsDelivr. Shopify's flat `assets/` folder
can't host the widget's `nagishli-files/` subtree, so it lives here.

Usage:
```html
<script>nagishli_config = { language: "he", color: "blue" };</script>
<script src="https://cdn.jsdelivr.net/gh/nirberko/nagishli-cdn@main/nagishli_beta.js?v=3.0b" defer charset="utf-8"></script>
```
