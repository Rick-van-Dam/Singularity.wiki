## Lifetimes
Singularity supports lifetimes with the `With` method:
```cs
config.For<ITestService10>().Inject<TestService10>().With(Lifetime.PerCall);
```
And
```cs
config.For<ITestService10>().Inject<TestService10>().With(Lifetime.PerContainer);
```

The `Lifetime.PerCall` is the default setting which will give a new instance everytime you request a certain type. The `Lifetime.PerContainer` will always return the same instance. Also using `Lifetime.PerContainer` means that Singularity will create a instance before you even requested one.

## End of life cleanup
Contrary to some other ioc containers Singularity will not cleanup resources automagically for you. You can however use the `OnDeath` method to execute code such as calling `Dispose` when the lifetime ends:
```cs
config.For<ITestService10>().Inject<TestService10>().OnDeath(instance => instance.Dispose());
```

Lifetimes end when the container that created the instance is disposed. Its important to note that for dependencies configured with `Lifetime.PerContainer` this instance is created when you configure the container not when you request a instance.