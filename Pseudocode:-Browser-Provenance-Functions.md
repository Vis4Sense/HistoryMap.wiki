/* Initializations and their Usage */

1. Set Count = 0
2. Initialize RecordID Array for recording Parent Tab Values 
3. Initialize recordNodeID Array for recording Node Id
4. Initialize recordNodeCounter Array for recording History Map
5. Initialize recordNodeTime Array for recording the time when node was created 
6. Initialize recordNodeLock Array for recording the node Lock

/* Conditions for function Calls */

1. If "New Tab" gets created Call function onCreatedCall()
2. IF "Tab Updates" Call function captureTabInformation()

/* Function Details */

**onCreatedCall():**

1. Check for the Tab Value when a tab gets created. 
2. If tab has no value then return 
3. If Tab returns openerTabId and url is not "chrome://newtab/" then set parent id = openerTabId   
2. If parent id is set then record the parent id for the tab in RecordID Array and consider this tab as edge
3. If parent id is not set then this is a new node and parent id will be the same as the tab id and record in RecordID Array. 
 
**captureTabInformation():**
1. Check for the Tab Value when a tab gets updated. 
2. If tab has no value then return 
3. If Tab belongs to empty or ignored urls and tab status is not complete then return 
4. IF Tab status is undefined or is null then 
        return 
   else
  
