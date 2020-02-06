# Schema


## `users`
|       column      | data type |          details          |
|:-----------------:|:---------:|:-------------------------:|
|        `id`       |  integer  |   not null, primary key   |
|     `username`    |   string  | not null, indexed, unique |
|      `email`      |   string  | not null, indexed, unique |
| `profile_picture` |   string  |         allow null        |
| `password_digest` |   string  |          not null         |
|  `session_token`  |   string  | not null, indexed, unique |
|    `created_at`   |  datetime |          not null         |
|    `updated_at`   |  datetime |          not null         |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `profile_picture` is optional

***

## `videos`
|       column      | data type |             details            |
|:-----------------:|:---------:|:------------------------------:|
|        `id`       |  integer  |      not null, primary key     |
|      `title`      |   string  |        not null, indexed       |
| `thumbnail_image` |    text   |            not null            |
|    `video_url`    |    text   |            not null            |
|   `description`   |    text   |            not null            |
|    `creator_id`   |  integer  | not null, indexed, foreign key |
|    `created at`   |  datetime |            not null            |
|    `updated at`   |  datetime |            not null            |
* index on `title`
* `:title, uniqueness: {scope: :creator_id}` in models
* index on `creator_id`
* `creator_id` references `users` 

***

## `likes`
|      column     | data type |        details        |
|:---------------:|:---------:|:---------------------:|
|       `id`      |  integer  | not null, primary key |
|  `like_dislike` |  boolean  |        not null       |
|  `likeable_id`  |  integer  |   not null, indexed   |
| `likeable_type` |   string  |   not null, indexed   |
|    `user_id`    |  integer  |   not null, indexed   |
* index on `likeable_id`
* index on `likeable_type`
* `likeable_type` can be `comments` or `videos`
* index on `user_id`
* `:user_id, uniqueness: {scope: [:likeable_id, :likeable_type]}` in models

***

## `comments`
|     column     | data type |             details            |
|:--------------:|:---------:|:------------------------------:|
|      `id`      |  integer  |        not null, primary       |
|    `comment`   |    text   |             not null           |
|  `response_to` |  integer  |     allow null, foreign key    |
|   `video_id`   |  integer  | not null, indexed, foreign key |
| `commenter_id` |  integer  | not null, indexed, foreign key |
|  `created_at`  |  datetime |            not null            |
|  `updated_at`  |  datetime |            not null            |
* index on `video_id`
* index on `commenter_id`
* `response_to` refers to `comments`
   * can be null (indicating it's a comment response to the video)
   * if not null, the comment is a response to another comment
* `video_id` references `videos`
* `commenter_id` references `users`