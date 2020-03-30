```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "jae1",
        email: "jae@hotmail.com"
      },
      5: {
        id: 5,
        username: "music_man2",
        email: "music_man@gmail.com"
      },
      10: {
        id: 10,
        username: "beatzboi",
        email: "beatzz@gmail.com"
      }
    },
    songs: {
      2: {
        id: 2,
        title: "td/tmr",
        artist_id: 1
      },
      8: {
        id: 8,
        title: "mumbly wumbly",
        artist_id: 10
      },
      11: {
        id: 11,
        title: "nightnight",
        artist_id: 1
      }
    },
    likes: {
      6: {
        id: 6,
        user_id: 1,
        song_id: 8
      },
      8: {
        id: 8,
        user_id: 5,
        song_id: 11
      },
      13: {
        id: 13,
        user_id: 10,
        song_id: 2
      }
    },
    reposts: {
      3: {
        id: 3,
        user_id: 1,
        song_id: 8
      },
      18: {
        id: 18,
        user_id: 5,
        song_id: 11
      },
      22: {
        id: 22,
        user_id: 10,
        song_id: 2
      }
    },
    ui: {
      loading : false,
      modal : "modal1"
    },
    errors: {
      login: ["Incorrect username or password"],
      songForm: ["Song title cannot be blank"]
    },
    session: { currentUserId: 1 }
}
```