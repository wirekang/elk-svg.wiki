## Getting Started

`elk-svg` is a renderer. It assumes that input node is propery "layouted". This example is using [elkjs](https://github.com/kieler/elkjs) to layout.

```ts
import ELK from "elkjs";
import { ElkSvg } from "elk-svg";

const elk = new ELK();
const elkSvg = new ElkSvg({
  container: document.querySelector("svg"),
  defaultOptions: {           // If you don't provide any options, elk-svg won't render shapes or arrows.
    node: { shape: "rect" },
    edge: { arrow: "normal" },
  },
});

const node = {
  id: "root",
  // children: [...]
  // edges: [...]
  svg : {             // This is the "options". In this example, I'm manually setting options for "root" because
    shape: null,      // I don't want root node be rendered as "rect" which I set it via "defaultOptions".
  }
}

await elk.layout(node); // now node is layouted.
elkSvg.render(node);

```

Check out [the type definitions](https://github.com/wirekang/elk-svg/blob/main/src/types.ts#L65). There is not much options for now, but I can add whatever you want.

Since almost everything is well-typed, there will be less confusing, but it's strongly recommended to read below pages. It'll take less than 10 minutes.

* [Structure](Structure)
* [Styling](Styling)
* [DOM Access](DOM-Access)

