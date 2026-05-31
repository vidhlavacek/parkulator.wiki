# Architecture

Parkulator follows a client-server architecture with a mobile frontend and a backend service layer connected through HTTP communication. The frontend is built with Expo (a framework on top of React Native for building and running mobile apps) and is responsible for the user-facing part of the system, such as destination input, parking search, map display, and collecting location samples from the device. These samples are then sent to the backend through defined API endpoints, using the agreed request format.

The backend is built with Spring Boot and follows a layered architecture, typically consisting of controller, service, repository, and entity layers on top of the database. The controller layer exposes API endpoints for the mobile application, the service layer contains the main business logic (e.g. parking search, occupancy estimation), the repository layer handles data access, and the entity layer represents persistent domain objects. Its responsibilities include loading parking data from external and static sources, validating and storing telemetry logs, and running scheduled background processes such as parking occupancy estimation.

The connection between frontend and backend is intentionally simple: the frontend collects data and requests functionality, while the backend performs the actual processing and returns structured results. In the occupancy estimation flow, the frontend only sends short movement samples, while the backend filters them, links them to a likely parking, stores them as logs, and later uses those logs in a separate scheduled estimation process. This separation keeps the frontend lightweight and moves the more complex logic into the backend, where it is easier to maintain and extend, especially within the layered structure provided by Spring Boot.

# Data gathering

Data gathering is done in two parts: static data and live data. Static data is gathered from a manually written JSON file, and live data is gathered from the Rijeka Plus API. Data is also periodically refreshed to ensure accuracy.

Data is gathered and uploaded to the database using the Parking Data Service. The Parking Data Service calls the Live Parking Data Service and Static Parking Data Service to retrieve parking data. After data is gathered, the Parking Data Service calls the Parking Location Data Service to obtain the location (latitude and longitude) of each parking.

The diagram below shows the process of data gathering:

<img width="642" height="673" alt="image" src="https://github.com/user-attachments/assets/c42c9c98-4abb-4408-b48d-5ffe7b3325be" />

Detailed UML sequence diagram:
<img width="1825" height="1254" alt="ovaj uml" src="https://github.com/user-attachments/assets/ff08c232-0066-4740-a034-4af90aa21ed1" />


## Live Parking Data Service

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

## Static Parking Data Service

`StaticParkingDataService` is used to load manually prepared parking data from local JSON files bundled with the backend. Its role is to provide the initial static parking dataset and a separate refresh dataset that can later be used to update existing parking records.

The service reads `parkings.json` for the initial import and `parkingsUpdate.json` for later refresh operations. In both cases, each JSON entry is mapped into a DTO object, so the rest of the application works with structured Java objects instead of raw JSON.

While reading the data, the service also creates a `sourceKey` for every parking entry by combining `externalId`, `name`, and `address` into one normalized string. This key is used as a stable identifier that helps match records consistently across static and live data sources. If a file cannot be opened or parsed, the service simply returns an empty list and logs the failure instead of breaking the whole process. 

Code implementation reference:
`[StaticParkingDataService](../src/main/java/hr/parkulator/parkulator_backend/services/DataServices/StaticParkingDataService.java)`

## Parking Location Data Service

`ParkingLocationDataService` is used to resolve a parking lot’s geographic coordinates from its name and address by calling the Nominatim API. Its purpose is not occupancy estimation, but enriching parking records with latitude and longitude so they can later be used by other parts of the system.

Before sending the request, the service builds a search query from the available parking name and address. Because the source data is not always consistent, the query is adjusted depending on what is available: if the name is missing or too generic, the address is used; if the address is missing, the name is used; otherwise both are combined. The address can also be cleaned first by removing prefixes such as street or parking labels so the final query is more likely to match a real location.

The prepared query is then sent to the Nominatim search endpoint, limited to a single result and restricted to Croatia. If a result is returned, the service extracts latitude and longitude and wraps them into a `ParkingLocationDTO`. If no usable result is found or an error occurs during the request or parsing, the service returns `null` and logs the failure instead of stopping the whole flow. 

Code implementation reference:  
`[ParkingLocationDataService](../src/main/java/hr/parkulator/parkulator_backend/services/DataServices/ParkingLocationDataService.java)`

# Parking Search

Searching for parking is done by sending a request containing latitude and longitude coordinates to the server. The server then gathers parking lots within a desired radius from the database. Gathered parking lots are then put through the weighted ranking algorithm and returned to the client.

UML Sequence diagram:
<img width="1337" height="532" alt="uml" src="https://github.com/user-attachments/assets/cc9bb051-c145-411b-9197-70d2bdafd3a1" />



## Parking filtering logic
The method `getFilteredParkings(...)` handles the main parking search flow. It supports filtering by **type**, **maximum distance**, and **maximum price**, based on the user’s location.

### 1. Input validation
- Checks that latitude and longitude are provided and valid.
- If provided, ensures that `maxDistance` and `maxPrice` are not negative.

### 2. Initial filtering (type, distance)
- If `maxDistance` is not provided:
  - Returns all parkings or filters only by `type` if specified.

- If `maxDistance` is provided:
  - A radius-based search is performed starting from the user given value.
  - If no parkings are found, the radius is gradually increased (by 0.1 km steps) up to a maximum of 20 km.
  - This ensures that the user still gets results even if there are no parkings in the exact requested radius.
  - The system also returns a flag to inform the user if radius expansion was needed.

### 3. Price filtering
- If `maxPrice` is provided, filtering is done on the DTO level
- Only parkings with `price <= maxPrice` are returned

#### 3.1 Mapping to DTO
- Parking entities are converted into `ParkingDTO`
- The current price is calculated using `ParkingPrice` rules

- If no pricing rule exists in the database:
  - price is set to `0.0`
  - a message is added (e.g. “No pricing information available”)

- If no valid pricing rule exists for the current time or day:
  - we cannot determine whether the parking is open and free or closed
  - a message is shown (e.g. “No pricing information available. Parking may be free or closed.”)

#### 3.2 Price handling
- Each parking has a list of `ParkingPrice` rules
- Each rule depends on:
  - day of the week
  - time range (opening/closing hours)
The current price of a parking is calculated dynamically during mapping to DTO.

### Scoring
After filtering, the remaining parkings are passed to the scoring service where we have a weighted ranking algorithm for ranking.

## Weighted ranking algorithm
The goal is to convert different metrics into a single comparable score so that the best parking options appear first.

### 1. Feature extraction
For each parking, the following values are collected:
- Price
- Distance of the parking from user (calculated using the Haversine formula)
- Availability (live data or estimated occupancy)

### 2. Normalization
Since price, distance and availability have different scales, they are normalized relative to the maximum value in the current result set:
- Price is normalized against max price
- Distance is normalized against max distance
- Availability is normalized against max availability

This ensures all values are in a **0–1 range**, making them comparable.

### 3. Score transformation
After normalization, values are transformed so that:
- Lower price = better score (`1 - normalizedPrice`)
- Lower distance = better score (`1 - normalizedDistance`)
- Higher availability = better score

### 4. Weighted scoring
Each factor is assigned a weight:
- Price: `0.25`
- Distance: `0.45`
- Availability: `0.30`

The final score is calculated as a weighted sum of these components.
If no valid pricing rule exists for the current time or day, the price component is excluded and only distance and availability are used.

### 5. Final ranking
- Each parking receives a final score (scaled to 0–5)
- Results are sorted in descending order
- Higher score = better recommendation for the user

## Parking occupancy estimation

Some parking lots provide live occupancy data, while others do not expose any information about how full they are. Parking lots without live data are marked in the system with the `isLive` field set to `false`. For these parkings, the system estimates occupancy based on user location data, in a three-step process:

1. The frontend application periodically sends a pair of user location coordinates together with timestamps and a single accuracy value.

2. The backend application receives these logs, validates them, and stores only the records that are considered relevant.

3. The estimation logic runs periodically, loads the relevant logs from the database, and calculates a score that adjusts the currently stored parking occupancy score for each affected parking lot.

### Frontend Location Tracking

Frontend location tracking is implemented by periodically sending the user’s location from the mobile app to the backend. The app uses React Native’s location APIs together with Axios to retrieve the current coordinates and post them on a fixed interval. Each new location is stored (e.g. via AsyncStorage) so that the last two locations are kept, allowing us to send consecutive records (previous and current position) for further processing on the server side.

### Location log service

`LocationLogService` first validates every incoming movement sample and immediately discards the ones that are clearly not usable. The basic criteria are that the second timestamp must be after the first, the time difference between the two points must stay within a short allowed interval, the reported GPS accuracy must be below the configured limit, and both points must lie inside the supported Rijeka area. Samples that fail any of these checks are ignored and never stored.

For the remaining logs, the service determines the most likely parking by checking parkings within a fixed radius around the second location point and assigning each candidate a combined score. This score is based mainly on two factors: how close the parking is to the user and how well the user’s movement direction aligns with the direction towards that parking. Conceptually, the selection works like `combinedScore = 0.7 * distanceScore + 0.3 * headingScore`, and the parking with the highest score is chosen as the best match for that log. 

After the best parking is selected, the service calculates `parkingLikelihood`, a value between `0` and `1` that expresses how strongly the movement sample appears to be related to that parking. This value combines proximity, speed, and heading into a single weighted result, so a user who is closer, slower, and moving more directly towards the parking receives a higher likelihood than someone simply passing by. The processed log is then saved and later used by the occupancy estimation layer. 

<img width="962" height="643" alt="fr na back log" src="https://github.com/user-attachments/assets/62d65f6c-319b-4f4c-be7c-dedca4c42270" />

Code implementation reference: 
`[LocationLogService](../src/main/java/hr/parkulator/parkulator_backend/services/Telemetry/LocationLogService.java)` [web:78][web:88]

### Parking capacity estimation service
`ParkingCapacityEstimationService` is responsible for periodically updating the estimated occupancy of parking lots that do not have live occupancy data available. Instead of calculating occupancy immediately when a new log arrives, the service works in the background and processes recently stored movement logs in fixed time intervals.

The service runs every 5 minutes and looks at logs collected during the previous 5-minute window. If there are no relevant logs in that period, the estimation run simply ends without making any changes.

Each log already contains the parking that was previously identified as the most likely parking related to that movement event. Because of that, the service does not search through all parking lots during estimation. It simply takes the parking linked to the log and applies the effect of that log to that parking's current estimated score.

Only logs that contain the required estimation data are used. Logs are ignored if they are not linked to a parking, if the linked parking already has live occupancy data, or if important fields such as movement category or parking likelihood are missing.

The main idea of the estimation is simple: every processed log slightly increases or decreases the current parking score. The size and direction of that change depend on two things: the movement category assigned to the log and the confidence of that log, stored as `parkingLikelihood`.

Conceptually, the score update can be described as:

$$
updatedScore = currentScore + (categoryImpact \cdot parkingLikelihood)
$$

This means that the movement category determines whether the score should go up or down, while `parkingLikelihood` determines how strongly that movement should affect the result.

After that, the updated value is limited to the valid range:

$$
0.0 \leq score \leq 1.0
$$

This keeps the internal score stable and prevents invalid values from being stored.

Once the score is updated, it is mapped to a simpler occupancy status. In the current version, lower scores represent parking lots that are more likely to be empty, middle values represent moderate occupancy, and higher values represent parking lots that are more likely to be full.

This gives the system two useful representations at the same time: a numeric score that can later be used for ranking and internal logic, and a simpler occupancy category that is easier to display or use in filtering.

In short, the service follows a straightforward flow: it periodically loads recent logs, reads the parking linked to each log, calculates the impact of that log on the parking score, updates the score, converts it to an occupancy category, and stores the result back in the database.

<img width="524" height="653" alt="estimacija" src="https://github.com/user-attachments/assets/71fbc393-285b-4ed6-853d-d3a6e933d6e7" />

Code implementation reference: 
`[ParkingCapacityEstimationService](../src/main/java/hr/parkulator/parkulator_backend/services/Telemetry/ParkingCapacityEstimationService.java)`

## Parking occupancy statistic data

...