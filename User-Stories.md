# Users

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
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

# Feature 1: Experiences

### Create Experiences

* As a logged in user, I want to create listings for Experiences that other users can book.  
  * When I'm on the `/experiences` page:
    * I can host a new Experience that others can book.
      * So that I can share my skills/insights/favorites and engage with the community.

### Viewing Experiences

* I want to be able to view newly listed Experiences as either a logged in or logged out user.
  * When I'm on the `/experiences` page:
    * I can view the ten most recently listed Experiences.
      * So that I can see what other users have to offer.

* I want to be able to view a specific Experience listing and its associated Reviews and Likes as a logged in or logged out user.
  * When I'm on the `/experiences/:id` page:
    * I can view the listing details, number of likes, and any reviews that have been posted.
      * So that I can gauge whether or not this is an Experience that I would like to book or show interest in an Experience that I like the sound of.

### Updating Experiences 

* As a logged in user, I want to be able to edit Experiences that I am hosting by clicking an Edit button associated with the Experience listing anywhere on the site that the particular Experience can be found.
  * When I'm on the `/experiences`, `/experiences/:id`, or `/users/:id/experiences` pages:
    * I can click an "Edit" button to update details for the Experience.
      * So that I can fix any errors or make additions to the Experience I am hosting. 

### Deleting Experiences

* As a logged in user, I want to be able to delete my hosted Experiences by clicking a Delete button for the Experience anywhere it appears on the site.
  * When I'm on the `/experiences`, `/experiences/:id`, or `/users/:id/experiences` pages:
    * I can stop hosting an Experience by clicking a "Delete" button.
      * So that when I do not want to, or I can no longer host an Experience, I can remove it from the site.

# Feature 2: Bookings

### Create Bookings

* As a logged in user, I want to book Experiences that other users are hosting.  
  * When I'm on the `/experiences/:id/bookings` page:
    * I can book an Experience that others are hosting.
      * So that I can learn/experience and engage with something new.

### View Bookings

* As a logged in user, I want to be able to view Bookings that I have created.
  * When I'm on the `/users/:id/bookings` page:
    * I can view all the Experiences that I have booked or that have been booked for my hosted Experiences.
      * So that I can see when I have booked Experiences or when I am hosting them.

*  As a logged in user, I want to be able to view a specific Booking and all the associated information about when the Experience will take place.
  * When I'm on the `/bookings/:id` page:
    * I can view the booking details, start date, end date, and host information.
      * So that I can keep track of when my booked Experiences will be and any pertinent information about them.

### Updating Bookings

* As a logged in user, I want to be able to edit Bookings that I have created by clicking an Edit button associated with the Booking.
  * When I'm on the `/bookings/:id`, or `/users/:id/bookings` pages:
    * I can click an "Edit" button to update details for the Booking.
      * So that I can fix any errors or avoid scheduling conflicts. 

### Delete Bookings

* As a logged in user, I want to be able to delete my Bookings by clicking a Delete button anywhere the Booking appears on the site.
  * When I'm on the `/bookings/:id`, or `/users/:id/bookings` pages:
    * I can cancel an Experience by clicking a "Delete" button.
      * So that I can remove the booking if it no longer works with my schedule or if I decide I do not want the Experience.