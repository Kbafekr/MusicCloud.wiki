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
        playlists: {
            playlistId: {
                id,
                userId,
                name,
                imageurl
            },
        }
    }