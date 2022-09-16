## All endpoints that require authentication

All endpoints that require a current user to be logged in.

- Request: endpoints that require authentication
- Error Response: Require authentication

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

## All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

- Request: endpoints that require proper authorization
- Error Response: Require proper authorization

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

## Get the Current User

Returns the information about the current user that is logged in.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/me
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
      "profileImage": "img url"
    }
    ```
## Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/session
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "token": ""
    }
    ```

- Error Response: Invalid credentials

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Email is required",
        "password": "Password is required"
      }
    }
    ```

## Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/users
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "username": "JohnSmith",
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "username": "JohnSmith",
      "email": "john.smith@gmail.com",
      "token": ""
    }
    ```

- Error response: User already exists with the specified email

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

- Error response: User already exists with the specified username

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```
## Create a Campsite

Creates and returns a new campsite.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/sites
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
       "name": "The site",
       "description": "A nice campsite."         
       "latitude": "38.5816",
       "longitude": "-121.4788",
       "previewImage" : "image URL"
    }
    ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
	  "id": 1,
	  "userId": 1,
      "name": "The site",
      "description": "A nice campsite."         
      "latitude": "38.5816",
      "longitude": "-121.4788",
      "previewImage" : "image URL"
	  "createdAt": "2021-11-19 20:39:36",
	  "updatedAt": "2021-11-19 20:39:36"
    }
    ```

- Error Response: Body validation error

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
	  "message": "Validation Error",
	  "statusCode": 400,
	  "errors": {
	    "latitude": "Latitude is not valid",
	    "longitude": "Longitude is not valid",
	    "name": "Name must be less than 50 characters",
	    "description": "Description is required",
  }
    }
    ```

## Get all Campsites

Returns all the campsites.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/sites
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Campsites": [
        {
          "id": 1,
          "userId": 1,
          "name": "The site",
          "description": "A nice campsite.",
          "latitude": "38.5816",
          "longitude": "-121.4788",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "previewImage" : "image url"
        }
      ]
    }
    ```
## Get all Campsites by the Current User

Returns all the sites created by the current user.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/my/sites
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Campsite": [
        {
          "id": 1,
          "userId": 1,
          "name": "A campsite",
          "description": "A nice campsite.",
          "latitude": "38.5816",
          "longitude": "-121.4788",
          "previewImage": "image url"
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```
## Get details of a Campsite by ID

Returns the details of a campsite specified by its id.

- Require Authentication: false
- Request

  - Method: GET
  - URL: api/sites/:siteId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "name": "Site name",
      "description": "Cool camp site.",
      "latitude": "38.5816",
      "longitude": "-121.4788",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
      "previewImage": "image url",
      "CampsiteImages": {
        "id": 1,
        "campsiteId" : 1,
        "userId" : 1,
        "image": ["image url"]
      },
      "Reviews": [
        {
          "id": 1,
          "userId": 1,
          "campsiteId": 1,
          "body": "A nice description.",
          "rating": 5,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```

- Error response: Couldn't find a Campsite with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Campsite couldn't be found",
      "statusCode": 404
    }
    ```

## Edit a Site

Updates and returns an existing site.

- Require Authentication: true
- Require proper authorization: The site must belong to the current user
- Request

  - Method: PUT
  - URL: api/sites/:siteId
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "name": "Site name",
      "description": "A nice campgroud.",
      "previewImage": "image url"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "name": "Nice new name",
      "description": "Nice new description.",
      "previewImage": "image url"
      "latitude": "38.5816",
      "longitude": "-121.4788",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-20 20:00:00",
    }
    ```

- Error Response: Body validation error

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "name": "name title is required",
        "description": "description"
      }
    }
    ```

- Error response: Couldn't find a Site with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Site couldn't be found",
      "statusCode": 404
    }
    ```

## Delete a Site

Deletes an existing campsite.

- Require Authentication: true
- Require proper authorization: Campsite must belong to the current user
- Request

  - Method: DELETE
  - URL: /sites/:siteId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

- Error response: Couldn't find a Site with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Site couldn't be found",
      "statusCode": 404
    }
    ```

## Add an image to a campsite by ID.

Returns all the albums created by the specified artist.

- Require Authentication: true
- Require proper authorization: The site must belong to the current user
- Request

  - Method: POST
  - URL: /api/spots/:spotId/images
  - Body:
	```json 
	{ "imageUrl" : "imageUrl" }

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
          "id": 1,
          "userId": 1,
          "imageUrl": "image url"
    }
    ```
## Delete a Review

Deletes an existing review.

- Require Authentication: true
- Require proper authorization: Review must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/sites/:sitesId/reviews/:reviewId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

- Error response: Couldn't find a Review with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Review couldn't be found",
      "statusCode": 404
    }
    ```
## Create a Review

Creates and returns new reviews for a campsite by ID.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/spots/:spotId/reviews
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "body": "I love this place",
      "rating": 5
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "spotId" : 1,
      "body": "I love this place",
      "rating": 5,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
    }
    ```

- Error Response: Body validation error

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "body": "Review body is required",
        "rating": "A rating must be from 1 to 5"
      }
    }
    ```
    - Error response: Couldn't find a campsite with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Campsite couldn't be found",
      "statusCode": 404
    }
    ```
- Error response: Review for this campsite already exists from this user.

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Review for this campsite already exists from this user.",
      "statusCode": 403
    }
    ```
## Get all Reviews created by the Current User

Returns all the reviews created by the current user.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /my/reviews
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Reviews": [
        {
          "id": 1,
          "userId": 1,
          "body": "Description of place .",
          "rating" : 5,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```
## Edit a Review

Updates and returns an existing review.

- Require Authentication: true
- Require proper authorization: Review must belong to the current user
- Request

  - Method: PUT
  - URL: /api/spots/:spotId/reviews/:reviewId
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "review": "Edit my review.",
      "rating": 5
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
       "id": 1,
       "userId": 1,
       "body": "Edit of my review.",
       "rating" : 5,
       "createdAt": "2021-11-19 20:39:36",
       "updatedAt": "2021-11-19 20:39:36",
    }
    ```

- Error Response: Body validation error

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
        "body": "Body is required"
        "rating": "A rating must be from 1 to 5"
      }
    }
    ```

- Error response: Couldn't find a review with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Playlist couldn't be found",
      "statusCode": 404
    }
    ```
## Get all Favorite Campsites of the current user

Returns all the favorite campsites by the current user.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /favorites
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Favorites": [
        {
          "id": 1,
          "userId": 1,
          "campsiteId": 1,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "previewImage": "image url"
        }
      ]
    }
    ```
## Delete from Favorite

Deletes an existing campsite from favorite list

- Require Authentication: true
- Require proper authorization: Favorites must belong to the current user
- Request

  - Method: DELETE
  - URL: /favorites/:favoriteId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

- Error response: Couldn't find a favorite site with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Campsite couldn't be found",
      "statusCode": 404
    }
    ```
## Add Campsite to Favorite list

Add a campsite to the favorite list based on Campsite ID

- Require Authentication: true
- Require proper authorization: Favorite list must belong to the current user
- Request

  - Method: POST
  - URL: /favorites
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "campsiteId": 1
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "campsiteId": 1,
    }
    ```

- Error response: Couldn't find a Campsite with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Campsite couldn't be found",
      "statusCode": 404
    }
    ```