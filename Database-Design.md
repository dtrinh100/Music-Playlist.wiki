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
  author: string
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
Contributions {
  id: integer
  song_id: integer
  username: string
}
```

### Model Relations ###

From these rules:
* A `User` can have many `Song` in their playlist.
* A `User` can contribute many `Song`.

We get the following table-relationships:
* `User` (one-to-many) `Contribution` AND `Contribution` (one-to-one) `Song`.
* `User` (one-to-many) `Playlist` AND `Playlist` (one-to-one) `Song`.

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
	`author` VARCHAR(255) NOT NULL,
	PRIMARY KEY (`id`)
);

ALTER TABLE `Contribution` ADD CONSTRAINT `Contribution_fk0` FOREIGN KEY (`song_id`) REFERENCES `Song`(`id`);
ALTER TABLE `Contribution` ADD CONSTRAINT `Contribution_fk1` FOREIGN KEY (`username`) REFERENCES `User`(`username`);
ALTER TABLE `Playlist` ADD CONSTRAINT `Playlist_fk0` FOREIGN KEY (`song_id`) REFERENCES `Song`(`id`);
ALTER TABLE `Playlist` ADD CONSTRAINT `Playlist_fk1` FOREIGN KEY (`username`) REFERENCES `User`(`username`);
```

###### It should be noted that `Playlist` and `Contribution` both have an `id` as their primary key but that the combination of the fields `song_id` and `username` could also serve as a composite primary key. ######

##### Destroyer-Schema #####
```
ALTER TABLE `Contribution` DROP FOREIGN KEY `Contribution_fk0`;
ALTER TABLE `Contribution` DROP FOREIGN KEY `Contribution_fk1`;
ALTER TABLE `Playlist` DROP FOREIGN KEY `Playlist_fk0`;
ALTER TABLE `Playlist` DROP FOREIGN KEY `Playlist_fk1`;

DROP TABLE IF EXISTS `User`;
DROP TABLE IF EXISTS `Contribution`;
DROP TABLE IF EXISTS `Playlist`;
DROP TABLE IF EXISTS `Song`;
```
