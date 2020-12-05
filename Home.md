Creating a DB necessary for the project:

CREATE TABLE Songs(
    id int PRIMARY KEY IDENTITY,
    title varchar(255),
    artist VARCHAR(255),
    category VARCHAR(255),
    playtime int,
    filePath VARCHAR(255)
    
 );  


CREATE TABLE Playlists(
 	id int PRIMARY KEY IDENTITY,
 	playName varchar(255),
    numberOfSongs int,
    totalPlaytime int
 	); 



CREATE TABLE PlaylistItems (
    songID int,
    playlistID int,
    FOREIGN KEY (songID) REFERENCES Songs(id),
    FOREIGN KEY (playlistID) REFERENCES Playlists(id),
    PRIMARY KEY (songID, playlistID)
); 

