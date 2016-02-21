There are a few core concepts that need to be understood to use Alluvial.

### [[Streams|Streams]]

Streams are the starting point for all data flows using Alluvial. They are an abstraction over your data, independent of how it's stored.

A stream allows multiple independent readers to traverse the data in a fault-tolerant and restartable manner, and to distribute that work, whether over threads or machines. Each reader's position in the stream (a "cursor") can be stored by the reader for later continuation. 

Streams are virtual. You define a stream through a query that imparts an order to the data that may not be explicit in the storage. The common theme for rapidly changing data is that the ordering of the data follows the flow of time, so that cursors represent a position in a timeline. This is a natural fit for append-only data sources and provides a unified programming model for both catchup and realtime. But this is not the only use case. For example, for bulk operations where realtime processing is not the main goal, stream ordering and partitioning may simply be a means of dividing up and distributing a large workload. If you want to make a projection of the Oxford English Dictionary, the alphabet may be a reasonable basis for the ordering of the stream, and the words themselves could serve as cursors.

### [[Cursors|Cursors]]

In order for the work of querying a stream to be restartable, readers need to know how far along a stream they've traversed. Cursors represent this position. This concept is sometimes called an offset or a checkpoint.

Cursors are intended to be stored along with a projection to indicate what portion of the stream has been "seen" by the aggregator creating the projection. The cursor is passed when querying the stream, as part of a stream query. If the stream contains data after the cursor, it will advance the cursor to a new value representing the stream position of last value being returned. 

### [[Stream queries|Stream-queries]]

Streams have a very constrained query interface in order to facilitate replayability and distribution. It is comprised of two parameters: 

* How much of the stream should be skipped because it has already been read? 
* How many items should be returned? 

These are referred to respectively as the cursor position and the batch size. In LINQ and some other query APIs, they correspond to `Skip` and `Take`.

### [[Aggregators|Aggregators]]
 
Once you have a batch of data from a stream, you want to do something with it, whether take some action or project it into some shape. This is the role of aggregators. They receive batches of data along with a prior aggregated state, update the state using the data, and return a new state. They are pure functional constructs. They can be assembled into pipelines to add concerns such as storage and telemetry. 

### [[Catchups|Catchups]]

A catchup is a worker that continually polls or awaits data from a stream or multiple streams and, when new data arrives, it passes it to one or more aggregators that are subscribed.

### [[Distributors|Distributors]]

Streams can be partitioned so that the work of catching up a partitioned stream can be done in parallel, whether in-process or across machines. A distributor is a worker that waits for availability of a given partition and leases it out to be worked on.