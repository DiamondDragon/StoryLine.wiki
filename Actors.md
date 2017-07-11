Each scenario uses at least on actor (either implicitly or explicitly). It no explicit actor is define implicit actor is used by scenario. 

**Actor** is container of artifacts which are produced during scenario execution and be used to define actions and expectations. Contract of actor looks as follows:

```c#
    public interface IActor
    {
        IArtifactCollection Artifacts { get; }
    }
```

