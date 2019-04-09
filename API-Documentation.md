## CoreAPI Docs
  - Check out our API documentation: [https://weeb-tears.herokuapp.com/docs/](https://weeb-tears.herokuapp.com/docs/)

## Browseable interface
  - Author: [https://weeb-tears.herokuapp.com/author/](https://weeb-tears.herokuapp.com/author/)
  - Posts: [https://weeb-tears.herokuapp.com/posts/](https://weeb-tears.herokuapp.com/posts/)

## Descriptions
Due to the horrible documentation surrounding the `coreAPI` package, none of us know how to edit some of the information on the documentation page, so in place of that, here is some specific endpoints and their documentation. This is more for `POST` and `PUT` operations since they require detailed input.

### `/posts/`

#### POST: Create a new post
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

#### GET: Gets all public posts on the server
Query Parameters:  
- page: A page number within the paginated results set
- size: The page size
```http
{
    "posts": [
        {
            "title": "cole is ok i guess",
            "source": "https://weeb-tears.herokuapp.com/posts/69333b25-0a51-4ec4-81f9-26f741127790",
            "origin": "https://weeb-tears.herokuapp.com/posts/69333b25-0a51-4ec4-81f9-26f741127790",
            "description": ".",
            "contentType": "text/plain",
            "content": ".",
            "author": {
                "host": "https://weeb-tears.herokuapp.com",
                "url": "https://weeb-tears.herokuapp.com/author/e99a797b-3d1e-4755-857a-59bfe87f0f6c",
                "id": "https://weeb-tears.herokuapp.com/author/e99a797b-3d1e-4755-857a-59bfe87f0f6c",
                "displayName": "elonmusk"
            },
            "categories": [],
            "count": 0,
            "size": 5,
            "next": "https://weeb-tears.herokuapp.com/posts/69333b25-0a51-4ec4-81f9-26f741127790/comments",
            "comments": [],
            "published": "2019-04-09T02:09:06.600387Z",
            "id": "69333b25-0a51-4ec4-81f9-26f741127790",
            "visibility": "PUBLIC",
            "visibleTo": [],
            "unlisted": false,
            "images": []
        }
    ],
    "query": "posts",
    "count": 1,
    "size": 5,
    "next": "https://weeb-tears.herokuapp.com/posts/?page=1"
}
```

### `/posts/:pid/update`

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

### `/posts/:pid/comments/`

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

### `/author/`
GET: Gets a list of all active authors  
Query Parameters:  
- page: A page number within the paginated result set.

```http
{
    "count": 2,
    "next": null,
    "previous": null,
    "results": [
        {
            "id": "7db5f471-5aba-471a-9824-150e5927a38d",
            "github": null,
            "bio": null,
            "user": {
                "id": 27,
                "username": "Team14-Prod-User",
                "email": "",
                "first_name": "",
                "last_name": ""
            }
        },
        {
            "id": "a7587bb0-1f12-47ba-8399-44de7f3836ba",
            "github": null,
            "bio": null,
            "user": {
                "id": 28,
                "username": "scream",
                "email": "",
                "first_name": "",
                "last_name": ""
            }
        }
    ]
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

### `/author/posts/`
GET: Gets a list of posts visible to the currently authenticated author  
Query Parameters:  
- page: A page number within the paginated results set
- size: The page size

```http
{
    "query": "posts",
    "count": 1,
    "size": 25,
    "posts": [
        {
            "title": "cole is ok i guess",
            "source": "https://weeb-tears.herokuapp.com/posts/69333b25-0a51-4ec4-81f9-26f741127790",
            "origin": "https://weeb-tears.herokuapp.com/posts/69333b25-0a51-4ec4-81f9-26f741127790",
            "description": ".",
            "contentType": "text/plain",
            "content": ".",
            "author": {
                "host": "https://weeb-tears.herokuapp.com",
                "url": "https://weeb-tears.herokuapp.com/author/e99a797b-3d1e-4755-857a-59bfe87f0f6c",
                "id": "https://weeb-tears.herokuapp.com/author/e99a797b-3d1e-4755-857a-59bfe87f0f6c",
                "displayName": "elonmusk"
            },
            "categories": [],
            "count": 0,
            "size": 5,
            "next": "https://weeb-tears.herokuapp.com/posts/69333b25-0a51-4ec4-81f9-26f741127790/comments",
            "comments": [],
            "published": "2019-04-09T02:09:06.600387Z",
            "id": "69333b25-0a51-4ec4-81f9-26f741127790",
            "visibility": "PUBLIC",
            "visibleTo": [],
            "unlisted": false,
            "images": []
        }
    ]
}
```

### `/author/:id/`
GET: Gets the specified author's profile  

```http
{
    "id": "https://weeb-tears.herokuapp.com/author/e99a797b-3d1e-4755-857a-59bfe87f0f6c",
    "host": "https://weeb-tears.herokuapp.com",
    "displayName": "elonmusk",
    "url": "https://weeb-tears.herokuapp.com/author/e99a797b-3d1e-4755-857a-59bfe87f0f6c",
    "friends": [
        {
            "id": "https://weeb-tears.herokuapp.com/author/8bda1c44-01e4-41d8-a14d-457a0a5ff4b5",
            "host": "https://weeb-tears.herokuapp.com",
            "url": "https://weeb-tears.herokuapp.com/author/8bda1c44-01e4-41d8-a14d-457a0a5ff4b5",
            "displayName": "coleiswrongabouthowfriendswork"
        }
    ],
    "bio": "A bio description"
}
```

### `/author/:id/followed/`
GET: Lists all users that the specified author is following    

```http
{
    "query": "listFollowed",
    "followed": [
        {
            "id": "https://cmput404w19-web-project.herokuapp.com/author/8638d68b-052b-469a-a47c-f6d8868a358f",
            "host": "https://cmput404w19-web-project.herokuapp.com",
            "url": "https://cmput404w19-web-project.herokuapp.com/author/8638d68b-052b-469a-a47c-f6d8868a358f",
            "displayName": "fredsuxx"
        },
        {
            "id": "https://cmput404w19-web-project.herokuapp.com/author/f5e881bb-5ffb-498b-a1ce-9dff72fbde48",
            "host": "https://cmput404w19-web-project.herokuapp.com",
            "url": "https://cmput404w19-web-project.herokuapp.com/author/f5e881bb-5ffb-498b-a1ce-9dff72fbde48",
            "displayName": "rfsh"
        },
        {
            "id": "https://weeb-tears.herokuapp.com/author/8bda1c44-01e4-41d8-a14d-457a0a5ff4b5",
            "host": "https://weeb-tears.herokuapp.com",
            "url": "https://weeb-tears.herokuapp.com/author/8bda1c44-01e4-41d8-a14d-457a0a5ff4b5",
            "displayName": "coleiswrongabouthowfriendswork"
        }
    ]
}
```

### `/author/:id/followers/`
GET: Lists all users that the specified author is followed by  

```http
{
    "query": "listFollowing",
    "followers": [
        {
            "id": "https://cmput404-front.herokuapp.com/author/41",
            "host": "https://cmput404-front.herokuapp.com/api",
            "url": "https://cmput404-front.herokuapp.com/author/41",
            "displayName": "Michael Lin"
        },
        {
            "id": "https://weeb-tears.herokuapp.com/author/8bda1c44-01e4-41d8-a14d-457a0a5ff4b5",
            "host": "https://weeb-tears.herokuapp.com",
            "url": "https://weeb-tears.herokuapp.com/author/8bda1c44-01e4-41d8-a14d-457a0a5ff4b5",
            "displayName": "coleiswrongabouthowfriendswork"
        },
        {
            "id": "https://weeb-tears.herokuapp.com/author/da8d3365-664a-4548-890d-351c02ebb6e2",
            "host": "https://weeb-tears.herokuapp.com",
            "url": "https://weeb-tears.herokuapp.com/author/da8d3365-664a-4548-890d-351c02ebb6e2",
            "displayName": "worldtraveller"
        }
    ]
}
```

### /author/:id/follows/
POST: Gets whether the author follows the one specified in the request body  
Example Body  
```http
{
    "author": "e99a797b-3d1e-4755-857a-59bfe87f0f6c"
}
```

Response
```http
{
    "isFollowingUser":false,
    "isOtherFollowing":true,
    "isOtherFriendRequest":true
}
```

### /author/:id/friendrequests/
GET: Gets all friend requests the specified author has  
```http
[
    {
        "id": "https://cmput404-front.herokuapp.com/author/41",
        "host": "https://cmput404-front.herokuapp.com/api",
        "url": "https://cmput404-front.herokuapp.com/author/41",
        "displayName": "Michael Lin"
    },
    {
        "id": "https://weeb-tears.herokuapp.com/author/da8d3365-664a-4548-890d-351c02ebb6e2",
        "host": "https://weeb-tears.herokuapp.com",
        "url": "https://weeb-tears.herokuapp.com/author/da8d3365-664a-4548-890d-351c02ebb6e2",
        "displayName": "worldtraveller"
    }
]
```

### /author/:id/friends/<other_user>/
GET: Gets whether the first author is friends with the second one  

```http
{
    "query": "friends",
    "authors": [
        "https://weeb-tears.herokuapp.com/author/e99a797b-3d1e-4755-857a-59bfe87f0f6c",
        "https://weeb-tears.herokuapp.com/author/a"
    ],
    "friends": false
}
```

### /author/:id/posts/
GET: Gets all posts made by the specified author visible to the currently authenticated one  
Query Parameters:  
- page: A page number within the paginated results set
- size: The page size
```http

    "query": "posts",
    "count": 2,
    "size": 25,
    "posts": [
        {
            "title": "cole is ok i guess",
            "source": "https://weeb-tears.herokuapp.com/posts/69333b25-0a51-4ec4-81f9-26f741127790",
            "origin": "https://weeb-tears.herokuapp.com/posts/69333b25-0a51-4ec4-81f9-26f741127790",
            "description": ".",
            "contentType": "text/plain",
            "content": ".",
            "author": {
                "host": "https://weeb-tears.herokuapp.com",
                "url": "https://weeb-tears.herokuapp.com/author/e99a797b-3d1e-4755-857a-59bfe87f0f6c",
                "id": "https://weeb-tears.herokuapp.com/author/e99a797b-3d1e-4755-857a-59bfe87f0f6c",
                "displayName": "elonmusk"
            },
            "categories": [],
            "count": 0,
            "size": 5,
            "next": "https://weeb-tears.herokuapp.com/posts/69333b25-0a51-4ec4-81f9-26f741127790/comments",
            "comments": [],
            "published": "2019-04-09T02:09:06.600387Z",
            "id": "69333b25-0a51-4ec4-81f9-26f741127790",
            "visibility": "PUBLIC",
            "visibleTo": [],
            "unlisted": false,
            "images": []
        },
        {
            "title": "Dropped a new single 🔥",
            "source": "https://weeb-tears.herokuapp.com/posts/357cbd66-4410-4df0-b0d4-983bcc16f9aa",
            "origin": "https://weeb-tears.herokuapp.com/posts/357cbd66-4410-4df0-b0d4-983bcc16f9aa",
            "description": "",
            "contentType": "text/markdown",
            "content": "Dropped my latest hit today.\n\n[RIP Harambe](https://www.youtube.com/watch?v=Z1U2x63aERw)",
            "author": {
                "host": "https://weeb-tears.herokuapp.com",
                "url": "https://weeb-tears.herokuapp.com/author/e99a797b-3d1e-4755-857a-59bfe87f0f6c",
                "id": "https://weeb-tears.herokuapp.com/author/e99a797b-3d1e-4755-857a-59bfe87f0f6c",
                "displayName": "elonmusk"
            },
            "categories": [
                "rap"
            ],
            "count": 0,
            "size": 5,
            "next": "https://weeb-tears.herokuapp.com/posts/357cbd66-4410-4df0-b0d4-983bcc16f9aa/comments",
            "comments": [],
            "published": "2019-04-03T16:42:04.803890Z",
            "id": "357cbd66-4410-4df0-b0d4-983bcc16f9aa",
            "visibility": "PUBLIC",
            "visibleTo": [],
            "unlisted": false,
            "images": []
        }
    ]
}
```

### /author/:id/update/
POST: Updates the author's profile details
Request Body
```http
{
    "firstName":"Adil",
    "lastName":"",
    "github":"https://github.com/amalik2",
    "email":"",
    "bio":"",
    "displayName":"adil",
}
```

### /author/:id/friendrequests/respond/
POST: Respond to a pending friend request
Request Body:
```http
{
    "query":"friendResponse",
    "approve":true,
    "friend":{
        "id":"https://weeb-tears.herokuapp.com/author/f3c0f2f9-d15e-485a-ba29-3b31944fc765",
        "host":"https://weeb-tears.herokuapp.com",
        "url":"https://weeb-tears.herokuapp.com/author/f3c0f2f9-d15e-485a-ba29-3b31944fc765",
        "displayName":"Meinders"
    }
}
```

Response Body
```http
{
    "message":"Your response has been recorded",
    "success":true,
    "query":"friendrequest"
}
```

### /author/:id/friends/
GET: Gets all of this author's friends  
```http
{
    "query": "friends",
    "authors": [
        "https://weeb-tears.herokuapp.com/author/8bda1c44-01e4-41d8-a14d-457a0a5ff4b5"
    ]
}
```

POST: Checks whether this author is friends with any in the array specified in the request body  
Request Body  
```http
{
	"query":"friends",
	"author":":id",
	"authors": [
	    "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
	    "http://127.0.0.1:5454/author/ae345d54-75b4-431b-adb2-fb6b9e547891"
  	]
}
```

Response
```http
{
	"query":"friends",
 	"author":":id",
	"authors": [
	    "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
            "http://127.0.0.1:5454/author/ae345d54-75b4-431b-adb2-fb6b9e547891",
  	]
}
```

### /friendrequest/
POST: Creates a friend request for the specified author from the requester  
Request Body:  
```http
{
    "author":{
        "id":"https://weeb-tears.herokuapp.com/author/605e8479-f09b-44b2-9115-02ab225fcf3f",
        "host":"https://weeb-tears.herokuapp.com",
        "displayName":"adil",
        "url":"https://weeb-tears.herokuapp.com/author/605e8479-f09b-44b2-9115-02ab225fcf3f"
    },
    "friend":{
        "url":"https://radiant-savannah-77591.herokuapp.com/author/54af9670-2868-4c21-a909-ff53417f2385",
        "id":"https://radiant-savannah-77591.herokuapp.com/author/54af9670-2868-4c21-a909-ff53417f2385",
        "displayName":"test1_radiant",
        "host":"https://radiant-savannah-77591.herokuapp.com"
    },
    "query":"friendrequest"
}
```

Response:
```http
{
    "query":"friendrequest",
    "success":true,
    "message":"Friend request sent"
}
```

### /unfollow/
POST: Stop following the specified author  
Request Body:  
```http
{
    "author":{
        "id":"https://weeb-tears.herokuapp.com/author/605e8479-f09b-44b2-9115-02ab225fcf3f",
        "host":"https://weeb-tears.herokuapp.com",
        "displayName":"adil",
        "url":"https://weeb-tears.herokuapp.com/author/605e8479-f09b-44b2-9115-02ab225fcf3f"
    },
    "requester":{
        "url":"https://radiant-savannah-77591.herokuapp.com/author/54af9670-2868-4c21-a909-ff53417f2385",
        "id":"https://radiant-savannah-77591.herokuapp.com/author/54af9670-2868-4c21-a909-ff53417f2385",
        "displayName":"test1_radiant",
        "host":"https://radiant-savannah-77591.herokuapp.com"
    },
    "query":"unfollow"
}
```

Response:
```http
{
    "query":"unfollow",
    "success":true,
    "message":"The author was unfollowed successfully"
}
```

### /login/
POST: Log in to the application as a user  
Request Body:  
```http
{
    "query":"login",
    "username":"adil",
    "password":"a"
}
```

Response:
```http
{
    "query":"login",
    "success":true,
    "message":"You have been signed in successfully",
    "userId":"605e8479-f09b-44b2-9115-02ab225fcf3f"
}
```

### /users/
POST: Register for a new account  
Request Body:  
```http
{
    "username":"yeet",
    "password":"yaw",
    "email":""
}
```

Response:
```http
{
    "id":32,
    "username":"yeet",
    "email":"",
    "first_name":"",
    "last_name":""
}
```