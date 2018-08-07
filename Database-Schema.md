# `Users`

| Column Name     |      Data Type      |  Detail    |
|-----------------|:-------------------:|------------|
| id              | integer             | not null, add index  |
| first_name        | string              | not null, unique true   |
| last_name        | string              | not null, unique true   |
| email           | string              | not null, unique true   |
| password_digest | string              | not null   |
| session_token   | string              | not null, add index, unique true   |
| zip             | integer             | not null   |
| birthday        | date                |            |
| city            | string              |    |
| state            | string              |    |
| timestamp       | DATETIME              | not null   |



# `Businesses`

| Column Name     |      Data Type      |  Detail    |
|-----------------|:-------------------:|------------|
| id              | integer             | not null   |
| name            | string              | not null   |
| latitude        | float             | not null   |
| longitude       | float             | not null   |
| address            | string              | not null   |
| city            | string              | not null   |
| state            | string              | not null   |
| zip            | integer              | not null   |
| stars          | float             |            |
| price           | integer             | not null      |
| timestamp       | DATETIME              | not null   |



# `Reviews`

| Column Name     |      Data Type      |  Detail    |
|-----------------|:-------------------:|------------|
| id              | integer             | not null    |
| business_id     | integer             | not null, add index   |
| user_id         | integer             | not null, add index   |
| stars           | integer             | not null           |
| text           | text                |  not null          |
| post_date        | date             | not null   |
| timestamp       | DATETIME              | not null   |



# `Business Images`

| Column Name     |      Data Type      |  Detail    |
|-----------------|:-------------------:|------------|
| id              | integer             | not null    |
| business_id     | integer             | not null, add index   |
| review_id         | integer             | not null, add index   |
| image_url         | string           | not null, unique true  |
| timestamp       | DATETIME              | not null   |

# `Profile Images`

| Column Name     |      Data Type      |  Detail    |
|-----------------|:-------------------:|------------|
| id              | integer             | not null    |
| user_id     | integer             | not null, add index   |
| image_url         | string           | not null, unique true  |
| timestamp       | DATETIME              | not null   |



# `Categories`

| Column Name     |      Data Type      |  Detail    |
|-----------------|:-------------------:|------------|
| business_id     | integer             | not null, add index   |
| category     | string             | not null   |
| timestamp       | DATETIME              | not null   |



# `Hours`

| Column Name     |      Data Type      |  Detail    |
|-----------------|:-------------------:|------------|
| business_id     | integer             | not null, add index   |
| open     | integer             | not null,    |
| close     | integer             | not null,  |
| timestamp       | DATETIME              | not null   |



# `Friends`

| Column Name     |      Data Type      |  Detail    |
|-----------------|:-------------------:|------------|
| user_id         | integer             | not null, add_index    |
| friend_id     | integer             | not null, add index   |



// Bonus

# `Useful Joins`

| Column Name     |      Data Type      |  Detail    |
|-----------------|:-------------------:|------------|
| review_id     | integer             | not null,   |
| user_id         | integer             | not null    |



# `Funny Joins`

| Column Name     |      Data Type      |  Detail    |
|-----------------|:-------------------:|------------|
| review_id     | integer             | not null,   |
| user_id         | integer             | not null    |



# `Cool Joins`

| Column Name     |      Data Type      |  Detail    |
|-----------------|:-------------------:|------------|
| review_id     | integer             | not null,   |
| user_id         | integer             | not null |
