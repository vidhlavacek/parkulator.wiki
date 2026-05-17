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

...

## Parking Location Data Service

...

# Parking Search

Searching for parking is done by sending a request containing latitude and longitude coordinates to the server. The server then gathers parking lots within a desired radius from the database. Gathered parking lots are then put through the weighted ranking algorithm and returned to the client.

UML Sequence diagram:
<img width="1337" height="532" alt="uml" src="https://github.com/user-attachments/assets/cc9bb051-c145-411b-9197-70d2bdafd3a1" />



## Parking filter by radius

...

## Weighted ranking algoritham

... 

## Parking occupancy estimation

...

## Parking occupancy statistic data

...