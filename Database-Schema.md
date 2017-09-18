## `users`
|column name | data type | details|
|------------|-----------|--------|
|`id`        | `int`     | `primary_key`   |
|`username`  | `string`  | `not_null`, `unique` |
|`img_url`   | `string`  |       |
|`bio`       | `text`   |       |
|`password_digest`| `string` | `not_null`|
|`session_token`| `string` |     |

`has_many` `lessons`
 
## `lessons`
|column name | data type | details|
|------------|-----------|--------|
|`id`        | `int`     |`primary_key`   |
|`audio_url` | `string`   |        |
|`render_data`| `text`   | `not_null`|
|`author_id` | `int` .   | `not_null |

`belongs_to` `author`