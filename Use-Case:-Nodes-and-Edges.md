# Overview

In SenseMap, particularly the 'history map', the **_nodes_** represent the url/webpages user opened and the **_edges_** represent the relationships between the nodes. 

Below are currently how the nodes and edges are created. However, they can (and will) change so long as it will make it easier for the users to understand what happened and/or conduct analysis (**this is always the most important**).

# Node

## New node

A new **node** is created in the SenseMap when the URL is changed. This can happen when user

1. manually enters a URL (in the address bar);
1. clicks a link on a page (doesn't matter whether the link is opened in the existing tab or a new tab/windows);
1. performs any other interaction that causes change in URL, such as pressing a 'button'.

## No new node

There are also a few exceptions: 

1. **Ignored URLs:** Currently all Chrome URLs are ignored. Examples are 'new tab' (`chrome://newTab`) and extension page (`chrome://extensions`). When such a page/url is opened, no new node is created in the history map.
1. **URL Redirection:** In this case, user didn't perform any action, but rather the website changes the URL automatically. It often does not make much sense to show the intermediate URL (is there any case for showing it?).

## Unclear cases

There are also cases that are not decided yet:

1. **Duplicating URLs:** what should happen when two tabs have the exact same url? Examples are the 'duplicate' option from the tab right-click menu and user types in the same url (such as google.com) in different tabs. Should there be one or two nodes?


## Challenges

- It can be difficult to get the right (concise) URL when page re-direction happens.

# Edge

## New Edge
An edge is added to connect two nodes if there is some 'relationship' between the two. 
For case 1, there will be no new edge, just a new node representing the new URL.

For case 2 & 3 under 'New Node', the newly created node should be linked to the node for the previous URL, i.e., the page where the link is in (case 2) or where the interaction happened (case 3).

## No New Edge

## Unclear

only when a new node is created. If there is no new node; there is no new edge. However, there 

## Challenge

Correctly detecting case 3 can be difficult

* Currently, the way to detect right-clicking and then 'open in new tab' is not reliable. 
* I am not sure if button clicking or any other user interaction caused URL update is detected at all
* Page update caused by ajax call doesn't change the URL (?). Not clear how to detect this.
