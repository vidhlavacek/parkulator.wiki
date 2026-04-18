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

# Live Parking Data Service

The **Live Parking Data Service** is used for gathering initial parking facility data and refreshing parking facility data:

### Initial Data Method 

The initial data method connects to Rijeka Plus API and gets a JSON response. This is done with `Jackson` Java library. Example of Rijeka Plus parking object:
```
{
    "parking_name": "Srednja Delta",
    "category": "Garaže i zatvorena parkirališta",
    "link": "https://www.rijeka-plus.hr/parkiraliste-srednja-delta",
    "parking_data": {
      "parking_id": 8,
      "kapacitet": 596,
      "live_status": true,
      "status_sustava": "OK",
      "slobodno": 494,
      "arhiva_dokumenata": false,
      "last_update_date": "16.04.2026",
      "last_update_time": "19:47",
      "lokacija": {
        "lat": 45.32388375551,
        "lng": 14.4462700528526
      },
      "vrijeme_naplate": [
        {
          "dani_i_sati": "Radnim danom, subotom, nedjeljom i blagdanom:",
          "vrijeme_start": "00:00:00",
          "vrijeme_kraj": "00:00:00"
        }
      ],
      "cijena": [
        {
          "termin": "",
          "cijena": 1.3
        },
        {
          "termin": "Parkirališno mjesto za punjenje električnih vozila",
          "cijena": 3
        }
      ],
      "placanje": [
        {
          "nacin_placanja": "kovanicama i novčanicama na automatskim blagajnama"
        },
        {
          "nacin_placanja": "Maestro, Mastercard, Diners i Visa karticom na automatskim blagajnama"
        }
      ],
      "ogranicenje_vremena": "neograničeno",
      "napomene": "",
      "info_contact": [
        {
          "telefon": "051311401",
          "info_napomene": "Od ponedjeljka do petka 8:00 - 16:00 sati"
        }
      ]
    }
  }
```
The method first extracts all easily accessible attributes, such as the parking name, address, link, type, live-data flag, total number of spots, and number of available spots. After that, it resolves three additional problems:

- **Parking price mapping** is handled by `mapParkingPrice(JsonNode parking)`. This method first iterates over all price entries for a given parking and determines whether the parking has a single default price or multiple special prices with their own time ranges and conditions. Once the pricing pattern has been identified, the method processes either the `vrijeme_naplate` (working hours) or the `cijena` (price) entries accordingly. For parkings with a default price, it combines the default price with each working-hours entry and converts them into `ParkingPriceDTO` objects using `WorkDayEnum` values such as `WORKDAY`, `SATURDAY`, `SUNDAY`, `ALLDAYS`, and `SPECIAL`. For parkings with only special prices, the method parses the natural-language text stored in the `termin` field by using Java regular expressions in order to extract opening and closing hours and determine the appropriate day category. The output is a normalized list of `ParkingPriceDTO` objects that can be used by the rest of the application independently of the original Rijeka Plus JSON structure.

- **Parking zone splitting** is handled by `addressSplitter(String address)`. Some parking entries returned by the API represent parking zones rather than individual parking facilities. In such cases, the address field contains a list of street-level parking locations grouped into a single record. The `addressSplitter` method parses this string, splits it into individual addresses, cleans the extracted values, and creates separate parking records for each address so that the internal data model can represent them as distinct parking facilities.

- The API provides an external parking identifier, but this identifier alone is not sufficient for the application’s internal data model. Some API entries represent parking zones that are later split into multiple individual parking facilities, which means that several internal records may share the same external ID. To ensure that each parking facility can be uniquely identified and correctly matched with its corresponding static metadata, the application creates a custom `sourceKey` for every parking record. This key is composed of `externalId | parkingName | parkingAddress` and is used both for merging live API data with static JSON data and for updating the correct parking entry during refresh operations.

Implementation available in: `src/main/java/hr/parkulator/parkulator_backend/services/LiveParkingDataService.java`

