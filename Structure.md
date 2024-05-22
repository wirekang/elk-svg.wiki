```mermaid
flowchart TD
  ElkNode-->ElkElement
  ElkEdge-->ElkElement
  ElkLabel-->ElkElement
  ElkPort-->ElkElement
  ElkEdgeSection -->ElkEdge
  ElkEdgeJunctionPoint-->ElkEdge
```



## Terminology
**ElkElement** is Node, Edge, Label or Port defined in [ELK json format](https://eclipse.dev/elk/documentation/tooldevelopers/graphdatastructure/jsonformat.html). Note that EdgeSection and JunctionPoint are not ElkElement: they are part of Edge. ElkElement has extra `svg` property for render-specific options. Check out "Styling" page for more information.

**Group** is a SVG `g` element. Each ElkElement has its own Group. Each Group has a Component and other Groups.

**Component** is a SVG element. Each ElkElement can have its own Component. Component could be anything(e.g. `<rect/>` for node, `<g><path/><polygon/></g>` for edge).

## Nesting

Groups have same nested structures with elk json, except those representing `edge.labels[]`.
Check out the exceptions of [ELK coordinate system](https://eclipse.dev/elk/documentation/tooldevelopers/graphdatastructure/coordinatesystem.html).

## Example

The node:
```js
node = {
  id: "root",
  children: [
    {
      id: "n1",
      children: [{ id: "n3"}],
    },
    { id: "n2" },
  ],
  edges: [
    { id: "e1_2", sources: ["n1"], targets: ["n2"], labels: [{ id: "l1", text: "l1" }] },
  ],
}
```

It's structure:

![image](https://github.com/wirekang/elk-svg/assets/43294688/6cbe09a8-ff9a-4da3-ada4-b72208a10272)


Rendering:

![image](https://github.com/wirekang/elk-svg/assets/43294688/4aad0954-a98d-4fa5-ace9-017758a70cef)

Rendered Structure:

![image](https://github.com/wirekang/elk-svg/assets/43294688/7c77e539-86ab-4e12-a360-fe452c263901)

