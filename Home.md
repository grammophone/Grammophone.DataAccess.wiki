This .NET Framework library abstracts data access and reinforces it with higher-level functionality.

At the center of the abstract contract is `IDomainContainer`.
This abstracts the repository class for communicating with the data store, which typically is
handled by `DbContext` descendants in Entity Framework or NHibernate's `ISession`.

Most properties and methods of `IDomainContainer` follow what is common in such frameworks.
In our interfaces derived from `IDomainContainer` which define the data repository, we expect to have
properties of type `IEntitySet<T>` or even Entity Framework's `IDbSet<T>`, depending on the level of 
framework abstraction we desire. 
There is one exception to the similarities: Transactions are leveraged to allow nesting of units of work. Let's see an example.

```C#
private void AddAlbum(Album album)
{
  if (album == null) throw new ArgumentNullException(nameof(album));

  using (var transaction = this.DomainContainer.BeginTransaction())
  {
    bool albumAlreadyAdded = this.DomainContainer.Albums.Any(a => a.ArtistID == album.artistID && album.Name == a.Name);

    if (albumAlreadyAdded)
      throw new LogicException($"The album '{album.Name}' has already been added to the artist's albums.");

    this.DomainContainer.Albums.Add(album);

    // The following is optional; it is provided for easy transition of existing code of frameworks which require it.
    // this.DomainContainer.Save();

    transaction.Commit();
  }
}
```

`DomainContainer` property is supposed to be our data repository interface.
The `Commit` method of the `ITransaction` we obtained via `BeginTransaction` method auto-saves any entities if needed
before committing the changes. Else it only commits the changes, falling back to the behavior of existing
framework. This permits building higher blocks of transactional works around `ITransaction` interface alone.
Thus we can define a method which uses the `AddAlbum` method several times but running in a single transaction:

```C#
private void AddAlbumsToGenre(string genreName, IEnumerable<Album> albums)
{
  if (genreName == null) throw new ArgumentNullException(nameof(genreName));
  if (albums == null) throw new ArgumentNullException(nameof(albums));

  using (var transaction = this.DomainContainer.Begintransaction())
  {
    var genre = this.DomainContainer.Genres.Create();
    this.DomainContainer.Genres.Add(genre);

    genre.Name = genreName;

    foreach (var album in albums)
    {
      AddAlbum(album);
      album.Genre = genre;
    }

    transaction.Commit();
  }
}
```

The method `AddAlbumsToGenre` will run in a single transaction. If any of the calls to `AddAlbum` in it
raises an exception, the whole unit of work will roll back.