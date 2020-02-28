    • /
        ◦ go to /author/posts
    • /author/posts
        ◦ home page (your feed version)
        ◦ filter set to show all posts visible to current user
    • /author/
        ◦ home page (global version)
        ◦ filter set to all public posts on server
    • /author/{AUTHOR_ID}/posts
        ◦ author page showing all posts by author_id visible to current author
    • /posts/{POST_ID}/
        ◦ single post view for post id
    • /posts/{POST_ID}/comments
        ◦ single post view for post id with fragment to comment 
    • /author/account
        ◦ current author account page
    • /login/
        ◦ login page
        ◦ homepage if cookies say logged in
    • /createaccount/
        ◦ new user page
    • /forgotpassword/
        ◦ forgot password page
    • /search/
        ◦ blank search page
    • /search/{AUTHOR_NAME}/
        ◦ search page with partial matches for author name
    • /notifications/
        ◦ list of pending request 


*for all feeds use: ?page=x&size=y


    • /friendrequest
        ◦ Post request
            ▪ make a friend request

    • author/{author_ID}
        ◦ Get: 
            ▪ Enables viewing of foreign author's profiles

    • /posts/{POST_ID}
        ◦ Get: Confusing line in specs: # then this returns with the generic GET http://service/posts/{POST_ID}
        ◦ Post: send the body

    • /author/<authorid>/friends
        ◦ POST:  ask a service if anyone in the list is a friend
        ◦ GET: a response if friends or not

    • GET http://service/author/<authorid>/friends/<authorid2>
    • GET http://service/author/<authorid1>/friends/<service2>/author/<authorid2>

    • /posts/{POST_ID}/comments
	post: JSON post body of what you post to a posts' comments

    • http://service/posts/{post_id}/comments access to the comments in a post
    • http://service/posts/{post_id}/comments?page=4
    • http://service/posts/{post_id}/comments?page=4&size=40