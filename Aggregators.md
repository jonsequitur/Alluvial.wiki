# Aggregators

An aggregator in Alluvial has the responsibility of taking a "projection" (an object of any type you choose) and some data (a batch of objects, all of the same type), updating the initial state of the projection based on the batch, and returning a new object state. It can be implemented in a few ways. The simplest example of an aggregator is a [[function|https://github.com/jonsequitur/Alluvial/blob/master/Alluvial/AggregateAsync%7BTProjection,TData%7D.cs]]:

```csharp
    public delegate Task<TProjection> AggregateAsync<TProjection, in TData>(
        TProjection initial,
        IStreamBatch<TData> batch);
```

There's also a corresponding 
[[interface|https://github.com/jonsequitur/Alluvial/blob/master/Alluvial/IStreamAggregator%7BTProjection%2CTData%7D.cs]], which is used throughout Alluvial.

```csharp
    public interface IStreamAggregator<TProjection, in TData>
    {
        Task<TProjection> Aggregate(TProjection projection, IStreamBatch<TData> events);
    }
```

But since the interface is so simple, writing a class may be more code than you need. The anonymous implementation pattern is often more convenient. Here's an example with an aggregator that does simple totaling of integers:

```csharp
    var aggregator = Aggregator.Create<int, int>((projection, batch) => projection += batch.Sum());
```





