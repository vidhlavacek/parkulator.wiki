# Introduction
Parkulator is a mobile application for finding available parking spots near a desired location in Rijeka, Croatia. The application finds all available parking lots near a user‑specified location and lists them. Parking lots are listed by a calculated grade that takes into account the proximity of the parking lot to the desired location, the hourly parking price, and the availability of parking spots in the parking lot.

Parkulator is intended to be used by people who live in or are visiting Rijeka. Its purpose is to help users easily and quickly find a parking spot near their desired location in the city, reducing the time spent searching for parking and unnecessary driving around. The main task of the application is to locate available parking lots near a user-specified destination and present them in a clear and convenient way.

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
