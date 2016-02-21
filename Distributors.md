# Distributors

Streams can be partitioned so that the work of catching up a partitioned stream can be done in parallel, whether in-process or across machines. A distributor is a worker that polls or waits for availability of a given partition and leases it out to be worked on.