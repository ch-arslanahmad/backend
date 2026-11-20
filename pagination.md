# Pagination

Pagination is the process of dividing a large content body into smaller chunks, like how the whole book is not written on one page, rather divided into multiple pages.

Each page holds an index value (page no) & connects to the next page.

## Example

A server may return 1000s of results and frontend may render that.

So we may send divide those results into smaller chunks.

A server instead sends 50 at a time; first 50, then next 50 and so on.

For 1000 records we would have 1000/50 = 20 pages.

if left unpaginated, it can make the output messy & unefficient (as uneeded output), difficult to read, resource intensive & effects user readiblity. Pagination keeps each response small for this purpose. Each response is called a page

This is called pagination.

> [!note]
> “Page” is just the name we give each chunk. It doesn’t have to mean numbered pages.
> A chunk can be defined by a page number, an offset (skip the first 50 records), a cursor (start after the last item you saw) or any other, or any other way of taking a fixed-size piece of the data.

Every list endpoint must be paginated from start. Frontend must not render everything. Server must also not send everything.

Pagination runs at two levels:

## Server-side pagination

- DB query (most common, scales, efficient)
- Server memory (data already there: in-memory filter, cache, etc.)

## Client-side pagination

Client side pagination is usually built on top of server-side paging however it may be fully isolated as well.

Split what server sent into local pages. Moving between pages (1 in 50 pages), no new request (only client-side pagination)

Different levels, so both run at once. Hybrid (two-level) paging is fairly common Fairly common.

A hybrid paging would look like:

```
DB/Backend: LIMIT 100 OFFSET 0 → sends 100 rows
Frontend: slices those 100 into pages of 10
```
