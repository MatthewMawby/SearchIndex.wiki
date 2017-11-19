# Table of Contents
- [Overview](#overview)   
- [Operations](#operations)   
   - [Search](#search)   
   - [Index Document](#index-document)   
   - [Delete](#delete)   


# Overview   
The indexing API provides two main operations for writing to and  
reading from the index. Additionally an optional delete operation  
is provided for removing a document from the index. These operations  
are executed over HTTP through a RESTful interface. All requests use  
the POST HTTP method so that JSON may be attached to the request body.  
Examples of requests and responses for the operations are found below.  

# Operations  
## Search  
The search operation retrieves the documents in which the tokens  
provided in the request body are present. It also specifies in   
which document each token occurred as well as the locations of  
each token within each individual document.   

**POST  `<search-api-route>`**  

**request body**  
```javascript
{
  tokens: [string]
}
```

**response body**  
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

**search return codes**

| return code | error | description |
|-------------|-------|-------------|
| 0 | success | Search completed without error. |
| 1 | throttling failure | Search failed due to throttling. |
| 2 | internal failure | Search failed due to internal error. |
| 3 | timeout failure | Search failed due to timeout. |

## Index Document  
The index document operation adds a document and associated tokens to    
the index. If the document is already in the index, the document version  
is updated and old tokens are removed.  

**POST `<index-document-api-route>`**  

**request body**  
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

**response body**  
```javascript
{
  returnCode: int,
  failedTokens: [string],
  documentID: string
}
```

**index document return codes**

| return code | error | description |
|-------------|-------|-------------|
| 0 | success | Indexing completed without error. |
| 1 | throttling failure | Indexing failed due to throttling. |
| 2 | internal failure | Indexing failed due to internal error. |
| 3 | timeout failure | Indexing failed due to timeout. |
| 4 | lock failure | Indexing failed to acquire document level lock. |


## Delete  
The delete operation has two behaviors. If tokens are specified in the  
request body, then those tokens will be deleted for the given document.  
If no tokens are specified, then the document and all associated tokens  
will be deleted.  

**POST `<index-document-api-route>`**  

**request body**  
```javascript
{
  documentID: string,
  tokens: [string]
}
```

**response body**  
```javascript
{
  returnCode: int
}
```

**delete return codes**

| return code | error | description |
|-------------|-------|-------------|
| 0 | success | Delete completed without error. |
| 1 | throttling failure | Delete failed due to throttling. |
| 2 | internal failure | Delete failed due to internal error. |
| 3 | timeout failure | Delete failed due to timeout. |
| 4 | lock failure | Delete failed to acquire document level lock. |
