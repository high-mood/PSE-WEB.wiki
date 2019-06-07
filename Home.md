# APP Routes

## Public routes

#### GET / or /index
Return homepage/login page

## Backend routes
### NOTE: Caller must be authorized (i.e. logged in)
#### GET /api/<user_id>/recently_played
Return json message with recently played songs for <user_id>

#### GET /api/<user_id>/top_songs
Return json message with top songs for <user_id>

#### GET /api/<user_id>/top_genres
Return json message with top genres for <user_id>

#### GET /api/<user_id>/total_time_spent
Return json message with total time spent listening for <user_id>

#### GET /api/<track_id>/mood
Return json containing mood information for <track_id>