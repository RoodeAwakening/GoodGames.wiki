* This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

# Ratings
### A logged in user may upvote, downvote, edit their vote, or delete their vote on a GoodGame Game with visible confirmation without causing a refresh/redirect
* POST /api/games/:id/ratings
* PATCH /api/games/:id/ratings
* DELETE /api/games/:id/ratings 


# Updating Comments
### A logged in user may delete comments on a GoodGame game with visible confirmation without causing a refresh/redirect
* DELETE /api/games/:id/comments/:id

