## This is a rough draft of potential web pages and the data that would need to be displayed on each page.

### 1. SPLASH PAGE:
* Sign In button (pops up a modal)
* Create Account button (pops up a modal)
* Popular/trending songs
* Search

### 2. LOG IN/SIGN UP:【 MODAL 】
#### Sign Up Form:
* username, email, password, confirm password
#### Log In Form:
* email or username, password

### 3. HOME PAGE:
* Cards with songs user likes
* Most popular playlists
* Random playlists
* Most popular songs
* Random songs

### 4. USER PROFILE PAGE:
#### Header:
* pfp, banner image, username, location, bio, track count
#### Main:
* TABS:
* * ALL: song cards (order by createdAt DESC)
* * POP TRACKS: song cards (order by number of likes DESC)
* * PLAYLISTS: playlist cards (order by title)
* * LIKES: liked songs (order by createdAt DESC)
* * COMMENTS: comment cards (small) (order by createdAt DESC)
#### Sidebar:
* likes (song cards (small) limit 3 with 'see all' button)
* comments (comment card (small) limit 3 with 'see all' button)

### 5. EDIT PROFILE PAGE:
#### Form:
* username, email, pfp, banner image, location, bio

### 6. SONG PAGE:
#### Header/Main:
* song playback, artwork
* likes, num comments, artists pfp, genre, description
* add to playlist button, like button, artist profile button
#### Comment Section:
* container with cards of comment
* username, timestamp, content, time posted, user's pfp
* order by time posted
#### Sidebar:
* cards with other songs from the artist

### 7. SONG UPLOAD PAGE:
#### Form:
* artwork, audio file, title, genre, description
* cancel button, save button

### 8. EDIT SONG:【 MODAL 】
#### Form:
* replace artwork, title, genre, description
* cancel button, save changes button
* delete button with confirmation modal

### 9. PLAYLIST PAGE:
#### Header: [SAME LAYOUT AS SONG PAGE]
* Playlist artwork
* name, user, likes, track count, run time, updated time elapsed
#### Main:
* song cards (small)
(...)

### 10. PLAYLIST CREATION:【 MODAL 】
(...)

### 10. EDIT PLAYLIST PAGE:【 MODAL 】
* TABS:
* * Playlist Info: Form to edit title, description, artwork
* * Tracks: song cards (small) with 'remove song' button next to each song

### 11. SEARCH RESULTS PAGE:
...