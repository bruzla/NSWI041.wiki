This page contains the analysis for the Carsharing App.

# Functional Requirements

## Actors

- Lender: A car owner who lists their idle vehicle on the platform to earn income while setting conditions to protect their asset.

- Borrower: An individual who rents a car temporarily through the app, gaining convenient access without the burdens of ownership or maintenance.

## User Stories

- List of user stories can be found [here](https://github.com/bruzla/NSWI041/labels/user%20story).

## Use Cases

- List of use cases can be found [here](https://github.com/bruzla/NSWI041/labels/use%20case).

- Use case diagram:

![Use Case Diagram](https://github.com/user-attachments/assets/c67b4ce6-edba-476e-a96a-d816959ee464)

# Domain Model

## Diagram

![Domain Model Diagram](https://github.com/user-attachments/assets/8d715495-b39d-40a0-8625-15aae6c05cfb)

## Classes

### User
A base class for all system users.

### Lender
A specialized user who offers vehicles for rent.

- Owns vehicles.
- Writes reviews about borrowers.


### Borrower
A specialized user who rents vehicles.

- Makes bookings.
- Receives reviews from lenders.
- Can set preferences  for searching vehicles.

### Vehicle
Representation of a vehicle available for rent.

- Can be booked ([Booking](#booking)).
- Defines [Usage Restrictions](#usage-restrictions)
- Has [Rental Terms](#rental-terms) and [Availability Schedule](#availability-schedule)

### Booking
Represents a reservation of a vehicle for a specific time period.

- Created by a borrower.
- Linked to a specific vehicle.
- May be associated with a review.

### Review
A review written by a lender about a borrower after a rental.
- Belongs to exactly one booking.
- Links one lender and one borrower.

### Preferences
Settings that define a borrower's vehicle search criteria.

### Rental Terms
Conditions under which a vehicle is rented.

### Usage Restrictions
Defines restrictions for vehicle usage.

### Availability Schedule
Specifies when a vehicle is available for booking.

### Photo
Photo of the vehicle or anything in general which is related to this application.

### Geographic boundary
Deines where the borrower is able to drive the vehicle.





