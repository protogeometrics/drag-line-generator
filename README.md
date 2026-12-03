# Protogeometrics Drag Line Generator

A free browser tool that makes fine-line art for diamond drag engravers and writes the G-code to cut it.

**Use it here: https://protogeometrics.github.io/drag-line-generator/**

It is one HTML file. Nothing to install, nothing is uploaded, and it works offline if you save the page.

## Why it exists

A drag engraver cannot vary depth. What it can vary is the direction and spacing of its lines, and each groove only flashes when light hits it at the right angle. So the interesting designs are fields of hatching at different angles. Drawing thousands of those lines by hand, or pushing them through CAM, is slow. This makes them directly.

## What it does

- **Patterns:** tessellations (tumbling blocks, hex pyramids, hexagons, triangles, squares, random cells), guilloché, waves, terrain, moiré rings, and a pitch ladder for testing a new material.
- **Text:** leave letters bare with the pattern around them, fill only the letters, or give the letters their own line angle. Any font installed on your computer works.
- **Fill area:** the whole box, or a shape you draw with movable corners and bendable edges.
- **Whole shapes only:** drops any tile the boundary would cut.
- **Preview:** a light-angle slider shows which lines will flash, and a cut-order view shows the path the tool will take.
- **Export:** DXF (R12), SVG, or G-code, in inches or millimeters. X0 Y0 is the center of the box.

## About the G-code

- Two controller styles:
  - **Fanuc or Haas:** O number, G54, G43 with an H offset, G2 and G3 with R, G28 home at the end.
  - **GRBL, Mach or LinuxCNC:** plain code with no program number, tool change, height offset or homing. Zero X and Y at the center and Z on top of the part before running it.
- The spindle stays off. A drag engraver is pulled, not spun. There is an option to orient and hold the spindle with M19.
- Program number, program name, tool number, height offset, feed, depth and plane heights are all inputs.
- By default it first traces the boundary in the air and stops at M0, so you can check the fit before anything touches the part.
- Curves are fitted with arcs to keep programs small.
- The program states its units with G20 or G21.
- Other controls may need edits. The output is plain text, so change whatever your machine wants.

## Prove it out first

Read the program, run it in graphics, and cut air before it touches a part. This tool is provided as is, with no warranty. What your machine does with the output is your responsibility.

## License

MIT. See [LICENSE](LICENSE).

Made by [Protogeometrics](https://protogeometrics.com), a precision CNC machine shop in Stafford, Texas. First cuts were made with an RDZ Engraver spring-loaded diamond drag tool; this project is not affiliated with RDZ.
