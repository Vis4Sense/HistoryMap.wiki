Suggested changes v2
```
function onTabCreation(newTab) {
  add a new action to the action array use the information in newTab; 
  if there is a valid openerTabId, link to this node;
}

function onTabUpdate(changeInfo, tab) {
  if (previousTabStatus == complete && changeInfo.status == loading) { 
    // there is a change in url
    if (redirection) update current action/node;
    if (user typed a new url || clicked a link) create a new action/node;
  }      
  if (changeInfo.title) update node title/label;

  // we may need to process other types of changeInfo

  previousTabStatus = changeInfo.status;
}

```

Suggested changes
```
function updateAction(tab) {
    update the information of the 'action' element corresponding to 'tab' in the 'actionArray';
}

function addAction(tab) {
    actionArray.push(new Action(tab));
}

function onTabCreation(newTab) {
    addAction(newTab);
}

function onTabUpdate(tab) {
    if (finish loading) updateAction(tab);
    if (redirection) updateAction(tab);
    if (a link clicked by user) addAction(tab);
}
```

Current code

```
/* Initializations and their Usage */
1. Set Count = 0
2. Initialize RecordID Array for recording Parent Tab Values 
3. Initialize recordNodeID Array for recording Node Id
4. Initialize recordNodeCounter Array for recording History Map
5. Initialize recordNodeTime Array for recording the time when node was created 
6. Initialize recordNodeLock Array for recording the node Lock
7. Initialize recordNodeHasChild Array for recording ancestors existence

/* Conditions for function Calls */

1. If "New Tab" gets created Call function onCreatedCall()
2. IF "Tab Updates" Call function captureTabInformation()

/* Function Details */

**onCreatedCall():**

1. Check for the Tab Value when a tab gets created. 
2. If tab has no value then return 
3. If Tab returns openerTabId and url is not "chrome://newtab/" then set parent id = openerTabId   
2. If parent id is set then record the parent id for the tab in RecordID Array and consider this tab as edge and return
3. If parent id is not set then this is a new node and parent id will be the same as the tab id and record in RecordID Array. 
4. Create a node as well in History Map which later can be updated. 
5. Store All Incoming values from Tab in their respective Array. 
6. Set recordNodeID = +time // Generated Id with respect to time
7. Set recordNodeTime = time // the time when tab was created 
8. Set recordNodeCounter = count 
9. Set recordNodeLock = 1  and lock the node // 1 = Lock state, 0 = Unlock
10.Send it to history Map
11. Increase the count value by 1 
12. Return

**captureTabInformation():**
1. Check for the Tab Value when a tab gets updated. 
2. If tab has no value then return 
3. If Tab belongs to empty or ignored urls and tab status is not complete then return 
4. If Tab status is undefined or is null then return 

5. Check If Node is not locked then 
5a. Create a node in History Map 
5b. Store All Incoming values from Tab in their respective Array. 
5c. Set recordNodeID = +time 
5d. Set recordNodeTime = time  
5e. Set recordNodeCounter = count 
5g. Set recordNodeLock = 1  and lock the node 
5h. Set recordNodeHasChild Array = 1 for the Parent of this Node (Basically you reference the previous node and store against its parent that is has a child)
5i. Send it to history Map
5j. Increase the count value by 1 

6. Check if Node is locked then 
6a. If current tab has a child as per recordNodeHasChild then its a new node 
6b. Create a node in History Map 
6c. Store All Incoming values from Tab in their respective Array. 
6d. Set recordNodeID = +time 
6e. Set recordNodeTime = time  
6f. Set recordNodeCounter = count 
6g. Set recordNodeLock = 1  and lock the node 
6h. Set recordNodeHasChild Array = 1 for the Parent of this Node (Basically you reference the previous node and store against its parent that is has a child)
6i. Send it to history Map
5j. Increase the count value by 1 

7. If current tab has no child as per recordNodeHasChild then update the existing node and release the node lock
```