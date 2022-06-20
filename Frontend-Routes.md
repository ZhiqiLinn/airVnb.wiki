Front-End Routes

## Home Page '/'
> This page displays the home page.
> * GET /login
> * GET /signup
> * GET /listings
> * GET /bookings

## **navbar**
> This is the nav bar on top of each page
> * POST /logout
> * GET /search

## Log-in Page'/login'
> This page displays a log-in form.
> * POST /login


## Sign-up Page '/signup'
> This page displays a sign-up form.
> * POST /signup

## Listings Page '/Listings'
> This page displays all the Listings.
> * GET /Listings
> * POST /Listings
> * GET /Listings/:id
> * POST /Bookings/:id (reserve a booking in the listing detail page)


## User Listings Page '/User/:id/Listings'
> This page displays all the Listings that were posted by a logged in user.
> * GET /User/:id/Listings
> * GET /User/:id/Listings/:id
> * PUT /User/:id/Listings/:id
> * DELETE /User/:id/Listings/:id

## User Bookings Page '/User/:id/Bookings'
> This page displays all the Bookings that were posted by a logged in user.
> * GET /User/:id/Bookings
> * GET /User/:id/Bookings/:id
> * PUT /User/:id/Bookings/:id
> * DELETE /User/:id/Bookings/:id