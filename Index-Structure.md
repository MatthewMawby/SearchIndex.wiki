## Index Representation
This section will focus primarily on the structure of the index itself. This is
the place to look if you want to know what information the index stores. This
section also describes how the index is partitioned and persisted. The index is
broken up into two major parts, the reverse index partitions containing the tokens,
and a database store containing document and index metadata.

**Index Structure**  
![Index Structure](https://github.com/MatthewMawby/SearchIndex/blob/master/assets/index_structure.png)  

### Index Representation
This is the part of the index that actually stores the tokens. Aside from storing
tokens, this structure also needs to store metadata that can only be determined
by the functional dependency of token + docID -> metadata. Metadata that fits in
this category includes location of a token in a document, the number of times a
word occurs in a document, and a version number so we know which version of data
is present.

The actual data structure that is used to store this information is a HashMap. This
gives us constant access time for any given token, so searches are extremely quick
once the structure is loaded into memory.

Each index partition will be a HashMap mapping a token to a data object
```java
import java.util.HashMap;
HashMap<String, Object> index_partition = new HashMap();
```

This is the proposed schema of the data object stored for each token:
```javascript
{
  ngramSize: int,
  documentOccurences: [
    {
      documentID: string,
      versions: [
        {
          lockNo: int,
          locations: [int]
        }
      ]
    }
  ]
}
```
This saved data object enables us to save not just the locations of a token
in multiple documents, but it also enables us to save multiple versions of
the locations within a given document. The necessity of this addition is
explained in the consistency section. It is important to note that there will
never be more than two versions of data saved for each token + document combo.

### Index Partitioning & Persistence
Since it is not possible to keep a large index in memory, the index must be
partitioned, persisted, and distributed in some manner. Since one of our constraints
is the lack of hosts, we will need to use a centralized data store rather than
keeping the partitions distributed across hosts in RAM.

One of the easiest, cheapest, and most scalable ways to accomplish this is to
serialize the partitions and to store them in S3. New index partitions can easily
be added, and partitions can be stored and retrieved in batches. This also enables a
node to iterate over the objects in a given S3 bucket, so a node could be instructed
to process a particular range of index partitions by being provided with a starting
and ending partition key.

The size of each index is also important. Partitions need to be large enough that
the overhead of de-serializing each partition into memory doesn't take too much time,
but they also must remain small enough that they can be easily transferred across
a network. They must also remain small enough that a host is able to load multiple
indices into memory. This allows the host to process multiple partitions sequentially
by loading the next partition into memory as it's searching the current partition.
Indices will also need to be merged as tokens are added/removed from the index. This
will be performed by a background process. More information on how this will work
can be found below.

The final important aspect to consider when partitioning an index is how tokens
are distributed across index partitions. Given a write heavy load, it would make
sense to distribute tokens randomly across all partitions as this would prevent
hot spots and would enable performant writes. The downside to this arrangement is
twofold: First, duplicate tokens might be stored since a token may already be
present in a different partition. Second, this makes read inefficient as every
index partition must be searched to guarantee that all data was retrieved. A
different solution that would be more optimal for a read heavy load is to partition
the index based upon the ranges of tokens in each segment. Each partition will
contain tokens beginning with the same character, and each partition will know
which alphabetical range of tokens it contains. This enables us to easily narrow
down which index partitions might contain a particular token thus providing
much more performant reads.

### Index Metadata Table
Given that the index is partitioned and persisted externally, we need some way
to determine which tokens are in which partitions as well as where each partition
is stored. This needs to be done without having to load partitions into memory,
thus this metadata must be stored externally. As mentioned in the previous section,
the index is partitioned based on the starting character of tokens, and each
partition stores tokens within a certain range. The starting character for each
partition will not change after creation of the partition, but the range of tokens
stored in each index can change with updates. This necessitates that the database
documents containing indices ranges must be stratified by partition in order to
avoid a database partition hotspot. We don't want to update the same document every
time we write to a partition.

```javascript
INDEX_PARTITION_METADATA
{
  pKey: string,
  sortKey: string,
  uri: string,
  size: int,
  versionNo: int
}
```

The sortKey will have the format "startingToken|endingToken"
The format of the sort key makes it possible to perform range queries that
retrieve all documents for partitions relevant to a given token. Concatenating
the tokens in this format essentially provides sorting first based on first by the
token at the start of the range stored in that partition, and secondarily based on
the token at the end of the alphabetical range stored in the partition.

### Document Table
In addition to storing information about which tokens are found in which documents,
the search index must also store and retrieve metadata regarding each document.
Document metadata will be persisted in the DOCUMENTS table in DynamoDB. The types
of metadata stored can be broken up into two categories: internal and external.

**Internal**  
Internal metadata is metadata saved for each document that is needed to provide
synchronization and consistency across nodes.

**External**  
External metadata is metadata that is stored for each document that is not used
by the index itself, but is instead needed for Ranking to use in their algorithm.

The proposed document metadata schema is this:
```javascript
DOCUMENTS
{
  pKey: string,
  internal: {
    lockNo: int,
    updating: bool,
    markedForDeletion: bool,
    lastUpdate: datetime,
    tokenCount: int
  },
  external: {
    wordCount: int,
    pageLastIndexed: datetime,
    importantTokenRanges: [
      {
        fieldName: string,
        rangeStart: int,
        rangeEnd: int
      }
    ]
  }
}
```