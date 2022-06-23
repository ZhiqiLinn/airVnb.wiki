Front-End Routes

## Home Page '/'
> This page displays the home page.
> * GET /login
> > > > This page allows user to redirect to log in page.
> * GET /signup
> > > > This page allows user to redirect to sign up page.
> * GET /listings
> > > > This page allows user to redirect to listings page.

## Log-in Page'/login'
> * POST /login
> > > > This page displays a log in form and allows user to log in.


## Sign-up Page '/signup'
> * POST /signup
> > > > This page displays a sign up form and allows user to sign up.

## Listings Page '/posting'
> * POST /posting
> > > > This page displays a listing posting form and allows user to post a listing.

## Listings Page '/listing'
> * GET /listing
> > > > This page displays all the Listings.
> * GET /listing/:id
> > > > This page displays listing detail page that allows either logged in or logged user to view.
> * POST /listing/:id/booking
> > > > This page displays a listing posting form and allows user to reserve a booking.

## User Listings Page '/user/:id/Listings'
> * GET /user/:id/listing
> > > > This page displays all the Listings that were posted by the logged in user.
> * GET /user/:id/listing/:id
> > > > This page displays detail of a listing that was posted by the logged in user.
> * PUT /listing/:id
> > > > This page allows user to edit a listing that was posted by the logged in user
> * DELETE /listing/:id
> > > > This page allows user to delete a listing that was posted by the logged in user

## User Bookings Page '/user/:id/Booking'
> * GET /user/:id/booking
> > > > This page displays all the bookings that were reserved by the logged in user.
> * GET /user/:id/booking/:id
> > > > This page displays detail of a booking that was reserved by the logged in user.
> * PUT /booking/:id
> > > > This page allows user to edit a booking that was reserved by the logged in user
> * DELETE /booking/:id
> > > > This page allows user to delete a booking that was reserved by the logged in user