# Splash

#Auth/Users

* `GET /signup` get the signup form
* `POST /signup` create an account
* `GET /login` get the login in form
* `POST /login` login to the site

#Posts

* `GET /posts`: get a list of all posts of the users you follow
* `GET /posts/<int:post_id>`: get the details of a particular post
* `POST /posts`: make a new post
* `PUT /posts/<int:post_id>`: edit the details of a post
* `DELETE /posts/<int:post_id>`: delete a post with all associated records

#Comments

* `GET /<int:post_id>/comments`: get all the comments for a post
* `PUT /comments`: edit the text of a comment
* `DELETE /comments/<int:comment_id>`: delete a comment

#Likes

* `GET /<int:post_id>/likes`: get all the likes for a post
* `POST /likes`: add a like
* `DELETE /likes/<int:like_id>`: delete a like

#Follows