# API-Routes

**Listings**
> *  As either logged out or logged in user, I want to be able to view all listings by clicking on the "Listings" button associated with the nav-bar.
>> * GET /Listings

**Listings**
> *  As a logged in user, I want to be able to edit and delete a listing by clicking on the ‘Edit’ or ‘Delete’ button associated with the listings without causing a refresh/redirect.
>> * GET /user/:id/listing/:id
>> * POST /user/:id/listing/:id
>> * PUT /user/:id/listing/:id
>> * DELETE /user/:id/listing/:id

**Bookings**
> *  As a logged in user, I want to be able to edit and delete a booking by clicking on the ‘Edit’ or ‘Delete’ button associated with the bookings without causing a refresh/redirect.
>> * GET /user/:id/booking/:id
>> * POST /user/:id/booking/:id
>> * PUT /user/:id/booking/:id
>> * DELETE /user/:id/booking/:id



