## Configuring with module components
When using `Singularity.Duality` the framework already creates a container for you. You only have to configure the dependencies. This can be done by creating a component that implements the `IModule` interface. The interface itself is explained in more detail [here](https://github.com/Barsonax/Singularity/wiki/Modules).

When the entering a new scene `Singularity.Duality` will search the entire scene for any components implementing `IModule`. It will then call `Register` on all those components in order to setup the dependencies. A example component that implements `IModule` can be found below:
```cs
public class GameDependenciesComponent : Component, IModule
{
	public void Register(BindingConfig bindingConfig)
	{
		bindingConfig.For<IPathfinder>().Inject<Pathfinder>();
		bindingConfig.For<IGameManager>().Inject(() => GameObj.ParentScene.FindComponent<GameManagerComponent>(true)).With(Lifetime.PerContainer);
	}
}
```
Since this is just a example we used a very generic name but in a real application I do suggest to use a less generic name than `GameDependenciesComponent`.

## How are dependencies injected?
Ok you now know how to configure your dependencies but how do you actually get them in the components? Duality already creates the components so unfortunately we cannot use constructor injection here. Instead we have to resort to method injection. In order to use method you need is a component with a method thats marked with the `[Inject]` attribute:

```cs
public class ExampleComponent : Component
{
	public IGameManager GameManager { get; private set; }
	public IPathfinder Pathfinder { get; private set; }
	
	[Inject]
	public void Init(IGameManager gameManager, IPathfinder pathfinder)
	{
		GameManager = gameManager;
		Pathfinder = pathfinder;
	}
}
```

`Singularity.Duality` with then call those methods whenever a component is activated.

More info about method injection can be found in this [article](https://github.com/Barsonax/Singularity/wiki/Method-injection).