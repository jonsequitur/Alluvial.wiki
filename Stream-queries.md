A stream query ([`IStreamQuery`](https://github.com/jonsequitur/Alluvial/blob/master/Alluvial/IStreamQuery.cs)) is used to specify which data to fetch from a stream. Since streams are linear and replayable, this effectively means two parameters:

* Cursor position (sometimes referred to as an offset or a checkpoint), and
* Batch size, e.g. how many items to take from the stream

