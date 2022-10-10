# Twitter Clone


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

## Get Logged User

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
	"id": 1,
	"firstName": "Demo",
	"lastName": "Lition",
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


## Get User by User Id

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
	"id": 1,
	"firstName": "Demo",
	"lastName": "Lition",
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
      "message": "The provided credentials were invalid. Please retry with the correct username and password.",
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
      "message": "Unique username required.",
      "statusCode": 403,
      "errors": {
        "username": "A user with that username already exists."
      }
    }
    ```
* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

 ```json
{
	"message": "Unique email required.",
    "statusCode": 403,
    "errors": {
      "username": "A user with that email already exists."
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
      "firstName": "Please provide a valid first name.",
      "lastName": "Please provide a valid last name.",
      "email": "Please provide a valid email.",
      "username": "Username cannot be an email.",
      "username": "Please provide a username with at least 4 character.",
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
	        "profileImage": "img.com",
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
      "Tweets":
      [
        { 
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
	        "User": {
		        "id": 1,
		        "firstName": "Demo"
		        "profileImage": "img.com",
		        "username": "demo101"
		        "verified": false
			 }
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
		{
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
	"Tweet": {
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
		"User": {
			"id": 1,
			"firstName": "Demo",
			"profileImage": "img.com",
			"username": "demo101",
			"verified": false
			},
		},
	"Comments": [
		{
			"id": 2,
			"userId": 2,
			"tweetId": 3
			"comment": "cool tweet!",
			"image": null,
			"gif": "gif.com",
			"createdAt": "2021-11-19 20:39:36"	,
			"updatedAt": "2021-11-19 20:39:36"	
			"user": {
				"id": 1,
				"firstName": "Demo",
				"username": "demo101",
				"profileImage": "img.com",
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
  * URL: '/api/tweets/create'
  * Headers:
    * Content-Type: application/json
  * Body: 
   
```json
{ 
	"tweet": "my first tweet!",
	"image": null,
	"gif": null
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
	"usTrId": 1,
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
        "tweet": "Please provide a tweet.",
      }
    }
```

## Edit a Tweet

Edit a tweet caption only.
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
	"tweet": "my first tweet!!!!!"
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
        "tweet": "Please provide a tweet.",
      }
    }
```

* Error response: Could not find a tweet with the specified id.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

```json
    {
      "message": "Could not find a tweet with the specified id.",
      "statusCode": 404
    }
```
* Error response: Cannot edit a tweet that is not yours.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

```json
    {
      "message": "Cannot edit a tweet that is not yours.",
      "statusCode": 404
    }
```


## Delete a Tweet
Delete a tweet.
#### Route Renders: Deletes tweet

 * Require Authentication: True
 * Request
	 * Method: DELETE
	 * URL: /api/tweets/:tweetId/delete

  * Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
   * Body:
   
```json
{ 
	"id": "1",
	"userId": 1,
	"tweetId": 2,
	"comment": "super cool tweet!!", 
	"updatedAt": "2021-11-19 20:39:36"
}
```

-   Error response: Could not find a Tweet with the specified id    
-   Status Code: 404        
    -   Headers:
        -   Content-Type: application/json
    -   Body:
    
```json
{
	"message": "Could not find a Tweet with the specified id.",
	"statusCode": 404
}
```


## Get all Tweets liked by a user by user id

Gets all the tweets that user has liked

* Require Authentication: true
* Request
  * Method: GET
  * URL: '/api/tweets/users/:userId/likes
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
[
	{
		"id": 2,
		"userId": 1,
		"tweet": "loving these bird gifs! hahaha",
		"image": null,
		"gif": "[https://media.giphy.com/media/3o7WIKJzFh68P9iJI4/giphy.gif](https://media.giphy.com/media/3o7WIKJzFh68P9iJI4/giphy.gif)",
		"createdAt": ["Sun","Oct","09","2022"],
		"updatedAt": ["Sun","Oct","09","2022"],
		"User": 
			{
			"id": 1,
			"firstName": "Demo",
			"lastName": "Bird",
			"username": "demo",
			"bio": "I am the demo user and the official Twitter logo!",
			"location": "Everywhere",
			"website": "[https://twitter.com](https://twitter.com/)",
			"profileImage": null,
			"coverImage": null,
			"verified": true,
			"createdAt": "2022-10-09T18:43:05.000Z",
			"updatedAt": "2022-10-09T18:43:05.000Z"},
			"createdAt1": "2022-10-09T18:43:05.000Z",
			"commentCount": 0,
			"retweetCount": 1,
			"likeCount": 3,
			"likes": 
				[
					{	
					"id": 1,
					"userId": 1,
					"tweetId": 2,
					"createdAt": "2022-10-09T18:43:05.000Z",
					"updatedAt": "2022-10-09T18:43:05.000Z"},
					{
					"id": 5,
					"userId": 3,
					"tweetId": 2,
					"createdAt": "2022-10-09T18:43:05.000Z",
					"updatedAt": "2022-10-09T18:43:05.000Z"
					}
				],
			"retweets": [
				{
					"id": 2,
					"userId": 3,
					"tweetId": 2,
					"createdAt": "2022-10-09T18:43:05.000Z",
					"updatedAt": "2022-10-09T18:43:05.000Z"
				}	
			]
		}
]
```
* Error response: Could not find a User with the specified id.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

```json
{
	"message": "Could not find a User with the specified id.",
	"statusCode": 404
}
```
## Get a Search request from GIPHY

Returns all gifs that meet the search condition.
#### Route Renders: Search for gif for tweets or comments.

* Require Authentication: True
* Request
  * Method: GET
  * URL: '/api/tweets/search/:query'
  * Body: none

## Get all Trending GIFS as a landing page

Returns all trending GIFS on GIPHY as the landing page of GIFs before a search request
#### Route Renders: Trending gifs for tweets or comments.

* Require Authentication: True
* Request
  * Method: GET
  * URL: '/api/tweets/trending'
  * Body: none


## Create a Comment for Tweet by Tweet Id
Creates a comment for a tweet.
#### Route Renders: A modal on the feed/explore page and a static form on the one tweet page by id. 

 * Require Authentication: True
 * Request
	 * Method: POST
	 * URL: /api/comments/tweets/:tweetId
	 * Headers: 
		 * Content-Type: application/json
	* Body: 
	
```json
    {
      "comment": "super cool tweet!!", 
      "image": null,
      "gif": null
    }
```

  * Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
   *Body:
```json
{
	"id": "1",
	"userId": 1,
	"tweetId": 2,
	"comment": "super cool tweet!!", 
	"createdAt": "2021-11-19 20:39:36"
	"updatedAt": "2021-11-19 20:39:36"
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

	
## Edit A Comment
Updates and returns an existing comment caption.
#### Route Renders: a modal form to edit comment

 * Require Authentication: True
 * Request
	 * Method: PUT
	 * URL: /api/comments/:commentId/tweets/:tweetId
	 * Headers: 
		 * Content-Type: application/json
	* Body:  
```json
{ 
	"tweet": "my first comment!!!!!"
}
```

  * Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
   * Body:
```json
{
	"id": "1",
	"userId": 1,
	"tweetId": 2,
	"comment": "super cool tweet!!", 
	"createdAt": "2021-11-19 20:39:36",
	"updatedAt": "2021-11-19 20:39:36"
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


## Delete a Comment
Delete a comment.
#### Route Renders: An option on the side of the comment that deletes the comment.

 * Require Authentication: True
 * Request
	 * Method: DELETE
	 * URL: /api/comments/:commentId/tweets/:tweetId

  * Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
   * Body:
   
```json
{ 
	"id": "1",
	"userId": 1,
	"tweetId": 2,
	"comment": "super cool tweet!!", 
	"updatedAt": "2021-11-19 20:39:36"
}
```

-   Error response: Could not find a Tweet with the specified id    
-   Status Code: 404        
    -   Headers:
        -   Content-Type: application/json
    -   Body:
    
```json
{
	"message": "Could not find a Tweet with the specified id.",
	"statusCode": 404
}
```
## Get all Likes for user

Gets all liked tweets by user id

* Require Authentication: true
* Request
  * Method: GET
  * URL: '/api/likes/tweets/:tweetId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
	{
		"id": 4,
		"userId": 3,
		"tweetId": 1,
		"createdAt": "2022-10-09T18:43:05.000Z",
		"updatedAt": "2022-10-09T18:43:05.000Z"
	}
```
## Create a Like for tweet based on the tweet id

Like (Create) a tweet based on tweet id

* Require Authentication: true
* Request
  * Method: POST
  * URL: '/api/likes/tweets/:tweetId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
	{
		"id": 4,
		"userId": 3,
		"tweetId": 1,
		"createdAt": "2022-10-09T18:43:05.000Z",
		"updatedAt": "2022-10-09T18:43:05.000Z"
	}
```

* Error response: Cannot like a tweet twice.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

```json
{
	"message": "Cannot like a tweet twice.",
	"statusCode": 404
}
```
* Error response: Could not find a Tweet with the specified id.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

```json
{
	"message": "Could not find a Tweet with the specified id.",
	"statusCode": 404
}
```

## Delete a Like (unlike)

Delete an existing like on a tweet

* Require Authentication: true
* Require proper authorization: Like must belong to the current 'Like' on the tweet
* Request
  * Method: DELETE
  * URL: '/api/likes/:likeId/tweets/:tweetId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
```json
	{
		"id": 4,
		"userId": 3,
		"tweetId": 1,
		"createdAt": "2022-10-09T18:43:05.000Z",
		"updatedAt": "2022-10-09T18:43:05.000Z"
	}
```

* Error response: Cannot unlike a tweet you do not already like.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

```json
{
	"message":"Cannot unlike a tweet you do not already like.",
	"statusCode": 404
}
```
* Error response: Could not find a Tweet with the specified id.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

```json
{
	"message": "Could not find a Tweet with the specified id.",
	"statusCode": 404
}
```


## Get all Tweets by Tweet Id

Gets all the likes for a tweet

* Require Authentication: true
* Request
  * Method: GET
  * URL: '/api/likes/tweets/:tweetId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
[
	{
		"id": 4,
		"userId" : 3,
		"tweetId": 1,
		"createdAt": "Mon, 12 Sep 2022 20:01:11 GMT",
   "updatedAt": "Mon, 12 Sep 2022 20:01:11 GMT"
	}
]
```
* Error response: Could not find a User with the specified id.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

```json
{
	"message": "Could not find a User with the specified id.",
	"statusCode": 404
}
```


## Get all the followers for the user

Gets all the followers for the user

* Require Authentication: true
* Request
  * Method: GET
  * URL: '/api/follows/users/:userId/followers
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
		"id": 1,
		"userId": 1,
		"followerId": 1,
		"createdAt": "2021-11-19 20:39:36",
		"updatedAt": "2021-11-19 20:39:36",
		"User": {
			"id": 1,
			"firstName": "skim",
			"username": "skimby",
			"bio": "my name is skimby!",
			"profileImage": "profileImage.com",
			"verified": false
		}
	}
]
}
```
* Error response: Could not find a User with the specified id.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

```json
{
	"message": "Could not find a User with the specified id.",
	"statusCode": 404
}
```
## Get all Follows for user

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
		"id": 1,
		"userId": 1,
		"followerId": 1,
		"createdAt": "2021-11-19 20:39:36",
		"updatedAt": "2021-11-19 20:39:36",
		"User": {
			"id": 1,
			"firstName": "skim",
			"username": "skimby",
			"bio": "my name is skimby!",
			"profileImage": "profileImage.com",
			"verified": false
			}
		}
	]
}
```

* Error response: Could not find a User with the specified id.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

```json
{
	"message": "Could not find a User with the specified id.",
	"statusCode": 404
}
```


## Get all of the Logged User's following accounts 

Gets all accounts the currently logged user is following

* Require Authentication: true
* Request
  * Method: GET
  * URL: '/api/follows/users/me'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
{
	"LoggedUserFollowing": [
		{  
			"userId": 1,
			"followerId": 1,
			"User": {
				"id": 1,
				"firstName": "skim",
				"username": "skimby",
				"bio": "my name is skimby!",
				"profileImage": "profileImage.com",
				"verified": false
			}
		}
	]
}
```
* Error response: Could not find the logged User.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

```json
{
	"message": "Could not find the logged User.",
	"statusCode": 404
}
```



## Get all accounts that the Logged User does not follow

Gets all non-followed users

* Require Authentication: true
* Request
  * Method: GET
  * URL: '/api/follows/users/:userId/nonFollowers'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
  
{
"nonFollowers": 
	[
		{
			"id": 4,
			"firstName": "Flamingo",
			"lastName": "Pink",
			"username": "flamingflamingo",
			"bio": "Pink is my favorite color but you already knew that.",
			"location": "Galapolos Islands",
			"website": "[https://facts.net/flamingo-facts/](https://facts.net/flamingo-facts/)",
			"profileImage": "[https://images.unsplash.com/photo-1629394661462-13ea8fe156ef?ixlib=rb-1.2.1&ixid=MnwxMjA3fDB8MHxleHBsb3JlLWZlZWR8M3x8fGVufDB8fHx8&w=1000&q=80](https://images.unsplash.com/photo-1629394661462-13ea8fe156ef?ixlib=rb-1.2.1&ixid=MnwxMjA3fDB8MHxleHBsb3JlLWZlZWR8M3x8fGVufDB8fHx8&w=1000&q=80)",
			"coverImage": "[https://www.travelandleisure.com/thmb/nT4rCPeW_GCtozBoLuYpSFh0sn0=/775x581/smart/filters:no_upscale()/flamingo-beach-aruba-FLAM0517-b2f4c8163f154fbab2aea7b2d3139ae1.jpg](https://www.travelandleisure.com/thmb/nT4rCPeW_GCtozBoLuYpSFh0sn0=/775x581/smart/filters:no_upscale()/flamingo-beach-aruba-FLAM0517-b2f4c8163f154fbab2aea7b2d3139ae1.jpg)",
			"verified": false,
			"createdAt": "2022-10-09T18:43:05.000Z",
			"updatedAt": "2022-10-09T18:43:05.000Z"
			}
		]
```
* Error response: Could not find the logged User.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

```json
{
	"message": "Could not find the logged User.",
	"statusCode": 404
}
```
## Follow a User (Create)

Follow (Create) a user by user id. 

* Require Authentication: true
* Request
  * Method: POST
  * URL: '/api/follows/users/:userId/follow'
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
* Error response: Cannot follow a user twice.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

```json
{
	"message": "Cannot follow a user twice.",
	"statusCode": 404
}
```

* Error response: Could not find a User with the specified id.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

```json
{
	"message": "Could not find a User with the specified id.",
	"statusCode": 404
}
```


## Unfollow a user (Delete)

Delete a follow

* Require Authentication: true
* Require proper authorization: User must already be following the other user
* Request
  * Method: DELETE
  * URL: '/api/follows/users/:userId/follows/:followId'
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


## Create a Retweet for tweet based on the tweet id

Retweet (Create) a tweet based on tweet id

* Require Authentication: true
* Request
  * Method: POST
  * URL: '/api/retweets/tweets/:tweetId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
{ 
	"id": 1,
	"userId": 1
	"tweet": "my first tweet!",
	"image": null,
	"gif": null,
	"createdAt": "2021-11-19 20:39:36",
	"updatedAt": "2021-11-19 20:39:36"
}
```

* Error response: Cannot retweet a tweet twice.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

```json
{
	"message": "Cannot retweet a tweet twice.",
	"statusCode": 404
}
```
* Error response: Could not find a Tweet with the specified id.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

```json
{
	"message": "Could not find a Tweet with the specified id.",
	"statusCode": 404
}
```

## Delete a Retweet

Delete an existing retweet on a tweet

* Require Authentication: true
* Require proper authorization: Retweet must belong to the current 'Retweet' on the tweet
* Request
  * Method: DELETE
  * URL: '/api/retweets/tweets/:tweetId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
```json
{ 
	"id": 1,
	"userId": 1
	"tweet": "my first tweet!",
	"image": null,
	"gif": null,
	"createdAt": "2021-11-19 20:39:36",
	"updatedAt": "2021-11-19 20:39:36"
}
```

* Error response: Cannot undo a retweet you did not already retweet.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

```json
{
	"message":"Cannot undo a retweet you did not already retweet.",
	"statusCode": 404
}
```
* Error response: Could not find a Tweet with the specified id.
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

```json
{
	"message": "Could not find a Tweet with the specified id.",
	"statusCode": 404
}
```

## Get all Retweets for user

Gets all retweeted tweets by user id

* Require Authentication: true
* Request
  * Method: GET
  * URL: '/api/retweets/tweets/:tweetId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

```json
{ 
	"id": 1,
	"userId": 1
	"tweet": "my first tweet!",
	"image": null,
	"gif": null,
	"createdAt": "2021-11-19 20:39:36",
	"updatedAt": "2021-11-19 20:39:36"
}
```