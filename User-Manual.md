# Getting started
We tried to make our site easy to navigate. You shouldn't have a problem completing most tasks but if you get stuck you can look here. Happy posting!


# Making a new account and login
* go to https://d3d64kgwcelaiu.cloudfront.net/ 
* click 'sign in' at the top right
* login to a [pre-made account](https://github.com/i-5ive/cmput404-project/wiki/Logins) OR click 'register for a new account' to make a new account and use [admin credentials](https://github.com/i-5ive/cmput404-project/wiki/Logins) to verify yourself on [djando admin site](https://weeb-tears.herokuapp.com/admin)
* Now you are able to access all parts of the website!

# Different tabs
**Our website contains there different tabs: 'Core', 'Discover Local' and 'Remote Travel'.** 'Core' shows your posts and the posts of your friends. 'Discover Local' shows the public posts on your sever. 'Remote Travel' shows all remote posts from other servers. 

# User stories
* As an author I want to make posts.
    * click the pencil icon on the black banner
* As an author I want to edit posts.
    * find the post you want to edit (on your profile or feed) and then look for the blue pencil icon on the top right of the post
* As an author, posts I create can link to images.
    * attach images with a file upload when making posts or embed them with markdown!
* As a server admin, images can be hosted on my server.
* As an author, posts I create be private to me
    * see the drop down menu when creating a post
* As an author, posts I create be private to another author
    * see the drop down menu when creating a post
* As an author, posts I create be private to my friends
    * see the drop down menu when creating a post. For the user to see this it will not show up in their feed, they will have to go to that friends profile and view the post there
* As an author, posts I create be private to friends of friends
    * see the drop down menu when creating a post. For the user to see this it will not show up in their feed, they will have to go to that FOAF's profile and view the post there
* As an author, posts I create be private to only friends on my host
    * see the drop down menu when creating a post
* As an author, posts I create can be public
    * see the drop down menu when creating a post
* As an author, posts I make can be in simple plain text
    * see the radio button for markdown and plain text when creating a post
* As an author, posts I make can be in markdown (commonMark is good)
    * see the radio button for markdown and plain text when creating a post
* As an author, I want a consistent identity per server
* As a server admin, I want to host multiple authors on my server
* As a server admin, I want to share or not share posts with users on other servers.
    * we have the ability to change this in the django admin panel
* As a server admin, I want to share or not share images with users on other servers.
    * we have the ability to change this in the django admin panel
* As an author, I want to pull in my github activity to my “stream”
    * click on your name in the top right, from there click 'view profile'. find the blue edit button near your name. Scroll down and add your github URL. Once this is saves your repos and activity will be added to your profile and feed. 
* As an author, I want to post posts to my “stream”
    * once you make a post you will see it on your profile and in 'Core'
* As an author, I want to delete my own posts.
    * find the post you want to edit (in your profile or feed) and look for the red trash icon in the top right of the post
* As an author, I want to befriend local authors
    * Find other authors by scrolling through 'Discover Local' or 'Remote Travel' and clicking on their username in the post. You can also find other authors by looking at other peoples friends. Once you click their name you will be brought to their profile. Near their name their should be a blue 'send friend request' button. Click this. 
* As an author, I want to befriend remote authors
    * same process as above
* As an author, I want to feel safe about sharing images and posts with my friends – images should not publicly accessible without authentication.
* As an author, I want un-befriend local and remote authors
    * Where you found the 'send friend request' button there will now be an 'unfollow' button
* As an author, I want to be able to use my web-browser to manage my profile
    * you have been doing this all along!
* As an author, I want to be able to use my web-browser to manage/author my posts
    * you have been doing this all along!
* As a server admin, I want to be able add, modify, and remove authors.
    * click on the authors model in the django admin site to be able to do this. 
* As a server admin, I want to be able allow users to sign up but require my OK to finally be on my server
    * click on the authors model in the django admin site to be able to do this. 
* As a server admin, I don’t want to do heavy setup to get the posts of my author’s friends.
* As a server admin, I want a restful interface for most operations
* As an author, other authors cannot modify my data
* As an author, I want to comment on posts that I can access
    * find a post you would like to comment on. Either click the comments link or the blue link button in the top right of the post. This will bring you to a post view where you can read and post comments. 
* As an author, my server will know about my friends
* As an author, When I befriend someone it follows them, only when the other authors befriends me do I count as a real friend.
* As an author, I want to know if I have friend requests.
    * There is a notification icon at the top which will notify you when you have a friend request
* As an author I should be able to browse the public posts of everyone
    * you can do this in our various tabs
* As an author I should be able to browse the posts of others depending on my status
* As a server admin, I want to be able to add nodes to share with
    * you can do this by interacting with the servers model in the django admin site
* As a server admin, I want to be able to remove nodes and stop sharing with them.
    * you can do this by interacting with the servers model in the django admin site
* As a server admin, I can limit nodes connecting to me via authentication.
* As a server admin, node to node connections can be authenticated with HTTP Basic Auth
* As a server admin, I can disable the node to node interfaces for connections that are not authenticated!
* As an author, I want to be able to make posts that are unlisted, that are publicly shareable by URI alone (or for embedding images)
    * there is a checkbox to do this when you are creating a post