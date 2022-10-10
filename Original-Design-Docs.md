# Minimum Viable Product
The Twitter Clone is a pixel perfect application clone of the Twitter site. It was built using JavaScript, HMTL, CSS, React/Redux, Node.js, Sequlize, Express.js, SQLite3, GIPHY API, PicMo (project) and deployed with Heroku and cloud support from AWS.

## Application Features Include:
 - Create a User
 - Sign in a user
 - Sign in with a Demo user
 - Create, edit, view and delete a tweet (add image or gif feature included)
 - Create, edit, view and delete a comment on a tweet (add image or gif feature included)
 - Follow and unfollow other users
 - Like and unlike tweets
 - Retweet tweets


## Backend 
 https://github.com/skimby/Twitter-Clone/wiki/Backend-Database-Schema

## Implementation Timeline
#### Phase 1: Create DB schema and corresponding models, migrations and seed data | 3 days
 - Design a database schema
 - Create models and migrations
 - Add preliminary seed data
#### Phase 2: Backend  | 4 Days
 - User authentication 
 - Error handling
 - Build Tweets, Comments, Likes, Follows and Retweets routes
#### Phase 3:  Frontend  (User functions) | 2 days
 - User Login, Sign up and Demo User Functions 
 - Create a User state to determine access and authentication for the application.  
 - Create a demo user 
 - Re-route users with denied access to the home page.
#### Phase 4:  Frontend | Full CRUD Features (Tweets & Comments)  | 3 days
 - Create a Tweets full CRUD features by implementing multiple slices of state (Feed Tweets, Explore Tweets, Logged User Tweets, User Tweets and Current Tweet)
 - Multiple states must be created so that state does not overlap for several functions. 
 - Create a Comments full CRUD with one state.
#### Phase 5:  Frontend | Half CRUD Features (Likes, Follows and Retweets)  | 3 days
 - Create slices of state with respect to a Logged User's likes, follows, retweets versus a User's likes, follows, retweets.
 - Both a logged users' data and a user's data ( a user whose page we are currently on) are needed for proper functions. 
#### Phase 6: Implement GIPHY  |  1 day
 - Incorporate GIPHY's API key and create a route that searches their database for searched gifs to add as an attachment to your tweet or comment.
#### Phase 6:  Styling  |  1.5 weeks
 - Style all features (Nav bar to the left, middle section of altering components and recommended follows to the right)
 - Convert one create tweet and comment form to modals as well as an inline create tweet and comment form
 - Add a preview image and gif image for all uploaded content for comment and tweets
#### Phase 7:  Deployment and Testing
 - Deploy on Heroku and test for bugs.
 
## Bonus Features
 - Retweets feature (similar to likes)
 - Allowing users to upload or gif to their tweet or comment.
 - Implementing a pop up emoji picker (PicMo) to their tweet or comment.
 - Creating a get all likes, tweets and retweets component on the user page that collects all the user's actions
 - Verified badge for approved verified users (currently only implemented on the Demo user)
 - Modal forms
