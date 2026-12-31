# Tree spirals for WLED

`tree.htm` is a page that runs on the tree's own WLED controller. No custom firmware is needed.
It draws spiral animations to fit the 2D matrix, uploads them as GIFs and plays them with WLED's
built-in **Image** effect. Made for WLED 16.0.1 on an ESP32 with a 2D matrix set up.

1. Open `http://<tree address>/edit`, and upload `tree.htm`.
2. Open `http://<tree address>/tree.htm`.
3. Pick an effect, adjust it, then **Play on tree** or **Save as preset**.

After a WLED reset: set the LED outputs again, upload `tree.htm`, then use **Set up after a WLED reset** on
the page. It restores the 2D matrix and saves all effects as presets, with default settings.

- Spiral lies on its side or runs upside down: change the settings under **Tree layout**.
- Several trees on one controller: put them side by side in the matrix and set **Trees side by side**.
  With **Top row is the star**, the first matrix row gets its own color instead of the pattern.
- Each preset has its own `tree_p<number>.gif`. Files that no preset uses are deleted the next time you play or save.
- Opened anywhere other than the tree, the page is a preview only.
