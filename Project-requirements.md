# Introduction
Parkulator is a mobile application for finding available parking spots near a desired location in Rijeka, Croatia. The application finds all available parking lots near a user‑specified location and lists them. Parking lots are listed by a calculated grade that takes into account the proximity of the parking lot to the desired location, the hourly parking price, and the availability of parking spots in the parking lot.

Parkulator is intended to be used by people who live in or are visiting Rijeka. Its purpose is to help users easily and quickly find a parking spot near their desired location in the city, reducing the time spent searching for parking and unnecessary driving around. The main task of the application is to locate available parking lots near a user-specified destination and present them in a clear and convenient way.

# Work Breakdown Structure (WBS)
The project is organized using a Work Breakdown Structure (WBS) to divide the project into smaller manageable components. The WBS provides a high-level decomposition of all major tasks.

<img width="2300" height="1300" alt="WBS(2)" src="https://github.com/user-attachments/assets/b0075fac-e87c-45ff-821c-8a46ab62b388" />


# PERT Diagram
The project schedule is modeled using a PERT (Program Evaluation and Review Technique) diagram. The PERT diagram defines task dependencies, durations and the overall project flow.

<img width="1300" height="953" alt="PERT" src="https://github.com/user-attachments/assets/f14032a4-c0a4-41e1-86ea-52d5afedc2ac" />


# Project Requirements

## Functional Requirements

### FR-1 Find Parking

**FR-1.1 Input**
- FR-1.1.1 The application allows the user to enter a destination address.

**FR-1.2 Search**
- FR-1.2.1 The application searches for parking spots within a selected radius (e.g. 500 m).

**FR-1.3 Data Retrieval**
- FR-1.3.1 The application gets parking availability data for Rijeka (e.g. from an API or database).

**FR-1.4 Display Results**
- FR-1.4.1 The application shows available parking options in a list.

**FR-1.5 Display Details**
- FR-1.5.1 The application shows the distance from the destination.
- FR-1.5.2 The application shows the availability status.
- FR-1.5.3 The application shows the price.
- FR-1.5.4 The application shows the type of parking.

**FR-1.6 Parking Ranking (Grade Calculation)**
- FR-1.6.1 The application calculates a ranking score (grade) for each parking lot.
- FR-1.6.2 The application ensures that parking lots are sorted in descending order based on this score.
- FR-1.6.3 The application ensures that the ranking score is based on three factors:
  - distance from the destination
  - hourly parking price
  - availability of parking spots
- FR-1.6.4 The application ensures that each factor is a value between 0 and 1 before calculation.

##### FR-1.6.5 Ranking Formula
- score (grade) = (W1 × DistanceScore) + (W2 × PriceScore) + (W3 × AvailabilityScore)
  - DistanceScore - higher when closer
  - PriceScore - higher when cheaper
  - AvailabilityScore - higher when more spots are free 

*FR-1.6.6 Weights*
- `W1` (Distance) = 0.4  
- `W2` (Price) = 0.3  
- `W3` (Availability) = 0.3 

*FR-1.6.7 Score Definitions*

`DistanceScore`
- Represents how close the parking lot is to the destination.
- Calculated from the distance in meters between user location and parking lot.
- Closer parking = higher score.
- Value between 0 and 1.

`PriceScore`
- Represents how expensive the parking is per hour.
- Lower price = higher score.
- Value between 0 and 1 based on min/max price in dataset.

`AvailabilityScore`
- Represents how many free parking spots are available.
- More available spots = higher score.
- Based on percentage of free spaces.

**FR-1.7 User Location**
- FR-1.7.1 The application retrieves the user’s current geographic location.
- FR-1.7.2 The application requests permission to access device location services.
- FR-1.7.3 The application uses the user’s location as a reference point for parking search.

**FR-1.8 Geocoding**
- FR-1.8.1 The application converts an entered address into geographic coordinates (latitude and longitude).
- FR-1.8.2 The application uses the coordinates as input for parking search.
- FR-1.8.3 The application handles cases where the address cannot be resolved.


### FR-2 Authentication and User Account

**FR-2.1 User Registration**
- FR-2.1.1 The application allows the user to create an account using a username, email and password.
- FR-2.1.2 The application validates the format of the username, email, and password.
- FR-2.1.3 The application ensures the password is at least 6 characters long.
- FR-2.1.4 The application stores the date when the account was created.

**FR-2.2 User Login**
- FR-2.2.1 The application allows the user to log in using their email and password.
- FR-2.2.2 The application verifies the user’s credentials.

**FR-2.3 Token-Based Authentication**
- FR-2.3.1 The application generates a JWT token after a successful login.
- FR-2.3.2 The application ensures the JWT token is valid for 1 hour after it is issued.
- FR-2.3.3 The application uses the JWT token to authenticate user requests.
- FR-2.3.4 The application rejects requests with invalid or expired tokens.

**FR-2.4 Account Management**
- FR-2.4.1 The application allows the user to view their account information (username, email, date joined).
- FR-2.4.2 The application allows the user to update their username.
- FR-2.4.3 The application allows the user to update their email.
- FR-2.4.4 The application allows the user to update their password.
- FR-2.4.5 The application validates updated user data before saving changes.


### FR-3 Favorite Parking Lots

**FR-3.1 Add Favorite**
- FR-3.1.1 The application allows the user to add a parking lot to their favorites list.
- FR-3.1.2 The application stores the relationship between the user and the selected parking lot using user ID and parking lot ID.
- FR-3.1.3 The application prevents duplicate favorites for the same user and parking lot.

**FR-3.2 Remove Favorite**
- FR-3.2.1 The application allows the user to remove a parking lot from their favorites list.
- FR-3.2.2 The application removes the relationship between the user ID and parking lot ID when a favorite is deleted.

**FR-3.3 View Favorites**
- FR-3.3.1 The application allows the user to view their list of favorite parking lots.
- FR-3.3.2 The application displays only favorites that belong to the logged-in user.


### FR-4 Parking History

**FR-4.1 Store History**
- FR-4.1.1 The application stores previously selected parking spots for each user.
- FR-4.1.2 The application saves the user ID, parking lot ID and timestamp of selection.

**FR-4.2 View History**
- FR-4.2.1 The application allows the user to view their parking history.
- FR-4.2.2 The application displays only history entries that belong to the logged-in user.
- FR-4.2.3 The application shows the date and time when each parking spot was selected.

**FR-4.3 Manage History**
- FR-4.3.1 The application allows the user to remove individual entries from their parking history.
- FR-4.3.2 The application allows the user to clear their entire parking history.


## Non-Functional Requirements

### NFR-1 Security
- User passwords must be securely hashed before storage.
- The application uses JWT tokens for authentication and session management.
- JWT tokens expire after 1 hour of inactivity.

### NFR-2 Usability
- The application shall provide a simple and intuitive user interface.
- Users should be able to find parking within a few interactions.

### NFR-3 Reliability
- The application ensures that parking data displayed is as up-to-date as possible.

### NFR-4 Compatibility
- The application will run on both Android and iOS devices using React Native (Expo).


## External Systems

### ES-1 Backend System
- The application backend is implemented using Spring Boot.
- The backend provides REST API endpoints for authentication, parking search, favorites and history management.

### ES-2 Database
- The application uses PostgreSQL as the primary database.
- The database stores user accounts, parking data, favorites and parking history.

### ES-3 Frontend Application
- The mobile application is built using React Native with Expo.
- The frontend communicates with the backend using REST API calls.

### ES-4 API Testing Tool
- Postman is used for testing and validating backend API endpoints during development.
