# Object Storage

Object storage can be a storage which holds binary, blob data for example but not limited to PDF, Word documents, png, jpeg and so on.

A blob of bytes are called an object, which are stored with a unique key. You write or read them over HTTPs. It is built for large opaque files and can be spread across many disks or servers. You can't query inside an object or edit from inside. You replace the whole thing.

## Common HTTP Methods in Object Storage

Object storage commonly uses the following HTTP methods to interact with objects:

| Method     | Purpose                 | Behaviour                                                                                 |
| ---------- | ----------------------- | ----------------------------------------------------------------------------------------- |
| **GET**    | Retrieve an object      | Returns the object's data, allowing it to be read or downloaded.                          |
| **PUT**    | Store an object         | Creates a new object or replaces an existing object at a specific address (key).          |
| **POST**   | Send data to the server | Sends data to the server, which determines the resource's address or how it is processed. |
| **DELETE** | Delete an object        | Removes an existing object from storage.                                                  |
| **HEAD**   | Retrieve metadata       | Returns the object's metadata without returning its actual data (body).                   |

> [!NOTE] `PUT` uses an address specified by the client, whereas `POST` generally lets the server determine the resulting resource or processing behaviour.

The most common approach of a object storage is AWS S3, created by Amazon. S3 (Simple Storage Service) has become a standard of object storage hence most object storage solutions are S3-compatible, like Cloudflare R2.

If we want to use it locally we can by using:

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
