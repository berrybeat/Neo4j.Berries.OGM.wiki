Well group relations maybe is not the best name, but let me explain.

Consider a situation where in a `Movie` you want to add different type of equipments under the movie and one way is to adjust your model like this:

```csharp
public class Movie {
    public Guid Id { get; set; }
    public List<Camera> Cameras { get; set; } = [];
    public List<Light> Lights { get; set; } = [];
}
```

This will work, but as your equipments list grow, you need to add them under the `Movie` class too. Now let's say we have an interface called `IEquipment`.


```csharp
public interface IEquipment;
```

Now `Camera` and `Light` will implement it.

```csharp
public class Camera: IEquipment {

}

public class Light: IEquipment {

}
```

Let's see how your movie will look like now:

```csharp
public class Movie {
    public Guid Id { get; set; }
    public List<IEquipment> Equipments { get; set; }
}
```

Now you can add equipments of any type to your movie. The `INodeConfiguration` will automatically get all implementations of `IEquipment` and will add them all as `EndNodeLabel` under the relation config.