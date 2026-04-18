# System Architecture
The Parkulator system is built using a client-server architecture.

- Frontend: React Native (Expo) mobile application
- Backend: Spring Boot REST API
- Database: PostgreSQL

The frontend communicates with the backend using HTTP REST requests.  
The backend processes business logic and interacts with the database.

External services used:
- OpenStreetMap (map rendering)
- Nominatim API (geocoding)
- Expo Location API (GPS location)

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
Each parking lot is ranked using a weighted scoring system:

Score (grade) formula:
Score = (W1 × DistanceScore) + (W2 × PriceScore) + (W3 × AvailabilityScore)

Weights:
- Distance = 0.4
- Price = 0.3
- Availability = 0.3

All values are normalized between 0 and 1.

# Testing
API endpoints were tested using Postman.
