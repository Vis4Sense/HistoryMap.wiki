- node background colour: active tab - blue; favourite/starred node - yellow *
- node border: dashed for unopened tabs; solid for opened tabs *
- Different nodes have the same URL: existing node(s) with the same URL 'flashes' when the new node is added.
- auto panning/zooming to keep the active tab in focus *
  - Need buttons for zoom in and out
  - Semantic zoom instead of geometric zoom: the amount of information showed for node reduces as user zooms out; not just smaller size.
  - Zoom first, and then pan when it is not possible to fit everything in even after zooming out.
- node label disambiguation (compare the node label with its parent's and hide the duplicate part)
- Notes: showing only the highlights and annotations (a different view of history map?)
- page screenshot (shows when mouse over a node) *
- (last a few opened tabs - using node background colour?)
- (closed tab: transparent node?) possible issue: all nodes will be transparent after loading a saved session.
- (auto node resizing to fit more nodes: resize older nodes first)

Item marked with a * means at least some code is available in another branch: the 'master' branch or the 'rebuild-old'.