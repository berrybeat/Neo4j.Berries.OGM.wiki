Node configuration will give you the option to define for example how your save should look like at the end when the save function is translated from a C# object to a Neo4j node.

## Before start
When registering the library in the dotnet's DI, the `Assembly` which you pass will define the group of `NodeConfigurations` that the library should take into account.

It is also important to know that it is `Mandatory` to have this configuration defined for all the nodes you hold in one domain.

Beside the assembly method, you can also build your configuration generically if it is not possible to implement the `INodeConfiguration`.

## How
To define a configuration you will simply implement `INodeConfiguration` for the object you want, like the following.
```csharp
public class MoviesConfiguration: INodeConfiguration<Movie>
{
    public void Configure(NodeTypeBuilder<Movie> builder) 
    {
        //Do the config
    }
}
```
Now the `NodeTypeBuilder` offers you some methods so you can define how your node should eventually look like. It is also possible top have no configuration setup in the `Configure` method, but more on that later.

## Relations
Your csharp object by default only understands what are the properties it directly owns and what are their types, but in neo4j it is a bit more complicated than that. You may need to define how this ownership should look like. For example, an instance of the following class only knows that there is `a list of People` which belongs to a `Movie` as `Actors`.
```csharp
public class Movie
{
    public Guid Id { get; set; }
    public string Title { get; set; }
    public string Year { get; set; }
    public List<Person> Actors { get; private set; } = [];
}
```
But in neo4j the actors connection with a movie could have different variations like:

<div align="center">
<img src="https://github.com/berrybeat/Neo4j.Berries.OGM/assets/57224511/3a04ab01-873a-42ab-b30e-b437d6063d04" alt="Neo4j incoming relation from person to the movie" /><br>
<i>Neo4j incoming relation from person to the movie</i>
</div>
<br>
<div align="center">
<img src="https://github.com/berrybeat/Neo4j.Berries.OGM/assets/57224511/176a136a-e351-4b0a-a03c-3de24c6aefb1" />
<br>
<i>Neo4j outgoing relation from movie to the person</i>
</div>
<br>
As you see the connection between a movie and and an actor, could be more than just listing actors under the movie and here the direction matters too. To define the relations you can use the following methods:

### To create a relation with multiple nodes
The following code is under `MoviesConfiguration.Configure`.
```csharp
builder.HasRelationWithMultiple(x => x.Actors, "ACTED_IN", RelationDirection.In);
```
The method above tells the library, whenever it wants to add a new actor to a movie, it needs to label the actor's relation as `ACTED_IN` from the actor to the movie.

**Note:** This relation will be automatically excluded from the properties map.

### To create a relation with a single node
The following code is under `MoviesConfiguration.Configure`.
```csharp
builder.HasRelationWithSingle(x => x.Director, "DIRECTED", RelationDirection.In);
```
The method above tells the library, whenever it wants to add a new director to a movie, it needs to label the director's relation as `DIRECTED` from the director to the movie.

As you see in both cases, we are connecting a person as once `Actor` and then `Director` to a movie, so a person can be both just like in real world.

**Note:** This relation will be automatically excluded from the properties map.

**Note:** At the moment there is no semantic meaning between `HasRelationWithMultiple` and `HasRelationWithSingle` since in neo4j all relations can be bidirectional and they could be `many to many *:*`. **The actions on what should happen with replacing single relations will be available in the upcoming versions** <br>
**Note:** When there is suppose to be a relation in the C# object, it must be adjusted in the `Configure` method.

### Handling merges
At the moment when it is needed to create a new node with it's relations to other nodes, the library tries to merge the target node. For example:


```csharp
var movie = new Movie {
    Title = "The Matrix",
    Actors = new List<Person> {
        new Person {
            FirstName = "Keanu",
            LastName = "Reeves",
            Id = 1
        }
    }
}
graphContext.Movies.Add(movie);
await graphContext.SaveChangesAsync();
```

Will be translated to

```cypherr
CREATE (m0:Movie { Title: 'The Matrix' })
MERGE (p0:Person { Id: 1, FirstName: 'Keanu', LastName: 'Reeves' })
CREATE (m0)<-[:ACTED_IN]-(p0)
```
The merge in `cypher` means, create the node if not found, but use it if found. Now the issue with the code above in csharp, is that you don't always have the full information of the target node, so you may only want to merge based on an `Id` and you will later update the node if this `Id` is given for update.

The OGM library will solve this issue by giving the developer the option to configure what data should be compared on merging. So to achieve this, your configuration for relations will look like this:

```csharp
builder
    .HasRelationWithSingle(movie => movie.Actors, "ACTED_IN", RelationDirection.In)
    .OnMerge() //here it will jump into the end node type to let the developer configure the merge to the end node
    .Include(x => x.Id)
```

* It is possible to add multiple includes and add different properties
* If no includes are passed for merge, the end node will be configured by the end node, node configuration if exists

## Properties
When mapping an object to a node in neo4j, maybe not all the properties are needed to be mapped. In this case those properties should be Included/Excluded. The relations must be excluded from the mapping as well.

### Excluded properties
Let's say from the movie object we need everything, except the relations. In this case we can do the following under `MoviesConfiguration` to achieve what we want.

```csharp
builder.Exclude(x => x.Actors);
```

This way, when the library is mapping the object to a node, it will ignore the `Actors` list.

### Included properties
Let's say the number of properties which must be included is lower than the number of exclusions. In this case, we can od the following under the `MoviesConfiguration`.

```csharp
builder.Include(x => x.Id);
builder.Include(x => x.Title, x => x.Description);
```

**Note:** The same type properties can be Excluded/Included with the same method as `params`.<br>
**Note:** If neither exclusions nor inclusions are defined, the library will try to map everything.

### Identifiers
Identifiers are needed specially when a merge is happening. A merge command happens if the `Merge` or `MergeRange` are directly called or if in `Add` or `AddRange` you are trying to have some relations too. For example, let's say we pick the `Id` under a person as Identifier like this:

```csharp
builder.HasIdentifier(x => x.Id);
```

Now when a merge is happening, the cypher will be like:

```cypher
MERGE(p:Person { Id: $id }) SET p.FirstName=$firstName, p.LastName=$lastName
```
In the cypher above, if a person with the passed id is found it will update it, otherwise will create it.


### Special types
The special types, like `Guid` or `Enums` are converted to string when saved to neo4j. Other types are still under investigation.


## Anonymous configuration
Under the GraphContext along with the explicitly defined `NodeSet<>`s, there is a method called `Anonymous()`. This method will accept the label of your node set and will give you a `NodeSet` object based on that label. The configuration for that anonymous NodeSet, should be passed while registering the GraphContext.

```csharp
builder.Services.AddNeo4j<ApplicationGraphContext>(builder.Configuration, options =>
{
    options
        .Configure(options => options.For("Person", builder =>
        {
            builder.HasIdentifier("Id");
        }));
});
```

As you see, here the configuration is a bit different and instead of passing the assemblies to build the config from, you will pass a configuration per label explicitly. These configurations will be stored as a Singleton as long as your service is alive.

## Conventions
In neo4j there are specific name conventions which we need to follow as much as we can. Some of these conventions conflict with C# conventions, but let's have a look.

### Relations
In neo4j, relations must be labeled with a verb. for example `Keanu Reeves` acted in `The Matrix`. Now to introduce this verb to neo4j, we should make is `SNAKE_CASE`. So the relation will be like `ACTED_IN`.

### Properties
This is where, there is going to be conflict between C# and neo4j and we can ignore this one, since the source of the object is C#. This means the properties can be stored in neo4j without converting their case. So the properties which this library saves in neo4j are going to be in `TitleCase/PascalCase`. By neo4j conventions, the property names must be `camelCase`.