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
