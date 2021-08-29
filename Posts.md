Gets a post.

`GET /posts/60c4d33f1ea77fed94251ab7`

Gets all of the comments of a post per page.

`GET /posts/60c4d33f1ea77fed94251ab7/comments?page=1`

Gets all of the replies of a comment per page.

`GET /comments/60c4d33f1ea77fed94251ab7/replies?page=1`

Forgot again.

`GET /posts`

Makes a new post with any text you input. (NOTE: You have to put your token in the `authorization` header or it won't make a post as you. And also, if you put in anything besides the strong, em, b, i, u, s, p, a, code, blockquote, or/and pre HTML tags, it's removed both by the server and the frontend.

`POST /posts`

Deletes any post of yours.

`DELETE /posts/60c4d33f1ea77fed94251ab7`

Deletes any comment of a post of yours.

`DELETE /comments/60c4d33f1ea77fed94251ab7/`

Pins any post of yours (both of these both make an OPTIONS request first)

`POST /posts/60c4d33f1ea77fed94251ab7/pin`

Unpins any post of yours

`POST /posts/60c4d33f1ea77fed94251ab7/unpin`