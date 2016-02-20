This is a rough specification, written in order to jump-start development. jsgrest has since imported tests from PostgREST and used them as specs.

# Startup configuration
* Set from command line:
  * Schema name (which becomes `search_path`)
  * Listening port
  * Postgres connection string
  * Connection pool size
  * Pure mode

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
* Format result data as JSON using Postgres' own JSON functions.
* Format DB errors as HTTP status codes and JSON descriptions.
* For security, robustness, all values are passed as parameters to prepared statements.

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
* Map `order` query parameter to `ORDER BY`, default direction `ASC` if unspecified.

## Writing
* `POST` for `INSERT`s
* `PATCH` for `UPDATE`s
* `DELETE` for `DELETE`s

##### Common rules
* If header `Prefer: return=representation` is set, return an array with the complete inserted/updated rows.

### PATCH request
##### SQL
```sql
UPDATE $relation SET $fields_from_request WHERE $url_query_string_condition
-- If returning representation:
--   RETURNING *
```
* Request body is a JSON object with fields to set on rows matching the URL condition.
  * If header `Prefer: return=representation` is set, return an array with the complete updated rows.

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
