Welcome to the SenseMapExtension wiki!

If this is your first time involved in the SenseMap development, the information below will get you started:

1. If you haven't done any Chrome extension development before, have a look of [Google's tutorial on Chrome extension development](https://developer.chrome.com/extensions);

1. We use Git a lot (this is GitHub anyway :-). If you are not familiar with it, there are many good tutorials, such as https://www.atlassian.com/git/tutorials and https://try.github.io/. The most important part is the ['collaborating'](https://www.atlassian.com/git/tutorials/syncing), as you will be working in a team. Github also has [a lot of information on this](https://help.github.com/categories/collaborating-with-issues-and-pull-requests/). More details about the SenseMap branch structure and how to add your the changes [[here|Git branches and team work]].

1. We are using Behaviour-Driven Development (BDD), which is a good software engineering practice to keep code effective and of good quality. It closely relates to user requirements and testing. There are more details [[here|Testing and Behaviour Driven Development (BDD)]].

1. We also use [Agile development](https://www.tutorialspoint.com/agile/agile_primer.htm), which is another good software engineering practice. The link before explains the important concepts, and the 'user story' and 'task' match those from the BDD. We map them to GitHub items like this:
   - Sprint (Agile) <--> Milestone (Github)
   - (more detailed) User story (Agile) <--> Wiki page (Github)
   - Task  (Agile) <--> Issue (Github)

1. We are using the github [project board](https://github.com/Vis4Sense/SenseMapExtension/projects/1) to keep track of who is working on what and the progress. This is very similar to other project management tools such as [Trello](https://trello.com/).

1. Now, you are almost ready. Before diving into the coding, have a look of the SenseMap [[architecture|Architecture]] and existing bugs and planned features in the [issues](https://github.com/Vis4Sense/SenseMapExtension/issues). This is Phong, who coded the original SenseMap, explaining how the code in the simplified 'rebuild' branch works: https://youtu.be/0F2onoJ_3wQ

1. Now you are ready! Make sure to follow the development process mentioned in the [[Summary section on the BDD and testing page|Testing and Behaviour Driven Development (BDD)]]:

   1. Create the use case or user story (as a wiki page such as [[this one|Use Case: Creating Nodes and Edges]], until we find a better way);
   1. Create you own branch (as described [here](https://help.github.com/articles/github-flow/));
   1. Create the test suites and specs (using Jasmine) based on the user case or user story;
   1. Write the JS code according to use case/user story;
   1. Use Sinon-Chrome to create the test doubles of chrome api and any other external functions needed;
   1. Make sure the JS code passes all the unit tests;
   1. Tidy up the code: add comments and remove unnecessary bits;
   1. Ask someone to review your code (this will be mostly Kai or Phong), using github pull request;
   1. Merge the changes to the 'rebuild' branch.

**Have fun!**