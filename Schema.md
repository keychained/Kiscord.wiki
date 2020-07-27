`users`
| Column Name       | Data type       | Details  |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `username`|  string  | not null, indexed, unique |
| `email` |        string       | not null, indexed, unique |
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`


`servers`

| Column Name       | Data type       | Details  |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `title`|  string  | not null, indexed, unique |
| `user_id` |        string       | not null, indexed|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `user_id` references `users`
* index on `title, unique: true`
* index on `user_id`

`channels`

| Column Name       | Data type       | Details  |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `title`|  string  | not null, indexed, unique |
| `server_id` |        string       | not null, indexed|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `server_id` references `servers`
* index on `title, unique: true`
* index on `server_id`

`messages`

| Column Name       | Data type       | Details  |
| ------------- |:-------------:| -----:|
| `id` | integer | not null, primary key |
| `body`|  string  | not null, indexed, unique |
| `channel_id` |        string       | not null, indexed|
| `user_id` |        string       | not null, indexed|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* `channel_id` references `channels`
* index on `user_id`
* index on `channel_id`