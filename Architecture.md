# Newer architecture for manifest v3 version 0.1 (Oct 2023) - 'mv3' branch

This is the bare minimal historymap (v0.1). All the other parts, such as content script and data storage, will be added later.

![Architecture for mv3 branch v0.1](https://github.com/Vis4Sense/HistoryMap/blob/rebuild-mvc/doc/HistoryMap-architecture-2023.png)

# New Architecture 2.0 ('rebuild-mvc' branch)

As everything in life, the SenseMap architecture evolves over time, too. Hopefully for the better :-)

![new architecture 2.0](https://github.com/Vis4Sense/SenseMapExtension/blob/rebuild-mvc/doc/architecture2.jpg)

[source file (editable)](https://docs.google.com/drawings/d/1TkfG31nv7osqHRsitsuQwYL_fUiD1E9pHCkDg2smZs4/edit?usp=sharing)

## Main (architecture) changes
- Added user login
- Added database 
- The model/data is no longer shared between the MVCs.

# New Architecture ('rebuild' branch)

The new architecture tries to follow the model-view-controller pattern

![new architecture](https://github.com/Vis4Sense/SenseMapExtension/blob/rebuild/doc/new-architecture-2.jpg)

[(source file)](https://docs.google.com/drawings/d/1pc0u82kHqJPIAu27gSNsxwOK2GbV2J94-2jKESm6pwc/edit?usp=sharing)

* Each view has its own controller; 
* Each view has its own provenance (model);
* This way it should be easy to add new views (such as comparison support for online shopping);
* There may be similarities between the views, for example the 'history map' and the 'knowledge map'. This will allow reuse part of the code for view, controller, and provenance.
* Each top level directory in the js source code contains one set of module-view-controller, such as those for the 'browser view'.

# Old Architecture ('master' branch)

This is the current architecture of the rebuild branch: 

![old architecture](https://github.com/Vis4Sense/SenseMapExtension/blob/rebuild/doc/system-flow-v0.0.1.jpg)

[(source file)](https://www.lucidchart.com/invitations/accept/f8a51e8e-db4c-4eb2-844c-8007ba565929)

## Files related to browser features:

![files for browser features](https://github.com/Vis4Sense/SenseMapExtension/blob/master/master-branch-browser-window.png)

[(source file)](https://www.lucidchart.com/invitations/accept/f8a51e8e-db4c-4eb2-844c-8007ba565929)