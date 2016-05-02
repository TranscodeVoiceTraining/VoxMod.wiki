# Plan
A high level plan of what functionality we want in the app. Mostly focusing on what we need for a minimal viable product.

## Learning Galaxy
Current status: Static png image in place on website. Content for some of the trees is in UXCopy and the LearningTree folder.
- Users should be able to navigate through the galaxy by clicking nodes
- ...

## Data storage
Curent status:
- Key value local storage set up in storage.js

TODO:
- Consider setting up some kind of server and database

## Data tracking graph
Current status: 
- Highcharts chart working on graph.html and .js.
- Only integration with website is through link on recording page
- Graph displays the historical voice frequency analysis data stored for the user.

TODO:
- Need to be able to switch between displaying frequency and other voice data
- Styling? It's currently using standard styles.
- Needs to be integrated with the rest of the website - have a link to it in a menu?

## Recording and analysis
Current status: 
- samples your voice and detects pitch and pitch variance.
- Displays real time graph.
- Stores data about each recording - time, pitch etc.

TODO:
- Ability to add other tags to the recording data for context (e.g. 'early in morning', 'getting over a cold' etc.)
- Option to save voice clip - either to a local file or to a database
- Detect [[other gendered voice markers|voice-analysis]]

## Goal setting
Current status: still at the brainstorming stage I think. The following is just ideas I remember being suggested
- Users need to be able to set goals for how they want to change their voice
  - Could start with just setting a desired pitch, range etc.
  - Could have samples of other people's voices and their characteristics, to give them an idea of what they're aiming for
  - Could shift the user's voice to the goal pitch etc. and play it back to them?
- Should be integrated into learning tree (I think)