# Object Storage

Object storage can be a storage which holds binary, blob data for example but not limited to PDF, Word documents, png, jpeg and so on.

A blob of bytes are called an object, which are stored with a unique key. You write or read them over HTTPs. It is built for large opaque files and can be spread across many disks or servers. You can't query inside an object or edit from inside. You replace the whole thing.

## Operations in Object Storage

Object storage commonly uses the following HTTP methods to interact with objects:

| Method     | Purpose                 | Behaviour                                                                                 |
| ---------- | ----------------------- | ----------------------------------------------------------------------------------------- |
| **GET**    | Retrieve an object      | Returns the object's data, allowing it to be read or downloaded.                          |
| **PUT**    | Store an object         | Creates a new object or replaces an existing object at a specific address (key).          |
| **POST**   | Send data to the server | Sends data to the server, which determines the resource's address or how it is processed. |
| **DELETE** | Delete an object        | Removes an existing object from storage.                                                  |
| **HEAD**   | Retrieve metadata       | Returns the object's metadata without returning its actual data (body).                   |

> [!CAUTION]
> `PUT` writes to a caller-chosen address and replaces whatever is there, so never expose it to clients. `POST` lets the receiver decide the result and generate the key. Clients should _always_ call an application `POST` endpoint, which checks access and then writes to storage with server-held credentials.

The most common approach of a object storage is AWS S3, created by Amazon. S3 (Simple Storage Service) has become a standard of object storage hence most object storage solutions are S3-compatible, like Cloudflare R2.

> [!important]
> "S3-compatible" means the server accepts the same HTTP requests and follows the same rules as Amazon S3: the same paths, methods, headers, and responses. Any client compatible with S3 can talk to it.
> Benefit of S3-compatible object storage is that you can switch between providers without changing your code, as long as the provider is S3-compatible.

Some local opensource popular S3-compatible object storage solutions include:

- MinIO
- SeaweedFS

MinIO is no longer opensource & was archived. Before this development, it was the most popular opensource local S3-compatible object storage. So from opensource options, you may now use SeaweedFS, Garage, RustFS etc..

> [!NOTE]
> An object storage cannot work in isolation because it only holds the actual data and doesn't provide the structure to query the metadata about the data (objects) it stores. That's why it needs to work with a database that can query and link records, such as a relational database or a non-relational one.
> We can only get metadata about a specific object using its key. You can list objects by key prefix, but you cannot filter or list files by size, ownership, etc.

## Components of Object

An Object has the following parts.

1. **Bucket**: A container for storing objects. Each bucket has a unique name within the object storage system and can contain multiple objects.
2. **Key**: A unique identifier for each object within a bucket. The key is used to retrieve the object, a unique ID or actual file name. It is often represented as a path-like string, such as `/folder/subfolder/objectname`.

> [!note]
> A key can be a filename however it can cause problems if 2 people upload a file with the same name. So it is better to use a unique ID as a key instead of a filename or a way for the object key to be unique (for example, storing actual filename in DB with key).

3. **Metadata**: Information about the object, such as its size, creation date, and any custom attributes.

4. **Object Bytes / Data**: The actual data of the object, which can be any type of binary data, such as images, videos, documents, etc.

Prefixing the key with `/` is just a convention to make it look like a folder structure, but it is not actually a folder.

> [!important]
> A bucket does not have folders or nested structures or buckets.
> You may have a file at `bucket`. with key `arslan/report.pdf`. The `arslan` part of the key is not a folder, it is just a part of the key. The object storage system treats the entire key as a single string and does not interpret any part of it as a folder or directory, so the full key is `arslan/report.pdf`.

## Stored Object vs Metadata Row

The metadata row is a record in a database that contains information about the object, such as its key, size, creation date, MIME type, checksum, location and any custom attributes.

The stored object is the actual data of the object, which can be any type of binary data, such as images, videos, documents, etc.

The API never exposes all the attributes of the stored object, it only exposes what is needed, for example `stored_location` attribute is added. It can be removed and any furhter attributes can be added without affecting the stored object.

This is encapsulation (data hiding).

## Internal Keys vs Original Filenames

We may store the original filename in the database for front-end display purposes, but we should not use it as the key for the object in the object storage to avoid duplicate filenames from multiple users, `display.pdf`. Instead, we should generate a unique internal key for each object, which can be a UUID or a hash of the file contents.

So 2 students can upload `Lab 3 report.pdf` and receive a file with that name back, while the store holds it under a key the student never saw.

This is to avoid collision. 2 different uploads getting the same key, which would cause one to overwrite the other.

As the recommended approach you may store the actual data in object storage & metadata in a databse. So you must decide on the order of deletion.
Each provides its own benefit. Deleing the metadata first will make the object inaccessible, but it will still be stored in object storage. Deleting the object first will make the metadata invalid, but it will still be stored in the database.

## Endpoints, credentials & path-style addressing

The following configurations exist for object storage:

1. **Endpoint:** the base URL of the S3 API, such as `http://seaweedfs:8333`. The backend sends every request here.
2. **Credentials:** an access key and a secret key. Every S3 request is signed with them, so the server knows who is calling.
3. **Addressing style:** how the bucket name appears in the URL.

### Using Object Storage in Docker Compose

In Docker Compose, virtual-hosted URLs fail against `seaweedfs:8333` because they turn the bucket name into a subdomain (`uni-lms.seaweedfs`), which Docker's own DNS doesn't resolve. Path-style addressing keeps the bucket in the path (`seaweedfs:8333/uni-lms/...`), so only the service name needs to resolve. Enable it with `APP_STORAGE_PATH_STYLE=true`.

Virtual-hosted needs DNS entries for each bucket, which a local Docker setup usually doesn't have. That's why local S3-compatible servers often need path-style turned on.

So now we would have, `http://seaweedfs:8333/uni-lms/42/report.pdf`

- **Host:** `seaweedfs:8333`
- **Bucket:** `uni-lms`
- **Key:** `42/report.pdf`

> [!note]
> You must persist data while using docker and you do it by mounting a volume to the container. Otherwise, all data will be lost when the container is removed.

> [!CAUTION]
> `docker compose down` stops and removes the containers but keeps named volumes. `docker compose down -v` also deletes them. Objects survive the first command and are lost with the second.

### Atomicity of Operations

A database transaction covers only the database. In databases, a transaction or operation must be atomic, meaning it either fully succeeds or fully fails.

In this mechanism, two systems are involved:

For example in an upload operation, there are 2 steps:

- an `INSERT` into the DB (PostgreSQL) and a `PUT` to Object Storage (SeaweedFS). Nothing makes them succeed or fail together.

Either step can succeed while the other fails, and the app runs them one after the other. A crash can also happen between them.

The invalid states are as follows:

- **Bytes stored but no record of it in the database:** The object is in storage, but the database has no record of it. It is inaccessible to the app.
- **Metadata stored but no bytes:** The database has a record of the object, but the object is not in storage. The app will try to read it and fail.

While deleting, the same problem exists in reverse. The app may delete the metadata but fail to delete the object, or vice versa.

#### Upload failure cases & cleanup

Atomicity is not guaranteed, so the app must handle failures and clean up after them.

Store the object first and then the metadata.

1. If the `PUT` succeeds and the `INSERT` fails, delete the bytes just stored, then return the error. If that delete also fails, log the key, then return the error.
2. If the `PUT` fails, no row is inserted. If the failure was a timeout, the bytes may still exist, so treat the key as possibly stored and apply the same cleanup.

## Authorization by Relationship

A file ID or key is an identifier not a secret. Knowing or guessing must never grant access.

Putting the owner's user ID in the key doesn't make the file private. The key is still guessable, and anyone who can guess it could read the file. The application must check the caller's authorization before returning any bytes.

Access control is done by the application, not the object storage.

1. Confirm user is authenticated, (otherwise 401).
2. Look up the file in the DB (if not found, 404).
3. Check the caller's relationship to the file (if not authorized, 403).
4. If authorized, generate a signed URL or stream the file from object storage to the caller.

The app checks the caller's identity and relationship to the file, then either returns the file or denies access.

You can either stream the file through the app or generate a signed URL for the client to download directly from object storage. The latter is more efficient, but the former allows the app to log access and apply additional checks.

- **Signed URL:** A signed URL is a temporary URL that grants access to a specific object in object storage. It is generated by the app and includes a signature that proves the caller is authorized to access the object. The signature is valid for a limited time, after which the URL expires and can no longer be used to access the object.

1. Browser requests your API.
2. Backend authenticates the user.
3. Backend checks database permissions.
4. Backend generates a temporary, signed URL.
5. Browser uses that URL to request the file directly from object storage.
6. Object storage validates the signature and expiry, then serves the file.

- **API URL(Proxy):** An API URL is a permanent URL that allows the client to access the object through the application's API. The app checks the authorization before returning the file. This is less efficient but allows for more control over access.

1. Browser requests your API.
2. Backend authenticates the user.
3. Backend checks database permissions.
4. Backend retrieves the file from object storage.
5. Backend streams the file to the browser.

The API URL can revoke access on the next request, while a presigned URL works until it expires

Choose based on requirenments. Use signed URLs for efficiency (with shorter expiration times) less bandwidth usage, but if you need to log access or apply strict access control, additional security check, apply checks at download time or revoke access quickly, use API URLs.

## Validation of Object

Validation is the server's check on what the client sent (object storage cannot validate this). Three things can be checked, and each proves a different amount:

**Size:** the server counts the bytes it received. This is the most reliable check, since the client can't lie about the length of what it actually sent. Enforce it at the HTTP multipart limit and again in the service (per the module rules).
**Declared MIME type and extension:** these are labels the client supplies. A client can name anything report.pdf and label it application/pdf. Useful as a quick filter, but they prove nothing.
**Actual content:** the bytes themselves. The module's content checks are:

- **PDF:** the file starts with %PDF.
- **DOCX:** a ZIP archive containing Word entries such as `word/document.xml` and `[Content_Types].xml`. A ZIP signature alone is not enough, since many file types are ZIPs.
- **CSV, Markdown, plain text:** the bytes decode as valid UTF-8 with no NUL bytes. These types have no signature, so this check cannot prove the type. It only rules out binary junk. A text file that happens to contain code or a PE header decoded as UTF-8 can still pass.

There can be other types of validation such as checksums etc, but these are the most common.

> [!note]
> A checksum is a hash of the file contents, which can be used to verify the integrity of the file. It can be stored in the metadata and compared with a newly computed checksum when the file is retrieved. This can help detect if the file has been tampered with or corrupted.

Sizes may be enforced at service level to enforce the rule, while the framework specific multipart limit is a hard limit on what the server will accept. The service can also enforce a minimum size, which the framework cannot do.

```shell
# Multipart file uploads (defaults: 1MB per file, 10MB per request)
spring.servlet.multipart.max-file-size=50MB
spring.servlet.multipart.max-request-size=100MB
```

## Error Mapping

The application maps errors to HTTP codes as follows:

- **400:** the client sent something invalid (missing file, too large, disallowed type). Caught by the framework or the service.
- **401:** not logged in (unauthenticated). Checked before any lookup.
- **403:** logged in, but not allowed (forbidden) to access this file. Checked after the record lookup.
- **404:** the record or the bytes don't exist (not found).
- **409:** a delete is blocked because a parent still references the file (conflict).
- **5xx:** a storage or server fault. Never mapped to 404 .

## Race Conditions

Race conditions can occur when multiple requests try to access or modify the same object simultaneously. This can lead to inconsistent states or unexpected behavior. To prevent race conditions, you can implement locking mechanisms, versioning, or optimistic concurrency control.

This is the main problem with concurrent access to object storage. The application must handle these cases and ensure that the operations are atomic and consistent.

This can cause problems while deleting & attaching (overwrite upload) at once on file 318.

The delete operation checks the row is referenced. It is not.
The attach operation checks the row exists. It is.
The attach inserts a reference from a submission to 318.
The delete deletes row 318.

Now the submission points to a non-existent file. The app must handle this case and ensure that the operations are atomic and consistent.

Each operation is correct in isolation, but the combination of them leads to an inconsistent state. The app must handle these cases and ensure that the operations are atomic and consistent.

To avoid that we may use a lock on the file while deleting or attaching. This will prevent other operations from accessing the file until the lock is released, & using a transaction to ensure that the operations are atomic and consistent.

## Cleanup of Orphaned Objects

Upload runs in steps: `PUT` the bytes, then `INSERT` the row. If the process crashes between those steps, the bytes stay in the bucket with no row pointing to them. Those are the orphan bytes. Nothing in the app can reach them, and the crash prevented the compensating delete from running.

A reconciliation (cleaning) job is a background process that finds these leftovers. It lists the objects in the bucket and deletes any with no matching stored_location in file_record.
