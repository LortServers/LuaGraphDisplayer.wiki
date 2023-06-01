`visual_graph_table(left, right, bottom, top, precision, equasion)`

Creates a table of visual text-based graph, split into lines of text, based on the provided limits, precision and equasion, where:

`left` - minimum X value,

`right` - maximum X value,

`bottom` - minimum Y value,

`top` - maximum Y value,

`precision` - accuracy of the graph, lower means more accurate - precision of 1 calculates X in (e.g.) `1, 2, 3, 4, 5` order, precision of 0.5 calculates X in (e.g.) `1, 1.5, 2, 2.5, 3, 3.5, 4, 4.5, 5` order, higher means less accurate - precision of 2 calculates X in (e.g.) `1, 3, 5` order.

`equasion` - Lua code that describes the equasion (but do NOT start with `y = `) (e.g. `x ^ 2`, `math.abs(5 + math.sqrt(x))`).

Will likely return a table containing the visual text-based graph, split into lines of text.

***

`visual_graph_text(left, right, bottom, top, precision, equasion)`

Creates a visual graph in text-based form, represented as a string (ready to show or use), based on the provided limits, precision and equasion, where:

`left` - minimum X value,

`right` - maximum X value,

`bottom` - minimum Y value,

`top` - maximum Y value,

`precision` - accuracy of the graph, lower means more accurate - precision of 1 calculates X in (e.g.) `1, 2, 3, 4, 5` order, precision of 0.5 calculates X in (e.g.) `1, 1.5, 2, 2.5, 3, 3.5, 4, 4.5, 5` order, higher means less accurate - precision of 2 calculates X in (e.g.) `1, 3, 5` order.

`equasion` - Lua code that describes the equasion (but do NOT start with `y = `) (e.g. `x ^ 2`, `math.abs(5 + math.sqrt(x))`).

Will likely return a string containing the visual graph in text-based form.