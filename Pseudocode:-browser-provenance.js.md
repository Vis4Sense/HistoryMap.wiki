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