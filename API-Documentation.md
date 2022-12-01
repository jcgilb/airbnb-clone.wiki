[API Docs here]

# Unofficial documentation: 

## Users

### GET /api/users/
Returns the information for all members of the community

### GET /api/users/:id
Returns the information for one user

## Sessions

### GET /api/auth/
Returns the information for the logged in user

### POST /api/auth/signup
Signs a new user up

### POST /api/auth/login
Logs in a user

### DELETE /api/auth/
Logs out a user

##  Experiences

### GET /api/experiences/
Returns the all the listed experiences

### POST /api/experiences/
Creates a new experience

### GET /api/experiences/:id
Returns the information for one experience

### DELETE /api/experiences/:id
Deletes an experience

### POST /api/experiences/:id/reviews/
Creates a new review for a specific experience

### POST /api/experiences/:id/likes
Creates a new like for a specific experience

### POST /api/experiences/:id/bookings/
Creates a new booking for a specific experience

## Bookings

### GET /api/bookings/
Returns the information for all bookings

### GET /api/bookings/:id
Returns the information for one booking

### PUT /api/bookings/:id
Edits the information for one booking

### DELETE /api/bookings/:id
Deletes a booking

## Reviews

### GET /api/reviews/
Returns the information for all reviews

### PUT /api/reviews/:id
Edits a review

### DELETE /api/reviews/:id
Deletes a review

## Badges/EXP

### GET /api/users/:id/exp
Gets total EXP for a user, based on number, assign "badges" as a way of creating credibility for users.

### PUT /api/users/:id/exp
Start at 0 EXP for every user, then update the number every time a user hosts/books an Experience, or decrement the number if a user cancels a booking.

