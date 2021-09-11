### MVP

## "/"
* Main home screen. Nice layout and lots of options for where a user could go.

## "/profiles/:id"
* Users profile page, or the profile page of a host (that a user is not logged in as, but viewing)

## "/profiles/new"
* Form for creating a new user account

## "/login"
* Form for logging in as an existing user

## "/spots"
* complete list of all available spots for booking.

## "/spots/new"
* logged in users can host their own bookings.

## "/spots/:spotId"
* Viewing the details of one spot

## "/spots/:spotId/new-review"
* if a user is logged in, has stayed at this spot prior, and has not already left a review they are enabled here to create a review for the spot. (This path may be changed to the /bookings/:id/reviews/new if it ends up making more sense to leae reviews from a users profile rather than the booking page. AirBnb typically asks for reviews post-stay which isn't really possible here)

## "/spots/:spotId/new-booking"
* logged in users can create a new booking for a spot from the spots page. 
***

### Bonus

## "/spots/category-name" (BONUS)
* sorting feature would enable a narrowing of spots being listed to specified categorical descriptors

## "/profile/:id/messages"
* logged in users could view all of their messages they have.

## "/profile/:id/new-message"
* users should be able to compose a new message to another user from the recipients profile page.