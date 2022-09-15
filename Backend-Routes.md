# InstaPix


## API Documentation

## All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

## All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

## Get the Current User

Returns the information about the current user that is logged in.
#### Route Renders: Route will render the frontend logged User profile page. 

* Require Authentication: true
* Request
  * Method: GET
  * URL: '/api/users/me'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
	  "firstName": "Demo",
	  "lastName": "Lition",
	  "email": "demo@aa.io",
	  "username": "demo101",
	  "bio": "This is about me",
	  "location": "Dallas, TX",
	  "website": "demoLition.com",
	  "profileImage": "myImage.com",
	  "coverImage": "myImage.com",
	  "verfied": false,
	  "tweetCount" : 0,
	  "followsCount": 1,
	  "followerCount": 1,
	  "createdAt": "Mon, 12 Sep 2022 20:01:11 GMT",
	  "updatedAt": "Mon, 12 Sep 2022 20:01:11 GMT"
	 }
    ```


## Get a User by user id

Returns the information about user by user id. 
#### Route Renders: Route will render the frontend all other User profile pages. 

* Require Authentication: true
* Request
  * Method: GET
  * URL: '/api/users/:userId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
	  "firstName": "Demo",
	  "lastName": "Lition",
	  "email": "demo@aa.io",
	  "username": "demo101",
	  "bio": "This is about me",
	  "location": "Dallas, TX",
	  "website": "demoLition.com",
	  "profileImage": "myImage.com",
	  "coverImage": "myImage.com",
	  "verfied": false,
	  "tweetCount" : 0,
	  "followsCount": 1,
	  "followerCount": 1,
	  "createdAt": "Mon, 12 Sep 2022 20:01:11 GMT",
	  "updatedAt": "Mon, 12 Sep 2022 20:01:11 GMT"
	 }
    ```


## Log In a User

Logs in a current user with valid credentials and returns the current user's
information.


* Require Authentication: false
* Request
  * Method: POST
  * URL: '/api/auth/login'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "username": "demo101",
      "password": "secret-password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
       {
	  "firstName": "Demo",
	  "lastName": "Lition",
	  "email": "demo@aa.io",
	  "username": "demo101",
	  "bio": "This is about me",
	  "location": null,
	  "website": null,
	  "profileImage": "myImage.com",
	  "coverImage": null,
	  "verfied": false,
	  "tweetCount" : 0,
	  "followsCount": 0,
	   "followerCount": 0,
	  "createdAt": "Mon, 12 Sep 2022 20:01:11 GMT",
	  "updatedAt": "Mon, 12 Sep 2022 20:01:11 GMT"
	 }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "username": "Username is required",
        "password": "Password is required"
      }
    }
    ```

## Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: '/api/auth/signup'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
	  "firstName": "Demo",
	  "lastName": "Lition",
	  "email": "demo@aa.io",
	  "username": "demo101",
	  "bio": "This is about me",
	  "location": null,
	  "website": null,
	  "profileImage": "myImage.com",
	  "coverImage": null
	 }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
       {
	  "firstName": "Demo",
	  "lastName": "Lition",
	  "email": "demo@aa.io",
	  "username": "demo101",
	  "bio": "This is about me",
	  "location": null,
	  "website": null,
	  "profileImage": "myImage.com",
	  "coverImage": null,
	  "verfied": false,
	  "tweetCount" : 0,
	  "followsCount": 0,
	  "followerCount": 0,
	  "createdAt": "Mon, 12 Sep 2022 20:01:11 GMT",
	  "updatedAt": "Mon, 12 Sep 2022 20:01:11 GMT"
	 }
    ```

* Error response: User already exists with the specified username
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```

## Get all Tweets (Feed Page) from followed users only

Returns all tweets for the user's feed
#### Route Renders: Logged User feed page, gets all tweets where userId of tweet is in the follows of the logged user.

* Require Authentication: True
* Request
  * Method: GET
  * URL: '/api/tweets/feed'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Tweets":[
        { 
        "tweet": {
          "id": 1,
          "userId": 1
          "tweet": "my first tweet!",
          "image": null,
          "gif": null,
		  "commentCount": 0,
		  "retweetCount": 0,
		  "likeCount" : 0,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        },
        "user": {
	        "id": 1,
	        "firstName": "Demo"
	        "profile_image": "img.com",
	        "username": "demo101"
	        "verified": false
        }
       ]
    }
    ```
    
## Get all Tweets (Explore Page)

Returns all tweets for the explore page from all users.
#### Route Renders: Explore page, gets any and all tweets. 

* Require Authentication: True
* Request
  * Method: GET
  * URL: '/api/tweets/explore'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Tweets":[
        { 
        "tweet": {
          "id": 1,
          "userId": 1
          "tweet": "my first tweet!",
          "image": null,
          "gif": null,
		  "commentCount": 0,
		  "retweetCount": 0,
		  "likeCount" : 0,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        },
        "user": {
	        "id": 1,
	        "firstName": "Demo"
	        "profile_image": "img.com",
	        "username": "demo101"
	        "verified": false
        }
       ]
    }
    ```

## Get all Tweets by User Id

Returns all tweets from a user by user id
#### Route Renders: Renders the user profile page with all the tweets

* Require Authentication: True
* Request
  * Method: GET
  * URL: '/api/tweets/users/:userId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
     "Tweets": [
			{
				"tweet": {
					"id": 1,
					"userId": 1
					"tweet": "my first tweet!",
					"image": null,
					"gif": null,
					"commentCount": 0,
					"retweetCount": 0,
					"likeCount" : 0,
					"createdAt": "2021-11-19 20:39:36",
					"updatedAt": "2021-11-19 20:39:36"
					}
			},
			{
				"tweet": {
					"id": 1,
					"userId": 1
					"tweet": "my first tweet!",
					"image": null,
					"gif": null,
					"commentCount": 0,
					"retweetCount": 0,
					"likeCount" : 0,
					"createdAt": "2021-11-19 20:39:36",
					"updatedAt": "2021-11-19 20:39:36"
					}
			}
		]
		}
    ```
-   Error response: Could not find a user with that id
    -   Status Code: 404
    -   Headers:
        -   Content-Type: application/json
    -   Body:
        {
          "message": "User could not be found",
          "statusCode": 404
        }

  


## Get Tweet by Id and Get all Comments for Tweet

Returns post based on post ID and returns comments. Comments cannot be viewed on tweet until it is singled by one tweet. 
#### Route Renders: Renders one single tweet by the tweetId. Also renders the get all comments for tweets.

* Require Authentication: True
* Request
  * Method: GET
  * URL: '/api/tweets/:tweetId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
     {
        "tweet": {
          "id": 1,
          "userId": 1
          "tweet": "my first tweet!",
          "image": null,
          "gif": null,
		  "commentCount": 0,
		  "retweetCount": 0,
		  "likeCount" : 0,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        },
        "user": {
	        "id": 1,
	        "firstName": "Demo".
	        "profile_image": "img.com",
	        "username": "demo101",
	        "verified": false
        },
        "comments": [
		        {
		        "comment": {
			         "id": 2,
			         "userId": 2,
			         "comment": "cool tweet!",
			         "image": null,
			         "gif": "gif.com",
			         "updatedAt": "2021-11-19 20:39:36"
		        },
		        "user": {
			        "id": 1,
			        "firstName": "Demo",
			        "username": "demo101",
			        "profile_image": "img.com",
			        "verified": false
		        }  
		    }    
        ]
        } 
    }
    ```
-   Error response: Could not find a tweet with the specified id
    -   Status Code: 404
    -   Headers:
        -   Content-Type: application/json
    -   Body:
        {
          "message": "Tweet could not be found",
          "statusCode": 404
        }

   
## Create a Tweet

Creates a tweet
#### Route Renders: Static form on feed page and modal form upon clicking button on side nav

* Require Authentication: True
* Request
  * Method: POST
  * URL: '/api/tweets'
  * Headers:
    * Content-Type: application/json
  * Body: 
```json
   { 
       "tweet": "my first tweet!",
       "image": null,
       "gif": null,
    }
```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
   { 
     "tweet": {
       "id": 1,
       "userId": 1
       "tweet": "my first tweet!",
       "image": null,
       "gif": null,
       "createdAt": "2021-11-19 20:39:36",
       "updatedAt": "2021-11-19 20:39:36"
    }
    ```
 * Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "tweet": "tweet is required",
      }
    }
    ```

## Edit a Tweet

Edit a tweet
#### Route Renders: Modal form upon clicking button on side nav

* Require Authentication: True
* Require proper authorization: Tweet must belong to the current user
* Request
  * Method: PUT
  * URL: '/api/tweets/:tweetId'
  * Headers:
    * Content-Type: application/json
  * Body: 
```json
   { 
       "tweet": "my first tweet!!!!!",
       "image": null,
       "gif": null,
    }
```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
   { 
     "tweet": {
       "id": 1,
       "userId": 1
       "tweet": "my first tweet!",
       "image": null,
       "gif": null,
       "createdAt": "2021-11-19 20:39:36",
       "updatedAt": "2021-11-19 20:39:36"
    }
    ```
 * Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "tweet": "tweet is required",
      }
    }
    ```

* Error response: Couldn't find a Tweet with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Tweet could not be found",
      "statusCode": 404
    }
    ```
    


## Create a Comment for Tweet by Tweet Id
Creates a comment for a tweet.
#### Route Renders: A modal on the feed/explore page and a static form on the one tweet page by id. 

 * Require Authentication: True
 * Request
	 * Method: POST
	 * URL: /api/tweets/:tweetId/comment
	 * Headers: 
		 * Content-Type: application/json
	* Body: 
	
	```json
    {
      "comment": "super cool tweet!!", 
      "image": null,
      "gif": null,
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

  * Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
   *Body:
    ```json
    {
    "comment": {
      "id": "1",
      "userId": 1,
      "tweetId": 2,
      "comment": "super cool tweet!!", 
      "updatedAt": "2021-11-19 20:39:36"
      },
    "user": {
	        "id": 1,
	        "firstName": "Demo"
	        "profile_image": "img.com",
	        "username": "demo101"
	        "verified": false
        }
    }
    ```

-   Error response: Could not find a tweet with the specified id    
-   Status Code: 404        
    -   Headers:
        -   Content-Type: application/json
    -   Body:
    
    ```json
    {
    "message": "Tweet could not be found",
	 "statusCode": 404
    }
    ```

-   Error response: Unauthorized
-   Status Code: 403        
    -   Headers:
        -   Content-Type: application/json
    -   Body:
    ```json
    {
     "message": "Not authorized",
	 "statusCode": 403
    }
    ```
	
## Edit A Comment
Updates and returns an existing comment.
#### Route Renders: a modal form to edit comment

 * Require Authentication: True
 * Request
	 * Method: PUT
	 * URL: /api/tweets/:tweetId/comments/:comment_id
	 * Headers: 
		 * Content-Type: application/json
	* Body:  {
		 "body": "edit",
	}

  * Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
   * Body:
    ```json
    {
	    "comment": {
	      "id": "1",
	      "userId": 1,
	      "tweetId": 2,
	      "comment": "super cool tweet!!", 
	      "updatedAt": "2021-11-19 20:39:36"
	      },
	    "user": {
	        "id": 1,
	        "firstName": "Demo"
	        "profile_image": "img.com",
	        "username": "demo101"
	        "verified": false
        }
    }
    ```

-   Error response: Could not find a Tweet with the specified id    
-   Status Code: 404        
    -   Headers:
        -   Content-Type: application/json
    -   Body:
    
    ```json
    {
    "message": "Tweet could not be found",
	 "statusCode": 404
    }
    ```

-   Error response: Unauthorized
-   Status Code: 403        
    -   Headers:
        -   Content-Type: application/json
    -   Body:
    ```json
    {
     "message": "Not authorized",
	 "statusCode": 403
    }
    ```
	




## Delete a Comment
Delete a comment.
#### Route Renders: An option on the side of the comment that deletes the comment.

 * Require Authentication: True
 * Request
	 * Method: DELETE
	 * URL: /api/tweets/:tweetId/comments/:comment_id

  * Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
   * Body:
    ```json
	 { 
	    "comment": {
	      "id": "1",
	      "userId": 1,
	      "tweetId": 2,
	      "comment": "super cool tweet!!", 
	      "updatedAt": "2021-11-19 20:39:36"
	      },
	    "user": {
	        "id": 1,
	        "firstName": "Demo"
	        "profile_image": "img.com",
	        "username": "demo101"
	        "verified": false
	        }
    }
    ```

-   Error response: Could not find a Tweet with the specified id    
-   Status Code: 404        
    -   Headers:
        -   Content-Type: application/json
    -   Body:
    
    ```json
    {
    "message": "Tweet could not be found",
	 "statusCode": 404
    }
    ```

-   Error response: Unauthorized
-   Status Code: 403        
    -   Headers:
        -   Content-Type: application/json
    -   Body:
    ```json
    {
     "message": "Not authorized",
	 "statusCode": 403
    }
    ```

## Like a tweet based on the tweet id

Like (Create) a tweet based on tweet id

* Require Authentication: true
* Request
  * Method: POST
  * URL: '/api/tweets/:tweetId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
   { 
     "tweet": {
       "id": 1,
       "userId": 1
       "tweet": "my first tweet!",
       "image": null,
       "gif": null,
       "createdAt": "2021-11-19 20:39:36",
       "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error response: Can not like a tweet that is already liked
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Can not like a tweet that is already liked",
      "statusCode": 404
    }
    ```

## Delete a Like (unlike)

Delete an existing like on a tweet

* Require Authentication: true
* Require proper authorization: Like must belong to the current 'Like' on the tweet
* Request
  * Method: DELETE
  * URL: '/api/tweets/:tweetId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
   { 
     "tweet": {
       "id": 1,
       "userId": 1
       "tweet": "my first tweet!",
       "image": null,
       "gif": null,
       "createdAt": "2021-11-19 20:39:36",
       "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error response: Cannot unlike a tweet you do not already like
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Cannot unlike a tweet you do not already like",
      "statusCode": 404
    }
    ```


## Get user's followers accounts

Gets all the followers for the user

* Require Authentication: true
* Request
  * Method: GET
  * URL: '/api/users/:userId/followers
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Followers": [
        {  
          "user_id": 1,
          "follower_id": 1,
          "User": {
	        "id": 1,
	        "firstName": "skim",
	        "username": "skimby",
	        "bio": "my name is skimby!",
	        "profileImage": "profileImage.com"
           }
        }
      ]
    }
    ```

## Get all of the User's following accounts 

Gets all accounts the user is following

* Require Authentication: true
* Request
  * Method: GET
  * URL: '/api/follows/users/:userId/following'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Following": [
        {  
          "user_id": 1,
          "follower_id": 1,
          "User": {
	        "id": 1,
	        "firstName": "skim",
	        "username": "skimby",
	        "bio": "my name is skimby!",
	        "profileImage": "profileImage.com"
           }
        }
      ]
    }
    ```


## Follow a User (Create)

Follow (Create) a user by user id. 

* Require Authentication: true
* Request
  * Method: POST
  * URL: '/api/follows/users/:userId/post'
  * Body: none

    ```json
        {
          "userId": 1,
          "followerId": 1
        }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 2,
      "followerId": 1,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error response: Could not find a User with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User could not be found",
      "statusCode": 404
    }
    ```


## Unfollow a user (Delete)

Delete a follow

* Require Authentication: true
* Require proper authorization: User must already be following the other user
* Request
  * Method: DELETE
  * URL: '/api/follows/users/:userId/delete'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 2,
      "followerId": 1,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error response: Could not find a User with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User could not be found",
      "statusCode": 404
    }
    ```

