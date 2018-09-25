[@BindSqlRelation](@BindSqlRelation) allows specifying that marked field is external to SQL table as a relationship with another model entity.

DAOs work with associated entities, so usually it can be used to insert/update/select/delete a specific type of bean. Suppose you have a data source which data model is composed of two entities: album and song. There is a one-2-many relation between them.

```java
@BindTable
public class Album {
  public  long id;
  public String name;

  @BindSqlRelation(foreignKey = "albumId")
  public List<Song> songs;
}
```

```java
@BindTable
public class Song {
  public long id;
  public String name;
  
  @BindSqlColumn(parentEntity=Album.class)
  public long albumId;
}
```

`albumId` is the foreign key of the relation. `songs` field, marked with [@BindRelation](@BindRelation), can contain all album's songs and it can not be stored in a table column. Every class is managed by its DAO. If you want, you can link associated DAO to load an album and its songs with the use of `child selects`.

```java
@BindDao(Album.class)
public interface DaoAlbum extends DaoBase<Album> {
  @BindSqlSelect(childrenSelects={
    @BindSqlChildSelect(relation="songs", method="selectByAlbumId")
  })
  List<Album> selectAlbums();
}

@BindDao(Song.class)
public interface DaoSong extends DaoBase<Song> {

  @BindSqlSelect
  List<Song> selectAll();
	
  @BindSqlSelect(where="albumId=${albumId}")
  List<Song> selectByAlbumId(@BindSqlParam("albumId") long dummy);
}
```

In the above DAO definitions, method `selectAlbum` load all albums and for each album, to valorize `songs` field, uses the `DaoSong#selectByAlbumId`.
