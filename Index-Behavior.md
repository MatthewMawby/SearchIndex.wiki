## Index Behavior
This section will focus on index behavior. This section describes how various
operations can be performed on the index as well as the consistency behavior
it will exhibit due to these operations. The three main operations that will be
performed on the index will be reads, writes, and deletes. Background processes
will also need to be run on the index to perform operations that would otherwise
block availability.

### Read
Read is the core function of the index, and as such this needs to be a quick
operation. Fortunately, partitioning our index enables asynchronous parallel
searches to be run for sets of tokens. In order to launch async searches of
different partitions we will make use of AWS Lambda. Searches will begin with
a REST call to an API Gateway that trigger a Lambda. This first lambda is
responsible for deconstructing the invocation and determining which index partitions
should be searched. The input for this call should simply be JSON containing
the tokens to be queried.

```javascript
{
  tokens: [string]
}
```

Once this has been determined, the Lambda posts records to a kinesis stream which
will trigger asynchronous Lambdas to process their given partitions. The documents
posted to kinesis, and thus the inputs for the second Lambdas will be of this format:

```javascript
{
  partitionURIs: [string],
  searchTokens: [string],
  queryID: string
}
```

These intermediary Lambdas will retrieve the partitions they need to search from S3,
search for their specified tokens, and relay the results to an aggregator via SQS. The
message sent to the aggregator will be of this format:

```javascript
{
  tokens: [
    {
      token: string,
      ngramSize: int,
      documentOccurences: [
        {
          documentID: string,
          lockNo: int,
          locations: [int]
        }
      ]
    }
  ],
  queryID: string
}
```
Note that the queryID is the SQS messageGroupID.

The aggregator is responsible for combining the results of the parallel
searches and resolving any consistency issues. This is done by ensuring that
if multiple tokens match to the same document, the returned values must be for
the correct lockNo. If the lockNo differs then the search is repeated for those
specific tokens. Once the results have been combined, the aggregator retrieves
document metadata for the resulting documents. Once again, the aggregator will
compare the lockNo of the document and re-launch queries for tokens that appeared
in a given document if there is a mismatch. If a document has been deleted while
a read was in progress, tokens for the deleted document will be discarded from
the results sent to the aggregator. Once all documents have been successfully
retrieved, the aggregator sends a response of the following format to the initial
requestor.

```javascript
{
  returnCode: int,
  error: string,
  documents: [
    {
      documentID: string,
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
  ],
  tokens: [
    token: string,
    ngramSize: int,
    documentOccurences: [
      {
        documentID: string,
        locations: [int]
      }
    ]
  ]
}
```

Valid return codes are:  

| return code | error | description |
|-------------|-------|-------------|
| 0 | success | Read completed without error. |
| 1 | throttling failure | Read failed due to throttling. |
| 2 | internal failure | Read failed due to internal error. |
| 3 | timeout failure | Read failed due to timeout. |

It is important to note that the role of the aggregator is performed
by the initial node that dispatched the search query.

**Read Operation**  
![Read Operation](https://github.com/MatthewMawby/SearchIndex/blob/master/assets/read_operation.png)  

1. Incoming request is sent to API gateway.
2. API gateway triggers first lambda.
3. First lambda retrieves partition URIs for given tokens from the INDEX_PARTITION_METADATA table.
4. First lambda posts a record with to kinesis stream for each partition.
5. Kinesis stream triggers second lambda for each partition.
6. Second lambda retrieves partition from S3 bucket.
7. Second lambda posts result to SQS.
8. First lambda retrieves messages by group ID from SQS and combines results.
9. API gateway captures lambda return and sends response.

### Write
Like read, writes can also be performed concurrently. Writing to the index is more
involved than reads. Writes begin with a call to index a document. This call will
pass an object such as the one detailed below to pass all information needed to
perform the write.

```javascript
{
  documentMetadata: {
    documentID: string,
    wordCount: int,
    importantTokenRanges: [
      {
        fieldName: string,
        rangeStart: int,
        rangeEnd: int
      }
    ]
  }
  tokens: [
    token: string,
    ngramSize: int,
    locations: [int]
  ]
}
```

The first step for a write to proceed is for it to acquire a lock on a the document.
To do this it retrieves the current lockNo of the document from the database and
sets the updating field to true. If the updating field was already true the write
is abandoned and the appropriate returnCode is set in the response. If the document
does not exist already, then the write continues. If the write proceeds, then the
lambda will check the INDEX_PARTITION_METADATA table to find the partitions to which the
provided tokens will be written. The next step in the write is to dispatch records of
the following format to a kinesis stream which will trigger a Lambda to write the given
tokens.

```javascript
{
  tokenOperations: [
    {
      token: string,
      locations: [int],
      partitionURIs: [string]
    }
  ],
  lockNoNext: int,
  documentID: string,
  writeID: string
}
```

Each triggered Lambda will then determine which index partition it needs to write each
token to. If more than one potential partition exists for the given token, it will
prioritize writing to the smaller partition. If only one partition exists, but it is
at maximum size, then a new partition will be created. Writes will use optimistic locking
at the index level. The lambda will write to the index, add the index to s3 with a new
s3 identifier, and then conditionally update the corresponding index metadata document.
If the update is successful, the metadata table will now point to the updated partition,
if the update fails, the lambda exits which will initiate a retry for the kinesis record.
After writing to the partition, the Lambda sends a record in the format below to the
aggregator via SQS.

```javascript
{
  returnCode: int,
  failedTokens: [string],
  writeID: string
}
```
Note that the writeID is the SQS messageGroupID.

The aggregator sends a response back to the requestor in the following format:

```javascript
{
  returnCode: int,
  failedTokens: [string],
  documentID: string
}
```

Valid return codes are:  

| return code | error | description |
|-------------|-------|-------------|
| 0 | success | Write completed without error. |
| 1 | throttling failure | Write failed due to throttling. |
| 2 | internal failure | Write failed due to internal error. |
| 3 | timeout failure | Write failed due to timeout. |
| 4 | lock failure | Write failed to acquire document level lock. |

**Write Operation**  
![Write Operation](https://github.com/MatthewMawby/SearchIndex/blob/master/assets/write_operation.png)  

1. Incoming request is sent to API gateway.
2. API gateway triggers first lambda.
3. First lambda acquires lock on document via DOCUMENTS table.
4. First lambda retrieves partition URIs for given tokens from the INDEX_PARTITION_METADATA table.
5. First lambda posts a record with to kinesis stream with write operations.
6. Kinesis stream triggers second lambda, one for each record posted.
7. Second lambda reads version number of index partition from the INDEX_PARTITION_METADATA table.
8. Second lambda retrieves partition from S3 bucket, writes, and pushes back to s3 with new s3 id.
9. Second lambda conditionally updates index metadata doc if version hasn't changed.
10. Second lambda posts result to SQS.
11. First lambda retrieves messages by group ID from SQS and combines results.
12. API gateway captures lambda return and sends response.

### Delete
The delete operation has differing behavior depending on the input. The input
comes in the following format:  

```javascript
{
  documentID: string,
  tokens: [string]
}
```

If the documentID is provided without any tokens the delete operation will delete
the document and all associated tokens. If both the documentID and tokens are
provided, then the provided tokens will be deleted for the given document.

**Deleting a document**  
Deleting a document is a simple operation. The document is simply marked for removal
and the document and its associated tokens will be cleaned up by a background scan.  

**Deleting specific tokens for a given document**  
This operation is performed in a similar manner to read and write. The initial
Lambda processes the delete command and posts records triggering delete operation
lambdas. The posted records are of the following format:  

```javascript
{
  documentID: string,
  tokens: [string],
  deleteID: string
}
```

The delete operation lambda acquires a lock on the given document and determines
which partitions the given tokens are present in and removes the tokens from the
partition. For each deleted token, the tokenCount for the document is decremented.
When the tokenCount reaches 0, the document is also deleted.

After completing a delete operation, the lambdas will post a record of the following
format to an aggregator:

```javascript
{
  returnCode: int,
  deleteID: string
}
```

The Aggregator will merge results and return a response of the following format
to the requestor:

```javascript
{
  returnCode: int,
  errorMessage: string
}
```

Valid return codes are:  

| return code | error | description |
|-------------|-------|-------------|
| 0 | success | Delete completed without error. |
| 1 | throttling failure | Delete failed due to throttling. |
| 2 | internal failure | Delete failed due to internal error. |
| 3 | timeout failure | Delete failed due to timeout. |
| 4 | lock failure | Delete failed to acquire document level lock. |

### Consistency
Since the index is partitioned and distributed, maintaining consistency can
be quite challenging. There are a couple of scenarios which can create an
inconsistent state. This section will enumerate those scenarios and describe
the ramifications this has on index usage.

**Write finishes during read**  
If a version is updated while a read is executing, it is possible that results
from differing versions of documents could be returned. The way this consistency
issue is resolved is described in more detail in the read operation. Users can
expect to see the results of a successful write in any read that completes after
the write finishes. This is true no matter which operation was invoked first.

**Delete occurs during read**  
If a document is deleted during a read, it is possible that a read will retrieve
tokens for a document that has been marked for deletion. Upon aggregation of results
the read operation will discard any results that point to a deleted document. Once
again this behavior only occurs if a delete operation terminates prior to termination
of the read operation. Again, the order of invocation has no bearing on this
behavior.

**Writing**  
Writing can cause consistency issues if multiple writes are started for the same
document at the same time. This consistency concern is avoided in this implementation
by providing a lock on the document. Pessimistic locking is used since it is easier
to implement than optimistic locking, despite multiple updates for the same document
occurring at once being an extremely unlikely scenario. Pessimistic locking is
used simply due to the ease of implementing it. There is also no risk of deadlock
since each Lambda will never need to acquire more than one lock at a time.

### Background Scans
There are some operations that require a linear scan of the index. These operations
will be run periodically and automatically in the background. These are largely
maintenance operations.

#### N-Gram Operations
N-Grams require that determine a list of stop words to provide to Text Transformation.
In order to keep our writes performant, we will determine stop words with a background
scan rather than adding the logic to maintain the list at token insertion time. This
simplifies the implementation of stop words, while keeping the option open to switch
to the other method later. The largest drawback to collecting stop words this way is
that it causes consistency issues. The stop words won't represent a consistent state
of the index since changes to the tokens may happen during stop word collection.

**Determining stop words**  
This operation requires a process to iterate over all partitions of the index and
count the number of occurrences for all tokens within the index. Only tokens with
ngramSize of 1 are checked. The top N most frequently occurring tokens are added
to the stopwords table.

```javascript
STOPWORDS
{
  pKey: string
  sortKey: int
}
```

The partition key is the token and the sort key is the number of occurences.


#### Index Partition Operations
Index partitions require linear scans in order to delete tokens and documents
that have been invalidated. Indexes also need resizing and redistribution as the
size of the overall index grows.

**Cleanup**  
This operation will iterate over all tokens in the index and check if the token
belongs to a document that was marked for deletion. If so, the token is removed
from the index and the tokenCount for the given document is decremented. When the
tokenCount for a document reaches 0, it is removed from the index.

**Resizing and Redistribution**  
This will involve a linear scan of all partitions. If a partition is at the maximum
size, the partition must be split into two partitions of half the size. This
operation will also need to check the surrounding partitions so that it can redistribute
token ranges to minimize overlap. This is to ensure that any given token is only found
in one partition (at least until we have enough data for one token to fill a partition).
This keeps reads and writes performant. Optimistic locking will be used at the partition
level to ensure that changes do not affect other operations. This also ensures that consistency
is maintained in case a partition is written to during resizing.