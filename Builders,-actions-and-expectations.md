Scenario is composed of the following building blocks:
* Actions
* Action builders
* Expectations
* Expectation builders
## Actions
Action is defined by the following contract:
```c#
    public interface IAction
    {
        void Execute(IActor actor);
    }
```
This any logic which may be executed against the provided actor. This action may use or may not use artifacts which can be located in artifacts collection of actor. Typical action may also add one or many artifacts which can be results of action execution.
*NOTE*: It's recommended to put action execution results into actor's artifact collection. This approach allows further actions to be build using these artifacts.
## Action builders
Action build is class which provides convenient interface for action definition. In order to create action builder the following needs to be done:
* Artifact builder must have constructor without parameters.
* `IActionBuilder` contract must be implemented.
Contact is defined as follows:
```c#
    public interface IActionBuilder
    {
        IAction Build();
    }
```
It's recommended to implement action builders which perform configuration using fluent syntax. Here is example of `HttpRequest` action: 
```c#
    .Performs<HttpRequest>(x => x
        .Method("GET")
        .Url("/swagger/ui/index.html"))
```