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

```
type (
	User struct {
		Id           	bson.ObjectId 	`bson:"_id,omitempty" json:"id"`
		HashPassword 	[]byte        	`json:"hash_password,omitempty"`
		Email        	string        	`json:"email"`
		FirstName    	string        	`json:"first_name"`
		LastName     	string        	`json:"last_name"`
		PicUrl		string		`json:"pic_url"`
		UserLocation	Location	`json:"user_location"`
		Contributions	[]Song		`json:"contributions"`
		Playlist	[]Song		`json:"my_playlist"`
	}

	Song struct {
		Id          bson.ObjectId 	`bson:"_id,omitempty" json:"id"`
		Title 	    string		`json:"title"`
		Duration    time.Duration	`json:"duration"`
		AudioPath   string		`json:"audio_path"`
		Likes	    uint32		`json:"likes"`
		Dislikes    uint32		`json:"dislikes"`
	}

	Location struct {
		Id          bson.ObjectId 	`bson:"_id,omitempty" json:"id"`
		Country	    string		`json:"country"`
		State	    string		`json:"state"`
		City	    string		`json:"city"`
	}
)
```

##### Indexing
```
	userIndex := mgo.Index{
		Key:        []string{"email"},
		Unique:     true,
		Background: true,
		Sparse:     true,
	}

	userCollection := session.DB("database_name").C("users")

	if err = userCollection.EnsureIndex(userIndex); err != nil {
		log.Fatalf("Failed To Add Index: %s\n", err)
	}
```