## Songs
* GET /api/Songs - (returns songs)
* GET /api/songs/:id - (returns a song)
* POST /api/songs - (uploads a song)
* PATCH /api/songs/:id - (edits a tracks info)
* DELETE /api/songs/:id - (remove a song)

## Follows
* POST /API/follows - (create a follow for an artist)
* DELETE /api/follow/:id - (removes a follow for an artist)

## Likes
* POST /API/likes - (create a like for a song/album/playlist)
* DELETE /api/likes/:id - (removes a like for a song/album/playlist)

## Playlist
* get /api/playlists - (returns playlists)
* GET /api/playlists/id - (returns a playlist)
* POST /api/playlists - (creates a playlist)
* PATCH /api/playlists/:id - (edits a playlist)
* DELETE /api/playlists/:id - (deletes a playlist)

## Picture
* GET /api/pictures/id - (returns a picture)
* POST /API/pictures - (uploads a picture)
* DELETE /api/pictures/:id - (deletes a picture)

## Recent Plays
* get /api/recent_plays - (returns recent Plays )

## Users
* GET /api/users/:userId - (returns user's profile)
* POST /api/users - (create an account)

## session
* POST /api/session - log in
* DELETE /api/session - log out