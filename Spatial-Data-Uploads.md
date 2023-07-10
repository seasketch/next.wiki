SeaSketch uses a system similar to [Felt](https://felt.com/blog/upload-anything) to enable spatial data uploads, converting them to pmtiles for storage and hosting.

```mermaid
sequenceDiagram
Client->>GraphQL API: createDataUpload mutation
GraphQL API-->>Client: DataUpload with presignedUploadUrl
Client->>R2: Uploads spatial file directly to cloud storage using presigned url
Client->>GraphQL API: Calls submitDataUpload when finished 
loop
    Client-->>GraphQL API: UploadManager polls for upload processing state
end
GraphQL API->>Graphile Worker: submitDataUpload triggers the processDataUpload task 
Graphile Worker->>Lambda: processDataUpload updates progress and triggers the lambda
Lambda->>R2: Lambda fetches uploaded data from cloud storage
```