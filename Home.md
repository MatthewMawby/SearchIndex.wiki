
## Overview
Creating a search index for a large number of documents is not an easy task. It
requires the acquisition, processing, storage, and retrieval of large amounts of
data. One of the main use cases for such an index is a web search engine. A search
engine capable of indexing the web can be divided into several large architectural
components that each perform one of the aforementioned subtasks.

| Component | Sub-task | Responsibilities |
|-----------|----------|------------------|
| Crawling  | acquisition | Crawl the web & accumulate data |
| Link Analysis | processing | Apply Page Rank to documents in the web graph |
| Text Transformation | processing | Parse tokens and metadata from documents |
| Indexing | storage, retrieval | Store & retrieve data from reverse index |
| Ranking | processing | Sort documents retrieved from index |
| Querying | retrieval | Deconstruct queries & display results |


This documentation is focused on the Indexing component, but it is important to
understand the system as a whole in order to understand the behavior the Index must
provide. The diagram below should help provide some clarity on how Indexing
interacts with the other components.

**Indexing Overview**  
![Indexing Overview](https://github.com/MatthewMawby/SearchIndex/blob/master/assets/overview.png)  

## Constraints
When designing any large scale data storage service there are certain trade-offs
that must be made. The CAP theorem states that it's impossible for a distributed
data store to provide more than two of the following qualities: Consistency,
Availability, and Partition Tolerance. An indexing solution needs to provide all
of these qualities to some extent, but since it is impossible to fully provide
all qualities, some sacrifices need to be made. In order to search large amounts
of data, an index must be large. This requires that the index be split across
multiple partitions which makes Partition Tolerance a required quality for the
system to function properly. Since the system is distributed it means that writes
take a much longer time, and in order to provide a completely consistent state
reads and writes would need to be blocked until a write completed. If many writes
happen, this completely kills availability. As such, availability is a higher
priority than consistency. In order to be useful, the index must still provide
some consistency, but it doesn't need to always have a consistent internal state.
The system must instead guarantee eventual consistency. This means that after
the completion of writes, all reads will return the same data. Essentially changes
will not be visible until the write finishes.

The constraints inherent to distributed data stores are not the only constraints
present for this project. The other main constraint we must work around is the
inability to retain our indices within RAM. This will drastically reduce the
performance of our index as the index must be partitioned and persisted and
loaded into memory partition by partition. This incurs the overhead of loading
a serialized object into memory as well as the network overhead associated with
retrieving the partitions. While these constraints reduce our performance, they
do make the design easier in that data persistence and distribution can be easily
managed. Since the index partitions must be persisted elsewhere, there is no
concern of losing data and as such no steps must be taken to provide features such
as data replication. The other benefit this provides is that the distribution of
indices across nodes can be dynamically changed at runtime. Since the partitions
are retrieved from persistent storage on each request, we can efficiently
distribute partitions across nodes without needing to coordinate transfer of
partitions between nodes.