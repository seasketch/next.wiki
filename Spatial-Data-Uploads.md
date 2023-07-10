SeaSketch uses a system similar to [Felt](https://felt.com/blog/upload-anything) to enable spatial data uploads, converting them to pmtiles for storage and hosting.

```mermaid
sequenceDiagram
participant Client
participant G as GraphQL API
participant D as Database
participant W as Graphile Worker
participant Lambda
participant R2
Client->>G: createDataUpload mutation
G->>D: creates record in data_uploads
G-->>Client: DataUpload with presignedUploadUrl
Client->>R2: Uploads spatial file directly to cloud storage using presigned url
Client->>G: Calls submitDataUpload mutation
G->>D: calls submit_data_upload fn 
D->>W: submit_data_upload triggers processDataUpload task 
W->>Lambda: processDataUpload updates progress and triggers the lambda
Lambda->>R2: Lambda fetches uploaded data from cloud storage
loop
    Lambda-->>D: Updates db with progress while processing
end
Lambda->>R2: Stores outputs (pmtiles, etc)
Lambda->>W: Returns status and list of outputs
W->>D: Creates table of contents items in DB
loop
    Client-->>G: UploadManager polls for upload processing state
end
G-->>Client: receives upload status
Client->>G: Fetches new table of contents
```