## Lifetimes
Singularity supports lifetimes with the `With` method:
```cs
config.Register<ITestService10, TestService10>().With(CreationMode.Transient);
```
And
```cs
config.Register<ITestService10, TestService10>().With(CreationMode.Singleton);
```

The `CreationMode.Transient` is the default setting which will give a new instance everytime you request a certain type. The `CreationMode.Singleton` will always return the same instance. This instance is created the first time its requested.

## End of life cleanup
Contrary to some other ioc containers Singularity will not cleanup resources automagically for you. You can however use the `OnDeath` method to execute code such as calling `Dispose` when the scope ends:
```cs
config.Register<ITestService10, TestService10>().OnDeath(instance => instance.Dispose());
```

A Scope ends when the container is disposed. This means it will execute the OnDeath actions on all created instances.