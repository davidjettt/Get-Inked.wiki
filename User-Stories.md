## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
      * So that I can easily log out to keep my information secure.

# Studios

### View Studios

* As user, I want to be able to view all the studios.
  * When I'm on the `/studios` page:
    * I can see all the studios
  * When I'm on the `/studios/:studioId` page:
    I can see details of a specific studio

### Create a Studio
* As a logged in user, I want to be able to create a new studio.
  * When I'm on the `/studios/new` page:
    * I can fill out a form to create a new studio which will appear when I go to `/studios`.

### Updating a Studio
* As a logged in user, I want to be able to update details of my studio by clicking a button to edit on the `/studio/:studioId` page.
  * When I'm on the `/studio/:studioId page:
    * I can click "Edit" to change my studio information.

### Deleting a Studio
* As a logged in user, I want to be able to delete my studio and all images associated with it by clicking a Delete button.
  * When I'm on the `/studios/:studioId` page:
    * I can click "Delete" to permanently delete a studio and all of its associated reviews, images, and other artists.


# Tattoo Images

### View Image

* As a user, I want to be able to view a studio's portfolio (tattoo) images.
  * When I'm on the `/studios/:studioId` page:
    * I can view all the tattoo images for that studio.
  * When I'm on the `/studios/:studioId/images/:imageId` page:
    * I can view the image with bigger dimensions.
  * When I'm on the `/users/:userId` page:
    * I can view all of the images I have uploaded

### Create an Image

* As a logged in user, I want to be able to post an image to the studio that I am a part of.
  * When I'm on the `/studios/:studioId` page:
    * I can fill out a form to upload an image to the studio's portfolio. 
    * This image will appear in both the studio's portfolio and my own portfolio.

### Updating an Image
* As a logged in user, I want to be able to update information about an image that I own.
  * When I'm on the `/studios/:studioId/image/:imageId` or `/users/:userId/images/:imageId` page:
    * I can complete a form to update the information of my image.

### Delete an Image
* As a logged in user, I want to be able to delete a tattoo image I don't want anymore.
  * When I'm on the `/studios/:studioId/image/:imageId` or `/users/:userId/images/:imageId` page:
    * I can click a "Delete" button to delete the image.

# Studio Reviews

### View Reviews

* As a user, I want to be able to view all reviews of a studio.
  * When I'm on the `/studios/:studioId` page:
    * I can view all reviews at the bottom of the page

### Create a Review
* As a logged in user, I want to be able to write a review for studio and upload an image.
  * When I'm on the `/studios/:studioId` page:
    * I can fill out a form up to create the review.

### Update a Review
* As a logged in user, I want to be able to update a review for studio.
  * When I'm on the `/studios/:studioId` page:
    * I can click an "Edit" button to update my review.

### Delete a Review 
* As a logged in user, I want to be able to delete a review for studio and its associated image.
  * When I'm on the `/studios/:studioId` page:
    * I can click a "Delete" button to delete my review.

# Appointments

### View Appointments
* As a logged in user, I want to be able to view what appointments I have with which studio.
  * When I'm on the `/users/:userId/myappointments` page:
    * I can view all my past, current, and future appointments.

### Create an Appointment
* As a logged in user, I want to be able to schedule a booking with a studio.
  * When I'm on the `studios/:studioId/appointments/new` page:
    * I can fill out a form with more details on what tattoo I want.

### Update an Appointment
* As a logged in user, I want to be able to update my appointment details.
  * When I'm on the `/users/:userId/myappointments` page:
    * when I click on an "Edit" button, I can update my appointment form submission. 

### Delete an Appointment
* As a logged in user, I want to be able to delete my appointment.
  * When I'm on the `/users/:userId/myappointments` page:
    * when I click on a "Delete" button, I can delete my appointment.