Use `ElkSvg.getGroupElement(id)` or `ElkSvg.getComponenetElement(id)` to get the reference of rendered SVG element. This is the only way by default, but if you initialize ElkSvg instance with `idAttribute` property, the id of element will be set by given name.

```ts
new ElkSvg({idAttribute: "data-elk-id"}).render(node);
// ...
document.querySelector('[data-elk-id="3"]') // <---- get reference without ElkSvg
```