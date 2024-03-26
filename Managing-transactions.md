By default each command the OGM library runs, will be running inside a transaction. For example:

```csharp
graphContext.Movies.Add(movie1);
graphContext.Movies.Add(movie2);
graphContext.People.Add(person1);
graphContext.SaveChangesAsync();
```

Will be translated to

```cypher
CREATE (movie0:Movie { /* movie0 props */ })
CREATE (movie1:Movie { /* movie1 props */ })
CREATE (person1:Person { /* person1 props */ })
```

and the above block will be sent to neo4j in one transaction. Now there will be cases where you need to manage this transaction by yourself and if one business logic fails, you wish to rollback all your changes and save nothing to perhaps keep your data consistent.

## Explicit transactions
When it is needed to handle the transaction's commit stage, then you need to open an explicit transaction. To do so, the OGM library offers an `OpenTransaction` method for you to run your business code block in this transaction.

```csharp
graphContext.Database.BeginTransaction(async () => {
    graphContext.Movies.Add(movie1);
    await graphContext.SaveChangesAsync();
    graphContext.Movies.Add(movie2);
    await graphContext.SaveChangesAsync();
});
```
At the end of the above block, the `Transaction.Commit` will run automatically. Now let's assume the block fails.

```csharp
graphContext.Database.BeginTransaction(async () => {
    graphContext.Movies.Add(movie1);
    await graphContext.SaveChangesAsync();
    throw new Exception("I'm a failure");
    graphContext.Movies.Add(movie2);
    await graphContext.SaveChangesAsync();
});
```
Now in the case above, the function will catch exception and will call `Transaction.RollBack` then will `throw;` the exception again for the business logic to be caught.


**Note:** The nested transactions are not yet supported. In case you are using `MediatR` and each command is opening their own transaction, you need to keep track of your opened transaction in the root command, yourself.