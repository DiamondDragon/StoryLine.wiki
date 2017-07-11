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