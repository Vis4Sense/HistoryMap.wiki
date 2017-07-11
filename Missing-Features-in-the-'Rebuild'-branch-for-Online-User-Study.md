(The features in brackets are optional)

Item marked with a * means the code is available in the 'master' branch; item without a * means some new code is needed.

# Front End

Browser window
- Text highlighting *
- Image highlighting * (what about multiple images?)
- Annotation *
- Going back to a highlighting or note *

History Map
- page screenshot (shows when mouse over a node) *
- node background colour: active tab - blue; favourite/starred node - yellow *
- node border: dashed for unopened tabs; solid for opened tabs *
- auto panning/zooming to keep the active tab in focus
- node label disambiguation (compare the node label with its parent's and hide the duplicate part)
- (last a few opened tabs - using node background colour?)
- (closed tab: transparent node?) possible issue: all nodes will be transparent after loading a saved session.
- (auto node resizing to fit more nodes: resize older nodes first)

# Backend 

mongoDB and Rest API
- User login
- Save session
- Retrieve session
- (share session)
- (search session)
- create different experiment conditions programmatically (via vis config file?)

Data analysis
- Data collected from SenseMap
- Google Analytics

Optional
- Knowledge map (free-form sensemaking)
- Notes: all the highlights and annotations (a different view of history map?)
- Table for comparison (for online shopping)
