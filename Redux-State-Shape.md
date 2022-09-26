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
         comments: {
            commentId: {
                User: {id, username, imageUrl},
                body,
                createdAt,
                id,
                songId,
                updatedAt,
                userId,
            },
        songPlayer: {
            currentSongUrl: { songUrl }
        currentPlaylist: {
            playlistData,
                         }
            },
        }
    }