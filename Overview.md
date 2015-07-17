There are a number of core concepts in Alluvial.

### Streams

Streams are the starting point for all data flows using Alluvial. They are an abstraction over your data, independent of how it's stored.

A stream allows multiple independent readers to traverse the data in a fault-tolerant and restartable manner, and to distribute that work, whether over threads or machines. Each reader's position in the stream (a "cursor") can be stored by the reader for later continuation. 

Streams are virtual. You define a stream through a query that imparts an order to the data that may not be explicit in the storage. The common theme for rapidly changing data is that the ordering of the data follows the flow of time, so that cursors represent a position in a timeline. This is a natural fit for append-only data sources and provides a unified programming model for both catchup and realtime. But this is not the only use case. For example, for bulk operations where realtime processing is not the main goal, stream ordering and partitioning may simply be a means of dividing up and distributing a large workload. If you want to make a projection of the Oxford English Dictionary, the alphabet may be a reasonable basis for the ordering of the stream, and the words themselves could serve as cursors.

### Cursors

Cursors represent a reader's position within a stream. They are intended to be stored along with a projection, for example, as a checkpoint to indicate what portion of the stream has been "seen" by the aggregator creating the projection. The cursor is passed when querying the stream, as part of a stream query object. If the stream contains data after the cursor, it will advance the cursor to a new value representing the stream position of last value being returned. 







