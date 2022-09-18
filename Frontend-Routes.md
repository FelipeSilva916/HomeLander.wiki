## Home/Session
* GET `/` - loads the homepage/login
* POST `/session` - logs in user
* DELETE `/session` - logs out current user 
* POST `/signup` - create an user

## Users
* GET `/users/:userId` - load information about a specific user
* PUT `/users/:userId` - update user profile information
* GET `/users/me` - load information about the current user logged in

## My
* GET `/my/sites` - load all campsites created by the current user

## Campsites
* GET `/sites` - load all sites
* GET `/sites/:siteId` - load a specific site
* POST `/sites` - upload a campsite to the database
* PUT `/sites/:siteId` - update campsite information
* DELETE `/sites/:siteId` - delete campsite from database

## Reviews
* GET `/sites/:siteId/reviews` - load all reviews for a specific campsite
* POST `/sites/:siteId/reviews` - post a review for a specific campsite
* PUT `/sites/:siteId/reviews` - update/edit a review on a specific campsite
* DELETE `/sites/:siteId/reviews` - delete campsite from the database

## Favorites
* GET `/favorites` - load all favorites of the current user
* POST `/favorites` - add campsite to favorites list
* DELETE `/favorites/:siteId` - remove campsite from favorite list