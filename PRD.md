# User Persona
* **Admin:** Moderate and System control
* **Parking Provider:** The ability to provide parking information in the system
* **User:** The ability to search and book parking in the parking provider building

# Functional Requirments

## User Functionality
* As a User I want to be able to register
* As a User I want to be able to log in
* As a User I want to be able to reset my password
* As a User I want to be able to update my personal information
* As a User I want to be able to Logout
* As a User I want to be able to explore parking providers
* As a User I want to be able to search for specific parking providers
* As a User I want to be able to explore parking for a specific provider
* As a User I want to be able to choose parking based on available time and plan
* _As a User I want to be able to choose a car plate (As booking requirements)_ (not finalized)
* _As a User I want to be able to add car plate_ (not finalized)
* As a User I want to be able to choose a parking slot
* As a User I want to be able to pay my parking fee
* As a User I want to be able to display my active parking booking
* As a User I want to be able to display my upcoming parking booking
* As a User I want to be able to display my active parking timer
* As a User I want to be able to display my parking history
* As a User I want to be able to receive a notification if my booking is about to end
* As a User I want to be able to view my ticket
* As a User I want to be able to add my ticket to my Apple wallet 
* As a User I want to be able to cancel my booking (**if the booking is starting in 15 Min not applicable**)
* As a User I want to be able to apply coupon code
* As a User I want to be able to delete my  account

## Parking Provider Functionality
* As a Parking Provider I want to be able to register (as a request to be approved by admins)
* As a Parking Provider I want to be able to log in
* As a Parking Provider I want to be able to reset my password
* As a Parking Provider I want to be able to update my personal information
* As a Parking Provider I want to be able to Logout
* As a Parking Provider I want to be able to add a parking map for my building
* As a Parking Provider I want to be able to add multiple building
* As a Parking Provider I want to be able to view booked slots 
* As a Parking Provider I want to be able to view available slots
* As a Parking Provider I want to be notified if the client wants his/her car to be delivered to his/her gate
* As a Parking Provider I want to be able to view booking details
* As a Parking Provider I want to be able to contact customer support
* As a Parking Provider I want to be able to change the parking status for each slot
* As a Parking Provider I want to be able to generate coupon code
* As a Parking Provider I want to be able to set a timeframe and set use limit per user for my coupons code



## Admin Functionality
* As an Admin I want to be able to log in
* As an Admin I want to be able to reset my password
* As an Admin I want to be able to update my personal information
* As an Admin I want to be able to Logout
* As an Admin I want to be able to manage users
* As an Admin I want to be able to link with the parking camera
* As an Admin I want to be able to view payments and booking lists
* As an Admin I want to be able to book for user
* As an Admin I want to be able to perform car providers' functionality

## PTS (Parking Ticket Scanner) API Integration
* As a PTS I want to be able to scan user tickets and return a response 


## System Functionality
* As a System I want to be able to send invoices to users by email (downloadable)
* As a System I want to be able to add extra money as a penalty if the user booking is finished and the car is still in the slot
* As a System I want to be able not to count coupon code use if the booking is canceled 
* As a System I want to be able to cut a percentage of each parking payment for system owners 



# Non-Functional Requirments
* Observability: Logging, Monitoring
* The API should be secure and protect against common web attacks
* Auditing
* The API should have a response time of less than 500ms
* Rest docs swagger/open-API
* High availability: 99.0 %
* Error handling
* Database Migration
* Testing

# Diagrams



# ARC
## Guest Functionality
* As a Guest I want to be able to explore parking providers
* As a Guest I want to be able to search for specific parking providers
* As a Guest I want to be able to explore parking for a specific provider
* As a Guest I want to be able to choose parking based on available time and plan
* As a Guest I want to be able to choose a parking slot
* As a Guest I want to be able to pay my parking fee
* As a Guest I want to be able to display my active parking booking
* As a Guest I want to be able to display my upcoming parking booking
* As a Guest I want to be able to display my active parking timer
* As a Guest I want to be able to display my parking history
* As a Guest I want to be able to receive a notification if my booking is about to end
* As a Guest I want to be able to view my ticket
* As a Guest I want to be able to view all my guest booking information after registration 
