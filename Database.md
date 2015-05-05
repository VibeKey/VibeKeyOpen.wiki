[WIP]

# User

Users have a username (Username), password (Password), user level (User_level), and screen name (Name).
User level identifies what kind of user the user is.  Currently there are defined levels: Admin (access to entire site), DJs (can view/modify channel stuff), and normal Users (listen to music/upvote/downvote/request/etc.).  There should also be capability to listen anonymously (just listen, not upvote/downvote/request/etc.), although this will not be reflected in the User table.

### [Album](https://github.com/VibeKey/VibeKeyOpen/wiki/Database#album-1)

### [Media](https://github.com/VibeKey/VibeKeyOpen/wiki/Database#media-1)

### [Channel](https://github.com/VibeKey/VibeKeyOpen/wiki/Database#channel-1)

### [Profile](https://github.com/VibeKey/VibeKeyOpen/wiki/Database#profile-1)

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