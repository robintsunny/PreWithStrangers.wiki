## **`user`**

| columns           | data type     | details                   |
| ----------------- | :-----------: | ------------------------- |
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `hometown_id`     | integer       |                           |
| `created_at`      | datetime      |                           |
| `updated_at`      | datetime      |                           |
* index on `username, unique: true`
* index on `session_token, unique: true`

## **`cities`**

| columns           | data type     | details                   |
| ----------------- | :-------------: | ------------------------- |
| `id`              | integer       | not null, primary key     |
| `name`            | string        | not null, indexed, unique |
| `created_at`      | datetime          |                           |
| `updated_at`      | datetime          |                           |
* index on `name, unique: true`


## **`events`**

| columns         | data type     | details                   |
| --------------- | :-------------: | ------------------------- |
| `id`              | integer       | not null, primary key     |
| `name`            | string        | not null                  |
| `description`     | text          | not null                  |
| `date`            | string        | not null                  |
| `time`            | string        | not null                  |
| `address`         | string        | not null                  |
| `city_id`         | string        | not null, indexed         |
| `host_id`         | integer       | not null, indexed         |
| `created_at`      | datetime          |                           |
| `updated_at`      | datetime          |                           |



## **`comments`**

| columns         | data type     | details                   |
| --------------- | :-------------: | ------------------------- |
| `id`              | integer       | not null, primary key     |
| `body`            | text          | not null                  |
| `author_id`       | integer       | not null, indexed         |
| `event_id`        | integer       | not null, indexed         |
| `created_at`      | datetime          |                           |
| `updated_at`      | datetime          |                           |

## **`user-event join`**

| columns         | data type     | details                   |
| --------------- | :-------------: | ------------------------- |
| `id`              | integer       | not null, primary key     |
| `user_id`         | text          | not null,indexed          |
| `event_id`        | integer       | not null, indexed         |
| `created_at`      | datetime          |                           |
| `updated_at`      | datetime          |                           |