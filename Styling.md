When it comes to styling, all elk-svg does is setting `class` proerty in rendered SVG element, and provide some useful features like shape of node which is fully overridable. 

## Caveat

There is no "default style": if you render a node without any CSS, it'll look like a empty-void.

By default, elk algorithm's text align is different from SVG's one. Use `dominant-baseline` option to match it.
> Note that `dominant-baseline` is not a CSS property: it's a SVG attribute can be set by CSS property.
```css
.elk-svg-label-component {
  dominant-baseline: hanging;
}
```

## Classnames
> First, read  the "Structure" page for ease of understand.

You can override the name of classes via `classnames` property in `ElkSvg` constructor.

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

## ElkElement.svg

Set `svg` property on ElkElement to provide render specific options.
|element|property|description|
|---|---|---|
|*|classes|additional `class` for individual element.|
|node|shape|see NodeShapeFunction.|
|node|radius|for rounded shapes.|
|edge|arrow|see EdgeArrowFuntion.|
|edge|arrowSize|the length between end of path and node.|


### NodeShapeFunction

There are some built-in shapes: `rect, circle, ellipse, diamond, round-rect`.
You can add custom shapes via `nodeShapeFunctions` property in `ElkSvg` constructor.

### EdgeArrowFunction

There is single built-in arrow: `normal`.
You can add custom arrow via `edgeArrowFunctions` property in `ElkSvg` constructor.

