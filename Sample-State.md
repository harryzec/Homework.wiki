// still not really sure what ui is doing

entities: {
  song: {
    1: {
      id: 1,
      title: "Lights Up",
      genres: ["Pop Rock"],
      Tags: ["Chill", "Catchy"],
      Date Release: 10/12/2019,
      userId: 1,
      AlbumId: 1,
    },
    2: {
      id: 1,
      title: "Humble",
      genres: ["Hip Hop"],
      Tags: ["Trap"],
      Date Release: 6/11/2016,
      userId: 2,
      AlbumId: 2,
    },
  },
  users: {
    1: {
      id: 1,
      username: "harrysytz82",
      songsUploaded: [1],
      songLikes: [1],
      songComments: [2]
    },
    2: {
      id: 2,
      username: "KLamar43xoxo",
      songsUploaded: [2],
      songLikes: [1],
      UsersFollowed: [1],
      trackComments: [2]
    }
  },
  songComments: {
      1: {
          trackId: 1,
          userId: 2,
          body: "DAMN"
      },
      2: {
          trackId: 2,
          userId: 1,
          body: "Oh helllll yeah"
      }
  }
  songLikes: {
      1: {
          id: 1,
          userId: 1,
          trackId: 2
      }
  }
   Recent Plays: {
       1: {
          id: 1,
          userId:2,
          trackId: 1
      }
  }
},
session: { currentUserId: 25 }