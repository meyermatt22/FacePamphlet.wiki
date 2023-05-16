![image](https://github.com/meyermatt22/Capstone-AA/assets/115898812/71042320-0b58-4a19-9e2b-5ecaec72a855)


# Backend Routes

## Users

GET /api/users/
  returns the information for all users
GET /api/users/:id
  return information for one user

## Sessions 

GET /api/auth/
  Returns the information for the logged in user
POST /api/auth/signup
  Signs a new user up
POST /api/auth/login
  Logs in a user
DELETE /api/auth/
  Logs out a user

## Posts
GET /api/posts/
  Returns the information for all posts
POST /api/posts/
  Creates a new post
GET /api/posts/:id
  Returns the information for one post
PUT /api/posts/:id/edit
  edits the information for on post
DELETE /api/posts/:id/delete
  Deletes a post

## Events
GET /api/events/
  Returns the information for all events
POST /api/events/
  Creates a new event
GET /api/events/:id
  Returns the information for one event
PUT /api/events/:id/edit
  Edits the information for one event
DELETE /api/events/:id/delete
  Deletes a event
POST /api/events/:id/reviews/
  Creates a new review for a specific event

