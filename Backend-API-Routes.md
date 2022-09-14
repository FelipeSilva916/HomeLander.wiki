# HomeLander

## Home/Session
* GET `/api` - loads the homepage/login
* POST `/api/session` - logs in user
* DELETE `/api/session` - logs out current user 
* POST `/api/signup` - create an user

## Users
* GET `/api/users/:userId` - load information about a specific user
* PUT `/api/users/:userId` - update user profile information

## Campsites
* GET `/api/sites` - load all sites
* GET `/api/sites/:siteId` - load a specific site
* POST `/api/sites` - upload a campsite to the database
* PUT `/api/sites/:siteId` - update campsite information
* DELETE `/api/sites/:siteId` - delete campsite from database

## Reviews
* GET `/api/sites/:siteId/reviews` - load all reviews for a specific campsite
*  POST `/api/sites/:siteId/reviews` - post a review for a specific campsite
* PUT `/api/sites/:siteId/reviews` - update/edit a review on a specific campsite
* DELETE `/api/sites/:siteId/reviews` - delete campsite from the database
