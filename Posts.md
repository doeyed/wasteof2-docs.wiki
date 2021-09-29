# jeffalo is legit stream sniping smh

Gets a post.

`GET /posts/60c4d33f1ea77fed94251ab7`

Gets all of the comments of a post per page.

`GET /posts/60c4d33f1ea77fed94251ab7/comments?page=1`

Gets all of the replies of a comment per page.

`GET /comments/60c4d33f1ea77fed94251ab7/replies?page=1`

Makes a new post with any text you input. (NOTE: You have to put your token in the `authorization` header or it won't make a post as you. And also, if you put in anything besides the strong, em, b, i, u, s, p, a, mark, code, blockquote, pre and/or img HTML tags, it's removed both by the server and the frontend. The only URLS that are supported for images are (https://api.wasteof.money & https://u.cubeupload.com) or else the src tag is removed by jeffalo's cringe dompurify script. also you can repost now using the `repost` parameter of your body JSON)

`POST /posts`

Edits a post. Requires token in `Authorization` header.

`PUT /posts/60c4d33f1ea77fed94251ab7`

`BODY {post: "new content string"}`

Deletes any post of yours.

`DELETE /posts/60c4d33f1ea77fed94251ab7`

Deletes any comment of a post of yours.

`DELETE /comments/60c4d33f1ea77fed94251ab7/`

Pins any post of yours

`POST /posts/60c4d33f1ea77fed94251ab7/pin`

Unpins any post of yours

`POST /posts/60c4d33f1ea77fed94251ab7/unpin`

Reports any post on wasteof (gets reported)

`POST /posts/612b7b3f1148ae87a61ab063/report`

`BODY {type: "none", reason: "reasoning on why you fondly find this post so horrendous that you had to report it so the admins could take care of it."}`

Loves / Unloves any post on wasteof

`POST /posts/612b7b3f1148ae87a61ab063/love`

See if an user loved a post or not

`GET /posts/612b7b3f1148ae87a61ab063/loves/jeffalo`