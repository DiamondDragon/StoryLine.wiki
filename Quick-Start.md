This page contains instruction required to install and configure **StoryLine** and test REST service. 

## Install NuGet packages
Two NuGet packages needs to be installed in order to implement test scenarios for REST service:
1. [StoryLine](https://www.nuget.org/packages/StoryLine/) package which contains core functionality of framework.
2. [StoryLine.Rest](https://www.nuget.org/packages/StoryLine.Rest/) package which contains REST-specific actions and expectations.

## Set global settings
**StoryLine** package doesn't require any configuration. The only configuration is required for **StoryLine.Rest**. The following lines must be executed **once** for your test pack execution. 

```c#
StoryLine.Rest.Config.AddServiceEndpont("MyService", "http://localhost:1234/");
StoryLine.Rest.Config.SetAssemblies(typeof(Config).GetTypeInfo().Assembly);
```

If you are using **NUnit** this code can be placed in class decorated with `SetUpFixture` attribute. If **XUnit** is used this code can be located in passed as parameter to `ICollectionFixture<T>` implementation. 

You may find detailed information regarding StoryLine.Rest on the following [page](https://github.com/DiamondDragon/StoryLine.Rest/wiki).

## Add test scenario
Put the following lines inside you test case (e.g. method decorated either with `Test` or `Fact` attributes).

```c#
Scenario.New()
    .When()
        .Performs<HttpRequest>(x => x
            .Method("GET")
            .Url("/swagger/v1/swagger.json"))
    .Then()
        .Expects<HttpResponse>(x => x
            .Status(HttpStatusCode.OK))
    .Run();
```
