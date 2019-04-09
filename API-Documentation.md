## CoreAPI Docs
  - Check out our API documentation: [https://weeb-tears.herokuapp.com/docs/](https://weeb-tears.herokuapp.com/docs/)

## Browseable interface
  - Author: [https://weeb-tears.herokuapp.com/author/](https://weeb-tears.herokuapp.com/author/)
  - Posts: [https://weeb-tears.herokuapp.com/posts/](https://weeb-tears.herokuapp.com/posts/)

## Descriptions
Due to the horrible documentation surrounding the `coreapi` package, none of us know how to edit some of the information on the documentation page, so in place of that, here is some specific endpoints and their documentation. This is more for `POST` and `PUT` operations since they require detailed input.

### `/posts/`

#### Create a new post
```http
POST /posts/
Accept: application/json, text/plain, */*
Authorization: Basic Y2RtYWNrZW46cXdlcXdlcXdlcXdl

{
	"title": "New Post Title",
	"content": "this is the post content",
	"contentType": "text/plain",
	"description": "this is the post desctiption",
	"categories": ["text"],
	"visibility": "PRIVATE",
	"author": "31f3c5b9-47ae-432f-8cf7-74897737bbf2",
	"unlisted": false
}

```

### `/posts/<pid>/update`

#### Update a Post
```http
POST /posts/3554530f-d895-4713-ab32-805910e78093/update/
Accept: application/json, text/plain, */*
Authorization: Basic Y2RtYWNrZW46cXdlcXdlcXdlcXdl

{
	"title": "New Post Title",
	"content": "new post content",
	"contentType": "text/plain",
	"description": "this is the post desctiption",
	"categories": ["text"],
	"visibility": "PRIVATE",
	"author": "31f3c5b9-47ae-432f-8cf7-74897737bbf2",
	"unlisted": false
}
```

### `/posts/<pid>/comments/`

Add a comment to a post

```http
POST /posts/3554530f-d895-4713-ab32-805910e78093/comments/
Accept: application/json, text/plain, */*
Authorization: Basic Y2RtYWNrZW46cXdlcXdlcXdlcXdl

{
	"comment": {
		"comment": "This is some comment text",
		"author": {
			"id": "https://weeb-tears.herokuapp.com/author/31f3c5b9-47ae-432f-8cf7-74897737bbf2",
			"host": "https://weeb-tears.herokuapp.com",
			"displayName": "cdmacken",
			"url": "https://weeb-tears.herokuapp.com/author/31f3c5b9-47ae-432f-8cf7-74897737bbf2"
		},
		"contentType": "text/plain",
		"post": "https://weeb-tears.herokuapp.com/posts/3554530f-d895-4713-ab32-805910e78093",
		"published": "2019-04-09T04:03:51.387Z",
		"id": "1"
	},
	"query": "addComment"
}
```

### `/author/external/`

Get an external authors profile

```http
http -a bhart:password GET https://weeb-tears.herokuapp.com/author/external/\?authorUrl\=https://cmput404w19-web-project.herokuapp.com/author/8638d68b-052b-469a-a47c-f6d8868a358f/
HTTP/1.1 200 OK
Allow: GET, HEAD, OPTIONS
Connection: keep-alive
Content-Length: 310
Content-Type: application/json
Date: Tue, 09 Apr 2019 02:08:02 GMT
Server: gunicorn/19.9.0
Vary: Accept, Origin
Via: 1.1 vegur
X-Frame-Options: SAMEORIGIN

{
    "bio": "",
    "displayName": "fredsuxx",
    "friends": [],
    "github": "",
    "host": "https://cmput404w19-web-project.herokuapp.com",
    "id": "https://cmput404w19-web-project.herokuapp.com/author/8638d68b-052b-469a-a47c-f6d8868a358f",
    "url": "https://cmput404w19-web-project.herokuapp.com/author/8638d68b-052b-469a-a47c-f6d8868a358f"
}
```

### `/author/unfollow/`

Unfollow an author

```http
curl -XPOST -a bhart:password https://weeb-tears.herokuapp.com/unfollow/ -d '{"author":{"url":"https://cmput404-front.herokuapp.com/author/41","id":"https://cmput404-front.herokuapp.com/author/41","displayName":"Michael Lin","host":"https://cmput404-front.herokuapp.com"},"requester":{"id":"https://weeb-tears.herokuapp.com/author/31f3c5b9-47ae-432f-8cf7-74897737bbf2","host":"https://weeb-tears.herokuapp.com","displayName":"cdmacken","url":"https://weeb-tears.herokuapp.com/author/31f3c5b9-47ae-432f-8cf7-74897737bbf2"},"query":"unfollow"}'

{
    "query" : "unfollow",
    "success" : true,
    "message" : "The author was unfollowed successfully"
}
```