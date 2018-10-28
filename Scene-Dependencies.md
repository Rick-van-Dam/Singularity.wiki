When the entering a new scene `Singularity.Duality` will search the entire scene for any components implementing `IModule`. It will then call `Register` on all those components in order to setup the dependencies. A example component that implements `IModule` can be found below:
```cs
public class GameDependenciesComponent : Component, IModule
{
	public void Register(BindingConfig config)
	{
		config.For<IPathfinder>().Inject<Pathfinder>();
		config.For<IGameManager>().Inject(() => GameObj.ParentScene.FindComponent<GameManagerComponent>(true)).With(Lifetime.PerContainer);
	}
}
```
Since this is just a example we used a very generic name but in a real application I do suggest to use a less generic name than `GameDependenciesComponent`.