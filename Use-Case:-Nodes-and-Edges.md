# Overview

In SenseMap, particularly the 'history map', the **_nodes_** represent the url/webpages user opened and the **_edges_** represent the relationships between the nodes. 

Below are currently how the nodes and edges are created. However, they can (and will) change so long as it will make it easier for the users to understand what happened and/or conduct analysis (**this is always the most important**).

# Node

## Ignored URLs

Currently all Chrome URLs are ignored. Examples are 'new tab' (`chrome://newTab`) and extension page (`chrome://extensions`). There are quite a few of these.

## New node

A new **node** is created in the SenseMap when a new URL is added. This can be done by

1. manually entering the URL (in the address bar)
1. clicking a link on a page
1. any other user interaction that causes change in URL, such as pressing a button or right clicking and then choosing 'open in new tab'

It doesn't matter whether the new URL is opened in the existing tab or a new tab/windows.

## No new node

1. URL Redirection
1. Refresh existing tab
1. Enter URL in a empty tab

## Challenges

* Currently SenseMap waits for a page to be fully loaded before creating its node. This can be an issue when a page takes a long time to complete loading.

~~It can be difficult to get the right (concise) URL when page re-direction happens.~~
* Google search result links are very long, containing the actual URL. It is possible to parse this to get the real URL. However, do we have do this manually for each website?
* Some page redirection results in completely different URL, so it will not be possible get the real URL from parsing. In such case, it is not clear how to detect there is a redirection happening and then wait for how long to get the new URL.

# Edge

For case 1, there will be no new edge, just a new node representing the new URL.

For case 2 & 3, the new node should be linked to the node for the previous URL, i.e., the page where the link is in (case 2) or where the interaction happened (case 3).

## Challenge

Correctly detecting case 3 can be difficult

* Currently, the way to detect right-clicking and then 'open in new tab' is not reliable. 
* I am not sure if button clicking or any other user interaction caused URL update is detected at all
* Page update caused by ajax call doesn't change the URL (?). Not clear how to detect this.
