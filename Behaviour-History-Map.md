1. node background colour: active tab - blue; favourite/starred node - yellow *
1. node border: dashed for unopened tabs; solid for opened tabs *
1. Different nodes have the same URL: existing node(s) with the same URL 'flashes' when the new node is added.
1. auto panning/zooming to keep the active tab in focus *
   1. Need buttons for zoom in and out
   1. Semantic zoom instead of geometric zoom: 
      1. the amount of information showed for node reduces as user zooms out; not just smaller size.
      1. First reduce the size of nodes _without_ highlight or annotation. When all such nodes are reduced to a dot, 
      1. Reduce the size of node _with_ highlight or annotation, but not only smaller not to a dot.
   1. Zoom first, and then pan when it is not possible to fit in everything even after zooming out.
1. node label disambiguation: compare the node label with its parent's and replace the duplicate part with '...'
1. 'Note view': a history map view that shows only the highlights and annotations; all other nodes are reduced to minimal (a dot).
  1. This is not needed if the 'auto zoom/pan' works.
1. page screenshot/thumbnail*: shows a screenshot/thumbnail of a webpage when mouse over a node
1. Closed tab: greyed out nodes or dashed borders.
1. last a few opened tab: 
   1. boldness of the font: the more recent, the bolder
   1. Only the three most recent nodes; so there is enough visual difference in boldness.

Item marked with a * means at least some code is available in another branch: the 'master' branch or the 'rebuild-old'.