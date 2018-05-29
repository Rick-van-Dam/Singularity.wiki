## Configuring Dependencies
Setting up the container is straightforward and easy:
```cs
var config = new BindingConfig();
config.For<ITestService10>().Inject<TestService10>();

var container = new Container(config);
```

You can then request a instance by calling GetInstance:
```cs
var value = container.GetInstance<ITestService10>();
```

Not very exciting yet right? Lets say we have a slightly different config:
```cs
config.For<ITestService10>().Inject<TestService10>();
config.For<ITestService11>().Inject<TestService11>();
```
The `TestService11` class looks like this:
```cs
public class TestService11 : ITestService11
{
    public ITestService10 TestService10 { get; }
    public TestService11(ITestService10 testService10)
    {
        TestService10 = testService10;
    }
}
```

When you request a `ITestService11` instance it will automatically inject a instance of type `ITestService10` which in this case will be a `TestService10` instance into the `TestService11` instance:
```cs
var value = container.GetInstance<ITestService11>();
```

How does this work? If there is only 1 constructor then Singularity will use that constructor's arguments types to determine what to inject. This also applies to dependencies configured with expressions:
```cs
config.For<ITestService10>().Inject<TestService10>();
config.For<ITestService11>().Inject((ITestService10 testService10) => new TestService11(testService10));
```
In this case the expression arguments will be used.

## Lifetimes
Singularity also supports lifetimes:
```cs
config.For<ITestService10>().Inject<TestService10>().With(Lifetime.PerCall);
```
And
```cs
config.For<ITestService10>().Inject<TestService10>().With(Lifetime.PerContainer);
```

The `Lifetime.PerCall` is the default setting which will give a new instance everytime you request a certain type. The `Lifetime.PerContainer` will always return the same instance.