Explanation of how the graph works (according to characters):

`*` - likely the exact, non-rounded point (doesn't yet always apply to multiple `*` characters in a single X row),

`.` - fill in rows where there are no points. Made to make a visual connection between points (fills are (currently) copies of the last row with existing points),

`-` - X row where Y is 0 (but X is not 0 too),

`|` - Y column where X is 0 (but Y is not 0 too),

`+` - point where X and Y is 0,

`^` - Y character on the top that adds a visual look of a drawn graph,

`>` - X character on the right side that adds a visual look of a drawn graph,

` ` - empty space.

Some of the characters may not be always visible on the graph due to either points/fill overlapping them or due to points and/or fill not being calculated.