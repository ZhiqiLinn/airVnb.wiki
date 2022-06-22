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

## Listings Page '/Listings'

> * GET /Listings
> > > > This page displays all the Listings.
> * POST /Listings/Posting
> > > > This page displays a listing posting form and allows user to post a listing.
> * GET /Listings/:id
> > > > This page displays listing detail page.
> * POST /Listings/:id/booking
> > > > This page displays a listing posting form and allows user to reserve a booking.

## User Listings Page '/User/:id/Listings'
> * GET /User/:id/Listings
> > > > This page displays all the Listings that were posted by the logged in user.
> * GET /User/:id/Listings/:id
> > > > This page displays detail of a listing that was posted by the logged in user.
> * PUT /User/:id/Listings/:id
> > > > This page allows user to edit a listing that was posted by the logged in user
> * DELETE /User/:id/Listings/:id
> > > > This page allows user to delete a listing that was posted by the logged in user

## User Bookings Page '/User/:id/Bookings'
> * GET /User/:id/Bookings
> > > > This page displays all the bookings that were reserved by the logged in user.
> * GET /User/:id/Bookings/:id
> > > > This page displays detail of a booking that was reserved by the logged in user.
> * PUT /User/:id/Bookings/:id
> > > > This page allows user to edit a booking that was reserved by the logged in user
> * DELETE /User/:id/Bookings/:id
> > > > This page allows user to delete a booking that was reserved by the logged in user