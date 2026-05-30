# System Architecture
The Parkulator system is built using a client-server architecture.

- Frontend: React Native (Expo) mobile application
- Backend: Spring Boot REST API
- Database: PostgreSQL

The frontend communicates with the backend using HTTP REST requests.  
The backend processes business logic and interacts with the database.

# Database Design
The application uses PostgreSQL as the primary database.

Main entities:
- User (id, username, email, password, dateJoined)
- Parking (id, externalId, name, address, link, type, is_live, available_spots, spots)
- Favorites (id, user_id, parking_id)
- History (user_id, parking_id, timestamp)

Relationships:
- One User -> Many Favorites
- One User -> Many History entries


# API Structure
## Authentication
- POST /auth/register - user registration
- POST /auth/login - user login (returns JWT token)

## User
- GET /users/current - get logged-in user
- PUT /users/username - update username
- PUT /users/email - update email
- PUT /users/password - update password

## Parking
- GET /parkings/{id} - get parking lot by ID
- GET /parkings - get all parking lots
   - Query parameters (optional):
     - type - parking type
     - maxPrice - maximum hourly price
     - maxDistance - maximum distance 
     - lat - latitude
     - lng - longitude

## Favorites
- POST /favorites - add favorite parking
- DELETE /favorites/{id} - remove favorite
- GET /favorites - get user favorites

## History
- GET /history - get user parking history
- DELETE /history - clear history

# Authentication And Security
The system uses JWT (JSON Web Token) authentication.

1. User logs in with email and password
2. Backend validates credentials
3. JWT token is generated and returned
4. Token is used for all protected requests
5. Token expires after 1 hour

Passwords are stored using hashing.

# Parking Ranking Algorithm
Each parking lot is ranked using a weighted scoring system to provide better recommendations to users. The final ranking combines price, distance, and availability.

Score (grade) formula:
- If current pricing information is available:
`Score = (W1 × DistanceScore) + (W2 × PriceScore) + (W3 × AvailabilityScore)`

- If pricing information is not available:
`Score = (W1 × DistanceScore) + (W3 × AvailabilityScore)`

Weights:
- W1 = Distance = 0.45
- W2 = Price = 0.25
- W3 = Availability = 0.3

## Availability logic:
The availability component depends on the type of parking:

1. Closed parking lots
For closed parking lots, availability is based on official data:
- number of available spots  
- total capacity

2. Open parking lots (no official data)
- availability is estimated using the occupancy estimation algorithm

## Occupancy estimation

Open parking occupancy is estimated using user behavior signals:

- number of users near the parking location  
- ratio of moving vs stationary users  
- dwell time (how long users stay in the area)  
- clicks and navigation actions toward the parking  
- distance-based weighting (closer users have higher impact)  

The result is normalized using a sigmoid function:
`EstimatedOccupancy ∈ [0, 1]`

# Testing
API endpoints were tested using Postman.
