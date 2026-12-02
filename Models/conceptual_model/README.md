# Emberlights Database - Conceptual Model
## Group Conceptual Model
![Group Conceptual Model](GroupConceptualModel.png)

### Entities & Attributes
1. Song
    - SongID
    - SongName
    - SongDuration
    - Artist
    - Album
2. Genre
    - GenreName
3. Playlist
    - PlaylistID
    - PlaylistName
    - CreationDate
4. Album
    - AlbumID
    - AlbumTitle
    - ArtistName
### Relationships
- Song is in Playlist M:M
- Song has Genre M:1
- Genre defines Playlist 1:M
- Song is in an Album M:1
