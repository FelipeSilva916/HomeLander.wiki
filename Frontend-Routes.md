## Home/Session
* GET `/` - loads the homepage/login
* POST `/session` - logs in user
* DELETE `/session` - logs out current user 
* POST `/signup` - create an user

## Users
* GET `/users/:userId` - load information about a specific user
* PUT `/users/:userId` - update user profile information

## Campsites
* GET `/sites` - load all sites
* GET `/sites/:siteId` - load a specific site
* POST `/sites` - upload a campsite to the database
* PUT `/sites/:siteId` - update campsite information
* DELETE `/sites/:siteId` - delete campsite from database

## Reviews
* GET `/api/sites/:siteId/reviews` - load all reviews for a specific campsite
*  POST `/api/sites/:siteId/reviews` - post a review for a specific campsite
* PUT `/api/sites/:siteId/reviews` - update/edit a review on a specific campsite
* DELETE `/api/sites/:siteId/reviews` - delete campsite from the database
