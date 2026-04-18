# Problems in code

### Getting initial data
The initial idea for obtaining data about parking in Rijeka was to fetch it from the internet using web scrapers or public APIs where available. However, scraping data from private parking providers’ websites is either not allowed by their terms of use or legally unclear, so the project focuses only on officially published data sources. For public parking managed by Rijeka Plus, a REST API is available and is used as the primary dynamic data source. To compensate for missing or unsuitable information in external sources, we maintain a manually curated JSON document that contains the static parking metadata required by the application. The image below illustrates the overall data acquisition process.

<img width="703" height="216" alt="image" src="https://github.com/user-attachments/assets/b8f77a66-9bea-4be3-969a-c12a4ffb8f69" />

The next challenge was parsing the Rijeka Plus JSON response, which exhibits several issues:

- The `vrijeme_naplate` (working hours) and `cijena` (price) fields are sometimes contradictory or logically inconsistent for certain parking facilities.
- Street parking facilities are grouped into larger parking zones, while the application needs a separate record for each individual street or parking lot within a zone.
- The `live_status` field cannot be fully trusted and must be validated against the `last_update_date` and other fields.
- Some fields contain long natural-language descriptions that are difficult to interpret programmatically, for example:  
  _"U garaži KBC Sušak - radnim danom od 00 do 07 te od 19 do 24 sata, subotom od 00 do 07 sati te od 16 do 24 sata, nedjeljom, blagdanom i neradnim danom 00 do 24 sata."_

To solve these problems, the application separates the data acquisition into two services: a **Live Data Service** and a **Static Data Service**. The Live Data Service parses the Rijeka Plus JSON response and dynamically extracts all information that can be reliably normalized to the application’s data model. The Static Data Service reads a manually maintained JSON document that contains parking facilities not covered by Rijeka Plus, as well as entries that cannot be normalized automatically from the API response.

Both services are used during the initial data import and during periodic refresh operations. During a refresh, the Live Data Service updates real-time attributes (such as current availability) for parkings that support live data, while the Static Data Service provides the corresponding static metadata. Parking facilities for which the Live Data Service cannot produce a consistent representation are handled exclusively through the static JSON documents.

More about the implementation of **Live Data Service** : [Technical documentation](Technical%20documentation#live-parking-data-service)
# Problems in other (non-coding) activities

### 
