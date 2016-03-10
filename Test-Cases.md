### Check list before releasing
1. New version in `manifest.json`
2. Set `debugging = false` in `background.js` => browser and SenseMap window will be resized to 50%, side by side
3. Set `closeConfirmation = true` in `index.js` => refresh and close SenseMap window will be asked to confirm
4. Empty `datasetName` in `index.js`
5. Menu is hidden and Replay is removed in `index.html`

### Search, Highlight, Note
1. Google search a random keyword on the address bar
2. Highlight something on the search result page
3. Open 2 links in a new tab
4. Switch to one of them, highlight 3 texts, take 2 notes, edit a note, remove a note
5. Open a new tab, go to google home page and search
6. Navigate using all captured actions
7. Close some tabs and navigate again
9. Click on a link
10. Go back to the previous page and click on another link to test branching
11. Save, Load, Replay

### Map, Filter
0. New map
1. Google search 'palmer house hilton'
2. Click on 'map' tab to go to google map
3. Zoom/pan on map
4. Find direction to 'chicago airport'
5. Zoom/pan on map
6. Close direction
7. Click on 'booking.com' link
8. Change 'date' and search
9. Change 'room', 'adults'
10. Click on nodes to navigate
 
### SenseMap Interaction
1. Remove leaf node, branch node, root node
2. Put them back
3. Add links from: leaf node, branch node, root node
4. Hide, relink, add new link from that source
5. Remove link
6. Favorite/unfavorite nodes
7. Minimize/restore nodes
8. Set key image in some pages and check tooltip
9. Move nodes around
10. Click on some nodes, do some highlights
11. Open new pages
12. Save, Load, Replay
