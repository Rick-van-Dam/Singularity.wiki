When using `Singularity.Duality` the framework already creates a container for you. You only have to configure the dependencies. This can be done by creating a component that implements the `IModule` interface. The interface itself is explained in more detail [here](https://github.com/Barsonax/Singularity/wiki/Modules).

When the entering a new scene `Singularity.Duality` will search the entire scene for any components implementing `IModule`. A example component that implements `IModule` can be found below:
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

TODO: clarify when exactly dependencies are injected