# Startup configuration
* Set from command line:
  * Schema name (which becomes `search_path`)
  * Listening port
  * Postgres connection string
  * Connection pool size

# Routing: Root path (`/`)
* Serve a JSON description of the schema.

# Routing: Data paths (_`/table`_)
##### Common logic
* Map URL path to relation (table) name.
* Map URL query string to `WHERE` clause.
  * Operators:
    * `eq` to `=`
    * `in` to `IN`
    * `ilike` to `ILIKE` (and `*` to `%` in pattern)
    * `not.ilike` to `NOT ILIKE` (and `*` to `%` in pattern)
    * _etc..._
* Format result data as JSON (array or object as appropriate)
  * For performance: Optionally use Postgres' own JSON functions to do it.
* Format DB errors as HTTP status codes and JSON descriptions.
* For security, robustness: Use parametrized queries as much as possible, don't concatenate strings at runtime.
  * For performance: Optionally cache _prepared_ parameteric statements.
* For performance: Stream results directly to response as much as possible, don't collect them in memory.

## Reading
* `GET` for `SELECT`s

##### Common rules
* If header `Range-Unit=items`, map request's `Content-Range` to `OFFSET` and `LIMIT`.
* Always provide `Range-Unit` and `Content-Range` in response.
  * If header `count=none` is set, don't calculate a total count and reply with `*` instead.

### GET request
##### SQL
```sql
SELECT ...
```
* Response is a JSON array.
* Map `order` query parameter to `ORDER BY`.
  * PostgREST's tests and documentation differ on the default direction! Actual functionality is to default to `ASC`.


## Writing
* `POST` for `INSERT`s
* `PATCH` for `UPDATE`s
* `DELETE` for `DELETE`s

##### Common rules
* If header `Prefer=representation` is set, return an array with the complete inserted/updated rows.

### PATCH request
##### SQL
```sql
UPDATE $relation SET $fields_from_request WHERE $url_query_string_condition
-- If returning representation:
--   RETURNING *
```
* Request body is a JSON object with fields to set on rows matching the URL condition.
  * If header `Prefer=representation` is set, return an array with the complete updated rows.

### POST request
##### SQL
```sql
INSERT INTO $relation (...$field_names) (...$field_values)
-- If returning representation:
--   RETURNING *
```
* Request body is a JSON object with fields for the inserted object
  
### DELETE request
##### SQL
```sql
DELETE FROM $relation WHERE $url_query_string_condition
