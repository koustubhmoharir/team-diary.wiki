# Roadmap for development

## Web front-end
The first step will be to develop a basic web front-end using React for the views, React-router for routing, MobX for managing state, and Jest for testing. A fake server will be used during this phase as the data source. For the first phase, the front-end will have 4 pages
1. Login page
2. Home page showing a reverse chronological view of the team diary with filters on date and user.
3. Editor page used to post to the diary. This should be a mark down editor with a preview.
4. Comment page to view the comment thread for any entry with an editor for a new comment.

Apart from a view component for each page, there should be a component that provides methods to login and logout, and make other requests to the server.

There should be one top level object that holds all the data in the app. This can be composed of other objects, one object per log entry and its comments, one object for each comment, etc. These objects will use MobX so that the views can react to changes in these objects. These objects will have methods that can be called from the views.

The first set of tests will make sure that these objects behave as intended.
