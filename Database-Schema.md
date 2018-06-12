## **`user`**

| **columns**           | **data type**     | **details**                   |
| ----------------- | :-----------: | ------------------------- |
| `id`              | integer       | not null, primary key     |
| `username`        | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `hometown_id`     | integer       | not null, indexed, foreign key |
| `created_at`      | datetime      |                           |
| `updated_at`      | datetime      |                           |
* index on `username, unique: true`
* index on `session_token, unique: true`
* index on `hometown_id` to `cities` table

## **`cities`**

| **columns**           | **data type**     | **details**                   |
| ----------------- | :-------------: | ------------------------- |
| `id`              | integer       | not null, primary key     |
| `name`            | string        | not null, indexed, unique |
| `created_at`      | datetime          |                           |
| `updated_at`      | datetime          |                           |
* index on `name, unique: true`


## **`events`**

| **columns**         | **data type**     | **details**                   |
| --------------- | :-------------: | ------------------------- |
| `id`              | integer       | not null, primary key     |
| `name`            | string        | not null                  |
| `description`     | text          | not null                  |
| `date`            | datetime        | not null                  |
| `time`            | datetime        | not null                  |
| `address`         | string        | not null                  |
| `city_id`         | string        | not null, indexed         |
| `host_id`         | integer       | not null, indexed         |
| `created_at`      | datetime          |                           |
| `updated_at`      | datetime          |                           |
* index on `city_id` to `cities` table
* index on `host_id` to `users` table


## **`rsvp`**

| **columns**         | **data type**     | **details**                   |
| --------------- | :-------------: | ------------------------- |
| `id`            | integer       | not null, primary key     |
| `user_id`       | text          | not null,indexed          |
| `event_id`      | integer       | not null, indexed         |
| `created_at`    | datetime      |                           |
| `updated_at`    | datetime      |                           |
* index on `user_id` to `users` table
* index on `event_id` to `events` table