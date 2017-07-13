# Participants

- Kai
- Humzah
- Reday
- Shahzaib

## Absent

- Phong
- Ameesha

# Agenda (to discuss)

1. Explanation of how the browser-provenance.js works: The browser-provenance.js has changed quite a bit since Phong’s last talk, and I will explain how it works currently.

   - The 'changeInfo' status and 'tab' object.
   - The logic to detect URL change, redirection, etc.

(Screen recording (no sound from headphone): https://youtu.be/U5z8QMXG2yo)

2. Update on the sinon testing: Phong and I have also been improving the sinon testing, and Phong will show the latest example of testing (spoiler: much cleaner than before)
   - Focus on sinon testing: does not require async testing, which is causing problems
   - Test/run the actual extension code (the old test example does not)
   - Move the test code from 'beforeAll' (only meant for setup) to within 'it'
   - Test should be independent of the code, i.e., changes in the code should not affect the test. 

(Screen recording (again no sound from headphone) https://youtu.be/gFRJytlMI6E)

3. Discussions about individual progress.

   - Improve the test coverage: including more test cases/URLs

3. Planning. We almost passed the learning stage, and will move a bit faster from now on. There are still quite a few features missing for the online study. Have a look [[Missing Features in the Rebuild branch for Online User Study]] and see which part you will be interested in. We will need to set the goals for Jul, Aug, and Sep, so we can start the experiment after Sep.
   - Go through the features on [[Missing Features in the Rebuild branch for Online User Study]]

(Screen recording https://youtu.be/kBb6mcSdBD8)

# Discussion Points

Frontend: Humzah?

Backend: Reday?, Shahzaib?

- This is **completely temporary**, and we will revisit this after we finish the 'behaviour' for the missing features. 

- This is also the possibility to be involved on both front and back end. 

# Action Points
   - Only sinon testing now; we will come back to Jasmine (real browser) testing later.
   - ~~File renaming, such as from 'browser-provenance.js' to 'browserProvenance.js'~~
   - **(Everyone) Update existing test using the new sinon example and merge the test specs into the rebuild branch (before the 'behaviour', by the end of this week?)**.
   - Create the 'behaviour' of each features in [[Missing Features in the Rebuild branch for Online User Study]]
        - **Reday and Shahzaib to complete the 'behaviour' for the backend ~~by next week~~**
        - **Humzah and Kai to complete the 'behaviour' for the frontend ~~by next week~~**
   - Decide the frontend and backend team
   - Decide the milestone (scrum target) for each week