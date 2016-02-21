# Cursors

In order for the work of querying a stream to be restartable, readers need to know how far along a stream they've traversed. Cursors represent this position. In other stream-processing systems, this concept is sometimes called an offset or a checkpoint.

Cursors are intended to be stored along with a projection to indicate what portion of the stream has been "seen" by the aggregator creating the projection. The cursor is passed when querying the stream, as part of a stream query. If the stream contains data after the cursor, it will advance the cursor to a new value representing the stream position of last value being returned. 