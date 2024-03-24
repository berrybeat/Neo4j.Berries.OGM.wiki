To create new nodes, it is simple. After defining the configuration for your nodes, a new node can be added by simply accessing the `NodeSet<>` and call the `Add` or `AddRange` commands as follow.

### Add single node
```csharp
graphContext.Movies.Add(newMovie);
await graphContext.SaveChangesAsync();
```

### Add multiple nodes of the same type
```csharp
graphContext.Movies.AddRange(newMovies);
await graphContext.SaveChangesAsync();
```
### Add multiple nodes with different types
```csharp
graphContext.Movies.Add(newMovie);
graphContext.People.Add(newPerson);
await graphContext.SaveChangesAsync();
```
The `SaveChangesAsync` will run all the creation methods in one transaction against the database.<br>
When the `newMovie` object has some actors in it too, the `SaveChanges` will try to `merge` those actors with their relations as well. In neo4j `MERGE` means `MATCH` or `CREATE`. So if you want to make sure that you are matching correctly and are not planning to create a new node. In actor just specify the `Id` of the actor. If neo4j finds a node with that specifications it will only do a match.


**Good to know:** The default `Isolation Level` in neo4j is `read-committed`.