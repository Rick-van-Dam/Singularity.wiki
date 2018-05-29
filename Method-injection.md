While not recommended sometimes you cannot get away with using just constructor injection and you have to use a different way to inject your dependencies. Because of this Singularity supports method injection through the `MethodInject` method:
```cs
var config = new BindingConfig();
config.For<ITestService10>().Inject<TestService10>();

var container = new Container(config);

var instance = new MethodInjectionClass();
container.MethodInject(instance);
```

The MethodInjectionClass is defined as follows:
```cs
public class MethodInjectionClass
{
    public ITestService10 TestService10 { get; private set; }

    [Inject]
    public void Inject(ITestService10 testService10)
    {
        TestService10 = testService10;
    }
}
```

When `MethodInject` is called the container will look for all methods that are marked with `[Inject]` and it will call those methods to provide the dependencies.