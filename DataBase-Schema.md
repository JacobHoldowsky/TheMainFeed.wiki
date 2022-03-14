## Users

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| username | string(50)  | not null, unique |
| email | string | not null, unique |
| hashedPassword| string | not null|
| profile_pic_src | text | not null |


## Posts

| name | data type | constraints |
| ------------- | ------------- | --------------- |
| id            | serial      |  primary key, not null  |
| img_src | text | not null |
| text | text | nullable |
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
| followedId | integer | not null, foreign key references Users |
| followerId | integer | not null, foreign key references Users |