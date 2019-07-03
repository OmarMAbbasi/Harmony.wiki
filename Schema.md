##

<h2>Standard Tables</h2>
<details open>
<summary><strong>Users</strong> </summary>

| column name       | data type | details                   | notes                                                                                                                                             |
| ----------------- | --------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`              | integer   | not null, primary key     |                                                                                                                                                   |
| `username`        | string    | not null, indexed         | Not Unique. Combined with unique randomized digits to differentiate. Cannot contain @, #, : , `, ", ' Cannot be everyone or here. Case sensitive. |
| `digits`          | string    | not null, indexed         | Combination of username and digits is unique. Assigned randomly. Validation for combination happens on Registration.                              |
| `session_token`   | string    | not_null, indexed, unique |                                                                                                                                                   |
| `email`           | string    | not null, indexed, unique |                                                                                                                                                   |
| `password_digest` | string    | not null, indexed         |                                                                                                                                                   |
| `created_at`      | datetime  | not null                  |                                                                                                                                                   |
| `updated_at`      | datetime  | not null                  |                                                                                                                                                   |

-    index on `[username,digits]: unique: true`
-    index on `email: unique: true`
-    index on `session_token: unique: true`

</details>

<details open>
<summary> <strong>Guilds</strong> </summary>

| column name  | data type | details               | notes                            |
| ------------ | --------- | --------------------- | -------------------------------- |
| `id`         | integer   | not null, primary key |                                  |
| `is_home?`   | boolean   | not null              | used to confirm if "Home" server |
| `name`       | string    | not null, indexed     |                                  |
| `owner_id`   | integer   | not null              | id of guild creator              |
| `created_at` | datetime  | not null              |                                  |
| `updated_at` | datetime  | not null              |                                  |

-    index on `name`
-    index on `owner_id`
-    `owner_id` references `users`

</details>

<details open>
<summary> <strong>Channels</strong> </summary>

| column name  | data type | details               | notes                                                                                    |
| ------------ | --------- | --------------------- | ---------------------------------------------------------------------------------------- |
| `id`         | integer   | not null, primary key |                                                                                          |
| `name`       | string    |                       | Set on Channel creation. Handled differently depending on type.                          |
| `guild_id`   | integer   | foreign key           |                                                                                          |
| `position`   | integer   | default: null         | temporarily null during dev. Used to sort channels within categories, servers, & DM list |
| `created_at` | datetime  | not null              |                                                                                          |
| `updated_at` | datetime  | not null              |                                                                                          |

-    index on `guild_id`

</details>

<details open>
<summary> <strong>Messages</strong> </summary>

| column name  | data type | details               | notes         |
| ------------ | --------- | --------------------- | ------------- |
| `id`         | integer   | not null, primary key |               |
| `body`       | string    | not null              |               |
| `author_id`  | integer   | not null, foreign key | id of author  |
| `channel_id` | integer   | not null, foreign key | id of channel |
| `created_at` | datetime  | not null              |               |
| `updated_at` | datetime  | not null              |               |

-    `author_id` references `users`
-    index on `author_id`
-    `channel_id` references `users`
-    index on `channel_id`

</details>

<details open>
<summary> <strong>Invite Links</strong> </summary>

| column name  | data type | details                   | notes          |
| ------------ | --------- | ------------------------- | -------------- |
| `id`         | integer   | not null, primary key     |                |
| `url_code`   | string    | not null, unique, indexed |                |
| `guild_id`   | integer   | not null, indexed         | id of server   |
| `uses`       | integer   | not null                  | remaining uses |
| `expiration` | integer   | not null                  |                |
| `created_at` | datetime  | not null                  |                |
| `updated_at` | datetime  | not null                  |                |

-    index on `guild_id`
-    index on `url_code: unique:true`

</details>

<h2>Joins Tables</h2>

<details open>
<summary> <strong>Friendships</strong> </summary>

| column name  | data type | details               | notes                              |
| ------------ | --------- | --------------------- | ---------------------------------- |
| `id`         | integer   | not null, primary key |                                    |
| `user_id`    | integer   | not null              | owner of friend's list Foreign Key |
| `friend_id`  | integer   | not null              | Foreign Key                        |
| `created_at` | datetime  | not null              |                                    |
| `updated_at` | datetime  | not null              |                                    |

-    index on `[user_id, friend_id] : unique:true`

</details>

<details open>
<summary> <strong>ServerMembership</strong> </summary>

| column name  | data type | details               | notes                         |
| ------------ | --------- | --------------------- | ----------------------------- |
| `id`         | integer   | not null, primary key |                               |
| `user_id`    | integer   | not null, foreign key | owner of sidebar. Foreign Key |
| `guild_id`   | integer   | not null, foreign key | Foreign Key                   |
| `created_at` | datetime  | not null              |                               |
| `updated_at` | datetime  | not null              |

-    index on `[user_id, guild_id] : unique:true`

</details>

<details open>
<summary><strong>Chat(Needs Work)</strong></summary>

| column name  | data type | details                       | notes                                 |
| ------------ | --------- | ----------------------------- | ------------------------------------- |
| `id`         | integer   | not null, primary key         |                                       |
| `channel_id` | integer   | not null, foreign key         | channel where chat exists Foreign Key |
| `message_id` | integer   | not null, unique, foreign key | all messages in chat. Foreign Key     |
| `created_at` | datetime  | not null                      |                                       |
| `updated_at` | datetime  | not null                      |                                       |

</details>

<details open>
<summary><strong>ChannelSubscribers(Needs Work)</strong></summary>

| column name  | data type | details               | notes                                       |
| ------------ | --------- | --------------------- | ------------------------------------------- |
| `id`         | integer   | not null, primary key |                                             |
| `channel_id` | integer   | not null, foreign key | Channel where chat exists. Foreign Key      |
| `member_ids` | integer   | not null, foreign key | all members subscribed to chat. Foreign Key |
| `created_at` | datetime  | not null              |                                             |
| `updated_at` | datetime  | not null              |                                             |

</details>
