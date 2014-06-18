## Repository Classes

Using NHibernateCocoon to get data in and out of your database is very simple and in many cases is only a couple lines of code. If you're using standard stateful NHibernate sessions, you'll need to use the `NHibernateRepository` class (this is most people), but if you're using stateless NHibernate sessions, you'll need to use the `NHibernateStatelessRepository` class.

```csharp
// Typical repository for albums
var albumRepo = new NHibernateRepository<Album>();

// But do this if using stateless sessions
var albumRepo = new NHibernateStatelessRepository<Album>();
```

Both repository classes expose a public `Session` property for accessing the NHibernate session, thus making it easy to switch from one to the other if needed. Just keep in mind that the `Session` property on NHibernateRepository is of type `ISession` while the `Session` property on NHibernateStatelessRepository is of type `IStatelessSession`.

_NOTE: Some methods exist in NHibernateRepository that do not exist in NHibernateStatelessRepository. These will be noted in the examples below._

## Examples

All examples below will use the standard NHibernateRepository class.

### Retrieve an entity based on its ID

NHibernateRepository, NHibernateStatelessRepository

```csharp
// Gets the album with ID 81

var albumRepo = new NHibernateRepository<Album>();

var albumId = 81;
var album = albumRepo.Get(albumId);
```

### Retrieve an entity based on the name and value of a property

NHibernateRepository, NHibernateStatelessRepository

```csharp
// Gets the artist with name Foo Fighters

var artistRepo = new NHibernateRepository<Artist>();

var propertyName = "Name";
var propertyValue = "Foo Fighters";
var artist = artistRepo.GetByProperty(propertyName, propertyValue);
```

### Retrieve the value of a property from an entity

NHibernateRepository, NHibernateStatelessRepository

```csharp
// Gets the email property for customer with ID 28

var customerRepo = new NHibernateRepository<Customer>();

var propertyName = "Email";
var idName = "CustomerId";
var idValue = 28;
var customerEmail = customerRepo.GetProperty<string>(propertyName, idName, idValue);
```

### Retrieve the values of many properties of an entity

NHibernateRepository, NHibernateStatelessRepository

```csharp
// Gets the title, email, and country properties for employee with ID 6

var employeeRepo = new NHibernateRepository<Employee>();

var propertyNames = new[] { "Title, Email, Country" };
var idName = "EmployeeId";
var idValue = 6;

var properties = employeeRepo.GetProperties(propertyNames, idName, idValue);
var values = (object[])properties[0];

var employeeTitle = values[0];
var employeeEmail = values[1];
var employeeCountry = values[2];
```

### Retrieve the first entity that matches criteria

NHibernateRepository, NHibernateStatelessRepository

```csharp
// Finds the first genre where the name contains "ck"

var genreRepo = new NHibernateRepository<Genre>();

var criteria = genreRepo.Session.CreateCriteria<Genre>();
criteria.Add(Restrictions.Like("Name", "%ck%"));

var genre = genreRepo.FindFirst(criteria);
```

### Retrieve the first entity that matches criteria (with sorting)

NHibernateRepository, NHibernateStatelessRepository

```csharp
// Finds the most recent invoice from Germany

var invoiceRepo = new NHibernateRepository<Invoice>();

var criteria = invoiceRepo.Session.CreateCriteria<Invoice>();
criteria.Add(Restrictions.Eq("BillingCountry", "Germany"));

var sortInvoiceDateDesc = new NHibernateRepositorySort("InvoiceDate", NHibernateRepositorySortDirection.Desc);
var sorts = new NHibernateRepositorySortList { sortInvoiceDateDesc };

var invoice = invoiceRepo.FindFirst(criteria, sorts);
```

### Retrieve entities that match criteria

NHibernateRepository, NHibernateStatelessRepository

```csharp
// Finds the line items that belong to invoice with ID 3

var invoiceLineRepo = new NHibernateRepository<InvoiceLine>();

var criteria = invoiceLineRepo.Session.CreateCriteria<InvoiceLine>();
criteria.Add(Restrictions.Eq("InvoiceId", 3));

var totalItems = 0;
var list = invoiceLineRepo.Find(criteria, out totalItems);
```

### Retrieve entities that match criteria (with sorting)

NHibernateRepository, NHibernateStatelessRepository

```csharp
// Finds the line items that belong to invoice with ID 11, sorted by track ID in descending order

var invoiceLineRepo = new NHibernateRepository<InvoiceLine>();

var criteria = invoiceLineRepo.Session.CreateCriteria<InvoiceLine>();
criteria.Add(Restrictions.Eq("InvoiceId", 11));

var sortTrackIdDesc = new NHibernateRepositorySort("TrackId", NHibernateRepositorySortDirection.Desc);
var sorts = new NHibernateRepositorySortList { sortTrackIdDesc };

var totalItems = 0;
var list = invoiceLineRepo.Find(criteria, sorts, out totalItems);
```

### Retrieve entities that match criteria (with sorting and paging)

NHibernateRepository, NHibernateStatelessRepository

```csharp
// Finds the first page of line items (page size of 5) that belong to invoice with ID 12, sorted by track ID in ascending order

var invoiceLineRepo = new NHibernateRepository<InvoiceLine>();

var criteria = invoiceLineRepo.Session.CreateCriteria<InvoiceLine>();
criteria.Add(Restrictions.Eq("InvoiceId", 12));

var sortTrackIdAsc = new NHibernateRepositorySort("TrackId", NHibernateRepositorySortDirection.Asc);
var sorts = new NHibernateRepositorySortList { sortTrackIdAsc };

var totalItems = 0;
var pageIndex = 0;
var pageSize = 5;
var list = invoiceLineRepo.Find(criteria, sorts, pageIndex, pageSize, out totalItems);
```

### Retrieve all entities

NHibernateRepository, NHibernateStatelessRepository

```csharp
// Finds all media types

var mediaTypeRepo = new NHibernateRepository<MediaType>();

var totalItems = 0;
var list = mediaType.FindAll(out totalItems);
```

### Retrieve all entities (with sorting)

NHibernateRepository, NHibernateStatelessRepository

```csharp
// Finds all media types, sorted alphabetically by name

var mediaTypeRepo = new NHibernateRepository<MediaType>();

var sortNameAsc = new NHibernateRepositorySort("Name", NHibernateRepositorySortDirection.Asc);
var sorts = new NHibernateRepositorySortList { sortNameAsc };

var totalItems = 0;
var list = mediaTypeRepo.FindAll(sorts, out totalItems);
```

### Retrieve all entities (with sorting and paging)

NHibernateRepository, NHibernateStatelessRepository

```csharp
// Finds the first page of media types (page size of 2), sorted alphabetically by name

var mediaTypeRepo = new NHibernateRepository<MediaType>();

var sortNameAsc = new NHibernateRepositorySort("Name", NHibernateRepositorySortDirection.Asc);
var sorts = new NHibernateRepositorySortList { sortNameAsc };

var totalItems = 0;
var pageIndex = 0;
var pageSize = 2;
var list = mediaTypeRepo.FindAll(sorts, pageIndex, pageSize, out totalItems);
```

### Retrieve entities based on the name and value of a property

NHibernateRepository, NHibernateStatelessRepository

```csharp
// Find tracks where the composer property is Foo Fighters

var trackRepo = new NHibernateRepository<Track>();

var propertyName = "Composer";
var propertyValue = "Foo Fighters";
var totalItems = 0;
var list = trackRepo.FindByProperty(propertyName, propertyValue, out totalItems);
```

### Retrieve entities based on the name and value of a property (with sorting)

NHibernateRepository, NHibernateStatelessRepository

```csharp
// Find tracks where the composer property is Foo Fighters, sorted alphabetically by name

var trackRepo = new NHibernateRepository<Track>();

var sortNameAsc = new NHibernateRepositorySort("Name", NHibernateRepositorySortDirection.Asc);
var sorts = new NHibernateRepositorySortList { sortNameAsc };

var propertyName = "Composer";
var propertyValue = "Foo Fighters";
var totalItems = 0;
var list = trackRepo.FindByProperty(propertyName, propertyValue, sorts, out totalItems);
```

### Retrieve entities based on the name and value of a property (with sorting and paging)

NHibernateRepository, NHibernateStatelessRepository

```csharp
// Finds the first page of tracks (page size of 3) where the composer property is Foo Fighters, sorted alphabetically by name

var trackRepo = new NHibernateRepository<Track>();

var sortNameAsc = new NHibernateRepositorySort("Name", NHibernateRepositorySortDirection.Asc);
var sorts = new NHibernateRepositorySortList { sortNameAsc };

var propertyName = "Composer";
var propertyValue = "Foo Fighters";
var totalItems = 0;
var pageIndex = 0;
var pageSize = 3;
var list = trackRepo.FindByProperty(propertyName, propertyValue, sorts, pageIndex, pageSize, out totalItems);
```

### Save (insert) an entity

NHibernateRepository, NHibernateStatelessRepository

```csharp
// Saves a new playlist to the database

var playlistRepo = new NHibernateRepository<Playlist>();

var playlist = new Playlist { Name = "New Playlist" };
playlistRepo.Save(playlist);
```

### Save (insert) or update an entity

NHibernateRepository only

```csharp
// Saves or updates a playlist to the database

var playlistRepo = new NHibernateRepository<Playlist>();

var playlist = new Playlist { Name = "New Playlist" };
playlistRepo.SaveOrUpdate(playlist);
```

### Save (insert) an entity then evict it from cache

NHibernateRepository only

```csharp
// Saves a new playlist to the database then evicts it from the cache

var playlistRepo = new NHibernateRepository<Playlist>();

var playlist = new Playlist { Name = "New Playlist" };
playlistRepo.SaveAndEvict(playlist);
```

### Evict an entity from cache

NHibernateRepository only

```csharp
// Evicts a playlist from the cache

var playlistRepo = new NHibernateRepository<Playlist>();

var playlist = playlistRepo.Get(17);
playlistRepo.Evict(playlist);
```

### Update an entity

NHibernateRepository, NHibernateStatelessRepository

```csharp
// Updates a playlist in the database

var playlistRepo = new NHibernateRepository<Playlist>();

var playlist = playlistRepo.Get(17);
playlist.Name = "Updated Playlist";
playlistRepo.Update(playlist);
```

### Merge an entity

NHibernateRepository only

```csharp
// Merges a playlist

var playlistRepo = new NHibernateRepository<Playlist>();

var playlist = playlistRepo.Get(17);
playlistRepo.Merge(playlist);
```

### Delete an entity using its ID

NHibernateRepository, NHibernateStatelessRepository

```csharp
// Deletes playlist with ID 17 from the database

var playlistRepo = new NHibernateRepository<Playlist>();

playlistRepo.Delete(17);
```

### Delete an entity using its object

NHibernateRepository, NHibernateStatelessRepository

```csharp
// Deletes playlist with ID 17 from the database

var playlistRepo = new NHibernateRepository<Playlist>();

var playlist = playlistRepo.Get(17);
playlistRepo.Delete(playlist);
```

### Delete entities that match criteria

NHibernateRepository, NHibernateStatelessRepository

```csharp
// Deletes all playlists that contains Classical from the database

var playlistRepo = new NHibernateRepository<Playlist>();

var criteria = playlistRepo.Session.CreateCriteria<Playlist>();
criteria.Add(Restrictions.Like("Name", "%Classical%"));

playlistRepo.Delete(criteria);
```

### Retrieve total number of entities that match criteria

NHibernateRepository, NHibernateStatelessRepository

```csharp
// Counts all tracks in the playlist with ID 8

var playlistTrackRepo = new NHibernateRepository<PlaylistTrack>();

var criteria = playlistTrackRepo.Session.CreateCriteria<PlaylistTrack>();
criteria.Add(Restrictions.Eq("PlaylistId", 8));

var count = playlistTrackRepo.Count(criteria);
```

### Check if at least one entity exists that matches criteria

NHibernateRepository, NHibernateStatelessRepository

```csharp
// Checks if any customers exist from state California and country USA

var customerRepo = new NHibernateRepository<Customer>();

var criteria = customerRepo.Session.CreateCriteria<Customer>();
criteria.Add(Restrictions.Eq("State", "CA"));
criteria.Add(Restrictions.Eq("Country", "USA"));

var exists = customerRepo.Exists(criteria);
```