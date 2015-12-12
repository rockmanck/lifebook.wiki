On each startup we need to sync enums with database:
* fetch all enums market with `@Support`
* for each find related table
* insert/update values

The primary key is field `code` and should be accessible via method `public String getCode()`