# API-Routes

**Listings**
> *  As either logged out or logged in user, I want to be able to view all listings by clicking on the "Listings" button associated with the nav-bar.
>> * GET /Listings

**Listings**
> *  As a logged in user, I want to be able to edit and delete a listing by clicking on the ‘Edit’ or ‘Delete’ button associated with the listings without causing a refresh/redirect.
>> * GET /user/:id/listing
>>>> Read all listings
>> * GET /user/:id/listing/:id 
>>>> Read one listing
>> * POST /listing
>> * PUT /listing/:id
>> * DELETE /listing/:id

**Bookings**
> *  As a logged in user, I want to be able to edit and delete a booking by clicking on the ‘Edit’ or ‘Delete’ button associated with the bookings without causing a refresh/redirect.
>> * GET /user/:id/booking
>>>> Read all bookings
>> * GET /user/:id/booking/:id 
>>>> Read one booking
>> * POST /booking
>> * PUT /booking/:id
>> * DELETE /booking/:id



