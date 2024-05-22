## Terminology
**ElkElement** is a plain object defined in [ELK json format](https://eclipse.dev/elk/documentation/tooldevelopers/graphdatastructure/jsonformat.html).

**Group** is a SVG `g` element. Each ElkElement has its own Group. Group is a base position for [ELK coordinate system](https://eclipse.dev/elk/documentation/tooldevelopers/graphdatastructure/coordinatesystem.html).

**Component** is a SVG element. Each ElkElement can have its own Component. Component could be anything(e.g. `<rect>` for node, `<g>` containing `<path>` and `<polygon>` for edge).


