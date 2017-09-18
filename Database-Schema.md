## `users`
|column name | data type | details|
|------------|-----------|--------|
|`id`        | `int`     |`not null`   |
|`username`  | `string`  | `not null`, `unique` |
|`img_url`   | `string`  |       |
|`bio`       | `text` .  |       |
|`password_digest`| `string` | `not null`|
|`session_token`| `string` |     |
 