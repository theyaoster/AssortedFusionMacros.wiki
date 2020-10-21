# Macro Index

Here's a list of the macros in the package, what they do, and how to use them.

## EquilateralTriangle

An equilateral triangle mask.

## Hexagon

A regular hexagon mask.

## OutputMask

Often times, I want to mask a specific output (e.g. output of a merge node or transform node), but doing this by hand requires an extra merge node with a transparent background. This macro combines everything so all you need to do is connect the desired input and the desired mask to this node.

## Pentagon

A regular pentagon mask.

## RadialWipe

A macro that radially wipes a circular area. The 'Angle' parameter controls the start and end of the sector that should be shown, and the rest is hidden. A start angle of 0 and end angle of 360 shows the entire circle, and a start angle of 90 and an end angle of 180 shows a quarter circle (bottom right). Positive angle changes move clockwise.

By default, the area that is "revealed" is a solid color, but this can be used with a Bitmap node to mask anything.

## SweepMask

A macro that uses a line to sweep across a rectangular area and reveal it. This allows for sweeping left, right, up, and down, but the mask can also be rotated. Currently, the line must be a solid color.