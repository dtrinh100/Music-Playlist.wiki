#  Database Design #

### Models ###

##### Primary Models #####
    
```
User {
  username: string
  f_name: string
  l_name: string
  pic_url: string
}
```

```
Song {
  id: integer
  name: string
  duration: integer
  audio_path: string
  likes: integer
  dislikes: integer
}
```

```
Location {
  id: integer
  country: string
  state: string
  city: string
}
```

##### Accessory Models #####

```
Playlist {
  id: integer
  song_id: integer
  username: string
}
```

```
Contribution {
  id: integer
  song_id: integer
  username: string
}
```

```
User_Location {
  id: integer
  username: integer
  location_id: integer
}
```

### Model Relations ###

From these rules:
* A `User` can have many `Song` in their playlist.
* A `User` can contribute many `Song`.
* A `Location` can have many `User`.

We get the following table-relationships:
* `User` (one-to-many) `Contribution` AND `Contribution` (one-to-one) `Song`.
* `User` (one-to-many) `Playlist` AND `Playlist` (one-to-one) `Song`.
* `User` (one-to-one) `User_Location` AND `User_Location` (many-to-one) `Location`.

### Database Schema ###

