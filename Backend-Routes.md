# HTML 
* GET `GET /` `StaticPagesController#root`

# API EndPoints

## users
* `GET /api/user/id` - returns user information
* `POST /api/users` - lets user sign up
* `PATCH /api/users/:id/edit` - lets user edit information
* `DELETE /api/users/:id` - delete account

## events
* `GET /api/events` - returns list of all events
* `GET /api/events/:id` - shows specific event
* `POST /api/events` - create events
* `PATCH /api/events/:id` - edit specific event
* `DELETE /api/events/:id` - delete specific event

##Likes/Bookmark
* `GET /api/users/:user_id/bookmark` - show all bookmarked events 
* `DELETE /api/users/:user_id/bookmark` - unbookmark an event

## tickets
* `GET /api/users/:user_id/tickets` - all tickets user has 
* `GET /api/users/:user_id/tickets/:id` - one specific ticket order user has
* `DELETE /api/users/:user_id/tickets/:id` - delete ticket order

## categories
* `GET /api/categories` - list of categories
* `GET /api/categories/:id` - show category

## session
* `POST /api/session` - login
* `DELETE /api/session` - logout