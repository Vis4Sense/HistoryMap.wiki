# Node

A new **node** is created in the SenseMap when a new URL is added. This can be done by

1. manually entering the URL (in the address bar)
1. clicking a link on a page
1. any other user interaction that causes change in URL, such as pressing a button or right clicking and then choosing 'open in new tab'

It doesn't matter whether the new URL is opened in the existing tab or a new tab/windows.

# Edge

For case 1, there will be no new edge, just a new node representing the new URL.

For case 2 & 3, the new node should be linked to the node for the previous URL, i.e., the page where the link is in (case 2) or where the interaction happened (case 3).

