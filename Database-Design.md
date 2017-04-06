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
##### Constructor-Schema #####

```
CREATE TABLE `User` (
	`username` VARCHAR(255) NOT NULL,
	`f_name` VARCHAR(255) NOT NULL,
	`l_name` VARCHAR(255) NOT NULL,
	`pic_url` VARCHAR(255) NOT NULL,
	PRIMARY KEY (`username`)
);

CREATE TABLE `Contribution` (
	`id` INT NOT NULL AUTO_INCREMENT,
	`song_id` INT NOT NULL,
	`username` VARCHAR(255) NOT NULL,
	PRIMARY KEY (`id`)
);

CREATE TABLE `Playlist` (
	`id` INT NOT NULL AUTO_INCREMENT,
	`song_id` INT NOT NULL,
	`username` VARCHAR(255) NOT NULL,
	PRIMARY KEY (`id`)
);

CREATE TABLE `Song` (
	`id` INT NOT NULL AUTO_INCREMENT,
	`name` VARCHAR(255) NOT NULL,
	`duration` INT NOT NULL,
	`audio_path` VARCHAR(255) NOT NULL,
	`likes` INT NOT NULL,
	`dislikes` INT NOT NULL,
	PRIMARY KEY (`id`)
);

CREATE TABLE `Location` (
	`id` INT NOT NULL AUTO_INCREMENT,
	`country` VARCHAR(255) NOT NULL,
	`state` VARCHAR(255) NOT NULL,
	`city` VARCHAR(255) NOT NULL,
	PRIMARY KEY (`id`)
);

CREATE TABLE `User_Location` (
	`id` INT NOT NULL AUTO_INCREMENT,
	`username` VARCHAR(255) NOT NULL,
	`location_id` INT NOT NULL,
	PRIMARY KEY (`id`)
);

ALTER TABLE `Contribution` ADD CONSTRAINT `Contribution_fk0` FOREIGN KEY (`song_id`) REFERENCES `Song`(`id`);
ALTER TABLE `Contribution` ADD CONSTRAINT `Contribution_fk1` FOREIGN KEY (`username`) REFERENCES `User`(`username`);
ALTER TABLE `Playlist` ADD CONSTRAINT `Playlist_fk0` FOREIGN KEY (`song_id`) REFERENCES `Song`(`id`);
ALTER TABLE `Playlist` ADD CONSTRAINT `Playlist_fk1` FOREIGN KEY (`username`) REFERENCES `User`(`username`);
ALTER TABLE `User_Location` ADD CONSTRAINT `User_Location_fk0` FOREIGN KEY (`username`) REFERENCES `User`(`username`);
ALTER TABLE `User_Location` ADD CONSTRAINT `User_Location_fk1` FOREIGN KEY (`location_id`) REFERENCES `Location`(`id`);
```

###### It should be noted that `Playlist`, `Contribution`, and `User_Location` all have an `id` as their primary key but that the combination of the fields `song_id` and `username` could also serve as a composite primary key for the first two tables and `username` and `location_id` for the last one. ######

##### Destroyer-Schema #####
```
ALTER TABLE `Contribution` DROP FOREIGN KEY `Contribution_fk0`;
ALTER TABLE `Contribution` DROP FOREIGN KEY `Contribution_fk1`;
ALTER TABLE `Playlist` DROP FOREIGN KEY `Playlist_fk0`;
ALTER TABLE `Playlist` DROP FOREIGN KEY `Playlist_fk1`;
ALTER TABLE `User_Location` DROP FOREIGN KEY `User_Location_fk0`;
ALTER TABLE `User_Location` DROP FOREIGN KEY `User_Location_fk1`;

DROP TABLE IF EXISTS `User`;
DROP TABLE IF EXISTS `Contribution`;
DROP TABLE IF EXISTS `Playlist`;
DROP TABLE IF EXISTS `Song`;
DROP TABLE IF EXISTS `Location`;
DROP TABLE IF EXISTS `User_Location`;
```
