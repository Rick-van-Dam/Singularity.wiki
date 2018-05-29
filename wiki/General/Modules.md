A module in Singularity is nothing more than a class that implements the `IModule` interface. The intention of this interface is to enable developers to group together related dependencies and make it easier to discover dependencies in a application.

`Singularity.Duality` uses this discovery feature when a scene is entered as it will search for all components that implement `IModule` in the scene. It will then use these components to configure the dependencies. A example component that implements `IModule` can be found below:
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