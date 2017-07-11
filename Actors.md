Each scenario uses at least on actor (either implicitly or explicitly). It no explicit actor is define implicit actor is used by scenario. 

**Actor** is container of artifacts which are produced during scenario execution and be used to define actions and expectations. Contract of actor looks as follows:

```c#
    public interface IActor
    {
        IArtifactCollection Artifacts { get; }
    }
```
Artifact collection contract is defined as follows:
```c#
    public interface IArtifactCollection
    {
        void Add(object artifact);
        T Get<T>(Func<T, bool> predicate = null);
        T[] GetAll<T>(Func<T, bool> predicate = null);
        void Clear();
    }
```
So collection can do the following:
* Adding artifact to collection of artifacts associated with current actor.
* Getting **last** artifact of type `T` added to collection and matching specified predicate. If predicate is not provided last artifact of type `T` is returned. It no artifact found `default(T)` value is returned.
* Getting all artifacts of type `T` matching provided predicate. If no predicate is provided all items of type `T` are returned. Items are sorted in reverse order of how they were added. E.g. latest added items is going to be first item of returned result.
* Clearing artifact collection. All artifacts in artifact collection are removed.
