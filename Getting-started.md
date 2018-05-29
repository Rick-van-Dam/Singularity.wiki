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

