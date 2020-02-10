## Components organized as follows
1. Navigation Bar
2. Main Application
3. Music Player


## Routes


* /
1. welcome

* /login
1. session form

* /signup
1. Session Form

* /discover
1. RecentPlayIndex
2. PlaylistsIndex
3. AlbumsIndex

* /:artistId
1. Profile
2. Songindex
3. SongIndexItem

* /:artistId/:songId
1. SongShow
2. CommentIndex
3. CommentIndexForm

* /:artistId/playlist
1. PlaylistsIndex
2. PlaylistIndexItem

* /:artistId/album
1. AlbumsIndex
2. AlbumIndexItem

* /upload
1. UploadTrackForm



Bonus:
* /stream
* /library
