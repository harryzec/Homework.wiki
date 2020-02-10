Songs

|          Name | Type     | Details  |
|--------------:|----------|----------|
| ID            | Integer  | Not Null |
| Title         | String   | Not null |
| Genre         | String   | Not null |
| Tags          | String   |          |
| Picture_id    | Integer  |          |
| Date released | datetime |          |
| album_id      | integer  |          |
| playlist_id   | integer  |          |


Follows
|    Name | Type    | Details  |
|--------:|---------|----------|
| user_id | Integer | Not Null |

Likes 
|        Name | Type    | Details |
|------------:|---------|---------|
| Album_id    | integer |         |
| Song_id     | integer |         |
| playlist_id | integer |         |

Playlist
|    Name | Type    | Details  |
|--------:|---------|----------|
| user_id | integer | not null |

Picture
|        Name | Type    | Details |
|------------:|---------|---------|
| user_id     | integer |         |
| song_id     | integer |         |
| album_id    | integer |         |
| playlist_id | integer |         |

Recent Plays
|     Name | Type    | Details  |
|---------:|---------|----------|
| user_id  | integer | not null |
| track_id | integer | not null |

User
|            Name | Type    | Details  |
|----------------:|---------|----------|
| Username        | string  | not null |
| email           | string  | not null |
| password_digest | string  | not null |
| session_token   | string  | not null |
| gender          | string  | Not null |
| age             | integer | Not null |