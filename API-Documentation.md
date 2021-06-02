# API Routes
This web app uses the following API routes to dynamically update the page to create a single-page app-like feel for the user for specific features.

## Spots
#### A logged in user can edit their own profile
- GET /api/users/:id
- PUT /api/users/:id

## Matches
#### A logged in user can view matches and associated analysis
- GET /api/matches/:match_key

## Favorites
#### A logged in user can add view their favorite matches and add to/remove their favorites
- GET /api/users/:id/favorites
- POST /api/users/:id/favorites
- DELETE /api/users/:id/favorites/:id

## Comments
#### A logged in user can view comments, and create, edit, and delete their own comments
- GET /api/matches/:id/comments
- POST /api/matches/:id/comments
- PUT /api/matches/:id/comments/:id
- DELETE /api/matches/:id/comments/:id