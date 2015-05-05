# Database Object Reference
The database is used to store important information required by the back-end for running the media server. It keeps track of information including user credentials, song and album information, and more. The database is purely text relational, and the media server is connected through the Java back-end. In terms of media usage, the database returns local file paths.


## UML Diagram
![](https://github.com/VibeKey/VibeKeyOpen/blob/master/Documentation/Diagrams/ERDiagramPretty.png)


## Reference Table of Contents

### [Album](https://github.com/VibeKey/VibeKeyOpen/wiki/Database#album-1)

### [Media](https://github.com/VibeKey/VibeKeyOpen/wiki/Database#media-1)

### [Song](https://github.com/VibeKey/VibeKeyOpen/wiki/Database#song-1)

### [Playlist](https://github.com/VibeKey/VibeKeyOpen/wiki/Database#playlist-1)

### [Channel](https://github.com/VibeKey/VibeKeyOpen/wiki/Database#channel-1)

### [Profile](https://github.com/VibeKey/VibeKeyOpen/wiki/Database#profile-1)

### [User](https://github.com/VibeKey/VibeKeyOpen/wiki/Database#user-1)

# Album
The album object holds information about music albums and their artists.

### Id
**Type:**
 INT

**Size:**
 11

### Num_Tracks
**Type:**
 INT

**Size:**
 11

### Artwork_path
**Type:**
 VARCHAR

**Size:**
 45

### Artist
**Type:**
 VARCHAR

**Size:**
 45

### Name
**Type:**
 VARCHAR

**Size:**
 45


# Media
This is the main object for individual songs, talks, programs and their media file data. The Song object on the database will be used to store a simplified version for playlists.

### Id
**Type:**
 INT

**Size:**
 11

### Filepath
**Type:**
 VARCHAR

**Size:**
 200

### Release_Year
**Type:**
 YEAR

**Size:**
 (Default)

### Length
**Type:**
 TIME

**Size:**
 (Default)
### Artist
**Type:**
 VARCHAR

**Size:**
 100

### Name
**Type:**
 VARCHAR

**Size:**
 100

### Genre
**Type:**
 VARCHAR

**Size:**
 100

### Size
**Type:**
 Integer

**Size:**
 11

# Song
The song object is a more simple database object that tracks ID and track_number in a playlist.

### ID
**Type:**
 INT

**Size:**
 11

### Track_number
**Type:**
 INT

**Size:**
 11

### SelectCount
**Type:**
 INT

**Size:**
 11

# Playlist
The playlist object is a basic object that is stored with an ID and name. The actual playlist contents are stored directly in the Java code on the back-end client.

### ID
**Type:**
 INT

**Size:**
 11

### Name
**Type:**
 VARCHAR

**Size:**
 45

# Channel
A radio station channel is stored with an ID and name.

### Id
**Type:**
 INT

**Size:**
 11

### Name
**Type:**
 VARCHAR

**Size:**
 45

# Profile
A profile is used at login and is stored with an ID, description, and icon.

### ID
**Type:**
 INT

**Size:**
 11

### Description
**Type:**
 TEXT

**Size:**
 (Default)

### Icon
**Type:**
 VARCHAR

**Size:**
 100

# User
A user object stores its login credentials, name, and user level.

### Username
**Type:**
 VARCHAR

**Size:**
 45

### Password
**Type:**
 VARCHAR

**Size:**
 45

### Name
**Type:**
 VARCHAR

**Size:**
 45

### User_level
**Type:**
 INT

**Size:**
 11