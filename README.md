# jingchuang layout demo

Static snapshot of the layout view of one finished run of the chiplet co-design flow.

**Open it:** https://cyrus-bh-huang.github.io/jingchuang-layout-demo/

- Design: SP2-4R2G (4 Rocket tiles, 2 of them with Gemmini, and the uncore) running a ResNet-50 workload,
  split into 3 chiplets on an interposer with a mesh PDN.
- Shown: chiplet outlines, the block-level layout of each chiplet (blocks, power rings and stripes, signal
  pins; Nangate45 / FreePDK45), average power density, interposer PDN metal, micro-bumps and C4 bumps,
  static IR-drop heatmaps, the workload schedule and the convergence of the micro-bump placement.
- Use: mouse wheel to zoom, drag to pan, `F` to fit, click an object for its properties, checkboxes to
  switch layers.
- It is a snapshot: it does not run the flow and it does not change.
