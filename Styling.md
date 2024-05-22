When it comes to styling, all elk-svg does is setting `class` proerty in rendered SVG element, and provide some useful features like shape of node which is fully overridable. 

**Caveat**: There is no "default style": if you render a node without any CSS, it'll look like a empty-void.

## Classnames
> First, read  the "Structure" page for ease of understand.

You can override the name of classes by `classnames` property in `ElkSvg` constructor.

```ts
new ElkSvg({ classnames:{ topLevelGroup: "foo", group: "bar" } })
```

|property|description|
|---|---|
|topLevelGroup|for TopLevelGroup|
|[name]Group| for Group (nodeGroup,edgeGroup...)|
|[name]Component| for Component (nodeComponent,edgeComponent)...|
|edgeLine| for <path> inside EdgeComponent |
|edgeArrow| for <polygon> inside EdgeComponent | 

Default value is kebab-case of property with prefix `elk-svg`: `nodeGroup -> elk-svg-node-group` `edge-line -> elk-svg-edge-line`


