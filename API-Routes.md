# Splash

* `GET /` this is the home page where a user can signup, login or login as a demo user

# Auth/Users

* `GET api/auth`: Authenticates a user
* `POST api/auth/signup`: Creates a new user and logs them in
* `POST api/auth/login`: Logs a user in
* `GET api/auth/logout`: Logs a user out
* `GET api/auth/unauthorized`: Logs a user out Returns unauthorized JSON when flask-login authentication fails


# Posts

* `GET /api/posts`: Gets a list of all followed posts
* `GET /api/posts/<int:post_id>`: Gets a post detail page
* `POST /api/posts`: Creates a post
* `POST /api/posts/<int:post_id>`: Updates a post
* `DELETE /api/posts/<int:post_id>`: Deletes a post

# Comments

* `GET api/comments/<int:post_id>`: Gets all comments for a post
* `POST api/comments/<int:post_id>`: Creates a comment
* `POST api/comments/<int:post_id>/edit`: Updates a comment
* `DELETE api//comments/<int:comment_id>`: Deletes a comment

# Follows

* `GET api/follows/<int:user_id>/followeds`: Gets all the followeds of a user
* `GET api/follows/<int:user_id>/followers`: Gets all of a user's followers
* `POST api/follows/<int:user_id>/follow`: Creates a follow
* `POST api/follows/<int:user_id>/unfollow`: Deletes a follow
