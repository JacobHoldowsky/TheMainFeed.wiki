![The Main Feed (2)](https://user-images.githubusercontent.com/52753308/158473079-921ea065-6807-4f72-9c6c-8910d991f8e2.png)

## Users

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| username | string(50)  | not null, unique |
| first_name | string(50)  | not null |
| last_name | string(50)  | not null |
| email | string | not null, unique |
| hashed_password| string | not null|
| profile_pic_src | text | not null |


## Posts

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| img_src | text
| text_content | text | nullable |
| userId | integer | not null, foreign key references Users |
| createdAt | datetime | not null |

## Comments

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| text | text | not null |
| userId | integer | not null, foreign key references Users |
| postId | integer | not null, foreign key references Posts |


## Likes

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| userId | integer | not null, foreign key references Users |
| postId | integer | not null, foreign key references Posts |


## Followers

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| followedId | integer | not null, foreign key references Users |
| followerId | integer | not null, foreign key references Users |