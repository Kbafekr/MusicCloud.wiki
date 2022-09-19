    store = {
        session: {
        user: {
            id,
            firstName,
            lastName,
            userName,
            email
        }
        songs: {
            songId: {
                    id,
                    userId,
                    albumId,
                    title,
                    description,
                    url,
                    imageurl
            }
        },
        albums: {
            albumId: {
                id,
                title,
                description,
                imageurl
            },
songPlayer: {
    currentSong: { songData }
    currentPlaylist: {
      playlistData,
      Songs : {
        songsData
      }
    }
  },
        }
    }